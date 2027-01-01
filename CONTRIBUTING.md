# Contributing — the Car Image cross-agent plugin

Car Image ships native packages for Claude Code, Codex, Cursor, Google Antigravity and Open Plugins. This directory is the source of truth and
is published verbatim to the public `MeterApp/car-image-plugins` repository,
where these files sit at the repository root. Everything here is customer- and
agent-visible.

## The shape

| Path | Consumed by |
| --- | --- |
| `.claude-plugin/marketplace.json` | `/plugin marketplace add MeterApp/car-image-plugins` |
| `claude/.claude-plugin/plugin.json` | `/plugin install car-image@meterapp`, and the Anthropic Directory listing (privacy, terms and support URLs) |
| `claude/skills/` | Claude vehicle-image skills |
| `.agents/plugins/marketplace.json` | `codex plugin marketplace add MeterApp/car-image-plugins` |
| `.codex-plugin/plugin.json` | `codex plugin add car-image@meterapp` (also the directory listing) |
| `.cursor-plugin/plugin.json` | Cursor |
| `.plugin/plugin.json` | Open Plugins, and anything else that reads the portable schema |
| `.antigravity-plugin/plugin.json` | `agy plugin install https://github.com/MeterApp/car-image-plugins` and the Antigravity Marketplace listing (logo, suggested prompts) |
| `.mcp.json` | Hosted MCP servers for Codex, Cursor and Open Plugins |
| `mcp_config.json` | The same hosted servers for Antigravity, which never loads `.mcp.json` |
| `assets/logo.png` | The Antigravity listing logo: square, transparent padding, PNG (the Anthropic Directory refuses SVG) |
| `skills/` | Codex, Cursor, Antigravity, Open Plugins and `npx skills add MeterApp/car-image-plugins` |

The Claude marketplace installs `./claude`. Its manifest selects the
vehicle-images profile on both hosted servers. The other packages install
from the repository root. For the Anthropic Directory, use the `claude/`
directory as the plugin root.

## Rules

- **Manifest versions move together.** All five `plugin.json` files carry the
  same `version` (and the plugin-version header in `.mcp.json`, `mcp_config.json`
  and the Claude manifest), and `CHANGELOG.md` gains a `## <version> ` heading in the same
  commit. The source repository's release validator fails otherwise.
- **Product facts do not drift.** A plan counts vehicle images: one vehicle
  in one color from one view, once per UTC month, delivered as often as
  needed at any size and format; a view the catalog has not prepared yet
  counts as one vehicle image like any other. Free: $0, 30 images per
  account in total, not per month, then a one-time courtesy of 30 more,
  100 credits once at signup, evaluation and personal projects; Pro
  $99/month: 2,500 images and 1,000 credits a month, a commercial license
  while subscribed (stored copies deleted within 30 days after the plan
  ends); Business $199/month: 10,000 images and 4,000 credits a month;
  Enterprise: custom. No overage (a `402` until the 1st; Free's images do
  not reset); credits are not
  sold and pay only for quality upgrades (20 per view). A 3D model is a
  beta at $5 per vehicle and color, paid upfront by a person in Stripe
  Checkout before anything is built (credits and plans do not buy one; the
  `402` `model_3d_payment_required` carries the link, and the same request
  returns the model once it is paid). A make logo counts as one vehicle
  image. One-time Image Packs may be self-hosted for
  good. Accounts that paid before 2026-10-25 keep the credit meter (1 credit
  per image or logo delivery) until the cutover date in their notice. 9 views, any paint color
  (15 named presets or any hex), PNG/WebP/JPG up to 2560 px (1024 px for older images); stable vehicle
  ids (`veh_…`); VIN decoding free. Prices, plans, allowances and credit
  values change only with a human decision.
- **Every `carimage.dev` link carries `?ref=`.** npm and GitHub strip referrers
  and terminals never had one, so an untagged link is permanently
  unattributable. The bare origin, `/api/*` and the machine-readable files
  (`openapi.json`, `agents.md`, `llms.txt`, `errors.md`, `install.sh`) are
  exempt — callers concatenate those. The validator enforces it.
- **Never link the private server repository.** It 404s for everyone outside the
  org. Link `/docs`, the open catalog, or `support@carimage.dev`.
- **Look up, then request the image.** Look up the vehicle with
  `resolve_vehicle`, `search_vehicles` or `decode_vin` for free. Request its
  image with the returned `vehicle` id to use the catalog's naming.
  `car-image` and `vehicle-catalog` explain the workflow. Other skills point
  to them and use `vehicle` in their examples.
