# Make logos

`get_make_logo({ make: "toyota", width: 256, trim: true })` returns a catalog make logo inline; `car-image logo --make Toyota --width 256 --trim --out toyota-logo.png` and `client.getMakeLogo({ make: "toyota", width: 256 })` save one. REST: `GET /api/v1/images/logo?make=toyota`. The tool is on `?toolset=all`, which the plugin configures; a connection on the bare URL has no logo tool (the `car-image-mcp` skill).

- **A logo counts as one vehicle image on the plan**, exactly like one vehicle in one color from one view: counted once per make per UTC month (on Free, once per account), then delivered as often as wanted at any size and format. A failed delivery is not counted, and no credits are involved (`X-Credits-Charged: 0`). Past the allowance it answers `402` `plan_image_limit` like any image: stop and ask the human. An account still on the credit meter pays 1 credit per delivery.
- Takes the make and the image transforms (`size`, `width`/`height`, `fit`, `background`, `trim` with `padding`, `format`; `auto` returns PNG over MCP). No model, year, view, paint color or custom prompt, and no signed URL: download the file and host it for a site. An unknown make is a `404`.
- Inspect each logo for accuracy before using it. Do not use the vehicle image or URL tools for logos.

Logos are third-party trademarks. They are served for referential display of the make they identify, no license is granted, and they sit outside every VehiclesDB indemnity — see the [API terms](https://carimage.dev/terms?ref=plugin#logos) and the [logo docs](https://carimage.dev/docs/logos?ref=plugin).
