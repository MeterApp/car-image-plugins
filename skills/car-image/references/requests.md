# What people ask for

Requests that come up in a conversation, the calls each takes and what each counts. Look every vehicle up first (the `car-image` skill, "Two steps, every time").

| Request | Calls | Counts |
| --- | --- | --- |
| "Show me a 2024 Porsche 911" | lookup, `get_car_image` → shown inline (a terminal: one signed URL instead) | 1 vehicle image |
| "Now from the side" / "in blue" | `get_car_image` with the same `vehicle`, new `view` or `color` | 1 image each |
| "Show me every angle" | the same `vehicle`, all nine views | 9 images. Look the car up, then ask before requesting images: all nine (9 images of the month), or front-3-4, side and rear-3-4 (3) |
| "What paint suits it?" | the same `vehicle` and `view`, one call per paint | 1 image per paint: agree the shortlist first |
| "Compare the RAV4 and the CR-V" | one lookup per car, then the same `view`, `color` and size for each. The tools return images, not specifications: add the comparison in words yourself and say those figures are not from the catalog | 1 image per car |
| "What does my car look like?" with a VIN | `decode_vin`, then `get_car_image` with `vehicle: vehicle.id`; show the decoded trim and engine as text | 1 image |
| "How did the Civic change?" | one lookup per model year, the same `view` and `color` | 1 image per year |
| "The Toyota logo" | `get_make_logo` | 1 vehicle image |
| "How many images are left this month?" / "What does this cost?" | `get_account` / `get_pricing` | free |
| "That looks wrong" / "That's great" | no call: an image is rated from the Recent images card on [the dashboard](https://carimage.dev/dashboard?ref=plugin#feedback) | none |
| "You don't have my car" | no call: say the catalog does not carry it and stop; never substitute another car | none |

A request for more than three images is a batch when the user has not specified a count: say the number and the cost, and wait for a yes.
