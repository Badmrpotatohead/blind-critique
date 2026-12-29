# blind-critique

Agent skills for **Antigravity**, **Claude Code**, and **Codex** that conduct blind play and usability critiques of shipped games, interactive apps, and websites on their latest production build or deployed URL.

## Included Skills

- **`blind-game-critique`** (`skills/blind-game-critique/SKILL.md`) — Blind game review against commercial peers. Full reviews lock play scores first, then verify completion against the exact shipped implementation. Both verdicts remain visible.
- **`blind-app-critique`** (`skills/blind-app-critique/SKILL.md`) — User-experience-only critique of any interactive non-game app (web app, SaaS, mobile/PWA, or desktop) against commercial category leaders.
- **`blind-website-critique`** (`skills/blind-website-critique/SKILL.md`) — Visitor-experience-only critique of any standalone website (marketing site, landing page, company/studio site, portfolio, storefront, or content site) against top brand, conversion, SEO, and GEO (AI discoverability) leaders.

## Why These Skills Exist

When an AI reviews a product by reading the repository, it picks up code-reading bias: it resurrects shelved experiments sitting behind developer flags, second-guesses internal constants or architecture a user never sees, and echoes old design docs instead of judging what is actually on screen.

All three skills prevent that by enforcing:

- **Strict blindness to internal history** — no PRDs, design docs, specs, audits, commit logs, developer rationale or project status. Game reviewers inspect production conditions only after locking play findings, solely to establish what shipped.
- **Live headless capture** — automatically syncs to the latest remote default branch (using a clean temporary worktree whenever your local checkout is on a feature branch, dirty, or diverged so your local work is never touched), builds and serves the production bundle (or opens the live deployed URL), drives it with headless Chromium across desktop, compact laptop, and mobile portrait viewports, and measures real cold-load bytes, request counts, and live console/network errors.
- **Commercial benchmarking** — compares tested dimensions against named commercial leaders. Game reviews compare a first run, a simple approach and deliberate play before recommending redesign or refinement. Critics judge fun independently from direct play and explain whether ordinary play sustains the appeal of its best moments. Commercial readiness requires verified completion and uses 50% Fun, 40% Craft and 10% market value when all apply. Missing required play evidence leaves the affected scores unscored.
- **Flexible review modes** — supports a fast **Single Agent** pass, a **Focused Deep Dive** into 1–2 specific areas, or a **Specialist Swarm** (four independent specialists and a judge sharing one blind play record) when you want deeper transition-level coverage.
- **Visual report output** — delivers a structured markdown report (sidebar artifact in Antigravity, untracked markdown report in Claude Code / Codex) with embedded screenshots, a verified-vs-unverified boundary, a cold-load asset table, and a three-tier finish-line action plan.

## Installation

### Using the Skills CLI

Install any or all skills from this repository:

```bash
npx skills add Badmrpotatohead/blind-critique
```

### Manual Install

Copy the desired skill folder(s) from `skills/` into your agent's global skills directory:

- **Shared / Antigravity:** `~/.agents/skills/<skill-name>/SKILL.md`
- **Claude Code:** `~/.claude/skills/<skill-name>/SKILL.md`
- **Codex:** `~/.codex/skills/<skill-name>/SKILL.md`

## Usage

In a game repository, ask your agent:

> Do a blind game critique of this game after a fresh pull.

In a web, SaaS, mobile, or desktop app repository (or with a live URL), ask your agent:

> Do a blind app critique of this app on its latest production build.

In a website repository (or with a live marketing, studio, portfolio, storefront, or landing page URL), ask your agent:

> Do a blind website critique of this site on its latest production build.

### Owner Verification Sign-Offs (`OWNER_VERIFIED.md`)

All three skills stay blind to design docs and internal history, but will check an optional `OWNER_VERIFIED.md` file in the repository root for human-only checks you have already signed off on (such as audio mix by human ear, real-device testing, or locked product decisions) so future critiques move them out of the unverified bucket.

```markdown
# Owner Verified

- **Audio mix & soundtrack** — Verified by human ear (2026-12-04, `9154522`)
```

### Text-Only Critique History (`critiques/`)

After delivering the visual report with embedded screenshots, each review saves a lightweight **text-only** copy (screenshots stripped) to `critiques/YYYY-MM-DD_<model>_<commit>.md` inside the target repo. All three skills explicitly forbid reading `critiques/` during a review so historical logs never bias future blind scores.

## License

MIT
