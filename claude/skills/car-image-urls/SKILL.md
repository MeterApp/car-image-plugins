---
name: car-image-urls
description: Create or reuse a signed vehicle image URL for a website, app, email, document, or a clickable link in Claude Code. Use for browser delivery, expiry, caching, and inventory embeds. Use car-image for inline images in Claude and vehicle-catalog for lookup.
---

# Share a vehicle image link

Look each vehicle up with `vehicle-catalog`. Call `create_car_image_urls` with its id as `vehicle` in each `images` entry and the desired `view`, `color`, and optional `width`, `height`, `framing`, `background`, `shadow`, and `format`.

- For a link in Claude Code, use `ttl_seconds: 604800` and `max_uses: 0`. Share the exact returned URL and expiry. Reuse a valid existing link.
- On websites, save the returned URL and expiry, use descriptive alt text, and refresh near expiry. Use `format: "auto"` when the browser should negotiate WebP or PNG.
- For stable pages, emails and documents that need a longer-lived image, ask whether to enable renewal. Treat anyone with the URL as able to load it.
- For an inventory list, check the vehicles first, confirm the count and cost of any expanded batch, and create up to 50 URLs per call. Use the same arguments and idempotency key when retrying the same operation.

When a result includes an image in `queue.images`, give the user the timing estimate and keep the returned link. The link serves the selected image once that view is prepared. An image listed under `unavailable` could not be prepared today: say so, do not show its link, and ask again after `retry_after_seconds`. On `402`, hand the human the applicable link and pause the job.

[Signed URL documentation](https://carimage.dev/docs/signed-urls?ref=plugin)
