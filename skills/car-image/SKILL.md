---
name: car-image
description: "Show or fetch a studio-quality catalog vehicle image with a transparent background (any make, model and year from 1931-2027), in a conversation or for a product page, a listing, a comparison, an email or a deck. Every image takes two steps - look the vehicle up first (resolve_vehicle, search_vehicles or decode_vin, free, the vehicle-catalog skill), then show it by its vehicle id (create_car_image_urls for the inline ChatGPT card; get_car_image in other chat hosts; one vehicle image of the plan's month). Covers the Car Image API by Meter - the chat workflow, angles, paint, sizing, what a plan counts (vehicle images), and how to handle 402, 404 and 429. Works before sign-in: lookups and a free preview of the picture a vehicle's page already shows (preview_car_image), then the account for the exact image. Use for any request involving a picture of a car, truck, motorcycle or other vehicle, including \"show me a car\" or \"a random car\"; do not use for embedding URLs in a browser or document (car-image-urls), SDK and CLI code (car-image-sdk), 3D models (car-3d), or connection setup (car-image-mcp)."
---

**ChatGPT image card:** For a requested image, after the free vehicle lookup, use `create_car_image_urls` with the returned `vehicle` id, `ttl_seconds: 604800`, `max_uses: 0`, and renewal off. ChatGPT displays the returned images in an inline card. Do not call `get_car_image` first or make another image call to fix display. Reuse an unexpired URL. If the card is unavailable, show the exact returned URL as a clickable link and state expiry. These ChatGPT instructions take precedence over the general chat examples below. Other hosts keep their own display workflow.

When no view is specified, use **Front three-quarter (facing left)**, `view=front-3-4` (35°). Preserve any view the user explicitly requests.

# Car Image API

