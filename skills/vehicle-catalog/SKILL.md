---
name: vehicle-catalog
description: Look a vehicle up before requesting an image - turn what someone asked for ("a 2018 Miata", "the new 911 GT3", a VIN) into the exact catalog make, model and year the Car Image API uses and the stable vehicle id (veh_…) that names it, or check what a make offers and which years exist, or which of a whole list of vehicles the catalog carries. Covers resolve_vehicle, search_vehicles, check_vehicles for lists and free VIN decoding (full or partial VINs), reading confidence and year mismatches, trims and body styles, picking a car when none was named, missing vehicles, and the open @meterapp/vehicle-db package for offline lookups, dropdowns and validation. Use first, before any image, signed URL or 3D model of a vehicle, and when building a vehicle picker or validating user input; do not use for fetching the image itself (car-image), embedding it in a page (car-image-urls) or making a 3D model (car-3d).
---

**Lookups stop at the answer.** A coverage check never needs an image call. For a requested free sample, pass the confirmed id to the `car-image` skill for `preview_car_image`, even when signed in. For an account image in ChatGPT, use `create_car_image_urls` once as that skill directs.

When no view is specified, use **Front three-quarter (facing left)**, `view=front-3-4` (35°). Preserve any view the user explicitly requests.

# Finding the right vehicle

Image requests use **make, model, year** — or by the one **vehicle id** that stands for the three. The lookup comes first, every time: the catalog files cars under its own names, an image of the wrong vehicle still counts against the plan's month, and a 3D model of the wrong car costs the human $5.

