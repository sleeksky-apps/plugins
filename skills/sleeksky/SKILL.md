---
name: sleeksky
description: Build, check and publish apps for the SleekSky platform (Cloudflare Workers sold as single-tenant apps). Use when the user wants to start a SleekSky app, write or fix its sleeksky.json manifest, add platform sign-in, schedules, secrets or migrations, make an existing Worker run on SleekSky, or publish a release with the sleeksky CLI.
---

# Building SleekSky apps

SleekSky sells finished software (products) as **apps**: every customer gets their own copy of your Worker, with its
own D1 database, buckets and address (`<name>.sleeksky.app`). You, the developer, publish a **package**: your code plus
`sleeksky.json`, the manifest: what the code needs and the `params` it takes. Products are made from the package in the
platform admin. The platform provisions, updates, bills and signs people in.

Read [reference/manifest.md](reference/manifest.md) before writing a manifest and
[reference/runtime.md](reference/runtime.md) before writing platform code, and
[reference/releases.md](reference/releases.md) before raising a version, publishing or promoting. Test every change in the running app first: [reference/testing.md](reference/testing.md). The full docs, which win if they differ,
are in the SleekSky knowledge base, space "SleekSky Developer Docs" (org members only; search it with the SleekSky
Knowledge Base connector when it's connected). `<console>/docs` only redirects there.

## Start a new app

```bash
npx @sleeksky/cli create <folder> [--name "My App"] [--id my-app]
cd <folder> && npm install && npm run dev
```

The template is a working app: `/_health`, an hourly schedule, platform sign-in, sessions, notes, and copy
detection. Change `id` and `name` in `sleeksky.json` first: `id` is permanent once published.

## Make an existing Worker a SleekSky app

1. Add `sleeksky.json` at the repo root (smallest valid one is in the manifest reference).
2. Remove `routes`, `workers_dev` and other service bindings from the Wrangler config. Turn crons into `schedules`
   with `/_sky/...` paths; turn hard-coded API keys into manifest `secrets` or platform `services`.
3. Keep it running on its own with the same code: `npm install @sleeksky/sky`, `export { Sky } from
   "@sleeksky/sky/standalone"`, wrap the default export in `withSky(app, { schedules })`, and in `wrangler.jsonc` bind
   `SKY` to the Worker's own `Sky` entrypoint, plus a `*/15 * * * *` cron for the schedules (reference/runtime.md).
   No `if (APP_ID && SKY)` branches: what really differs comes from init's `managed`.
4. Serve `GET /_health` (200 once the database answers) and each schedule path (`POST`, idempotent).
5. Move the schema into additive `migrations/*.sql`.
6. Replace self-hosted bootstrap (setup keys, "first user is admin") with platform sign-in when `APP_ID` is set.
7. Optional: so the owner is one of the app's users before their first visit (agents acting for them need this), set
   `"users_endpoint": true` and give `withSky` a `users: { async upsert(env, { email, name, platform_user_id, role, reason }) }`
   handler that reuses the sign-in upsert and maps the platform role (`owner`/`staff`/`member`) to the app's own.
   Idempotent; keep join-on-sign-in, since the push can fail. withSky checks the signature.

## Rules that the platform enforces

- Migrations **add**: new tables, nullable or defaulted columns, indexes. Anything that drops, renames or rewrites
  data needs a MAJOR version and `--data-note` (reference/releases.md). Old code runs on the new schema during updates.
- Talk to the platform only through `env.SKY.fetch("https://sky/...")`. No tokens or keys exist or are needed.
- Call `GET https://sky/api/app/init` and cache it for its `ttl`. Store `app.id`; if it changes, the data was
  copied from another app: clear the original's sessions, owners and outgoing jobs, then store the new id.
- Owners come from sign-in: a sign-in with `owner: true` makes that person an owner (one your own admins can't
  remove); a later sign-in with `owner: false` takes it away. Log `staff: true` sign-ins where owners can see them.
- When init says `"storage": "over"`, refuse writes that grow storage and point owners to the console.
- Never check for updates, show prices for the app itself, bill customers yourself, store customers' secrets in
  plain text, or fetch hosts outside the manifest's `egress`.
- `/_health` and `/_sky/*` are reserved. The platform calls nothing else on your app.

## Check before publishing

1. `npm run dev` works with no platform (`APP_ID` unset, `SKY` the stand-in), sign-in included, and you've driven
   the change in a browser and the local console ([reference/testing.md](reference/testing.md)).
2. The manifest is valid: `npx @sleeksky/cli publish` (and the platform) refuses an invalid one before anything
   goes live; the knowledge base's "The manifest" and "App spec" pages list every field.
3. Every migration is additive; the previous release still works on the new schema.
4. Every platform call goes over `env.SKY`; sign-in builds `` `${env.CONSOLE_URL}/auth` ``.

## Publish

Release from a tag: commit to `main`, `git tag v<version> && git push origin main v<version>`, and the repo's
`.github/workflows/publish.yml` publishes it ([reference/releases.md](reference/releases.md)). That workflow runs:

```bash
npx @sleeksky/cli publish --notes "First change|Second change"
```

The CLI and the platform refuse a release built from uncommitted changes.

- `sleeksky.json`'s `id` is the app's id on SleekSky: the platform creates the app with it and adds the user as one
  of its people (there are no roles: each publishes, promotes and sets secrets). Never change `id`. A publish for an app the platform hasn't created is refused.
- The first publish signs the user in: it prints a link and a code and opens their browser, where they sign in and
  approve; it waits until they do. Tell the user to approve it themselves. The sign-in lasts 30 days in
  `~/.sleeksky/credentials.json`: never read, print or copy that file. Don't run publish without the user asking.
- It publishes `"version"` from `sleeksky.json` to the **dev** channel; `promote` moves it to stg, then ga. Follow
  [reference/releases.md](reference/releases.md) for the channels, the four rules and which part of the version to
  raise. Promote only when the user asks.
- Flags: `--data-note "Adds 2 tables"` (describes migrations), `--security` (forced on manual updaters after 14
  days).
- Nothing waits for approval. A changed `sleeksky.json` travels with its release: an app runs under the `sleeksky.json`
  of the release it's on, so a new binding, host or service reaches customers only when that release is promoted to ga.
  Publish and the promote dialog list what changed: tell the user, above all about new access (`egress`, `services`,
  bindings, `payments`).
- Publishing never creates or changes a product. A release that removes a param, or an option of one, that a product
  or app is set to is refused, naming it. To sell something new, someone adds a product in the platform admin.
- Releases roll out to customers by their update channel. A failing `/_health` rolls back.
- Supplied secrets (manifest `secrets` of kind `supplied`), one value for every app:
  `printf %s "$VALUE" | npx @sleeksky/cli secret set --name NAME`, `npx @sleeksky/cli secret list`,
  `npx @sleeksky/cli secret clear --name NAME` (any of the app's people). The value comes on standard input, never as
  an argument.
