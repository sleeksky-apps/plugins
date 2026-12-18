# sleeksky.json

The manifest belongs to the platform: you propose it, a reviewer approves it, and only the approved copy is used to
set up or deploy apps. Full reference: "The manifest" and "App spec" in the knowledge base's SleekSky Developer Docs.

## Smallest valid manifest

```json
{
  "id": "acme-notes",
  "name": "Acme Notes",
  "resources": { "d1": { "binding": "DB" } },
  "products": [
    { "id": "acme-notes", "name": "Acme Notes",
      "variants": [{ "id": "acme-notes-solo", "name": "Solo", "price": 5 }] }
  ],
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
| `users_endpoint` | `true`: the app serves `POST /_sky/users` (`withSky(app, { users: { upsert } })`, `@sleeksky/sky` 0.10+). The platform tells it about the account owner who set it up (platform role `owner`) after setup, signed with `x-sky-signature` (HMAC-SHA256 with `SKY_CALL_KEY`). Reviewed. |
| `resources.d1` | `{ "binding": "DB" }`. Required. |
| `resources.r2` / `analytics_engine` | Lists of `{ "binding" }`, one per app. (`resources.kv` isn't offered: a manifest with it is refused; use D1.) |
| `resources.durable_objects` | List of `{ "binding", "class" }` (a class your Worker exports). |
| `assets` | `{ "binding": "ASSETS", "not_found_handling": "single-page-application" \| "404-page" \| "none", "run_worker_first": [...] \| true }`; set `release.assets_dir`. |
| `platform_bindings` | List of `{ "type", "binding" }`, type `images`, `browser`, `send_email`, `ai`, `payments` (Stripe on the account's connected Stripe: see runtime.md › Payments) or `uncage` (downloads a website as a static-site zip for migrating it: RPC `start({url, verified?, options?})`, `get(id)`, `list()`, `cancel(id)`, `zip(id)`, scoped to the app's account; `robots: false`, `stealth` and up to 200 pages need `verified`). |
| `secrets` | List of `{ "name", "kind" }`: `random` (per app, kept), `vapid` (Web Push pair: `<NAME>_PUBLIC_KEY`, `<NAME>_PRIVATE_KEY`), `supplied` (one value you set for every app; add `"override": true` to let account owners use their own). |
| `vars` | Plain strings, the same for every app. |
| `params` | Per-variant values: `{ "NAME": { "type": "int" \| "text" \| "select", "options": [...], "default": ... } }`. |
| `services` | Paid platform services: `openrouter`, `dataforseo`. Called at their normal URLs with no key; the platform meters them. |
| `egress` | `"any"` or a list of hosts (`api.example.com`, `*.example.com`) the app may fetch. |
| `edge_cache` | `true` to let the platform cache responses that send `Cache-Control: public, s-maxage=N`. |
| `payments` | `"none"` or `"connect"` (takes customers' payments on the Stripe account they connect in the console; needs the `payments` platform binding). |
| `schedules` | List of `{ "every", "path" }`: `every` in `m`/`h`/`d`, a multiple of 15m; `path` under `/_sky/`. |
| `clone` | Present (`{}`) lets owners clone an app: `skip_tables`, `copy_secrets`, `r2`. |
| `install` | Who can add an app: `"public"`, `"developers"`, or `{ "domains": [...], "emails": [...] }`. |
| `products` | How it's sold; see below. Sets the first listing: the platform can then edit its content and prices, and a release keeps those edits unless published with `--content`. |
| `release` | Build details for the CLI, not reviewed: `build` (shell command), `config` (Wrangler config), `assets_dir`. Install with `npm ci` in `build`, never `npm install`: `npm install` can rewrite a lockfile (on Linux in CI, for example), and the release's commit is then recorded as `-dirty`. |

Binding names are `CAPITALS_AND_UNDERSCORES`, unique across the manifest. Reserved: `APP_ID`, `CONSOLE_URL`,
`PLATFORM_DOMAIN`, `APP_SUBDOMAIN`, `APP_PRODUCT`, `SKY`, `GATEWAY`. Removed and refused: `alarm`, `clone.hook`.

## Products

| Product field | Meaning |
|---|---|
| `id`, `name` (≤40), `tagline` (≤60, one line under the name), `vertical` (optional industry slug: `construction`, `fitness-wellness`, `healthcare`, `manufacturing`, `restaurants-cafes`, `retail`, `other` (neither general nor for one industry; its page is "More apps"); such a product shows on `/new?vertical=<slug>`, not the general page), `description` (≤400) | |
| `icon` | `www`, `world`, `bag`, `store`, `rocket`, `sparkles`. |
| `color` | A hex brand colour, `"#rrggbb"` (e.g. `"#7c3aed"`), or `ember`, `cobalt`, `lagoon`, `grape`, `teal`, `gray`. |
| `replaces` | ≤8 names, shown as "Alternative to". |
| `features` | ≤3 lines of ≤60 chars. |
| `links` | `website`, `demo`, `terms`, `privacy` (https). |
| `variants` | ≥1: `{ id (SKU, unique platform-wide, permanent), name, price (USD/month, Starter accounts), businessPrice (USD/month, Business accounts; default: 0 if price is 0, else the higher of 50 and price), trialDays (default 7), params, description, icon, features }`. |

## The Wrangler config

No `routes`, `triggers`, `workers_dev`, or service bindings to other Workers: the platform decides how requests
reach the app. Keep the bindings you need for local development; on the platform they come from the manifest.
