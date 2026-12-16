# plugins

The Claude Code plugin marketplace (the `sleeksky` skill). See `../AGENTS.md` for the workspace. The skill teaches developers the release rules in `../AGENTS.md` (## Releases): keep `plugins/sleeksky/skills/sleeksky/SKILL.md` in step with them.

## Claude's memory

Claude Code keeps this repo's memory in `.claude/memory/` (set by `autoMemoryDirectory` in `.claude/settings.local.json`). Both are ignored by git, so memory stays on this machine. Rules everyone should follow belong in this file, not in memory.
