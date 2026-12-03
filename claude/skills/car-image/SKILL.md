---
name: car-image
description: Show or fetch a studio-quality catalog vehicle image with a transparent background in Claude. Use for a car, truck or motorcycle image, a specific angle or paint, a comparison, image availability, or a free preview. Use car-image-urls for embeds and car-image-sdk for application code.
---

# Show a vehicle image

1. Use the `vehicle-catalog` skill to look up the make, model and year or decode the VIN. Keep the stable `veh_…` id. Ask for confirmation if the match is ambiguous or the year differs.
2. Call `get_car_image({ vehicle, view, color })` once in Claude app surfaces that display images inline. In Claude Code, use `create_car_image_urls` once instead and present the returned link. For chat links use a seven-day TTL, unlimited uses, and renewal off unless requested.
3. Name the vehicle, view and paint in the reply. Describe the image as a catalog illustration of a make, model and year. Label the image as representative in a listing and avoid claims about exact options or individual vehicles.

Use `front-3-4` (front three-quarter, facing left) when the user leaves the angle open. The nine `view` values are `front`, `front-3-4`, `side`, `rear-3-4`, `rear`, `rear-3-4-right`, `side-right`, `front-3-4-right`, and `top`. Paint accepts a named color or a hex value. Images can be PNG, WebP or JPG, with transparency for PNG and WebP. The default is silver paint.

## Before sign-in

`preview_car_image` shows a stored preview without an account. Pass the vehicle id and any angle or color the user specified. When the preview meets the request, show it and reuse its link. Explain any difference in view or paint. If the account tool is needed, follow `car-image-mcp` and finish the original request once the account is connected.

## Availability and usage

`get_image_availability({ vehicle, view, color })` checks readiness and quality for free. A prepared view is ready to use in any paint and supported size. Report the `cached` and `quality` fields. Say that a view is verified only when the response says `verified: true`.

A request for a view in the queue returns `409 image_queued` with an estimated ready time. Tell the user the estimate and wait until `retry_after_seconds` before asking again. Use the same vehicle, color and view. For an existing signed link, let the user know it will serve the image once the view is ready.

A plan counts one vehicle image per make, model, year, color and view. Check the account before a large batch. Confirm the count and cost when expanding a request beyond what the user specified. On `402`, give the human the applicable link and let them decide. On `429` or `503`, use the returned retry or reset time. If a call fails repeatedly, offer to report the issue with the request id.

Inspect make logos for accuracy and use them for referential display. Use `get_make_logo` for a logo.

[Image documentation](https://carimage.dev/docs/images?ref=plugin) · [Error reference](https://carimage.dev/errors.md)
