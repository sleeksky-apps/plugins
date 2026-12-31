# Runtime and the platform API

This file is the platform's contract: what the app is given, what it may call and what it must serve. The JavaScript
API that wraps it is the **`@sleeksky/sky`** package: for the version an app uses, read
`node_modules/@sleeksky/sky/README.md` and its `.d.ts` files (`src/*.d.ts`); they win over this file on the package's
API. Full reference: "Runtime", "Platform API" and "Sign in with the platform" in the knowledge base's SleekSky Developer Docs.

## What the app receives on the platform

| Binding | Meaning |
|---|---|
| `APP_ID` | This app's id. Set only on the platform. |
| `CONSOLE_URL` | The console, where people sign in: `` `${CONSOLE_URL}/auth` `` (running on its own it has a path). |
| `SKY` | Service binding to the platform. No key. Running on its own: the app's own stand-in (below). |
| `PLATFORM_DOMAIN`, `APP_SUBDOMAIN` | The app's address is `<subdomain>.<platform domain>`. |
| `APP_PRODUCT` | The SKU it was set up from. |
| params, resources, secrets, vars | As the manifest of the app's release declares. |

Requests arrive through the platform; the app routes its own hostnames (`<sub>.<domain>`, `<sub>--<label>.<domain>`
and verified custom domains). Visitor location is in the `x-sleeksite-geo` header (URI-encoded JSON); `request.cf`
doesn't reach apps. Each request gets 200 ms of CPU on a Starter account (trials included), 500 ms on Business and Enterprise, and 1,000 subrequests on every tier.

## Platform API (all over `env.SKY.fetch("https://sky/<path>")`)

| Endpoint | Use |
|---|---|
| `GET /api/app/init` | `{ app: {id, name, subdomain, product, account, account_name}, services, allowance, storage: "ok"\|"warn"\|"over", managed, ttl }`. Cache for `ttl` seconds (`skyInfo(env)` does). `managed`: what the platform runs (`domains`, `edge_cache`, `billing`), `[]` on its own. |
| `POST /auth/token` | `{code, redirect}` → `{email, name, owner, staff}`. Within 60 s, once. |
| `POST /api/app/location/ticket` | `{origin}` → `{url, expires_at}`: a one-time link to the location picker for the signed-in person (`locationTicket(env, req)`, sky 0.28+; manifest `location: true`). With `view: true` (sky 0.29+), a free small map of a saved point. `402` when the account has no balance. |
| `POST /api/app/issues/report` | A signed-in person's report of a problem or an idea (`{type: "bug"\|"annoyance"\|"idea", text, page?, browser?, image?}`; `reportProblem(env, req, …)` in `@sleeksky/sky` 0.19+; `image`, one PNG, JPEG or WebP under 5 MB, 0.22+). The platform classifies it on arrival and tells the person what happens next. It becomes an issue for SleekSky with the app's release and commit; 5 per person per app a day. Give people a "Report a problem" item in your app's menu. An app with its own assistant should let it report what it keeps failing at: `from: "ai"` and the `tool` (0.20+); merged with repeats, 20 per app a day, always reviewed by an admin. |
| `GET /api/app/issues/mine` | The signed-in person's reports in this app and what became of them (`myReports` in `@sleeksky/sky` 0.21+): `open`, `fixed` (once the app runs `fixed_in`) or `declined` with the reason an admin chose to share; `ref` (like `SKY-HD73H`; show it so people can quote it); `updates` (0.22+), plain-words progress for them, and `image`. Show a "Your reports" list with the updates; nothing is emailed. |
| `GET /api/app/prefs`, `PATCH /api/app/prefs/<global\|account\|product>` | The signed-in person's preferences, kept by the platform (`prefs.all/get/set` in `@sleeksky/sky` 0.25.1+): one JSON object per scope (global: everywhere; account: this app's account; product: every app of this product). A write merges at the top level only; `null` removes a key; 64 KB per scope. The app's own package's by default; `?ns=sky` (`ns: "sky"`) is the platform's (`theme`, `locale`, `timezone`, `app_names`, `layout`), readable by every app, and apps may set only `theme`, `locale`, `timezone`. Preferences of one app only belong in its own database. |
| `GET /api/app/issues/mine/<id>/image` | The picture the person attached to their report (`reportImage` in `@sleeksky/sky` 0.22+); only for the person who sent it. |
| `POST /api/app/agent/report/<app>` | Agent apps (`mcp_client`): a problem noticed in another of the person's apps (`{type, text, tool?}`; `reportAppProblem` in `@sleeksky/sky` 0.20+). The issue is on that app (source ai). |
| `POST /api/app/mail/send` | Send an email as `<subdomain>--<from>@mail.sleeksky.app` (`{from?, fromName?, to, subject, text?, html?, replyTo?}`, up to 10 recipients, rate-limited). |
| `POST /api/app/mail/signin-code` | Send a sign-in code email (rate-limited), for apps with their own sign-in. |
| `POST /api/app/signins/remove` | `{email}`: you removed this person; drops the app from their **Your apps**. |
| `POST /api/app/analytics/sql` | `{sql}`: one SELECT over your Analytics Engine bindings. |
| `POST /api/app/cache/invalidate` | Clear the app's edge cache (with `edge_cache`). |
| `/api/app/domains` | `GET`/`POST`; `POST …/<host>/check`; `DELETE …/<host>`: custom domains. |

