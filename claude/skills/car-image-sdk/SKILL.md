---
name: car-image-sdk
description: Help developers integrate vehicle images, availability and signed URLs into an application using server-side HTTP or an existing TypeScript SDK client. Use for request parameters, retries, and webhooks. Use car-image for pictures in Claude and car-image-mcp for plugin setup.
---

# Integrate vehicle images

Use the application's authenticated server connection or existing SDK client. Keep the application credential in the server deployment. For client-side display, use signed URLs.

| Task | REST | Existing TypeScript client |
| --- | --- | --- |
| Resolve the vehicle name | `POST /api/v1/images/resolve` | `resolve(query)` |
| Check available images | `GET /api/v1/images/availability` | `getImageAvailability(params)` |
| Check a batch | `POST /api/v1/images/availability` | `checkAvailability(images)` |
| Fetch image bytes | `GET /api/v1/images/car` | `getImage(params)` |
| Create signed image URLs | `POST /api/v1/image-urls` | `createImageUrls(images)` |

Validate the vehicle id, resolved year and confidence before sending an image request. Use `vehicle`, `view`, and `color`. Check the signed-URL API reference for the body and expiry options. For deployments using an existing SDK client, inspect the installed client's types or documentation before relying on method signatures.

Prefer a stored signed URL for repeat display. Honor `Retry-After` for `429` and `503`. On `409 image_queued`, schedule a later request for the same view or handle `image.ready` with an account webhook. Verify webhook signatures against the raw body and deduplicate the event id. On `402`, pause the job and hand the human the applicable link.

Catalog images represent a make, model and year. See the image documentation for supported angles, options and file metadata.

[Image documentation](https://carimage.dev/docs/images?ref=plugin) · [Signed URL documentation](https://carimage.dev/docs/signed-urls?ref=plugin) · [Webhooks](https://carimage.dev/docs/webhooks?ref=plugin)
