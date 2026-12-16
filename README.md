# SleekSky plugins for Claude Code

```
/plugin marketplace add sleeksky-apps/plugins
/plugin install sleeksky@sleeksky
```

Then ask Claude to start, change or publish a SleekSky app ("make me a SleekSky app for booking rooms", "publish
version 1.2.0"). The `sleeksky` skill knows the manifest (`sleeksky.json`), the runtime rules, platform sign-in, and
the `sleeksky` CLI.

## Use it in your app's repo

So everyone who works on the repo locally gets the skill without installing it by hand, commit this as
`.claude/settings.json`:

```json
{
  "extraKnownMarketplaces": {
    "sleeksky": { "source": { "source": "github", "repo": "sleeksky-apps/plugins" } }
  },
  "enabledPlugins": { "sleeksky@sleeksky": true }
}
```

Claude Code in the cloud ignores marketplaces a repo declares. There, add the plugin to your claude.ai account
(claude.ai/customize/plugins), or install it in the cloud environment's setup script:

```bash
claude plugin marketplace add sleeksky-apps/plugins || true
claude plugin install sleeksky@sleeksky --scope user || true
```

Then point your `AGENTS.md` at the skill by name (`/sleeksky`) rather than copying its rules. Agents that don't load
Claude Code plugins can read it here: [SKILL.md](skills/sleeksky/SKILL.md).

| Plugin | What it does |
|---|---|
| [`sleeksky`](skills/sleeksky/SKILL.md) | Start apps from the template, write and check manifests, add sign-in, schedules, secrets and migrations, publish releases. |

Docs: https://apps.sleeksky.com/docs
