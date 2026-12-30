# sleeksky.json

The manifest describes the package: what the code needs and the `params` it takes. It ships with each release, and every
app is set up and deployed under the manifest of the release it's on. It says nothing about what's sold. Full reference: "The manifest" and "App spec" in the knowledge base's SleekSky Developer Docs.

## Smallest valid manifest

```json
{
  "id": "acme-notes",
  "name": "Acme Notes",
  "resources": { "d1": { "binding": "DB" } },
  "release": { "config": "wrangler.jsonc" }
}
```

## Fields

| Field | Meaning |
|---|---|
| `id` | Package id: lowercase letters, digits, dashes; 2–31 chars; starts with a letter. Permanent. |
| `name` | The app's name. |
| `home` | Path **Open app** lands on, e.g. `/app`. |
| `icon` | Path of the app's icon (PNG/JPEG/WebP/GIF/ICO/SVG, ≤200 KB). |
| `platform_signin` | `true`: people sign in with their platform account. |
| `signin_path` | With `platform_signin`: the path that starts sign-in (the console's **Your apps** opens it). |
| `users_endpoint` | `true`: the app serves `POST /_sky/users` (`withSky(app, { users: { upsert } })`, `@sleeksky/sky` 0.10+). The platform tells it about the account owner who set it up (platform role `owner`) after setup, signed with `x-sky-signature` (HMAC-SHA256 with `SKY_CALL_KEY`). |
| `resources.d1` | `{ "binding": "DB" }`. Required. |
| `resources.r2` / `analytics_engine` | Lists of `{ "binding" }`, one per app. (`resources.kv` isn't offered: a manifest with it is refused; use D1.) |
| `resources.durable_objects` | List of `{ "binding", "class" }` (a class your Worker exports). |
| `assets` | `{ "binding": "ASSETS", "not_found_handling": "single-page-application" \| "404-page" \| "none", "run_worker_first": [...] \| true }`; set `release.assets_dir`. |
| `platform_bindings` | List of `{ "type", "binding" }`, type `images`, `browser`, `send_email`, `ai`, `payments` (Stripe on the account's connected Stripe: see runtime.md › Payments), `github` (reads the GitHub repositories the account shares: see runtime.md › GitHub repositories) or `uncage` (downloads a website as a static-site zip for migrating it: RPC `start({url, verified?, options?})`, `get(id)`, `list()`, `cancel(id)`, `zip(id)`, scoped to the app's account; `robots: false`, `stealth` and up to 200 pages need `verified`). |
| `secrets` | List of `{ "name", "kind" }`: `random` (per app, kept), `vapid` (Web Push pair: `<NAME>_PUBLIC_KEY`, `<NAME>_PRIVATE_KEY`), `supplied` (one value you set for every app; add `"override": true` to let account owners use their own). |
| `vars` | Plain strings, the same for every app. |
| `params` | The settings each product sets, passed to the app as vars: `{ "NAME": { "type": "int" \| "text" \| "select", "options": [...], "default": ..., "label": "...", "description": "..." } }`. See below. |
| `services` | Paid platform services: `openrouter`, `dataforseo`. Called at their normal URLs with no key; the platform meters them. |
| `location` | `true` to ask people for a place on a map (`@sleeksky/sky/location`, sky 0.28+). Charged as usage. See runtime.md. |
| `egress` | `"any"` or a list of hosts (`api.example.com`, `*.example.com`) the app may fetch. |
| `edge_cache` | `true` to let the platform cache responses that send `Cache-Control: public, s-maxage=N`. |
| `payments` | `"none"` or `"connect"` (takes customers' payments on the Stripe account they connect in the console; needs the `payments` platform binding). |
| `schedules` | List of `{ "every", "path" }`: `every` in `m`/`h`/`d`, a multiple of 15m; `path` under `/_sky/`. |
| `clone` | Present (`{}`) lets owners clone an app: `skip_tables`, `copy_secrets`, `r2`. |
| `release` | Build details for the CLI: `build` (shell command), `config` (Wrangler config), `assets_dir`. Install with `npm ci` in `build`, never `npm install`: `npm install` can rewrite a lockfile (on Linux in CI, for example), and the release's commit is then recorded as `-dirty`. |

Binding names are `CAPITALS_AND_UNDERSCORES`, unique across the manifest. Reserved: `APP_ID`, `CONSOLE_URL`,
`PLATFORM_DOMAIN`, `APP_SUBDOMAIN`, `APP_PRODUCT`, `SKY`, `GATEWAY`. Removed and refused: `alarm`, `clone.hook`.

## Params and products

`params` is the only link between the code and what's sold. A product, made in the platform admin (admin.sleeksky.com ›
Products), picks a package, and each of its variants sets the params, a price, a trial and who can set it up. One package
can back many products: SleekSite and SleekStore are the `sleeksite` package with `APP_KIND` set to `website` and `store`.

```json
"params": {
  "APP_KIND": { "type": "select", "options": ["website", "store"], "default": "website",
                "label": "Kind", "description": "store adds the online store" }
}
```

- Give each param a `label` and `description`: the product form shows them.
- Give a new param a `default` that keeps today's behavior: products and apps that don't set it get the default.
- Don't remove a param, or an option of one, while a product or app is set to it: the release is refused.
- An app copies its variant's params when it's set up. Later edits to the product reach it only when someone updates its
  apps from the product's page.
- `products` and `install` in `sleeksky.json` are ignored, with a warning at publish. Remove them.

## The Wrangler config

No `routes`, `triggers`, `workers_dev`, or service bindings to other Workers: the platform decides how requests
reach the app. Keep the bindings you need for local development; on the platform they come from the manifest.