- **Write for the conversation as well as the codebase.** A chat host loads one
  skill and has no terminal: say which tool shows the result to a person, what
  to tell them, what it costs and when to ask first.
- **Skill frontmatter is `name` and `description` only**, the name matches the
  folder, and the description says both when to use the skill *and* when not to
  — that text is the only thing the model routes on. The validator requires at
  least 120 characters.
- **A skill body stays under 24,000 bytes.** Antigravity loads only that much
  of a `SKILL.md` after its frontmatter. Move detail into `references/*.md`
  next to the skill and link it.
- **`agents/openai.yaml` stays in sync with its skill.** Declare the MCP
  dependency only for skills that actually call MCP tools (`car-image`,
  `car-image-urls`, `vehicle-catalog`, `car-3d`, `car-image-support`).
- **Setup works before sign-in.** Keep the Codex and Open Plugins
  `extensions.com.openai.onboardingSkill` and first `defaultPrompt` on
  `car-image-setup`. This skill hands off to the one that owns the task.
  It has no MCP dependency. Keep technical connection help in `car-image-mcp`.
- **The plugin does no authentication.** Every MCP entry carries a URL and
  the `X-CarImage-*` attribution headers, nothing else: no plugin settings,
  no key or `Authorization` header, no `${...}` expansion, no `env` block.
  The host discovers OAuth from the server's 401 challenge, signs the person
  in with the browser and manages the token. Claude and the other packages use host-managed OAuth. Keep keys in
  server-side applications and CI.
- **No file shows a credential being read, not even an example or a denial.**
  The Anthropic Directory holds a plugin for review ("Uses a credential from
  the user's machine") when any shipped text looks like it reads a key from
  the machine and sends it on, and it cannot tell an example or a sentence
  that denies it from real code. An agent uses the connection the host
  authenticated. Keys are for code and CI: a skill may say a key is created in
  the dashboard and kept as a deployment or CI secret, and links to
  `https://carimage.dev/docs/authentication?ref=plugin#environment` for how code loads it. REST
  examples are HTTP requests with `cimg_…` standing for the key; a webhook
  secret is a parameter. Only `car-image-sdk` and `car-image-mcp` show a
  credential header or build an SDK client; every other skill uses the
  connected tools or a client the application already has (1.32.1). No skill has the agent run the CLI for an image, a
  URL or a model: the CLI signs in with its own saved login. A machine with no
  browser connects the server itself with `claude mcp add` and a header, as the
  install page shows; the plugin never repeats that command. The source
  repository's validator enforces all of this.
- **Only what an install uses ships.** Skills, manifests, docs and the listing
  art; no scripts. The release validator and the publish script are
  development tools of the source repository, because the plugin directory
  reads every shipped file as part of the plugin, and a validator full of the
  credential patterns it bans reads as a plugin that uses them.

## Safety

- A `402` is a question for a human. Nothing here may tell an agent to buy
  anything, change a plan, or touch billing on its own.
- Catalog images are studio illustrations of a make, model and year. Describe
  them as representative images and avoid claims about exact trims or
  individual listings.
- A signed delivery URL is unguessable, not access-controlled. Never describe
  one as private or as a security boundary.
- Batches cost real money. Skills must tell the agent to confirm the count and
  the cost before requesting a batch the user did not size.
- A lookup that is ambiguous, or that answers in another year than the one
  asked for, is a question for the human before requesting the image. Ask
  the human to confirm an alternative before requesting its image.

## Validation

```bash
claude plugin validate . --strict
claude plugin validate ./claude --strict
CODEX_HOME="$(mktemp -d)" codex plugin marketplace add . --json
npx -y skills@latest add . --list
agy plugin validate . --strict   # Antigravity, macOS: only the ".mcp.json: never loaded" warning is expected
```

CI runs all of these on every push, plus a scheduled check that the hosted MCP
URL in `.mcp.json` still answers. The source repository also runs its release
validator on every change and before every publish. `claude plugin validate --strict` needs
Claude Code 2.1.281 or later: earlier releases report the listing URLs in
`plugin.json` (`privacyPolicyUrl`, `termsOfServiceUrl`, `supportUrl`, `documentationUrl`) as
unknown fields.

## Releasing

Changes land in the private source repository and are published from there;
`node scripts/ops/publish-plugins.mjs` mirrors this directory to the public
repository. A pull request opened directly against the published repository
would be overwritten on the next release — redirect contributors to an issue.
