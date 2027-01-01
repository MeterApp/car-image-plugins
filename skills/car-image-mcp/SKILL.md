---
name: car-image-mcp
description: Connect an agent, IDE or chat app to the Car Image API over MCP, and fix it when the tools do not appear. Covers the hosted HTTP server, the catalog server that needs no sign-in (lookups and free previews), the local stdio alternative, browser OAuth sign-in for plugin installs and chat-app connectors (the plugin takes no key), API-key setup for connections a person adds themselves in Claude Code, Codex, Cursor, Claude Desktop and generic MCP hosts, what each of the twelve core tools costs (catalog lookups, VIN decoding, images, signed URLs, the account) and which twenty-five more ?toolset=all adds (image reports, make logos, 3D models, image options, the API reference, pricing, help and billing links), and how to diagnose a 401, a missing server or an empty tool list. Use for technical setup, sign-in and connection troubleshooting. For a general welcome or help getting started with car images use car-image-setup instead; do not use for calling the API from code (car-image-sdk) or for image workflows once the tools already work (car-image).
---

**ChatGPT image card:** For a free preview, use only `preview_car_image` as the `car-image` skill directs, even when signed in. For a requested account image, after the free vehicle lookup, use `create_car_image_urls` with the returned `vehicle` id, `ttl_seconds: 604800`, `max_uses: 0`, and renewal off. ChatGPT displays the returned images in an inline card. Do not call `get_car_image` first or make another image call to fix display. Reuse an unexpired URL. If the card is unavailable, show the exact returned URL as a clickable link and state expiry. These ChatGPT instructions take precedence over the general chat examples below. Other hosts keep their own display workflow.

When no view is specified, use **Front three-quarter (facing left)**, `view=front-3-4` (35°). Preserve any view the user explicitly requests.

# Connecting over MCP

Two servers expose the same tools. Prefer the hosted one — there is nothing to install and nothing to keep up to date.

- **Hosted (recommended):** `https://carimage.dev/api/mcp`, Streamable HTTP, with browser OAuth sign-in in supported hosts
- **Local stdio:** `npx @meterapp/car-image@latest mcp`, which uses the key `car-image login` saved for the CLI

A third, the **catalog server** at `https://carimage.dev/api/mcp/catalog`, needs no account at all: `resolve_vehicle`, `search_vehicles`, `check_vehicles` (a list of up to 50 in one call, without views), `list_image_options`, `get_pricing`, `search_help` and `describe_api`, plus `preview_car_image`, the picture a vehicle's page on carimage.dev already shows, free. It renders nothing and reads no account, so it never asks anyone to sign in. The plugin connects it next to the hosted server, so an install can look cars up and show previews before the user signs in.

The hosted server defaults to all forty-four tools. Use `?toolset=core` for the twelve core tools an agent needs to find a vehicle, request its image and check usage: `resolve_vehicle`, `search_vehicles`, `decode_vin`, `check_vehicles`, `get_image_availability`, `get_car_image`, `create_car_image_urls`, `get_account`, `request_feature`, `report_issue`, `upvote_feedback` and `submit_review`. Image reports, make logos, 3D models, image options, the API reference, pricing, help and billing links are twenty-five more with `?toolset=all` on the hosted URL or `--toolset all` for `car-image mcp`, forty-four tools in all. Fewer tools cost the agent less context and make the right one easier to pick, so opt in when the agent should also fetch logos, make 3D models or answer product and billing questions; the plugin does.

## Plugin installs: sign in with your browser

