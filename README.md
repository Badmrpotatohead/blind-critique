# blind-game-critique

An agent skill for **Antigravity**, **Claude Code**, and **Codex** that conducts a strict, blind, player-experience-only critique of a game on its latest live production build.

## Why This Skill Exists

When an AI reviews a game by reading the repository, it picks up code-reading bias: it resurrects shelved experiments sitting behind developer flags, second-guesses internal tuning constants a player never sees, and echoes old design docs instead of judging what is actually on screen.

`blind-game-critique` prevents that by enforcing:

- **Strict blindness to internal history** — no design docs, specs, audits, commit logs, developer comments, hidden flags, or raw tuning constants.
- **Live headless capture** — builds and serves the production bundle, runs headless Chromium across desktop (`1280×720`, `1024×600`) and mobile portrait (`390×844`) viewports, and measures real cold-load bytes and request counts.
- **Commercial benchmarking** — scores the game out of 10 across nine dimensions against named indie and AAA genre leaders.
- **Visual report output** — delivers a structured markdown report (sidebar artifact in Antigravity, untracked markdown report in Claude Code / Codex) with embedded screenshots, a verified-vs-unverified boundary, and a three-tier finish-line action plan.

## Installation

### Using the Skills CLI

```bash
npx skills add Badmrpotatohead/blind-game-critique
```

### Manual Install

Copy the `skills/blind-game-critique` folder into your agent's global skills directory:

- **Shared / Antigravity:** `~/.agents/skills/blind-game-critique/SKILL.md`
- **Claude Code:** `~/.claude/skills/blind-game-critique/SKILL.md`
- **Codex:** `~/.codex/skills/blind-game-critique/SKILL.md`

## Usage

In any game repository, ask your agent:

> Do a blind game critique of this game after a fresh pull.

## License

MIT