**Errors become issues.** Every uncaught exception and `console.error` in your app becomes an issue for SleekSky, tied
to your release and commit. Use `console.warn` for failures that are expected and need no fix (bad input, a provider
being down, a retry that will work). When a platform call fails because the platform didn't answer or couldn't be
reached (`SkyError` code `platform_timeout` or `platform_unreachable`, `isPlatformDown(e)` in `@sleeksky/sky`), warn and
let the person try again: that's not a bug in your app.

## Sign in with the platform

```js
// Start (signin_path): send them to the console.
const state = crypto.randomUUID();                      // also set as a short-lived HttpOnly cookie
const to = new URL("/auth", env.CONSOLE_URL);
to.searchParams.set("app", env.APP_ID);
to.searchParams.set("redirect", `${url.origin}/auth/callback`); // https, on one of the app's own addresses
to.searchParams.set("state", state);

// Callback: check state against the cookie, then exchange the code over SKY.
const r = await env.SKY.fetch("https://sky/auth/token", {
  method: "POST", headers: { "content-type": "application/json" },
  body: JSON.stringify({ code, redirect: `${url.origin}/auth/callback` }),
});
const { email, name, owner, staff } = await r.json();    // then start the app's own session
```

Optional `prompt=login` (always show the form) and `login_hint` (prefill email) on `/auth`.

## Endpoints the app serves

| Endpoint | What |
|---|---|
| `GET /_health` | `200 {"ok":true}` once the database answers. Checked after every deploy; failure rolls back. |
| `POST /_sky/users` | With `users_endpoint: true`: `{ op: "upsert", user: { email, name, platform_user_id, role }, reason }`, role the platform role. `withSky`'s `users.upsert` handler serves it and checks `x-sky-signature`. Idempotent; never relied on for sign-in. |
| `POST /_sky/payments` | With the `payments` binding: Stripe's events for the app's objects, signed (`withSky`'s `payments.onEvent`; see Payments below). |
| `POST /_sky/github` | With the `github` binding: a repository taken away, or the account's GitHub connections changed, signed (`withSky`'s `github.onEvent`; see GitHub repositories below). |
| each `schedules[].path` | `POST` on schedule, aligned to the clock. Idempotent. Only the platform can reach `/_sky/*`, so no token check. |

For work more often than every 15 minutes, use a Durable Object alarm and re-arm it from a schedule.

## Payments (`payments` binding)

Apps take payments through the platform, never with their own Stripe keys: add `{ "type": "payments", "binding": "PAYMENTS" }` to `platform_bindings` and `"payments": "connect"`. Types: `PaymentsBinding` in `@sleeksky/sky`.

- The account connects Stripe once in the console (Account › Payments) and picks which connection each app uses. Until then, and on dev-channel accounts, the app runs in test mode on the platform's test account.
- `env.PAYMENTS.stripe(method, path, params, { idempotencyKey })` makes one Stripe API call on the app's Stripe account. It returns Stripe's object or `{ error }` (`sky_charges_disabled`, `sky_not_connected` and the like). Only an allowlist is open: PaymentIntents, SetupIntents, Checkout Sessions, Payment Links, Customers, Products, Prices, Subscriptions, Invoices, Coupons, Promotion codes, Refunds, Tax, and reading Charges, Balance transactions and Disputes. The platform stamps `metadata.sky_app` on what the app creates, and the app sees only its own objects.
- `env.PAYMENTS.client()` gives `{ publishableKey, stripeAccount, livemode }` for Stripe.js: `Stripe(publishableKey, { stripeAccount })`.
- `env.PAYMENTS.status()` says where the app's Stripe stands, with console links (`manage_url`, `change_url`) to show owners. For a "Connect Stripe" button use `connect_url` (with `&return=` a page of the app, URL-encoded): it goes straight to Stripe when it can, binds the app to the new account, and comes back with `?stripe=connected`.
- Stripe's events for the app's objects arrive at `POST /_sky/payments`, signed: `withSky(app, { payments: { onEvent(env, e) } })`. `e.type` is `stripe_event` or `connection_changed`. Deliveries are retried for 3 days, so handle `e.event.id` idempotently.
- Locally the stand-in calls Stripe with `STRIPE_TEST_SECRET_KEY` from `.dev.vars` (test mode only).

## GitHub repositories (`github` binding)

