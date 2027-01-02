---
name: blind-game-critique
metadata:
  version: "2.14"
description: >-
  Conduct a blind, player-experience-only critique of a game on its latest live
  production build and deliver a visual sidebar artifact with embedded headless
  screenshots, measured load metrics, commercial benchmarks, and a tiered action
  plan. Use when the user asks for a game critique, critic review, playtest
  evaluation, or AAA-bar review of any game.
---

# Blind Game Critique

Evaluate a game strictly from what a real player sees, clicks, and experiences in a production build of the latest target commit (or an explicitly requested URL) — never from design docs, internal history, or raw tuning constants. Present the complete critique as a visual markdown artifact modeled on an executive AAA-bar review.

## 1. Strict Blindness Rules (Non-Negotiable)

1. **Judge only the live player experience.** Every critique point must trace back to something visible, interactive, or measurable in the built game.
2. **Do not read internal history or planning artifacts.** Never open or rely on design docs, specs, PRDs, audit folders (`context/`, `docs/`, `audits/`, `plans/`, `critiques/`, `COMPLETION_LOG*`), git commit history, changelogs, prior critiques, or developer rationale comments.
3. **Never surface unshipped or flag-gated code.** Do not recommend shipping hidden developer modes, debug switches, or shelved experiments found in source code.
4. **Never critique raw internal constants.** Do not judge speed multipliers, damage coefficients, or internal formulas from source code; evaluate pacing, feel, and balance only by how the game plays on screen.
5. **Limit source inspection to operational steps.** Only read `package.json` or build configs to discover how to pull, build, test, and serve the production bundle locally, or inspect runtime wiring after observing a concrete bug live.
6. **Honor `OWNER_VERIFIED.md` (sole owner sign-off ledger).** If an `OWNER_VERIFIED.md` file exists in the target repository root, you may read it strictly to record human-only checks the owner has already verified (such as audio mix by human ear, physical touch/controller feel, real-device memory/playtesting, or locked owner decisions) with their sign-off date or commit. Do not read any other internal docs.
7. **Owner benchmarks are the one comparison you may read.** If `~/.blind-critique/owner-benchmarks.md` exists, read it before scoring (Section 4). It is private: never commit it, publish it, or repeat its scores or quotes in an archived critique. If the game under review has its own entry, skip it and say so: you judge every game yourself from what you play. The owner's opinion of the game under review is never an input to its score, and you never ask for it.

## 2. Review Mode Selection (Single Agent, Focused Deep Dive, or Specialist Swarm)

Before syncing or building, determine the **Review Mode**:

