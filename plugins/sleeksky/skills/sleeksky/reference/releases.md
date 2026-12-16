# Releases

How a SleekSky release reaches customers, and the rules every package follows. The platform enforces these
(`sky-controller/src/release-channels.ts`); this file is the one place they are written down for people and agents.

## Channels

Every publish goes to **dev**. A release is promoted, never rebuilt: dev → stg → ga
(`npx @sleeksky/cli promote <version> --to stg|ga`, or Promote on the console's Releases page).

- Accounts on **dev** get every release at once.
- Accounts on **stg** (customers' Early access) get stg releases at once.
- Everyone gets **ga** releases in batches (5%, 25%, all).

Promote only when the user asks, GA above all: GA reaches every customer.

## The four rules

1. **Never downgrade.** An app never moves to a lower version, even when its account moves to a channel behind it.
2. **Forward only.** A channel only moves to a newer version, and a release reaches ga through stg (platform
   operators can send a hotfix from dev straight to ga).
3. **Migrations are cumulative.** Every release carries the app's full migration history; skipped versions'
   migrations still run, in order. Never ship migrations as a diff from the last release.
4. **Roll forward.** Data is never rolled back. Apps can be pinned back only to versions with the same `MAJOR.MINOR`
   (same schema); anything else is fixed with a new release.

## Versions say what a release does to data

The version is `"version"` in `sleeksky.json` (`MAJOR.MINOR.PATCH`), never `package.json`. Raise it before every
publish, higher than the last release; there is no `--version` flag.

| Raise | When the release's new migrations… |
|---|---|
| **PATCH** | none: code only |
| **MINOR** | only add (tables, nullable or defaulted columns, indexes) |
| **MAJOR** | drop, rename or rewrite data; needs `--data-note "<what and why>"` |

The platform refuses a bump that doesn't match the new migrations. Prefer additive migrations: old code runs on the
new schema during rollouts.

## Release notes

`--notes "First change|Second change"` on publish. Notes for a GA release cover everything since the previous GA
release; write them when promoting to GA.

## Shipping a change

1. Raise `version` in `sleeksky.json` by the table above (and update the app's CHANGELOG if it keeps one).
2. Commit and push the app's repo.
3. `npx @sleeksky/cli publish [--notes …] [--data-note …]` → dev.
4. Test it on a dev-channel account.
5. Promote to stg, then ga, only when the user asks.
