# When the connection does not work

**No `car-image` server in the list.** The host did not load the config. Restart it — most hosts read MCP configuration only at startup. Check you edited the file the host actually reads (`claude mcp list` shows what Claude Code sees).

**Plugin needs authentication, zero tools, or a connection error.** Needing authentication is the normal state of `car-image` before the first sign-in; `car-image-catalog` keeps answering lookups and previews meanwhile. Open the host’s MCP controls and sign in. In Claude Code, use `/mcp`, or let the agent call the `authenticate` tool and open the link it gives you. If it says the configured Authorization header was rejected, update the plugin and restart: releases before 1.10.1 required a key header, which prevented OAuth sign-in. Check that you selected the plugin server rather than an older manually configured server.

**After updating to 1.32.0, Claude Code asks for sign-in although a key was saved before.** Working as designed: the plugin no longer sends a saved key. Open `/mcp`, select `plugin:car-image:car-image` and sign in with the browser, or add the server yourself with the key, as the install page shows.

**A manual API-key connection in another host returns 401.** Check the key in that host's MCP settings; the host must be restarted after it changes. Create a new key in the dashboard if the old one was revoked. An unauthenticated 401 with `WWW-Authenticate: Bearer … resource_metadata="…"` is the normal start of OAuth, not by itself a failed sign-in.

**Twelve tools, but no `create_3d_model`, `get_make_logo` or `search_help`.** Check for `?toolset=core` on the hosted URL or add `--toolset all` to the stdio command. The ChatGPT directory shows the tools approved by OpenAI.

**`400 Unknown toolset`.** The query value must be `core` or `all`; anything else is rejected before any tool is listed.

**Tools appear but every call fails with 402.** The problem's `code` says why, and nothing was charged. `plan_image_limit`: the month's vehicle images (Pro 2,500, Business 10,000) are used up until `resets_at`, the 1st (UTC), or Free's 30 per account and its one-time courtesy of 30 are, which do not reset; images already received keep serving. `subscription_required_for_credits`: the balance is short for a quality upgrade, and credits are not sold. `model_3d_payment_required` (only from `create_3d_model`): 3D models are a beta at $5 per vehicle and color, paid upfront through the problem's `checkout_url`. On an account still on the credit meter, the balance or `plan_vehicle_limit`. Report the plan and what it includes, hand the human `checkout_url` or `pack_url`, and let them decide; never retry, buy anything or change a plan automatically.

**A call fails with `Input validation error`.** The tool refused an argument before the API saw it, and nothing was charged. The message names the argument and the rule. A host that holds no typed schema for a tool sends every argument as text, and both servers read that as it was meant: `"960"` is the number, `"true"` the flag, and the JSON of `images` the list. A `car-image mcp` server older than CLI 1.9.4 refuses a flag or a list sent that way (`expected boolean, received string`; `expected array, received string`): update the CLI.

**A vehicle the catalog has answers `404`.** The agent requested an image by a name from memory. It should look the vehicle up first (`resolve_vehicle`) and request the image by `vehicle` id; the `car-image` skill has the two steps.

**Calls fail with 403.** The key lacks `images:read`. Create a correctly scoped key.

**A tool answers 409 `image_queued`.** Expected, not a failure and not a connection problem: the view is not prepared yet and is in the queue, and nothing was counted or charged. Tell the person when to expect it (`eta.estimated_ready_at`; typically about 8 minutes for one image, about 25 for a view other than front-3-4 of a vehicle with no image yet; an estimate) and make the same call again after `retry_after_seconds`. Do not loop, raise a timeout or switch to another vehicle or view. The `car-image-mcp` skill's section on queued images has the whole procedure.

**A tool returns 429.** The per-key limit is 120 requests per minute on Free and Pro, 600 on Business and 1,200 on Enterprise, and every account also has a limit across all its keys (`code: "account_rate_limited"`). Wait the `Retry-After` seconds. If a batch job triggers this repeatedly, lower its concurrency. A 429 with `code: "account_image_capacity"` is different: the account reached its daily limit for preparing new views. Prepared views stay available. Preparation resumes at midnight UTC.