- If the user already named a mode in their prompt (e.g., "single agent", "quick pass", "focus only on onboarding", "swarm", "specialist team"), use that mode directly without asking.
- If running unattended, scheduled, or non-interactively, default directly to **Single Agent** without blocking.
- Otherwise, in an interactive chat where no mode was specified, ask briefly which mode the user wants before starting:
  1. **Single Agent (Default)** — One critic walks the full game and produces the complete 10-dimension scorecard and action plan (fastest for routine checks).
  2. **Focused Deep Dive** — One critic drills step-by-step into 1–2 user-chosen areas (e.g., onboarding, HUD/responsive restraint, core pacing, or audio/feel) to catch sequential transition bugs that broad passes miss. Score only the inspected dimension(s) and mark uninspected dimensions `Out of scope (focused pass)`.
  3. **Specialist Swarm (4 Specialists + Coordinator)** — Best for major milestones, launches, or post-overhaul audits. The coordinator performs git sync, builds the production bundle **once**, captures live screenshots and cold-load metrics via a **single** browser stream (offloaded to an own Orbit `browser.test@1` compute node when available, or strictly 1 sequential local headless browser at a time — **never** launch multiple concurrent headless browsers on the user's primary machine), and then dispatches **4 parallel blind specialist analysts** over the staged captures and telemetry (all bound by Section 1 Strict Blindness Rules; never rebuild per agent and never run parallel local WebGL browsers):
     - **Pod 1 — Onboarding & First-Run Flow:** Title screen, every tutorial beat (desktop and mobile, with and without audio cues), first-90-seconds clarity, and handoff into real gameplay.
     - **Pod 2 — Core Gameplay, Pacing & Retention:** Full runs/shifts under pressure, balance, difficulty curve, between-run progression, unlocks, secondary modes, and end-of-run screens.
     - **Pod 3 — UI, HUD, Typography & Cross-Viewport Restraint:** Every menu, drawer, modal, overlay, notification stack, legibility, touch ergonomics, and layout collisions across every in-scope viewport.
     - **Pod 4 — World Visuals, FX, Tactile Feel & Audio:** Cohesion, lighting, silhouettes, animation, readability at gameplay camera height, feedback on core verbs, and audio/voice consistency.
     - **Coordinator Synthesis:** Evaluates holistic dimensions (**Originality & Design Identity**, **Loading & Platform Readiness**, **Market Value, Pricing & Platform Placement**), deduplicates overlapping findings, resolves contradictions where a specialist requests extra UI/prompts that hurt global restraint, and writes the single unified scorecard, report, and archive.

## 3. Preparation & Live Capture (Headless Only)

1. **Sync to the latest commit and build locally (always):** When critiquing a repository, always critique the newest commit on the remote default branch built and served locally — never substitute a public production deployment URL unless the user explicitly asks to review that URL. If a public URL is explicitly requested alongside a repo, check whether its deployed commit matches the remote default branch and call out any mismatch up front instead of silently critiquing a stale deployment.
   - Run `git fetch` (never skip it; without it you cannot tell whether the checkout is behind).
   - Determine the target: if the user explicitly asked to critique a named branch or their uncommitted local edits, critique that exact target. Otherwise, the target is **always the latest remote default branch** (`git symbolic-ref refs/remotes/origin/HEAD`, e.g. `origin/main`).
   - **Never stop to ask branch, dirty-tree, or divergence questions when targeting the remote default branch:**
     - If the local checkout is already on the default branch, has no uncommitted tracked changes (`git status --porcelain --untracked-files=no` is empty), and is up to date or fast-forwardable (`git pull --ff-only`), sync and build directly there.
     - Otherwise — if the local checkout is on a feature branch, detached HEAD, has uncommitted changes, or has diverged from the remote default branch — **do not switch branches, stash, reset, merge, or ask the user**. Automatically create a clean temporary detached worktree directly at the latest `origin/<default-branch>` (reusing/linking `node_modules` or installing dependencies cleanly without modifying the user's checkout), build and critique from that temporary worktree, and remove it cleanly when done.
     - Only stop and ask about git state if `git fetch` fails (offline/auth error) or if the user explicitly requested a specific local branch whose state is ambiguous.
   - Confirm the built commit matches the target commit (`git rev-parse HEAD` vs `origin/<default-branch>`). Do not read commit messages, diffs, or logs to form product opinions; use git only to establish which commit you are critiquing.
   - Note the branch, short commit hash, and sync status (e.g., `up to date with origin/main`) for the artifact header only.
2. **Build the production bundle:** Run the project's production build and automated test suite to record pass/fail status and bundle size.
3. **Determine target platform scope & capture headlessly (Single-Browser / Remote-First Rule):** Before testing viewports, determine whether the game targets **Desktop-only**, **Mobile-only**, or **Desktop + Mobile** (default for public browser games) from the user's request, `OWNER_VERIFIED.md`, or clear live cues (such as a desktop-only wrapper or explicit mobile gate). **Never launch multiple headless browsers in parallel on the user's primary machine** (parallel software-rendered WebGL instances saturate CPU and RAM). First check `orbit_compute_nodes`: if an own remote computer advertises `browser.test@1`, offload capture there via `orbit_compute_submit` (passing `site_dir` for the local production build or `url` for a live URL, then fetching `result.json` + `captures.zip`). Otherwise, serve the built production output locally and drive it with **at most one** sequential headless browser at a time — never manipulate visible desktop windows.
   - **Desktop + Mobile:** Test and score desktop (`1280×720`), compact desktop (`1024×600`), and mobile portrait (`390×844`) — plus mobile landscape (`844×390`) if the game is landscape-first — at full weight.
   - **Desktop-only:** Test and score desktop (`1280×720`) and compact desktop (`1024×600`) at full weight. Do **not** dock scores or file Tier 0 blockers for mobile phone viewports — record mobile as out-of-scope in the Verification Boundary.
   - **Mobile-only:** Test and score mobile portrait (`390×844`) and landscape (`844×390`) at full weight; treat desktop as out-of-scope.
   - Walk the actual player path from a cold empty cache:
     1. Title / landing screen
     2. Onboarding / tutorial opening
     3. Early active gameplay (first 90 seconds)
     4. Mid-action gameplay (core loop under pressure)
     5. Menus, settings, drawers, and overlays
     6. Victory / defeat / results screen
   - **Use a fresh browser profile for every viewport run** (empty localStorage, cookies and cache). A profile carried over from an earlier run hides first-visit content such as intro comics, tutorials and consent banners, and makes later viewports look broken when they are not. If the capture tool cannot reset its profile between runs, add a fresh query string or clear storage before each run. If you still cannot guarantee a fresh profile, do not file a first-visit finding for that run.
   - Record real cold-load network metrics: total transfer bytes, decoded bytes, request count, largest blocking assets, and any browser console or page errors.
   - **Request-log evidence rule for load findings:** Every load, weight or asset finding must name the exact files the browser actually requested, with their transfer size and the moment they were fetched (title, tutorial, first 2 minutes, later). This comes from the captured request log, never from estimates, folder sizes, or guesses about what a total "probably" contains. Before recommending lazy-loading, splitting or deferring something, check the request log for whether it is already loaded on demand: if a file type (locale files, voice lines, videos, later-level models) shows up only when it is used, or only for the active language, it is already lazy and must not be flagged. Break the session download down by asset type (models, audio/music, voice, video, scripts, locales, images) from the log, and attribute weight only to types that actually appear in it. A load finding without request-log evidence must not dock a score; list it as Unverified instead.
   - **Check for standard controls before flagging their absence.** Before claiming a missing zoom, camera, skip or input option, try the platform's standard gestures and keys (scroll wheel and pinch to zoom, Esc/P to pause, drag versus tap). Report an absent control only after trying these.
4. **Stage evidence for the report:** Save or copy every screenshot you cite into an `evidence/` folder alongside the critique report (in Antigravity, `<artifactDir>/evidence/`) so every embedded image and clickable screenshot link resolves cleanly.

## 4. Evaluation Rubric — Adversarial Commercial-Buyer Frame

Evaluate as a **skeptical paying player and rival studio critic** who just paid full price for this game on Steam or the App Store. Before scoring, anchor your 10-point ruler with **three named reference tiers** in this exact genre (do **not** use Metacritic scores, which compress into 70–85):
- **~9.0 Benchmark (Genre Leader / Overwhelmingly Positive):** Name 2–3 commercial leaders players happily pay full price for (e.g., *Thronefall*, *Factorio*, *Bad North*, *Brawl Stars*).
- **~7.0 Benchmark (Solid Shipped Indie / Mostly–Very Positive):** Name 1–2 real, feature-complete shipped indies with full menus, shipped art, and playable viewports, but visible polish or pacing flaws.
- **~4.5 Benchmark (Game-Jam / Early Prototype / Mixed):** A functional playable build with placeholder/procedural art, missing screens (no title or results screen), or broken secondary viewports.

On every dimension, ask: *if I paid full price for this right next to the 9.0 leaders, would I keep playing or hit Refund in fifteen minutes?*

Score each dimension out of 10 to **one decimal place** (e.g., `4.3 / 10`, `8.4 / 10` — never whole-integer scores) using **commercial parity**, never school grades (where 70% is a polite C). Start every dimension at **`5.0`** (working prototype baseline) — **never treat `5.0` as a floor**. Every point above `5.0` must be **earned** with visible, shipped commercial-grade evidence; deduct below `5.0` whenever core foundations are missing or broken:
- **`1.0`:** Completely missing or non-functional (absent feature, crash, or totally unusable).
- **`2.0–3.9`:** Stubbed or severely broken (barebones tech proof, major blockers, unplayable core flows).
- **`4.0–4.9`:** Rough prototype with missing foundations (placeholder/fallback art, missing title/settings/results screens, broken secondary viewports, thin feedback).
- **`5.0`:** Working prototype baseline — something real is there in prototype fashion and playable on the main path, but clearly unfinished.
- **`5.1–5.9`:** Strong prototype showing clear craft in parts, still missing shipped assets, shell screens, or multi-viewport readiness.
- **`6.0–6.9`:** Feature-complete early indie with real shipped art and full basic shell, but rough edges or clear launch risks.
- **`7.0–7.9`:** Solid commercial indie with real craft, held back from top-tier leaders by specific, fixable gaps.
- **`8.0–8.9`:** Top-tier commercial quality genuinely competitive with named genre leaders; ready to charge money with pride.
- **`9.0–9.9`:** Award-caliber standout rivaling the best games in its genre.
- **`10.0`:** Absolute AAA, top-of-the-genre, award-winning, genre-defining benchmark.
- **Anchor self-check:** Before finalizing scores, compare each dimension directly against your own `~4.5` prototype anchor and the `1–10` ladder above. If a dimension still exhibits defining prototype defects (fallback/missing assets, missing front-end or end screens, broken secondary viewports, or severe friction), it must score below `5.0` — do not float it into the `5s` or `6s` just because the build boots cleanly.
- **Anti-nitpick, platform-scope & owner-verified rules:** Never invent findings just to fill a template — if a dimension genuinely matches commercial leaders with no observed defects, write `None observed` in the gap column and award `8.5+`. Never dock scores for viewports outside the game's declared platform scope (e.g., mobile phone layout on a desktop-only game). Any human-only check signed off in `OWNER_VERIFIED.md` or the prompt counts as verified and must never dock a score. If no true launch blockers exist, write `None — launch-ready` under Tier 0.

### Pull before polish

A beautiful, well-built game can still be dull. Settle whether it is worth playing, and whether it is all there, before scoring how well it is made. Both answers are yours to reach. Never wait for a person to supply them.

**Step 1: describe the ordinary minute.** Pick a typical stretch after the rules are understood, not the best moment. In plain verbs with no theme words, say what the player does, decides and waits for. If it reduces to going to a prompt and pressing it, say so and score it that way. Premise, writing, art, lists of modes and a smooth tutorial are not gameplay evidence.

**Step 2: compare with real games.** Use the owner benchmarks if the file exists, otherwise the named commercial tiers. For **core gameplay, retention, completeness and UI**, state whether this game is better than, level with or worse than each benchmark, and name the moment in this playthrough that shows it. Compare how strongly each game does its job, not its genre. A dimension may reach a benchmark's score only when the evidence is level with it, and pass it only when the evidence is better. A mode, unlock or later level you saw listed but did not play is a promise: it cannot win a comparison. Later content you reached by any route in Step 3 counts as seen. **When the evidence is level with a benchmark, give that benchmark's score.** Do not shave it for caution, or because you wish you had played longer. When it is worse, say what is missing and score the size of that gap.

**Step 3: run the beginning-to-end check.** Every full review answers one question: can a player start this game and play it through to an ending, even if the game is unfinished? For an endless or repeatable game, the equivalent is one full cycle: start, play, result, reward or progress, and a next round that carries it over. That progress must survive closing and reopening the game. A test room you can replay, with nothing saved, is a No.
**Settle this yourself. Never ask the owner, and never leave it for them to confirm.**
1. Play it. Aim a whole run at reaching the end, on the easiest setting, before spending time on side modes. A loss counts as a result screen, not as the ending.
2. If you did not reach the end, for any reason (length, difficulty, clumsy automated input), finish and lock your scores, then keep going until you have an answer:
   - Read the production source to list every stage from first launch to the ending, and what moves the player from each one to the next.
   - Watch as much of that path as you can in the running build. The project's own end-to-end test, a later save, a debug jump or faster time are all allowed here. Use them on a local copy, never on live data.
   - For any link you could not watch, name the code that carries it and confirm it is reachable, switched on and has its content.
   - This is the one exception to the source limits in Section 1. It may change only Completeness, the Range answer and the ceilings.
3. Answer from what you found:
   - **Yes:** every link from start to ending was watched or traced, and the ending itself appears. Your own failure to win is not a No.
   - **No:** a link is missing, broken, switched off or empty. Name the exact point where it stops.
   - **Not confirmed:** only when the build will not run and its source is unavailable, or you have a live URL with no source and could not finish. Say which.
4. Report the answer, whether the end was `played` or `traced`, and the chain of stages in one line. Check the build in front of you every time: an earlier record that says otherwise may be out of date, so your finding on this build wins.

**No, or Not confirmed, caps the overall at 6.0 however good everything else is.**

**Step 4: run the pull test.** Answer four questions from moments in play, rating each `strong`, `partial` or `absent` and naming the moment. Praise, premise, art and feature lists are not answers.

| Question | Strong | Absent |
|---|---|---|
| **Choice:** does the ordinary minute ask for a real decision? | The right move keeps changing, and you saw a worse choice lead to a worse result | One obvious action, repeated: walk to the prompt, hold, wait. Or the lazy round below did about as well as careful play |
| **Depth:** does later play ask for something the opening did not? | New rules, threats or tools change how you play | The same minute with bigger numbers or new scenery |
| **Return:** after a result, is there a specific reason to go again? | You know what you would do differently or chase next, and the game carries progress toward it | The result screen ends the interest |
| **Range:** is there enough different play to fill hours? | Several stages, builds or modes that play differently, working now | One scenario, or extra modes that are the same task renamed |

**Play one lazy round to test Choice.** Options on screen are not decisions unless they change what happens. After a careful round, play a comparable one past the tutorial by the dumbest rule that fits: go to the nearest prompt and press it, take the first option, ignore side threats. Compare the results. If lazy play earns the same top rating or the same progress, Choice is `absent`, however busy the screen looked. If it is punished only a little, Choice is `partial`. Two different approaches that both earned the top result count as the same warning. In a puzzle game, try the first idea without thinking: if it usually works, there was no puzzle. Report both results side by side.

The answers set a ceiling for Core Gameplay, Replayability and the overall score:

| Pull level | What you found | Ceiling |
|---|---|---:|
| **Chore** | Choice is absent | 5.0 |
| **Prototype** | Choice is there, but another answer is absent, or two or more are partial | 6.5 |
| **Strong, unfinished** | Nothing absent and at most one partial, but major parts are still rough or unfinished | 7.9 |
| **Finished** | Nothing absent, at most one partial, and the game is complete and consistent throughout | none |

- **Say which build you judged.** If the project holds an older complete version and a newer rebuild, review the one in active development unless told otherwise. Never let the older one's ending answer for the newer.
- **The beginning-to-end cap of 6.0 applies as well.** The lower ceiling wins.
- **A ceiling is not a target.** Score from the evidence first, then apply it. Show both numbers when they differ, for example `6.5 / 10 (7.4 before the ceiling)`, and say what would lift it.
- **Be as ready to say yes as no.** A strong answer needs one clear moment, not certainty. Separate what the game lacks from what you had no time to see: check the second in the build before marking it down.

**Step 5: work out the overall.** Average Core Gameplay, Replayability and Completeness (after ceilings) and count it 60%. Average the other seven dimensions and count it 40%. Apply the lowest ceiling to the result, round once to one decimal, and show the sum.

### Dimensions

1. **Originality & Design Identity** — Hook clarity, mechanical distinctiveness, and differentiation from genre peers.
2. **Core Gameplay, Balance & Pacing** — Feel of the core loop, cognitive load, difficulty curve, and first-90-seconds impression.
3. **Visual Polish — Game World** — Cohesion, readability, materials/art direction, animation, and specific visual blemishes seen in captures.
4. **Visual Polish — UI, HUD & Typography** — Menu-vs-gameplay consistency, layout collisions across viewports, text legibility, and cheap tells.
5. **Special FX, Tactile Feel & Audio** — Feedback on key verbs, visual payoff, and audio presence (mark human-ear mix quality as unverified unless signed off in `OWNER_VERIFIED.md` or the prompt).
6. **Replayability & Retention** — Session arc, progression cadence, variety, and "one more run" pull.
7. **Ease of Use & Onboarding** — How cleanly a cold player grasps the controls and rules without stalling.
8. **Loading & Platform Readiness** — Measured cold-load weight, request count, asset bottlenecks, and target-device fit.
9. **Market Value, Pricing & Platform Placement** — Realistic price band, best launch channels, competitive positioning, and funnel fit.
10. **Completeness** — Whether the game runs from first launch through its full arc to an ending, or through a full repeatable cycle with progress that carries over. Judge missing stages, dead ends, unfinished modes and placeholder content. Use the beginning-to-end check, and state what you reached and what you did not.

## 5. Editorial standard for every review mode

Write for someone deciding whether to buy the game and the team deciding what to improve. Give the reader a coherent account of playing it. Apply this standard to the first draft, including work delegated to Astra or another reviewer. Pass these instructions to each critic. In a swarm, synthesize one voice across the report.

- **Open with a buying decision.** After the build header, give a short, candid verdict grounded in a memorable moment of play. Explain what earned another session or made you want to quit, and which change would most affect that judgment. In a focused review, limit the verdict to the experience tested.
- **Tell the reader what happened and why it mattered.** Open each scored dimension with a substantive assessment. Follow a decision, expectation or obstacle through its consequence. Explain how it affected play, what earned the score and where a genre leader sets a higher bar. Connect related observations in natural paragraphs. Use short bold leads for distinct findings and tables for comparisons. Avoid a repeated series of tiny labels, isolated sentences or a play-by-play inventory of captures.
- **Keep proof close without interrupting the argument.** Make the player, game or mechanic the subject of the sentence. Keep decisive numbers in the prose. Put exact screenshot filenames in a compact *Evidence* line immediately after the relevant passage or action, separate from the image markup so references survive archiving. **Make every screenshot reference clickable** wherever a capture is cited (in *Evidence* lines, defect notes, or action items) — never leave bare filenames in backticks or shorthand numbers like `(10, 42)`: in Antigravity artifacts, link to the staged file with `[filename.png](file:///absolute/path/to/evidence/filename.png)` (using forward slashes on Windows and `%20` for any spaces); in standalone local reports (Claude Code / Codex), link with `[filename.png](evidence/filename.png)`. Verify every linked file exists in `evidence/`. Group related screenshots after the explanation with descriptive captions that tell readers what to look for. Keep multiple relevant views and before/after sequences when available. Never split a finding from its consequence with a wall of screenshots.
- **Preserve depth.** In full reviews, explore secondary modes, later challenges, menus, progression and results before scoring. State what you could not reach. Measure first paint, time to a usable action, frame pacing and network weight where possible. Explain the felt effect in plain language and keep detailed samples, conditions, request records and asset tables in a technical appendix. Label proxies, distinguish hardware from software rendering and separate observation from inference. Never cut evidence, coverage or uncertainty for brevity.
- **Make recommendations actionable.** Explain the player problem, propose a specific change and say how to verify it in the affected situation. Link each item to its captures or measurements. Keep the reasoning readable without opening those files.

### Example of the intended voice

Illustrative only. Use the current playthrough's evidence and never consult prior reviews for style.

> Building the gate cost ten of my 21 gold. Staffing its tower took another ten and a recruit, leaving me with one coin. Suddenly I wanted to head straight back out to fight, even though that meant leaving my new defenses to hold the road alone. The opening teaches the risk of expanding by making the next trip tempting.
>
> *Evidence · [loot.png](file:///.../evidence/loot.png) · [gate.png](file:///.../evidence/gate.png) · [tower.png](file:///.../evidence/tower.png)*

### Final editorial check

Read the text-only draft with the images and evidence lines hidden. Can a reader follow the key moments, understand each score and explain the proposed fixes? Rewrite passages that depend on filenames, repeat the scorecard or read like test notes. Then verify every reference against the staged captures and request logs. Confirm the archive retains the same findings, numbers, qualifications, evidence references and actions as the illustrated report. Editing must never change a score or invent player experience.

## 6. Report / Artifact Format

Write the full report as a markdown document (`<game-slug>_critique.md`) — in Antigravity, save it as a user-facing sidebar artifact in the conversation's artifact directory; in Claude Code or Codex, save it (and its `evidence/` screenshots) in a clean non-tracked report folder (or wherever the user specifies) so the repo stays clean — with the following structure:

1. **Title & Build Header:** Build commit/branch, sync status against the remote (e.g., `up to date with origin/main`, or why it could not be synced), **Platform Scope** (`Desktop-only`, `Mobile-only`, or `Desktop + Mobile`), **Review Mode** (`Single Agent`, `Focused Deep Dive (<area>)`, or `Specialist Swarm`), **Skill Version** (always print `Skill: blind-game-critique v2.14` matching this file's `metadata.version` field so test runs are traceable), automated check summary, and live browser console error count.
2. **Executive Verdict and Scorecard:** Follow the opening verdict with the named benchmarks and a 5-column 10-point scorecard table across all criteria plus an overall readiness bottom row:
   - Exact columns: `| Dimension | Score | Verdict | Biggest Strength | Biggest Gap to AAA |`
   - Always format `Score` to **one decimal place** (e.g., `7.4 / 10`, `8.2 / 10` — never whole numbers) for every dimension and the overall row.
   - Keep `Verdict` short and punchy (2–5 words, e.g., `Flagship differentiator`, `Strong, close`, `Biggest launch risk`).
   - Make `Biggest Strength` specific and concrete (what genuinely hits commercial quality today).
   - Make `Biggest Gap to AAA` pinpoint the single highest-leverage blocker holding that dimension back from an AAA score.
   - Directly above the table, print `Beginning to end: <Yes, No or Not confirmed> · <played or traced> · <the chain of stages, or where it stops>` and `Pull: <level> · <Choice, Depth, Return and Range ratings> · <what would lift it>`, then the benchmark comparison from Section 4 as a small table.
   - Include a bold final row for `Overall AAA Readiness` (calculated as Section 4, Step 5) summarizing the composite score, overall verdict, top standout strength, and top priority gaps.
3. **Verification Boundary (`> [!IMPORTANT]`):** Explicitly separate (a) **Observed Live** (viewports, cold-load capture, test runs), (b) **Owner-Verified** (any human-only checks signed off in `OWNER_VERIFIED.md` or the user's prompt, with date/commit — do not flag these as unverified gaps or launch blockers unless a concrete defect is observed live or the user asks for a re-check), and (c) **Unverified** (remaining human-only checks not yet signed off, such as audio mix by human ear, physical touch/controller feel, real mobile device memory, or outside human playtesting).
4. **Locked Owner Decisions (if any):** Record non-negotiable choices specified in the user's request or in `OWNER_VERIFIED.md`, and do not recommend reversing them.
5. **Deep-Dive Sections:** Give each reviewed dimension a heading with its score to one decimal place. Follow the opening assessment with **What hits commercial quality** and **What holds it back from 9.0+**. Embed key captures inline (`![Caption](/absolute/path/to/evidence/file.png)`) and make every cited capture filename a clickable link to its staged file in `evidence/` (`[file.png](file:///absolute/path/to/evidence/file.png)` in Antigravity, `[file.png](evidence/file.png)` in local reports — never unlinked backticks or numeric shorthand) using the editorial standard above. Honor the focused-pass and no-defect rules.
6. **Prioritized Action Plan:** Use **one continuous sequential numbering across all tiers** (`1, 2, 3, …` — never restart at `1` on a new tier) so every item has a unique number (e.g., "item 9" instead of "Tier 2, item 3"):
   - **Tier 0 — Must-Fix Before Launch** (blocking visual defects, onboarding collisions, critical load/funnel issues; write `None — launch-ready` if no true blockers exist)
   - **Tier 1 — High-Impact Polish** (raises perceived quality a full grade)
   - **Tier 2 — Post-Launch / V1.1 Multipliers** (retention hooks, expansion levers, marketing kits)
7. **Technical Appendix:** Include the measurement details and limitations from Section 5.
   - **Cold-Load Asset Table:** Measured top assets from the request log, with transfer size, when each was fetched, whether it is already loaded on demand, and concrete optimization targets only for assets that are not.

After writing the artifact, also save a **text-only** archive copy (all embedded screenshot image markup stripped, and all clickable screenshot links `[filename.png](...)` unwrapped to plain `filename.png` so no local `file:///` or broken relative paths enter git, while keeping the full text, scorecard, asset table, evidence references, and action plan) to `critiques/YYYY-MM-DD_<model-slug>_<short-hash>.md` in the target repository root so the repo keeps a lightweight, searchable history of critiques without bloating git with images. **Always commit and push that archive file to the target repository's default branch** — if you ran inside a clean temporary worktree (or if the main checkout is dirty, diverged, or on another branch), write the archive file inside a clean detached worktree off `origin/<default-branch>`, stage **only** that single `critiques/...md` file (never touch or commit unrelated working-tree changes), commit (`docs(critiques): archive blind critique (<short-hash>)`), push `HEAD:<default-branch>`, and remove the temporary worktree cleanly. If pushing is blocked (offline, no remote, or branch protection), keep the file in `critiques/` and tell the user it could not be pushed. Never read `critiques/` before conducting a review.

After saving both, point the user directly to the visual artifact in chat without re-summarizing the full report.
