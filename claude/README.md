# Car Image API for Claude

Studio-quality catalog vehicle images with transparent backgrounds. Look up the vehicle, then choose from nine angles and any paint color. Prepared views are ready to use in any supported size. Car Image prepares other views on request and estimates when they will be ready.

## Install in Claude Code

```text
/plugin marketplace add MeterApp/car-image-plugins
/plugin install car-image@meterapp
```

Ask “Help me get started with car images.” You can also ask “Is my list of cars supported?” or “Show me a free preview of a 2024 Porsche 911.”

The catalog connection works before sign-in and can show free previews. Sign in through Claude when you need the account tools. In Claude Code, open `/mcp`, choose `plugin:car-image:car-image`, and select **Authenticate**. The browser handles sign-in.

The plugin includes skills for getting started, catalog lookup, images in conversation, signed links, server-side integrations, connection setup, and product help.

## Availability

Use `get_image_availability` with the vehicle id, angle and paint to check readiness and quality for free. Omit `view` to check all nine angles. When a requested view is in the queue, `image_queued` gives its estimated time. A signed URL serves the image once the view is ready.

Images are studio illustrations of a make, model and year. In a listing, label the image as representative of the catalog vehicle.

[Image documentation](https://carimage.dev/docs/images?ref=plugin) · [Help center](https://carimage.dev/help?ref=plugin) · [Privacy policy](https://carimage.dev/privacy?ref=plugin) · [Terms](https://carimage.dev/terms?ref=plugin)