The `car-image` plugin configures two hosted servers: **`car-image-catalog`**, the catalog server, which works at once, and **`car-image`**, the hosted server with `?toolset=all` (the skills teach the logo, 3D, pricing and help tools beyond the core twelve), which signs in. **The plugin takes no API key**: your agent opens a Car Image sign-in in the browser and keeps the connection. Sign in when you first want an image: in Claude Code, the agent can start it with the `authenticate` tool Claude Code lists for a server that needs sign-in (`mcp__plugin_car-image_car-image__authenticate`) and hand you the link, or open `/mcp`, select `plugin:car-image:car-image`, and authenticate; complete Car Image sign-in and approve the connection in your browser. `/mcp` shows the connection later and signs in again if needed. Codex, Cursor, Antigravity and the Claude and ChatGPT apps use their connector settings. In the Codex CLI, have the person run `codex mcp login car-image`, approve in the browser and start a new session. Resume their request with the choices they already made. A connection alone never requests an image. Then skip to [Verifying](#verifying).

**A machine with no browser.** The plugin has no key setting (since 1.32.0). Either sign the CLI in with `npx @meterapp/car-image login` (a device code you approve from any browser) and use the local stdio server below, or have the human add the hosted server themselves with `claude mcp add` and their key as a header, as [the install page](https://carimage.dev/install?ref=plugin) shows, instead of the plugin's `car-image` server. The human enters the key there themselves; never ask for it in the conversation and never look for one on the machine to fill it in.

The plugin never sets an `Authorization` or key header. Claude Code treats a configured `Authorization` header as the whole credential and turns off OAuth sign-in, whatever its value. Do not add a header to the plugin's configuration to fix a sign-in problem.

Upgrading from an older release? Update the plugin, restart the host, and sign in with `/mcp`. A key saved in an earlier release's plugin settings is no longer sent (1.32.0); sign in with the browser, or add the server yourself with the key as the install page shows. A server you added yourself with a key header keeps working with that key.

## Chat apps: add it as a connector

A chat app that takes remote MCP servers (custom connectors in Claude, connectors or apps in ChatGPT) needs only the URL: `https://carimage.dev/api/mcp`, for all forty-four tools. The app discovers the sign-in itself (`/.well-known/oauth-protected-resource`), opens Car Image in the browser, and the human approves `images:read` and `account:read` on the consent screen. There is no key to paste, and payments for a connected app are completed by the user in the browser. Direct payment tools require an owner-authorized key with `billing:purchase`.

Once connected, a request for a picture of a car is two tool calls: `resolve_vehicle` (free), then `get_car_image` with the id it returned (one vehicle image of the plan's month); a chat app shows the returned picture inline. In a terminal, where a tool's image does not reach the person, `create_car_image_urls` instead, with the URL as a link. The `car-image` skill has the conversation workflow.

## Manual hosted setup with OAuth

### Claude Code

```bash
claude mcp add --transport http car-image https://carimage.dev/api/mcp
```

Then open `/mcp` and authenticate. Recent Claude Code versions also support `claude mcp login car-image` from a terminal. To have the lookups and previews before signing in, add the catalog server too; it needs no sign-in:

```bash
claude mcp add --transport http car-image-catalog https://carimage.dev/api/mcp/catalog
```

For the core tools only, use `"https://carimage.dev/api/mcp?toolset=core"` as the URL (quote it: the shell would otherwise treat `?` as a glob).

### Other OAuth-capable hosts

Use this in the host’s MCP configuration, such as `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "car-image": {
      "type": "http",
      "url": "https://carimage.dev/api/mcp"
    }
  }
}
```

Sign in using the host’s MCP controls. The bare URL includes make logos, 3D models, pricing and help. Add `?toolset=core` for a smaller tool list.

## Optional API-key or local stdio setup

For a host without OAuth, or an explicit API-key connection, the human gets a key: `npx @meterapp/car-image login` (a browser device flow; it prints the key once and saves it for the CLI) or [the dashboard](https://carimage.dev/dashboard?ref=plugin). Keys need the `images:read` scope.

- **Claude Code:** the human adds the hosted server with `claude mcp add --transport http` and the key as an `X-Api-Key` header, following [the install page](https://carimage.dev/install?ref=plugin).
- **Another host:** the human enters the key in that host's own MCP settings, as an `X-Api-Key` header (or `Authorization: Bearer`, which some hosts then use instead of OAuth), wherever that host keeps secrets. `car-image agent-config --host claude-code|claude-desktop|cursor|chatgpt|generic` prints the configuration for each host. Never put the key in a project file that gets committed, in a URL or in a prompt, and do not add a key header to the plugin's `.mcp.json`.

Local stdio instead, using the key `car-image login` saved:

```bash
claude mcp add car-image-local -- npx -y @meterapp/car-image@latest mcp
```

Append `--toolset all` after `mcp` for all forty-four tools.

## The tools

### Core — every connection has these twelve

| Tool | Costs |
| --- | --- |
| `resolve_vehicle` | free |
| `search_vehicles` | free |
| `decode_vin` | free |
| `check_vehicles` | free |
| `get_image_availability` | free and read-only |
| `get_car_image` | 1 vehicle image a month (each vehicle, color and view once a month) |
| `create_car_image_urls` | 1 vehicle image a month per image; loads included |
| `get_account` | free |
| `request_feature` | free |
| `report_issue` | free |
| `upvote_feedback` | free |
| `submit_review` | free |

Two count against the plan's monthly vehicle images (a view the catalog has not prepared yet counts like any other); no credit is charged for an image, and accounts that paid before 2026-10-25 stay on 1 credit per image until their cutover. The four lookups come first in the table because they come first in use: `resolve_vehicle` turns what was asked for into the catalog vehicle and its id, with a confidence of `high`, `medium` or `low`; `search_vehicles` lists a make's models and a model's years; `decode_vin` turns a full or partial VIN into the catalog vehicle; `check_vehicles` checks a list of up to 100 at once and answers each entry as a match with its id, a suggestion, a miss or an invalid entry (longer lists: `car-image check <file>` or `client.checkVehicles`). `get_car_image` and `create_car_image_urls` then take `vehicle` (that stable `veh_…` id) in place of make, model and year, `color` as a preset or any hex, and `fit`, `background`, `framing` (`consistent`, `tight` or `balanced`, a preset for `trim`/`padding`), `trim`, `padding` and `shadow` alongside width and height, so an agent can ask for exactly the box a layout needs, and `format` accepts `auto` (a signed URL negotiates WebP or PNG per viewer; an inline `get_car_image` delivers PNG for it). `create_car_image_urls` also honors `renew` and `renew_days`, and takes `idempotency_key`: pass one whenever the call might be repeated, because a retry with the same key and arguments replays the first result (`idempotent_replayed: true`) instead of counting again. `get_account` reports the plan in force (`data.plan`), the month's usage (`limits_usage.vehicle_images_this_month`), the credit balance and the key's scopes, whichever credential the connection holds. The four feedback tools are free: `request_feature` files a feature request and `report_issue` a problem with Car Image itself (with the failed call's `request_id` and what you know in `context`; private to the human and the team); both return `similar` items first and file nothing until `force: true`, so `upvote_feedback` a match instead of filing a duplicate. `submit_review` posts the human's own review, in their words. Every one is thanked by email and followed up at each status change.

### Check image availability and quality

After resolving the vehicle, call `get_image_availability({ vehicle, view, color })` when the human wants to know whether it is ready or what quality they will receive. Omit `view` to check all nine. Tell them **prepared means stored and served at once, in any color and size**; a view that is not prepared is put in the queue when it is asked for. Read each view's `cached`, `quality` (`standard`, `enhanced`, `premium`, or null), `upgrade_in_progress` and `render_eta` (for a view that is not prepared, the queue's wait in seconds, an estimate), and `verified` (true: the image served for that view was compared with the manufacturer's own material for that model year and matched; false says only that the view has not been verified yet, as most have not, never that it is wrong); the check is free and read-only. It leaves the queue and image allowance untouched. It does not authorize asking for an image or a quality upgrade. The public `preview_car_image` checks stored preview tiles; a missing preview does not establish that an authenticated image is not prepared. Local stdio needs SDK 1.36.0 / CLI 1.27.0.

### Twenty-five more with `?toolset=all` or `--toolset all`

| Tool | Costs |
| --- | --- |
| `report_image` | free |
| `list_feedback` | free |
| `get_feedback` | free |
| `list_my_feedback` | free |
| `remove_feedback_vote` | free |
| `comment_on_feedback` | free |
| `list_reviews` | free |
| `get_image_landmarks` | free and read-only |
| `get_make_logo` | 1 vehicle image a month per make |
| `create_3d_model` | beta: $5 per vehicle and color, paid by the human in Stripe Checkout (the `402` carries `checkout_url`); free once the account owns the vehicle and color |
| `get_3d_model` | free |
| `publish_3d_model` | free |
| `list_image_options` | free |
| `describe_api` | free |
| `get_pricing` | free |
| `search_help` | free |
| `create_checkout_link` | free; a link the human completes in the browser |
| `get_billing_link` | free; a link the human completes in the browser |
| `checkout_status` | free; polls a Checkout session from `create_checkout_link` until it completes |
| `purchase_plan` | charges a payment token (`spt_…`) for Pro or Business, only under the owner's agent spending limit and a key with `billing:purchase`; dry run first |
| `pay_invoice` | charges a fresh payment token for an open plan invoice (a renewal), under the same limit |
| `list_members` | free; the organization's members and teams with their roles, read only |
| `list_webhooks` | free; the account's webhook endpoints, their events, status and failure streak, read only |
| `list_counted_images` | free; the vehicle images counted toward a month's allowance, oldest first, paginated by `next_cursor`, read only |
| `list_hosted_image_loads` | free; how often each hosted image loaded in a month, most loaded first, crawler loads apart, paginated by `next_cursor`, read only |

What each of these does, and what the billing tools may charge: [references/more-tools.md](references/more-tools.md). The hosted default and the marketplace plugin both include these tools.

## Verifying

Ask the host to list tools (`/mcp` in Claude Code and Codex). The bare hosted URL and `?toolset=all` expose **forty-four** tools. Use `?toolset=core` for **twelve** tools. Plain `car-image mcp` uses core and takes `--toolset all` for the full set. The Git marketplace install also connects `car-image-catalog` for free lookups, previews and product reference before sign-in. The ChatGPT directory connection lists the tools OpenAI has approved for its registered URL. If a tool is missing there, check the actual tool list and explain the available options to the user.

A free end-to-end check that spends nothing:

> "Use search_vehicles to list the model years of the Porsche 911."

Then a real one, which counts one vehicle image of the month:

> "Show me a red 2024 Porsche 911, front three-quarter."

A working connection answers it in two calls, `resolve_vehicle` and then `get_car_image` with the vehicle id, and the picture shows in the chat (in a terminal, a signed URL from `create_car_image_urls`). `get_account` (free) says which account and plan the connection is using, whichever credential it holds.

To check that the server is reachable at all, with no credential, from a terminal:

```bash
curl -sS -i -X POST https://carimage.dev/api/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

A `401` with `WWW-Authenticate: Bearer realm="Car Image API", resource_metadata="…"` is the healthy answer: the server is up and asking for sign-in. Anything `5xx`, or no answer, is an outage. The same request to `https://carimage.dev/api/mcp/catalog` answers `200` with the catalog server's tools, no credential needed. `car-image doctor` tests the REST endpoints with the key the CLI saved.

## When it does not work

No server listed: restart the host, which reads MCP configuration at startup. `car-image` needing authentication before the first sign-in is normal: sign in from the host's MCP controls (`/mcp` in Claude Code) while `car-image-catalog` keeps answering lookups. Twelve tools only: the URL has `?toolset=core`, or stdio lacks `--toolset all`. Symptom by symptom, including 401, 402, 403, 404, 409, 429 and `Input validation error`: [references/troubleshooting.md](references/troubleshooting.md).

## An image that is not prepared yet is queued

Car Image prepares other views on request. `get_car_image` answers at once with `409` and `code: "image_queued"`. This is expected: it is not a failure and not a connection problem, and nothing is counted or charged.

- **Tell the person when to expect it.** The answer carries `eta` (`typical_seconds`, `slow_seconds`, `estimated_ready_at`). Quote that estimate, never a wait from memory. For a vehicle with no image yet, a view other than front-3-4 takes longer, because the front three-quarter view is prepared first. It is an estimate: say "typically" or "around", never promise a time.
- **Ask again later with the same call.** Wait `retry_after_seconds` (the `Retry-After` header, 30 to 600 seconds). Asking earlier is free and answers the same `409` with what is left of the wait, so do not loop and do not hold the conversation: tell the person to ask again around `eta.estimated_ready_at`.
- **Never substitute another vehicle or view** to have something to show. Offer a view that is already prepared only as the person's choice, named as the view it is: the answer's `ready_views` lists the vehicle's views prepared now (`get_image_availability` says it too, free). When it has none, `ready_vehicles` may list other vehicles of the same make prepared now: offer one only as the person's choice, named as the other vehicle it is.
- **Signed URLs still come back.** `create_car_image_urls` returns every URL and lists the images that are not prepared under `queue.images` (`index`, `queued_at`, `eta`). Such a URL answers `409` `image_queued` until its image is prepared, stays valid, and serves it after. Give the person the URL and the time to expect it. An image that could not be prepared today is listed under `unavailable` (`index`, `code`, `retry_after_seconds`): its URL answers `502` for now, so do not show it, and ask again after that time.
- **For code, two ways to be told instead of asking again:** the account's webhook endpoints receive a signed `image.ready` event, and `notify=email` on `GET /api/v1/images/car` (`"notify": "email"` in a `POST /api/v1/image-urls` body) emails the address on the account once when what the request queued is ready.

Once prepared, a view is stored and every color and size of it is served from storage. An account may queue as many views a day as its plan may start new images; past that the answer is `429` with `code: "image_preparation_rate_limited"`.

## Keeping the key safe

- A key is created in the dashboard and lives where the human put it: the host's own MCP settings, the CLI's login, or a deployment or CI secret. Never in a config file that gets committed. The plugin itself holds none.
- An agent never handles the key. It uses the connection the host already authenticated and never looks for a key on the machine to pass along.
- Never print the key, paste it into a chat, or include it in a screenshot or a bug report. Quote the `request_id` instead.
- A key that has leaked should be revoked in the dashboard and replaced. Revoking also invalidates the signed delivery URLs that key created.


## Product help and billing links

Pricing, licensing and terms questions, and a human's request to subscribe, buy an Image Pack or open billing settings, belong to the `car-image-support` skill (`search_help`, `get_pricing`, `create_checkout_link`, `get_billing_link`). [Help center](https://carimage.dev/help?ref=plugin).
