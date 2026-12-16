# Testing an app end to end

An app runs without the platform: `@sleeksky/sky/standalone` answers every platform call, signs people in and plays the
platform's side in the **local console**. So test a change in the running app, in a browser, before publishing. Unit
tests alone aren't enough.

## Run it

1. `npm install`, then make `.dev.vars` if it's missing (it's never committed): copy `.dev.vars.example` if the app has
   one, and make sure it has `DEV_SIGNIN=1`. That signs you in straight away as an owner, on localhost only.
2. `npm run dev`. The app's `AGENTS.md` (or `.claude/launch.json`) gives its port; Wrangler's default is 8787.
3. Check `GET /_health` answers `200`.

## Drive it in a browser

- Sign in, then use the feature you changed the way a person would: the pages, forms and the AI panel if it has one.
  Try a second role too, where the app has a dev "Sign in as…" or test users.
- Open **`/_sky/local`**, the local console. It shows every email and text the app sent and lets you play the
  platform: send the app an email or reply, text or ring it, add people to the team, run schedules now, add domains,
  set the usage balance. Use it for anything inbound or scheduled.
- Watch the browser console and the dev server's log for errors.
- Save screenshots of what you checked, to show the person.
- Then run the app's own checks (usually `npm run typecheck` and `npm test`).

**Where the browser comes from**

- **Locally**, use the browser tool you have (Claude's browser pane, Claude in Chrome).
- **In a Claude Code cloud session** there's no browser tool, but Chrome for Testing is installed at `$CHROME_PATH`.
  Drive it headless with a short script, without downloading a browser:

  ```js
  // npm i --no-save playwright-core && node check.mjs  (run from the app's folder)
  import { chromium } from "playwright-core";
  const browser = await chromium.launch({ executablePath: process.env.CHROME_PATH });
  const page = await browser.newPage();
  page.on("console", (m) => m.type() === "error" && console.log("console error:", m.text()));
  await page.goto("http://localhost:8787/");
  await page.screenshot({ path: "home.png", fullPage: true });
  await browser.close();
  ```

  This script works with a local Chrome. The docs list Chrome at `$CHROME_PATH` in the cloud, but it hasn't been run in a
  cloud session yet. If `$CHROME_PATH` is empty or Chrome fails to start, say so and fall back to the app's tests and `curl`.

## What this doesn't cover

Real carriers, DNS, real inboxes, the real console's sign-in and billing, and the review of `sleeksky.json`. Those
are tested after publishing, on an account on the dev release channel (see [releases.md](releases.md)).
