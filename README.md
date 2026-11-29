# Code_2

Experiment with Claude Code + GitHub repos.

## Layout

| Path | Purpose |
| --- | --- |
| `src/` | Project code |
| `tests/` | Tests, mirroring `src/` |
| `scripts/` | One-off helpers (setup, data loading) |
| `docs/` | Plans, notes and decisions |
| `.github/workflows/` | CI workflows |
| `CLAUDE.md` | Instructions Claude Code reads every session |
| `.claude/` | Shared Claude Code settings, commands, agents, skills and hooks |
| `.mcp.json` | MCP servers shared with everyone using the repo (add when needed) |

Personal files (`CLAUDE.local.md`, `.claude/settings.local.json`) are gitignored.
