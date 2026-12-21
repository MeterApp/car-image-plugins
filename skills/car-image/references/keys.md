# Keys and the user's own code

You never handle a key yourself: do not ask for one in the conversation, and do not look for one on the machine to put in a command or a header. Code you write for the user's own application gets its key from that application's secret settings, which the user manages (the `car-image-sdk` skill). Keys look like `cimg_…`; a user without one creates one at [the dashboard](https://carimage.dev/dashboard?ref=plugin) and keeps it where their application keeps its secrets.

**Never** put a key in a URL, in HTML, in client-side JavaScript, in a commit, in a log line, in a screenshot, in a config file that gets committed, or in a prompt. Do not guess or fabricate keys.

Browser code must never hold the key. Mint signed URLs server-side instead — that is what `create_car_image_urls` is for.
