# Testing an app end to end

An app runs without the platform: `@sleeksky/sky/standalone` answers every platform call, signs people in and plays the
platform's side in the **local console**. So test a change in the running app, in a browser, before publishing. Unit
tests alone aren't enough.

## Run it

1. `npm install`, then make `.dev.vars` if it's missing (it's never committed): copy `.dev.vars.example` if the app has
   one, and make sure it has `DEV_SIGNIN=1`. That turns on development sign-in, on localhost only.
2. Apply the migrations to the local database: `npm run db:migrate:local` if the app has that script, otherwise
   `npx wrangler d1 migrations apply DB --local` (use the D1 binding's name). Some apps' `npm run dev` does this
   itself; if it doesn't and you skip it, pages come up blank with 500s and `no such table` in the server log.
3. `npm run dev`. The app's `AGENTS.md` gives the exact command and port (`npm run dev -- --port <port>`); without
   `--port`, Vite uses 5173 and Wrangler 8787.
4. Check `GET /_health` answers `200`.

Testing changes nothing in the repo. If `npm install` rewrites `package-lock.json` in a fresh clone, put it back
(`git checkout package-lock.json`) unless the change you're making needs it. Keep test scripts and screenshots outside
the repo.

## Drive it in a browser

- **Sign in.** With `DEV_SIGNIN=1` there are no codes: click "Sign in with SleekSky", then "Sign in" on the
  stand-in's development page; you're back in the app as `dev@localhost`, an owner. To sign in as someone else, type
  their email there (only `dev@localhost` and `OWNER_EMAILS` are owners). If the app has its own email sign-in
  ("Email me a sign-in code"), the code is random: read it in the local console's **Email** tab. (The fixed code
  `121212` is only the SleekSky console's own local development, not apps.)
- Use the feature you changed the way a person would: the pages, forms and the AI panel if it has one. Try a second
  role too, where the app has a dev "Sign in as…" or test users.
- Open **`/_sky/local`**, the local console. It shows every email and text the app sent and lets you play the
  platform: send the app an email or reply, text or ring it, add people to the team, run schedules now, add domains, share GitHub repositories,
  set the usage balance. Use it for anything inbound or scheduled.
- Watch the browser console and the dev server's log for errors.
- Save screenshots of what you checked, to show the person.
- Then run the app's own checks (usually `npm run typecheck` and `npm test`).

**Where the browser comes from**

- **Locally**, use the browser tool you have (Claude's browser pane, Claude in Chrome).
- **In a Claude Code cloud session** there's no browser tool, but Chrome for Testing is installed at `$CHROME_PATH`.
  Drive it headless with a short script, without downloading a browser:

  ```js
  // In a folder outside the repo: npm init -y && npm i playwright-core, then node check.mjs
  import { chromium } from "playwright-core";
  const browser = await chromium.launch({ executablePath: process.env.CHROME_PATH });
  const page = await browser.newPage();
  page.on("console", (m) => m.type() === "error" && console.log("console error:", m.text()));
  await page.goto("http://localhost:8787/");
  await page.screenshot({ path: "home.png", fullPage: true });
  await browser.close();
  ```

  Tested in a cloud session: `$CHROME_PATH` is a wrapper that adds `--no-sandbox` when running as root, so no extra
  launch flags are needed. Wrangler's attempts to reach `workers.cloudflare.com` and `sparrow.cloudflare.com` are
  refused there; that's telemetry and update checks and changes nothing. If `$CHROME_PATH` is empty or Chrome fails to
  start, say so and fall back to the app's tests and `curl`.

## What this doesn't cover

Real carriers, DNS, real inboxes, the real console's sign-in and billing, and products and their params. Those
are tested after publishing, on an account on the dev release channel (see [releases.md](releases.md)).