Studio-quality, transparent-background images of any vehicle in the open [`@meterapp/vehicle-db`](https://github.com/MeterApp/vehicle-db) catalog — 1,651 makes, 43,971 models, model years 1931-2027. Nine views, any paint color, PNG/WebP/JPG up to 2560 px (1024 px for older images).

## Check readiness and quality

Whether a view is prepared, at which quality and whether it is verified: `get_image_availability({ vehicle, view, color })`, free and read-only, never a reason to request an image. How to read and report it: [references/availability.md](references/availability.md).

## Two steps, every time

**1. Look the vehicle up (free).** Do this before every image request, including for a car you know well and a car you picked yourself. If the `vehicle-catalog` skill is available, use it for this step: it covers ambiguity, VINs, years and what to do when nothing matches. The short version:

- `resolve_vehicle({ query })` with the year, make and model, plus the view and paint if the user named them: `"red 2018 Mazda MX-5 Miata, side view"`. It returns `params.vehicle_id` with a `view` and a `color`, `confidence` and up to five `candidates`. `extracted` is what the phrase itself said: where `extracted.view` or `extracted.color` is null, the value in `params` is only the default (`front-3-4`, `silver`), not something the user chose. Leave descriptions out of the phrase ("the electric one", "their sporty model"): it reads names, not descriptions. When the user gave no year, put one in and say which you chose.
- `decode_vin({ vin, year? })` when the user gave a VIN; `search_vehicles({ query, year?, limit? })` to list a make's models or a model's years.

**2. Show it by id (one vehicle image).** `get_car_image` with `vehicle: "veh_…"`, `view` and `color`, plus `package` when the lookup returned `params.package` (`f-sport`): the id alone is the car without it. It returns the picture itself, and a chat app shows it inline with the result (in claude.ai the image appears in the conversation; where the host lets you attach a file to the reply, attach it). No URL is needed for that: do not also call `create_car_image_urls` for the same image. Never retype the make, model and year once you hold the id. `view` defaults to `front-3-4` and `color` to `silver`: when the user named no paint, pick one that suits the car or leave the default, and say which it is.

```
resolve_vehicle({ query: "red 2018 Mazda MX-5 Miata, side view" })
  → params: { vehicle_id: "veh_59854qbgfvar3", make: "mazda", model: "mx-5", year: 2018, view: "side", color: "red" }, confidence: "high"
get_car_image({ vehicle: "veh_59854qbgfvar3", view: "side", color: "red", width: 960, height: 600, trim: true, padding: 8, background: "#f4f4f4" })
  → the PNG, shown inline; credits_charged: 0, vehicle_images: { used, included }, source: "cache", request_id
  → or, when the view is not prepared yet: 409 image_queued with eta and retry_after_seconds (queued, nothing counted)
```

**Why the lookup is not optional.** The catalog files cars under its own names, which are often not the names people, or you, use. That Miata is `mx-5`; a Mercedes C 300 is `c-300` in one year and `c-class` in another; a name the catalog used in the 1990s may be gone by 2018. A make and model typed from memory can answer `404` for a car the catalog carries, and a name that does resolve can land on a neighbouring model. The lookup costs nothing and takes one call; a wrong render uses up an image of the month and the user's trust.

**Read the lookup before you spend:**

| The lookup says | Do |
| --- | --- |
| `params.year` is not the year asked for (`extracted.year`) | Pause the image request. The car may be filed under another name that year: `search_vehicles` with the make, the model family and `year`. If that finds it, request the image with that id and say which catalog model it is. If not, the catalog lacks that model year: say so, offer the year it has, and ask. |
| `confidence: "low"` | Show the candidates and ask. Wait for the person to choose before requesting an image. |
| `confidence: "medium"`, in the year asked for | Render, and say in one line which vehicle you chose. |
| `confidence: "high"`, in the year asked for | Render. |
| No match | Not yet a missing vehicle: send only the year, make and model again, or `search_vehicles` with the model family alone. Its `suggestions` are close vehicles, not matches: name them and ask. When the catalog really lacks it, say the catalog does not carry it and stop; never substitute another car. |

The rows are in order: the first one that fits decides. `candidates` lists the nameplate's other variants that year (a Giulia Quadrifoglio next to the Giulia); offer them when the user may have meant one, and never treat them as a reason to stall a `high` match.

**Skip the lookup only** when you already hold the vehicle's id from this conversation (another angle or color of the vehicle you just showed) or the user handed you a `veh_…` id.

## Before the account is connected

The plugin runs two servers. **`car-image-catalog`** needs no account and works from the first session: `resolve_vehicle`, `search_vehicles`, `check_vehicles`, `preview_car_image`, `list_image_options`, `get_pricing`, `search_help` and `describe_api`. **`car-image`** is the account: the image in the view, paint and size asked for, signed URLs, VINs, lists, logos, 3D models and the balance. Until the user signs in, the host lists no `get_car_image` or `create_car_image_urls`; Claude Code shows `plugin:car-image:car-image` as needing authentication and may list an `authenticate` tool for it (`mcp__plugin_car-image_car-image__authenticate`).

When the user asks for a picture and `get_car_image` is not available:

1. **Look the vehicle up anyway**, as in step 1. Nothing about the lookup changes, except that `decode_vin` is on the account server: before sign-in, ask for the year, make and model a VIN stands for, or connect first.
2. **Show the free preview.** `preview_car_image({ vehicle })`, with `view` and `color` only when the user named them, returns the picture the vehicle's page on carimage.dev already shows, when one is stored. Display `data.preview` by the host rules below (its `markdown` in Claude's apps; in a terminal, the plain `url` on its own line) and say it is a preview, naming its view and paint when they differ from what was asked. A preview URL never expires. A preview only shows stored images. A `null` result means the requested preview is unavailable; `data.other_years` may then list other model years that have one. Ask the user before previewing one of those, and name its year. `data.stored` lists every stored view and paint, and `data.page` is the vehicle's page.
3. **Offer the account for what the preview cannot do, in one or two lines:** another view, paint or size, a file, or the image in a page, app or document (an image from the account counts one vehicle image of the plan's month and carries the plan's license; the preview is for looking at). A preview in the view and paint asked for answers the request: offer the rest, and reuse the preview for this request. To connect, in Claude Code call the `authenticate` tool when it is listed and give the user the URL it returns: it opens Car Image's sign-in provider (a supabase.co address), then carimage.dev, and works while this session is open. Otherwise ask them to run `/mcp`, choose `plugin:car-image:car-image` and **Authenticate**. In other hosts, connect Car Image in the MCP or connector settings. Signing up is free, and the Free plan includes 30 free vehicle images; the user needs no key for this.
4. **When the user says they have signed in, or the account tools appear, finish the original request** without asking them to say it again: `get_car_image` with the id you already hold.

