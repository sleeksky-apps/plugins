# Releases

How a SleekSky release reaches customers, and the rules every package follows. The platform enforces these
(`sky-controller/src/release-channels.ts`); this file is the one place they are written down for people and agents.

## Channels

Every publish goes to **dev**. A release is promoted, never rebuilt: dev → stg → ga
(`npx @sleeksky/cli promote <version> --to stg|ga`, or Promote on the console's Releases page).

- Accounts on **dev** get every release at once.
- Accounts on **stg** (customers' Early access) get stg releases at once.
- Everyone gets **ga** releases in batches (5%, 25%, all).

The hourly job **Promote to stg** promotes a package's newest release from dev to stg on its own once it has been on dev 6 hours with nothing newer published, and every dev-channel app of the package runs it with no failed or running update. Promote to ga only when the user asks: GA reaches every customer. It's also the only step a person checks: nothing is reviewed at publish, and `sleeksky.json` moves through the channels with its release, so look at the manifest changes the promote dialog lists.

## The four rules

1. **Never downgrade.** An app never moves to a lower version, even when its account moves to a channel behind it.
2. **Forward only.** A channel only moves to a newer version, and a release reaches ga through stg (platform
   operators can send a hotfix from dev straight to ga).
3. **Migrations are cumulative.** Every release carries the app's full migration history; skipped versions'
   migrations still run, in order. Never ship migrations as a diff from the last release.
4. **Roll forward.** Data is never rolled back. Apps can be pinned back only to versions with the same `MAJOR.MINOR`
   (same schema); anything else is fixed with a new release.

Releases no app runs are deleted, with their files, a week after they were published or last promoted. Each channel's current version, rollback and pin-back versions, and those between an app's version and the newest stay. `releaseNotes(env)` then lists only the releases still kept, so keep the full history in `CHANGELOG.md`.

## Versions say what a release does to data

The version is `"version"` in `sleeksky.json` (`MAJOR.MINOR.PATCH`), never `package.json`. Raise it before every
publish, higher than the last release; there is no `--version` flag. Publish from the app's git checkout with its
changes committed: the CLI records the `origin` repo and commit, and the platform's logs show them, with the version, on
every line from each installed app (a commit with uncommitted changes shows as `-dirty`).

| Raise | When the release's new migrations… |
|---|---|
| **PATCH** | none: code only |
| **MINOR** | only add (tables, nullable or defaulted columns, indexes) |
| **MAJOR** | drop, rename or rewrite data; needs `--data-note "<what and why>"` |

The platform refuses a bump that doesn't match the new migrations. It counts SQL as destructive when, outside
comments, it has `DROP TABLE|COLUMN|INDEX|VIEW|TRIGGER`, `RENAME TO|COLUMN`, `DELETE FROM` or `UPDATE … SET`. A
migration that only backfills a column it adds still trips that check: put a `-- sky: not-destructive (<why>)` line in
the file, and publish it as MINOR with `--not-destructive` (release-dev.yml does this for you). Prefer additive
migrations: old code runs on the new schema during rollouts.

## Release notes

`--notes "First change|Second change"` on publish. Notes for a GA release cover everything since the previous GA
release; write them when promoting to GA.

## Shipping a change

1. Raise `version` in `sleeksky.json` by the table above, and add a matching top section to the app's `CHANGELOG.md`
   (its notes become the release notes; the app's tests check the two agree).
2. Commit to `main` and push.
3. Tag the commit `v<version>` and push the tag: `git tag v1.2.3 && git push origin main v1.2.3`. The app's GitHub
   Action (`.github/workflows/publish.yml`) checks the tag matches `sleeksky.json` and is on `main`, runs typecheck
   and tests, then publishes to dev. Watch it with `gh run watch`. No branches or pull requests are involved.
   Or, in repos that have `.github/workflows/release-dev.yml`, let the workflow do steps 1–3 from what's on `main`:
   notes under `## Unreleased` at the top of `CHANGELOG.md` are optional (without them the workflow writes them from
   the commit messages since the last tag, so write commit subjects people can read), then run it (Actions › Release
   to dev, or "Release to dev" on admin.sleeksky.com). With `bump: auto` (what the hourly job uses) it picks the bump from the
   migrations new or changed since the last tag: PATCH with none, MINOR when they only add (or are marked
   `-- sky: not-destructive`), MAJOR when one is destructive, with a data note made from each such file's first
   comment line (so make that line say what changes for owners). It dates the notes, tests, commits `Release <version>`, tags and
   starts the publish. Issues fixed on `main` whose commits are in the release are marked fixed in that version.
   Any new commit on `main` is released: the hourly job starts the workflow once `main` has been quiet for 2 hours
   and the package wasn't released in the last 6.
4. Test it on a dev-channel account.
5. It reaches stg on its own after 6 quiet hours on dev with every dev app updated (or promote it sooner when the user
   asks). Promote to ga only when the user asks.

The workflow publishes with the `SLEEKSKY_KEY` organization secret on `sleeksky-apps` (the controller's
`ADMIN_TOKEN`); a repo outside the organization needs it as a repo secret. A failed run publishes nothing: fix it,
then cut the next version (or move the tag: `git tag -f v1.2.3 && git push -f origin v1.2.3`).

**Always release from a tag; never publish by hand from a working copy.** The CLI (0.6.4+) and the platform refuse a
release built from uncommitted changes, so every release is a commit on `main`. Only an app repo without the workflow
yet may run `npx @sleeksky/cli publish` by hand, from a clean checkout of the tagged commit; add the workflow instead
(copy `.github/workflows/publish.yml` from an existing app).