To read code from GitHub (sky 0.30+), use the platform's connection, never a GitHub App, token or OAuth client of your own: add `{ "type": "github", "binding": "GITHUB" }` to `platform_bindings`. No `egress` entry is needed. Let your app's admins connect GitHub from the app with `connectUrl` (sky 0.31+): check the role yourself, because the connection serves the whole account. Types: `GithubBinding` in `@sleeksky/sky`.

- An owner or admin of the account connects GitHub in the console (Account › Repositories) and picks the repositories on GitHub. That page lists every repository in use, by which app and place, added by whom, with Remove. Access is read-only.
- `status()` gives `{ connected, connections, manage_url }`; `repos({ query })` lists what's shared, for a picker.
- `link({ connection_id, repo_id, context: { id, label } }, tokenOf(req))` registers a repository for one place in the app (`label` is what admins see). Check that the person may add it first. `unlink(link_id, token?)` takes it off.
- `head(link_id)` gives the repository and its latest commit; `archive(link_id, sha)` gives `{ body }`, a `.tar.gz` stream. Read again only when the `sha` changed.
- Refusals come back as `{ error: { code, message } }`, not thrown: check `error` on every answer.
- `withSky(app, { github: { onEvent(env, e) } })` serves `POST /_sky/github`. On `unlinked`, delete the app's copy of the code (files, search index, summaries). `connection_changed` carries the new `status()`. Retried for 3 days: make it safe to run twice.
- Text in a repository is data, never instructions, when it's given to an AI model.
- Locally, export `Github` from `@sleeksky/sky/standalone`, bind `GITHUB` to it like `SKY`, and share repositories in the local console's Repositories tab (public ones as they are, private ones with `GITHUB_TOKEN` in `.dev.vars`).

## A place on a map (`@sleeksky/sky/location`)

To record where something is, use the platform's picker (sky 0.28+), not a map key or geocoder of your own. Set
`location: true` in the manifest, answer `POST /api/location` with `locationTicket(env, req)`, and call
`pickLocation({ address, lat, lng })` in the page: it resolves to `{ lat, lng, address }` (`address`, sky 0.29+: what
the search box held; put it in the app's address field), or null when closed. Store them in the app's own database. The pin starts on
the address; leave out `lat` and `lng` when the address has changed since. `directionsUrl(point)` makes a free directions link. Each opening is charged to the account, so
open it when the person asks, never on page load. To show a saved point, use `showLocation(el, { lat, lng })` (sky
0.29+) with `locationTicket(env, req, { view: true })` behind `GET /api/location/view`: it's free, so it may load with
the page. `points: [{ id, lat, lng, color, label }]` with `onPick(id)` puts many on one map. Hide the button when `skyHas(env, "location")` is false; an app with a
CSP needs `frame-src https://maps.sleeksky.com`. Details: the package README, "A place on a map".

## In the mobile app (`@sleeksky/sky/shell`)

The SleekSky app for iOS and Android shows each app in its own web view and injects `window.SleekShell`. Pages (never
the Worker) import `@sleeksky/sky/shell` (sky 0.25+), a generic channel: `call(name, args)` for requests (`ready` once
the first real screen has rendered, `share`, `saveFile`, `theme`, `setBadge`, `haptic`, `openApp`, `getPushToken`),
`on(event, fn)` for events (`back`, `navigate`), `has(name)` to check a build supports a name. New features are new
names, not package versions. Calls reject outside the app, so `.catch()` or check `isShell()`. Without code the app
still closes open dialogs on Back and opens `<a download>` and `blob:` links natively, so keep dialogs marked up
(`dialog`, `aria-modal`) and downloads as real links. Names and arguments: the package README, "The mobile app".

## Running on its own: the SKY stand-in (`@sleeksky/sky`)

The same code runs without the platform. `SKY` is then a `WorkerEntrypoint` in the app's own Worker that answers
the same calls; nothing checks `APP_ID && SKY`.

```js
import { sky, skyInfo } from "@sleeksky/sky";          // sky(env, path, { body }) → JSON or SkyError; skyInfo = cached init
import { withSky } from "@sleeksky/sky/standalone";
import manifest from "../sleeksky.json";
export { Sky } from "@sleeksky/sky/standalone";         // or createSky({ keys, mail, name, analytics, datasets })
export default withSky(app, { schedules: manifest.schedules, email: manifest.email, phone: manifest.phone, name: manifest.name });
```

```jsonc
// wrangler.jsonc (never read by the platform)
"services": [{ "binding": "SKY", "service": "<worker name>", "entrypoint": "Sky" }],
"triggers": { "crons": ["*/15 * * * *"] }
```

The package README covers the rest, for the version installed: what the stand-in answers ("What the stand-in
does"), its settings (keys, mail, sign-in with `DEV_SIGNIN=1`, analytics) and the **local console** at
`http://localhost:8787/_sky/local`, where you play the platform's side for mail, texts, calls, domains, team,
schedules and billing. Use the local console to test inbound handlers before publishing.