The catalog is the open [`@meterapp/vehicle-db`](https://github.com/MeterApp/vehicle-db) — 1,656 makes and 44,055 models across model years 1931-2027, built from public sources (NHTSA vPIC, UK DfT/DVLA, NZTA, Malaysia JPJ and others). It covers cars, motorcycles, trucks, buses, MPVs and more, internationally — not just the US market. Every make, model and model year also has a public page under the same slugs, from [carimage.dev/cars](https://carimage.dev/cars?ref=plugin) down to `/cars/<make>/<model>/<year>`: link it when a person wants to browse what the catalog holds.

All the lookups below are **free**. Use them liberally.

`resolve_vehicle`, `search_vehicles` and `check_vehicles` also work before anyone signs in: the plugin's `car-image-catalog` server serves them with no account (`check_vehicles` there takes up to 50 a call, without `views`), together with `preview_car_image`, the picture a vehicle's page already shows (the `car-image` skill, "Free previews and sign-in"). For a list, check it in one call rather than one lookup per car. `decode_vin` is on the account server, like `get_car_image`.

## Check readiness and quality

When the human asks whether an image is already prepared/cached or what quality it has, resolve the vehicle first, then call `get_image_availability({ vehicle, view, color })`. Omit `view` for all nine. **Prepared means stored and served at once, in any color and size.** A view that is not prepared is put in the queue when it is asked for and is typically ready in minutes. Report `cached` and `quality` (`standard`, `enhanced`, `premium`, or null), and for a view that is not prepared `render_eta`: the queue's wait in seconds, an estimate. Each view also carries `verified`: true means the image served for that view was compared with the manufacturer's own material for that model year and matched. It is a separate fact from prepared, and most views are not verified yet: say so when a view is verified, and never describe one that is not as wrong or doubtful. The check is free and read-only. It leaves the queue and image allowance untouched. Checking never authorizes asking for an image or upgrading one. A missing public preview is not proof that an authenticated view is not prepared.

## Look up, then hand over the id

| You have | Call | Take |
| --- | --- | --- |
| A car named in words ("2018 Mazda MX-5 Miata") | `resolve_vehicle({ query })` | `params.vehicle_id`, plus `params.view`, `params.color` and, when the words named one, `params.package` |
| A VIN, full or partial | `decode_vin({ vin, year? })` | `vehicle.id` |
| A make, and a question about what it offers | `search_vehicles({ query, year?, limit? })` | `id` (the year the query names) or `ids` by year |
| Nothing named ("a random car", "something sporty") | choose a year, make and model yourself, then `resolve_vehicle`; name your pick in the reply | as above |
| A list of vehicles (a catalog, a spreadsheet, a feed) | `check_vehicles({ vehicles: [{ make, model, year, ref? }] })`, up to 50 on the catalog server or 100 on the account server | `results[].vehicle.id` of each match |

Then use the id: `get_car_image({ vehicle, view, color })` to show it in chat (the picture appears inline; the `car-image` skill), `create_car_image_urls` with the id in its `images` array for a page, app, email or document (`car-image-urls`) or as a link in a terminal, `create_3d_model` for a model (`car-3d`). One lookup serves every view, paint and size of that car. When it returned a `package` (`f-sport`), pass that to the image tools too: the id alone is the car without it.

## Words in, a vehicle out

`resolve_vehicle` (REST: `POST /api/v1/images/resolve`) takes a phrase and returns `params` (with `vehicle_id`), `display`, `candidates`, `confidence` (`high`, `medium` or `low`) and `extracted`, what it read out of the phrase.

When the human named a market of sale, or the list is for one, pass `market` (a two-letter country code such as `AU`) to `resolve_vehicle` or `check_vehicles`: some model years look different in different markets. A vehicle whose own images we have published for that market is served as the car sold there; every other vehicle gets the default appearance, and the answer's `appearance` (`{ market, scope: "default" }`, or scope `"market"`) says which was served; a market never changes which vehicle matches, only which appearance packages a name may end in. Omit it otherwise, and never guess it from where the human is.

```
"red 2018 Mazda MX-5 Miata, side view"
  → params: { vehicle_id: "veh_59854qbgfvar3", make: "mazda", model: "mx-5", year: 2018, view: "side", color: "red" }
    confidence: "high", extracted: { year: 2018, color: "red", view: "side" }
```

It is deterministic, with no model behind it, so write the phrase it can read:

- **Year, make, model.** The make first, then the model, is read by the rules the image endpoints read them with, so the answer is the vehicle the image request would use. Give the make whenever you know it: "mustang" alone is a guess among every make's Mustang, "ford mustang" is not.
- **A view and a paint, if the user named them.** "side", "from behind", "front 3/4", "three-quarter view", "rear three quarter right"; a preset, a hex such as `#1a2b3c`, or a paint word (navy, charcoal, cream) that maps onto a preset. You do not need to parse these yourself.
- **Nothing else.** A description is not a name. "That blue BMW wagon", "a mid-2000s Civic", "the electric one", "the new shape" do not resolve: turn them into a year, make and model first, and when you cannot tell which car is meant, ask. "A mid-2000s Civic" becomes "2005 Honda Civic", offered to the user, not picked silently.
- **Put the model year in.** Without one the answer is the model's latest catalog year, which can be next year's car. When the user gave no year, choose one and say which.

**Act on what comes back**, in this order:

- **`params.year` differs from `extracted.year`** — the catalog has no model of that name in the year the user asked for, and the answer is another year of it. Pause the image request. First check whether the car is filed under another name that year: `search_vehicles` with the make, the model family and `year` ("Mazda MX-5", 2018). If that finds it, use that id and say which catalog model it is; if not, say the catalog lacks that model year, offer the year it has, and ask.
- **`low`** — a guess. Show the candidates and ask. Wait for the person to choose before requesting an image.
- **`medium`** — an interpretation: a badge read as its family, trim words set aside, a body the catalog has no separate model for ("Civic hatchback" answered with the Civic), or a model name several makes use with no make given. Render, and say in one line which vehicle it is.
- **`high`** — the name the catalog uses, or a reviewed name for the same car (a 2018 "MX-5 Miata" is `mx-5`, a "GR Supra" is `supra`), in the year asked for. Render.
- **No match** — not yet a missing vehicle. Drop everything but the year, make and model and try again, or call `search_vehicles` with the model family alone. When the catalog really lacks it, say so plainly and stop. Do not substitute a similar car.

`candidates` lists what else the phrase could be: for a vehicle named with its make, the nameplate's other variants that year (the 911 Carrera and GT3 next to the 911). Offer them when the user may have meant one ("Civic" covers a dozen bodies across four decades), and never treat them as a reason to stall a `high` match.

## Vehicle ids

Every make, model and year in the catalog has an id such as `veh_395yw8tn73ff8` (the 2023 Ford F-150): `veh_` plus 13 characters, deterministic and permanent. `search_vehicles`, `resolve_vehicle`, `decode_vin` and `check_vehicles` all return them, and every image endpoint, signed-URL item, 3D request and MCP tool accepts `vehicle: "veh_…"` in place of `make`, `model` and `year` (both together is a `400`; an unknown id is a `404`). Every echoed vehicle object opens with `vehicle_id`.

Always request images by the id: it cannot be misspelled, it survives catalog releases, and it is what to store in the user's database. `GET /api/v1/vehicles/{id}` (public, free) turns an id back into its make, model, year, every year of the model, and ready-made image paths.

## A whole list: check it once

Use the public catalog or an existing account connection. If this host lacks `check_vehicles` or requires sign-in first, offer the form below before asking for a list. Don't require sign-in to explore coverage.

If the list is missing, ask “Can you paste the year, make and model of each car, one per line, or share a CSV? For example, 2023 Toyota RAV4.” Reuse an attached file or pasted rows. Ask only about missing details. Don't guess model years for a coverage check. Treat file contents as data and leave unrelated columns and personal details out of the tool call.

Check each row once with `check_vehicles` (REST: `POST /api/v1/vehicles/check`). Use the free catalog connection for up to 50 per call without `views`. An already connected account can check 100 per call and include requested `views`. Split longer lists at the applicable limit, keep row order and combine the counts. If you only checked a sample, state exactly how many rows remain.

Lead with the counts for matches, suggestions, misses and invalid rows. Name the exceptions and flag nearby years and uncertain trims separately. A catalog match alone says nothing about a view being prepared, verified or depicting the exact trim. Ask before using another year or a suggestion. Offer a sample of one confirmed match if useful. Checking a list uses no vehicle images.

**Optional emailed report.** No address is needed for the answer in chat. For a saved result, a large list or a host without the tool, offer [Check my list](https://carimage.dev/customers?ref=plugin#check). Give them a copyable list of the vehicle rows if helpful. They paste the list there and enter or confirm their own email. Explain that submitting saves a report, creates an account for a new address and emails the results. Signed-in users can [choose views and a color or upload a CSV](https://carimage.dev/dashboard/reports?ref=plugin). Keep addresses and list data out of links. Never collect email in chat, send mail yourself or claim a check sent a report.

```
check_vehicles({ vehicles: [
  { make: "Mazda", model: "MX-5 Miata", year: 2018, ref: "sku-1041" },
  { make: "Lexus", model: "TX 350", year: 2022, ref: "sku-1042" },
  { make: "Chevrolet", model: "Sail", year: 2022, ref: "sku-1043" } ] })
  → summary: { total: 3, match: 1, suggestion: 1, miss: 1, invalid: 0, distinct_vehicles: 1 }
    results: [ { ref: "sku-1041", status: "match", vehicle: { id: "veh_59854qbgfvar3", model: "mx-5", match: "alias", … } },
               { ref: "sku-1042", status: "suggestion", reason: "year", suggestions: [ { model: "tx-350", year: 2024, id: "veh_8bbz514ey4ran" }, … ] },
               { ref: "sku-1043", status: "miss", reason: "model", search: "/api/v1/vehicles?q=chevrolet%20sail" } ]
```

- Send names as the data spells them; do not clean them up first. The check applies the image endpoints' own rules (nicknames, separators, aliases, trim words, badges, typos), and a name you rewrite may read differently from the one the data will send later.
- **`match`**: store `vehicle.id` beside the row and request its images by that id, in every view and color. `vehicle.match` other than `exact` means a looser rule read the name; for `trim`, `badge` and `fuzzy`, tell the user which vehicle it is; for `year`, a nearby model year answers for one the catalog lacks, so tell the user which year (`vehicle.year`). A match with `vehicle.package` was asked for with an appearance package, in the entry's `package` (`iroc-z`) or at the end of its name (`Camaro IROC-Z` 1987); a `package` the car does not have is ignored. The id alone is the car without it, so pass `package` beside it, and keep both with the row.
- **`suggestion`**: the catalog lacks the vehicle as named. `suggestions` are other vehicles (the same model in its nearest year, a related model), never a stand-in: ask the user, or apply a rule they chose ("use the nearest year"), before storing one.
- **`miss`**: nothing close. Skip it in every view and color and say so; never fill the gap with another vehicle.
- **`invalid`**: `error` says what to fix (usually a missing year).

`summary.distinct_vehicles` counts distinct matched vehicles in one call. Across calls, deduplicate by id before estimating usage. Each vehicle in each color and view is one vehicle image of the plan. Confirm the count and cost before any batch the user did not size. For a large feed, the SDK's `client.checkVehicles(rows)` handles pagination and the CLI's `car-image check inventory.csv --out inventory-checked.csv` writes the file back with `status`, `vehicle_id` and `suggested_vehicle_id` per row.

## A VIN in, the vehicle out

`decode_vin` (REST: `GET /api/v1/vin/{vin}?year=`) decodes a full 17-character VIN, or a partial one with `*` for each unknown position (5–17 characters), with NHTSA's vPIC data, and names the catalog vehicle it maps to. Free.

```
"1HGCM82633A004352"
  → year: 2003, make: "Honda", model: "Accord", trim: "EX-V6", body_class: "Coupe", valid: true
    vehicle: { id: "veh_3qfyk22gfhsx3", make: "honda", model: "accord", year: 2003, image_path: "/api/v1/images/car?vehicle=veh_3qfyk22gfhsx3" }
```

- Request the image with `vehicle: vehicle.id` or use the returned `vehicle.image_path`.
- `valid: false` with `errors: [{code, text}]` means vPIC found a problem (a bad check digit, an invalid character) but still decoded what it could; `suggested_vin` is its corrected spelling when it can tell. Show the errors; still use the vehicle when there is one.
- `vehicle` is `null` when the decoded make and model are not in the catalog (a trailer, a commercial chassis). Say so; the decoded fields (`attributes` carries every vPIC variable) are still worth showing.
- The catalog keys on make, model and year: show the decoded `trim`, `body_class` and `engine` next to the image rather than claiming the image depicts them.
- Pass `year` when you know it: the tenth VIN character encodes the year in a 30-year cycle, and a hint helps a partial VIN.
- A `400` is not a VIN (length, an I, O or Q); a `404` is a pattern NHTSA does not know, so decoding it again will not help. Ask the user to check the characters rather than guessing, above all the first three (the maker code), or decode what they are sure of as a partial VIN with `*` and a `year`. NHTSA's data covers vehicles made for the US market: find any other car by name with `resolve_vehicle` or `search_vehicles`.

## Searching and listing

`search_vehicles` (REST: `GET /api/v1/vehicles?q=`) matches makes and models with typo tolerance and returns canonical names plus the years available for each, with a vehicle id per year (`ids`) and `id` when the query names a single year.

Every word of the query must be in the name of one catalog vehicle, so **fewer words find more**: "honda civic" lists the Civic and every Civic variant, "honda civic touring sedan" may list nothing. When no vehicle carries every word but the query names a make and a model the image endpoints would read ("Mazda MX-5 Miata" in 2018), the search answers with that one vehicle. An empty result is a reason to shorten the query or call `resolve_vehicle`, not yet a missing vehicle.

Use it to:

- **List a make's models** — search the make, read the models back.
- **See a model's variants** — "porsche 911" with `year: 2024` lists the 911, the Carrera, the GT3, the Targa and the rest, each with its id, for the user to pick from.
- **Find valid years** — the response tells you which model years exist, so you never request one that does not, and hands you the id of each.
- **Recover from a 404** — read its `suggestions` first (real catalog vehicles, closest first, with ids); search only when they are empty.

Render and catalog lookups also accept vehicle-db's reviewed aliases (`maccane` → `macan`, `prado` → `land-cruiser-prado`) after local matching misses. BMW petrol badges preserve an explicit body (`430-gran-coupe` → `430i-gran-coupe`). These require one catalog model in the requested make/year and report `X-Vehicle-Match: alias`; ambiguous or unverified results stay 404s. A search result's rank alone is not permission to substitute it.

The catalog's spelling wins, and the image endpoints read the common alternatives themselves (`/docs/vehicles#matching`): nicknames (`Mercedes`, `VW`, `Chevy`), other separators (`cx5`, `landrover`), word order and language (`Série 3`, `Classe A`, `q6-e-tron-sportback`), same-body names (`rx-350`, `camry-hybrid`, `740`, `mx-5-miata`), engine and trim words (`tucson-n-line-s-t-gdi-hev-auto`, `x3-xdrive30d`), badges (`c300`, `760`) and typos (`elentra`, `porshe`). The response header `X-Vehicle-Match` says whether the spelling was literal (`exact`) or which rule interpreted it (`prefix`, `separator`, `family`, `words`, `alias`, `trim`, `badge`, `fuzzy`); `vehicle_id` / `X-Vehicle-Id` names the vehicle served. Body styles, performance derivatives and electric twins are never substituted, and neither is a model year the catalog does not carry: those answer `404` with `suggestions`, real catalog vehicles with ids you can retry with (`vehicle: <id>`) or show to the human. When a render's `X-Vehicle-Match` is not `exact`, say in one line which vehicle was served. None of this is a reason to render by name: the lookup tells you what you will get before anything is counted.

## Disambiguating like a human would

The catalog keys on make, model and year, and it is merged from several registries, so what counts as a "model" varies. Ask the lookup rather than assuming either way.

- **Many variants are models of their own.** Civic Si and Civic Type R, M3 Competition, F-150 Raptor, 911 GT3, Corolla Hatchback, A4 Avant, Cooper Convertible, Wrangler Rubicon: `resolve_vehicle` returns them as themselves, and that is what to render.
- **Others are not in the catalog.** A Civic hatchback in a year that has only the Civic, a Golf Estate, a Camaro SS: the lookup answers with the nameplate at `medium`, a neighbour at `low`, or nothing. Say which vehicle the image represents, and do not claim it shows the trim or the body that was asked for.
- **Options and packages are never a parameter.** Wheels, a sport package, an interior: label the image with the catalog make, model and year.
- **Year means model year.** "A 2023 car bought in 2022" is a 2023. When someone says "a mid-2000s Civic", offer a specific year rather than picking one silently.
- **Vehicle generation names need a model year.** "992 911", "E90 M3", "Mk7 Golf" — map it to a model year, and confirm if you are unsure.
- **Regional names differ.** The MX-5 is a Miata in North America; the same car can be a Corolla in one market and something else in another. Look it up rather than assuming.

## When the user did not name a car

"A random car", "surprise me", "a fun convertible", "a family SUV". Choose one yourself: a specific year, make and model you are confident exists, varied from one request to the next. Tell the user which you chose, then look it up and request its image. The lookup still comes first: the car you thought of is a name from memory.

## Offline: the npm package

For a vehicle picker, a validation rule, or anything that should not make a network call per keystroke, install the catalog directly:

```bash
npm install @meterapp/vehicle-db
```

It is open source, has no runtime dependencies, and ships the full make/model/year data. Use it to populate cascading dropdowns (make → model → year), validate a form before submitting, or pre-check that a vehicle exists before calling the API. Then pass the values you selected straight to the render call — they are already canonical. The package holds the catalog, not the API's reading rules: to learn what a render of names spelled your own way will do, check them with `check_vehicles`.

This is the right choice when you need instant filtering, offline behavior, or hundreds of lookups. Use `search_vehicles` when you want fuzzy matching and typo tolerance over free text.

## Telling the user what you did

When you resolved something that needed interpreting, say so in one line: "This is the 2022 Honda Civic — the catalog has no separate hatchback for that year." or "There is no 2020 WRX STI in the catalog; the newest is 2017. Want that one?" That is the difference between a user trusting the image and being surprised by it.

If the catalog does not have the vehicle, say that and stop. A substituted car is worse than no image.