Do not stop at "authentication required", and do not send the user to the website to make the image by hand. Work that needs no image needs no account either: explaining views, sizes and prices, or writing code against the API (`describe_api`, `list_image_options`, `get_pricing`; the code itself needs the user's own key, the `car-image-sdk` skill).

## In a conversation

Show the picture with `get_car_image`, once per image. In Claude's apps (claude.ai, Claude Desktop, mobile) and other chat apps that display a tool's image, the image appears inline with the result: that is the answer. Do not paste a URL as well, download it again, or make another paid image call to "fix" the display. If the host offers a way to attach a file to the reply, attach the returned image.

**Where the person cannot see a tool's image**, fall back to one signed URL: in a terminal (Claude Code, Codex), or a host that hands tool images to the model alone. Call `create_car_image_urls` once instead of `get_car_image` (not after it), with one `images` entry, `ttl_seconds: 604800` (seven days) and `max_uses: 0`, renewal off unless the user asks for a link that outlives the week, and show it by host:

- In a terminal such as Claude Code, put the plain `data[].url` on its own line; the terminal makes it clickable, and Markdown image syntax does not render there.
- In Codex, show each exact returned `data[].url` as a normal clickable Markdown link, for example `[View the vehicle image](https://example.com/image.png)` with the returned URL substituted, not Markdown image syntax. Open that same URL with an available browser-opening tool, preferably the in-app browser (for example, `open_in_codex` with a browser target). Keep the link in the final reply whether opening succeeds or not, and do not claim the browser opened unless the tool confirms it.
- Elsewhere, paste each returned `data[].markdown` outside code fences where inline images render, otherwise link the URL. State the expiry.

If you already showed the picture with `get_car_image` and the person then asks for a link, mint the URL then: on a plan the same image again this month counts nothing more. Reuse an unexpired URL already in the conversation for the same image. A link for a page, an email or a document is the `car-image-urls` skill.

- **Ask for a frame that suits a chat**, beside `vehicle` (in `get_car_image`, or in the `images` entry of a URL): `width: 960, height: 600, trim: true, padding: 8, background: "#f4f4f4"` gives a wide image the car fills, on a light surface that reads in both light and dark themes. The dimensions and the padding are numbers and `trim` is a boolean. With no sizing at all the image is a 1024 px square with the car floating in the middle; without a `background` a dark car can vanish on a dark theme. Keep the background transparent when the image is going onto a page.
- **Default to the hero angle**, `front-3-4`, unless the user named one.
- **Say what is shown**, in one or two lines: year, make, model, view and paint, and that it is a catalog illustration of the model. Mention the month's usage (`vehicle_images.used` of `included` in the result; `billing.vehicle_images` on a URL) when the allowance is nearly used or the user asks.
- **Offer the next step**, once: another angle or paint, the same view of another car to compare, a link for a page or email (`car-image-urls`), a 3D model (`car-3d`).
- **When the user did not name a car** ("a random car", "surprise me", "a fun convertible"), choose one yourself: a specific year, make and model, and a paint. Look it up and request its image, and name your pick in the reply. Vary the pick from one request to the next.

### What people ask for

Common requests with their calls and counts (every angle, a paint shortlist, comparisons, a VIN, a logo, usage questions, "that looks wrong"): [references/requests.md](references/requests.md).

A request for more than three images is a batch when the user has not specified a count: say the number and the cost, and wait for a yes.

## What an image counts — say this before a big batch

A plan counts **vehicle images**: one vehicle in one color from one view, counted once per UTC month, then delivered as often as needed at any size and format. A view not prepared yet answers `409` `image_queued` (nothing counted): tell the person when to expect it, ask again after `retry_after_seconds`, and never substitute. Free: 30 vehicle images per account, not per month. There is no overage: a `402` is a question for the human. Lookups, VIN decoding, options and the account are free; a 3D model is a beta at $5, paid upfront by the human. Tell the user the number before a batch they did not size, and call `get_account` first when it is large. Plans, credits, the queue and the credit meter: [references/billing.md](references/billing.md).

## Pick the right call

| You need | Use |
| --- | --- |
| Show a vehicle in chat | `get_car_image` → the picture inline with the result; in a terminal, `create_car_image_urls` once instead and the URL as a link |
| A first look before the user has signed in | `preview_car_image` (free, catalog server; the picture the vehicle's page shows, when one is stored) → see [Before the account is connected](#before-the-account-is-connected) |
| Which vehicle a request means, and its id | `resolve_vehicle` (free) first → see the `vehicle-catalog` skill; use `params.vehicle_id` for the image request |
| A VIN, full or partial | `decode_vin` (free) → year, make, model, trim, engine and the catalog `vehicle.id` for the image request; see the `vehicle-catalog` skill |
| To list a make's models or a model's years | `search_vehicles` (free; returns a vehicle id per year) |
| Which vehicles of a list (a catalog, a spreadsheet) the catalog carries, with their ids | `check_vehicles` (free, up to 100 per call; `car-image check <file>` or `client.checkVehicles` for longer lists) → see the `vehicle-catalog` skill |
| Image bytes or a file | `get_car_image` (one vehicle image) — returns the MCP image plus the billing usage, `source` (`cache`), `request_id`, or `409` `image_queued` with an ETA when the view is not prepared yet; for a script or backend, the CLI or SDK (`car-image-sdk`) |
| A URL a browser, email or document can load | `create_car_image_urls` → see the `car-image-urls` skill |
| The month's allowance before a batch | `get_account` (free) |
| A catalog make logo | `get_make_logo` (1 vehicle image) — inline image; make and transforms only; no trademark license |
| A 3D model (GLB, USDZ, FBX) of a vehicle | `create_3d_model` (beta, $5 paid by the human through the `checkout_url` its `402` returns; free once owned) then `get_3d_model` (free) → see the `car-3d` skill |
| A 3D model on a web page, with no key in the page | `create_3d_model` with `publish: true`, or `publish_3d_model` (free) → paste `public.embed.html`; see the `car-3d` skill |
| Valid views, colors, sizes, formats, pricing | `list_image_options` (free) |
| Current prices or product help | `get_pricing`, `search_help` (free) → see the `car-image-support` skill |
| Human-requested checkout or billing settings | `create_checkout_link`, `get_billing_link` (free links; the human confirms in the browser) → see the `car-image-support` skill |
| API reference | `describe_api` (free) |

The rows from `get_make_logo` down are included by the hosted endpoint and marketplace plugin, or with `car-image mcp --toolset all` for stdio. The `car-image-mcp` skill explains both.

Without MCP tools connected, the same operations are REST endpoints and CLI commands: [references/rest-and-cli.md](references/rest-and-cli.md).

## What you can ask for

- **Views:** nine: eight in order around the car, `front`, `front-3-4` (the hero, the default), `side`, `rear-3-4`, `rear`, `rear-3-4-right`, `side-right`, `front-3-4-right`, then `top` (straight down from above, nose up). `front-3-4`, `side` and `rear-3-4` show the car's left side with the nose pointing left; each `-right` twin shows its right side with the nose pointing right, so pick the one that faces into your layout
- **Colors:** any paint. The 15 presets `white black gray silver blue red green brown beige tan orange yellow gold burgundy purple` (`grey` is `gray`), any other CSS color name (`navy` is `#000080`), or any hex (`"#1a2b3c"` in JSON, `color=1a2b3c` in a URL); a custom paint counts like a preset: one vehicle image per color. `resolve_vehicle` reads paint words such as navy, charcoal and cream onto the presets
- **Vehicle ids:** every make, model and year has a stable id such as `veh_395yw8tn73ff8`; pass it as `vehicle` in place of make, model and year (both together is a 400)
- **Formats:** `png` (transparent), `webp`, `jpg`, or `auto` (WebP or PNG negotiated from `Accept`), up to the stored image's own size: a 1024 px square for older images, a canvas of up to 2560 px for new ones
- **Sizing:** `size=thumb|small|medium|large` (256/512/768/1024), or `aspect_ratio`/`resolution`, or `width`/`height` up to the stored image's own size (a larger size is clamped, a box keeping its shape) — both together return exactly that box, placed by `fit=contain|cover|inside`; `trim` crops to the car first (`framing: "balanced"` or `"tight"` names that composition); a soft ground shadow is under it by default and `shadow: false` leaves it out; `background` flattens onto a solid color

### Getting the size right

Every sizing input (`size`, `aspect_ratio`, `resolution`, `width`/`height`, `fit`, `framing`, `trim`/`padding`, `shadow`, `market`, `background`, `format`), when to use each, and worked examples: [references/sizing.md](references/sizing.md).

## Authentication

The catalog server needs no credential. The account server signs in through browser OAuth managed by the host: the plugin itself takes no key. If the account tools work, use that connection; it is the only sign-in you need. If they ask for sign-in, follow [Before the account is connected](#before-the-account-is-connected): the `authenticate` tool, or `/mcp` in Claude Code (select `plugin:car-image:car-image` and authenticate).

You never handle a key yourself, never ask for one and never put one where a browser, repository or log can see it: [references/keys.md](references/keys.md).

## Work the user can trust

1. **Look up before you spend.** Look up each vehicle once before its first image request. An image of the wrong vehicle still counts against the allowance.
2. **Ask when it is ambiguous.** "Civic" spans four decades and a dozen bodies. On `low` confidence, or when the candidates are different cars, show them and let the user pick.
3. **Reuse the id and the parameters.** One lookup serves every view, paint and size of that car, and an identical request hits the cache, so repeats stay fast.
4. **Write real alt text.** "2024 Porsche 911, side view, red" — not "car image".
5. **Describe images as catalog illustrations.** They represent a make, model and year. For a used-car listing, label the image as representative and avoid claims about exact options or the individual vehicle.
6. **Close the loop.** When the user comments on an image, point them at the Recent images card on [the dashboard](https://carimage.dev/dashboard?ref=plugin#feedback), where an image is rated; there is no tool for it.
7. **Say so, don't substitute.** When the catalog lacks the vehicle, say it does not carry it and stop. Never substitute another vehicle for the one requested.

## When something fails

Every failure carries a `request_id`: keep it, support needs it. A `402` means stop and ask the human (never retry, buy or change a plan); a `404` means read the problem's `suggestions` or look the vehicle up, never send the same name again; a `409` `image_queued` is not a failure, so ask again after `retry_after_seconds`; a `429` or `503` means wait `Retry-After`. What to do for each status, and how to report a bug: [references/failures.md](references/failures.md). Every `type` URI: [references/errors.md](references/errors.md).

## Never do these on your own

- Request an image before looking up the vehicle, or send a name again after a `404`.
- Buy an Image Pack, or subscribe to, change or cancel a plan, or touch billing. A `402` of either kind is a question for the human, not a purchase to make.
- Request a large batch the user did not ask for. Confirm the count and the cost first.
- Create a 3D model without saying it is in beta and costs $5, paid upfront, or pay for one yourself: hand the human the `checkout_url`.
- Put the API key anywhere a browser, a repository or a log can see it.
- Claim an image is a photograph of a specific vehicle.

## Make logos

`get_make_logo({ make })` (on `?toolset=all`, which the plugin configures) counts as one vehicle image. Logos are third-party trademarks: no license is granted. Counting, options and terms: [references/logos.md](references/logos.md).

## Product help and billing links

Questions about pricing, licensing, terms or an Enterprise agreement, and a human's request to subscribe, buy an Image Pack or open billing settings, belong to the `car-image-support` skill (`search_help`, `get_pricing`, `create_checkout_link`, `get_billing_link`). A link is never a purchase: the human completes it in the browser. [Help center](https://carimage.dev/help?ref=plugin).
