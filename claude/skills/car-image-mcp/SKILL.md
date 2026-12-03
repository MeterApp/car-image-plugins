---
name: car-image-mcp
description: Connect the Car Image vehicle-image plugin in Claude and troubleshoot sign-in, missing tools or request failures. Use for Claude Code marketplace setup and browser OAuth. Once connected, use car-image for pictures and car-image-urls for signed links.
---

# Connect Car Image in Claude

In Claude Code, add the marketplace `MeterApp/car-image-plugins` and install `car-image@meterapp`. The plugin connects the account server and the free catalog server. The catalog server can look vehicles up and show prepared previews before sign-in.

If the account server asks for authentication, use the host's authentication action. In Claude Code, open `/mcp`, select `plugin:car-image:car-image`, and choose **Authenticate**. Follow the browser sign-in, then finish the original request. The account connection exposes image requests, signed URLs, availability, logos, pricing, feedback and product help.

- **401:** Reconnect through the host's authentication action and retry the original request.
- **403:** Check the account or connection permissions for the requested operation.
- **404:** Look up the vehicle again and use the returned id. Ask the human about ambiguous matches.
- **409 `image_queued`:** Give the estimated time for the selected view and repeat the same call after the stated wait.
- **429 / 503:** Use `Retry-After` or the returned reset time before retrying. Keep any valid signed URL.
- **402:** Pause and hand the human the applicable link.

If tools are missing after an update, update the marketplace and plugin, then reload the plugin or restart the host. For recurring problems, collect the request id and the tool name.

[Installation guide](https://carimage.dev/install?ref=plugin) · [Help center](https://carimage.dev/help?ref=plugin)
