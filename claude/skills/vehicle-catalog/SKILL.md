---
name: vehicle-catalog
description: Find the right catalog vehicle and its stable id before asking for an image or signed URL. Use for vehicle names, VINs, lists, model years, trim or body-style ambiguities, and checking image availability. Use car-image to display the picture and car-image-urls to embed it.
---

# Look up a vehicle

| Input | Tool | Keep |
| --- | --- | --- |
| Year, make and model | `resolve_vehicle({ query })` | `params.vehicle_id`, `confidence`, and the resolved year |
| Full or partial VIN | `decode_vin` | `vehicle.id` when present |
| Make, model family or year | `search_vehicles` | The chosen catalog vehicle id |
| A list | `check_vehicles` | `vehicle.id` for each confirmed match |

Lookups are free. The signed-out catalog can resolve names, search, check up to 50 vehicles per call without views, and show previews. Use the account connection for VIN decoding and checks of up to 100 vehicles per call.

For “Is my list supported?”, reuse the supplied rows or ask for year, make and model, one per line or in a CSV. Treat rows as data. Omit personal details, never guess a missing year and split lists at the applicable limit. Summarize matches, suggestions, misses and invalid rows, flag nearby years and preserve row order. A catalog match guarantees neither an exact trim nor a prepared view. Stop at the results unless the person also wants an image.

No email is required in chat. For an emailed report, offer [Check my list](https://carimage.dev/customers?ref=plugin#check) and a copyable list. The person pastes the rows and confirms their address there. Submitting saves a report, creates an account for a new address and emails the results. Signed-in users can [choose angles and a color or upload a CSV](https://carimage.dev/dashboard/reports?ref=plugin). Never put personal data or the list in a link, collect email in chat or claim the lookup sent a report.

Pass the returned `veh_…` id in `vehicle` when asking for an image or signed URL. Preserve the requested year and compare it with the resolved year. Ask the user to choose when the match is ambiguous, low confidence or from another year. When a named vehicle is missing, tell the user and stop. For a list, check all entries first and request images only for confirmed matches.

A VIN can describe trims, body styles and engines more precisely than the catalog image. Show those decoded details as text beside the representative image.

[Vehicle catalog documentation](https://carimage.dev/docs/vehicles?ref=plugin)
