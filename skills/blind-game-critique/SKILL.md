---
name: blind-game-critique
metadata:
  version: "5.0"
description: >-
  Conduct a blind, player-experience-only critique of a game on its latest live
  production build and deliver a visual sidebar artifact with embedded headless
  screenshots, independent judgments of fun, craft and completeness, measured load metrics, commercial benchmarks, and a tiered action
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

## 2. Review Mode Selection (Single Agent, Focused Deep Dive, or Specialist Swarm)

Before syncing or building, determine the **Review Mode**:

- If the user already named a mode in their prompt (e.g., "single agent", "quick pass", "focus only on onboarding", "swarm", "specialist team"), use that mode directly without asking.
- If running unattended, scheduled, or non-interactively, default directly to **Single Agent** without blocking.
- Otherwise, in an interactive chat where no mode was specified, ask briefly which mode the user wants before starting:
  1. **Single Agent (Default)** — One critic walks the full game and produces the evidence-gated 10-dimension scorecard and action plan (fastest for routine checks).
  2. **Focused Deep Dive** — One critic drills step-by-step into 1–2 user-chosen areas (e.g., onboarding, HUD/responsive restraint, core pacing, or audio/feel) to catch sequential transition bugs that broad passes miss. Score only the inspected dimension(s) and mark uninspected dimensions `Out of scope (focused pass)`.
  3. **Specialist Swarm (four specialists and a judge)** — One blind play lead captures a shared production build and raw play record under Section 3. Use fresh contexts with no inherited conversation, one game and edition per context. The play lead may return as judge after the four independent passes. Where slots are limited, run specialists in waves. Never substitute a role-played panel. Identify missing passes.
     - **Skeptic** — Find the strongest reason to quit, the easiest strategy that bypasses the intended experience and contrary evidence. Challenge first-run clarity and the transition from learning to independent play.
     - **Gameplay critic** — Reconstruct decisions, costs, alternatives, timing, recovery and changes across attempts. Test whether a familiar strategy stops working and whether new demands reward mastery.
     - **Commercial critic** — Examine distinctiveness, session value, progression, secondary modes and replay. Name a close shipped peer and compare the same player activity. Separate breadth advertised from depth reached.
     - **Presentation critic** — Examine world, HUD, usability across viewports, feedback, audio and measured performance during actual play. Identify where presentation changes a player's choices.
     - **Judge** — Share raw inputs, outcomes, captures and telemetry only. Specialists work independently, each recording run IDs, strongest support, strongest objection, missing evidence, recommended design verdict and highest defensible bands in their remit. Never share another specialist's opinion until all four are locked. Assign final scores only after testing objections against evidence. Preserve material dissent and explain rejected claims. Do not average votes or assume that the harshest critic is right. Request missing play through the same lead. Use one unified report and archive.

**Comparative reviews.** Freeze the rubric before play. Use neutral briefs with identical evidence demands. Withhold expected rankings, project maturity, development effort, previous scores, owner reactions, other games in the batch and their reports. Keep repository identities and build hashes for verification. Never suggest a result through examples. Lock each report before opening the comparison. Compare common supported dimensions and publish abstentions and contrary results. No quotas, rankings by default for missing evidence, or retroactive adjustments to match expectations.

## 3. Preparation & Live Capture (Headless Only)

For native games use an isolated offscreen production build and supported player inputs. Apply the same evidence requirements. Mark browser metrics inapplicable, record native startup, frame pacing and build size where measurable. Never substitute a website, video or demo for the requested game. If interactive capture is blocked, preserve verified observations and withhold affected scores.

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

## 4. Is it fun? Is it well made? Is it finished?

For focused passes run only the relevant checks and never issue an overall score. For every mode, score only what the review team directly exercised on this build. The following rules override scorecard formatting and commercial prompts. Keep demo, full game, platform and mode coverage distinct. A full build cannot establish a demo's quality. Start at the requested player entry point.

### Play before judging

Keep the critic blind. Form an independent judgment from play. Never request, consult or incorporate player ratings, owner preferences about enjoyment, prior reviews or audience sentiment when scoring. Keep technical owner sign-offs separate.

- **First encounter.** Before optimizing, record your stopping-point judgment as specified under Fun scoring below. Follow the obvious prompts from a fresh start. Record the first moment player judgment, expression, discovery or execution changes something the player cares about. Count compulsory steps and measure the wait to that moment. If the experience ends first, say so. Distinguish a well-explained instruction from an interesting action.
- **Probe the simplest route.** After the cold start try a low-effort strategy, skipping the signature mechanic if possible. Measure what changes in agency, feel, expression, success and progression. An accessible win or an optional shortcut matters in proportion to how likely it is to displace enjoyable ordinary play.
- **Compare approaches.** Play deliberately toward the same goal at normal speed. Try a mistake, recovery and a changed situation. Record differences in starting state, decisions, consequences and the next demand. Losses count. Two failures can show rich adaptation or frustrating repetition. A win is necessary only to substantiate claims about winning or what follows. For expressive or narrative work compare intentions or passages.
- **Go beyond the introduction.** Reach an independent challenge, see what progression changes and play the next challenge where offered. For a finite demo, play to its actual end. For open-ended games use a goal and its observable payoff. For linear, narrative, creative or low-pressure play compare routes, interpretations, expression, mastery or discovery across meaningful passages. A single button can support deep timing. Difficulty, branching and punishment are optional.
- **Keep a play record.** For each attempt log a run ID, build or URL, mode, viewport and input, starting state, actions, observed outcome, furthest point and linked evidence. Disclose scripted inputs, retries, skips and acceleration. Use normal speed for feel and pacing. Never infer human enjoyment, voluntary return, attention or willingness to pay from automation.

### Diagnose the core loop before scoring polish

For full reviews and gameplay-focused passes, lead the report with a short table comparing **cold play**, **simple approach** and **deliberate play**. Include run IDs, required inputs, what the player had to figure out, outcome and what changed next. One run can fill two roles if it supplies multiple kinds of evidence. Keep optional challenges and later modes separate from the ordinary first experience.

1. **What occupies the player?** Trace the ordinary route from entry to payoff. Estimate time spent obeying prompts, waiting, and actively judging, discovering, creating or executing. Cite representative stretches and label estimates. Name the longest stretch where the game proceeds without meaningful involvement. Do not count time spent by the critic taking notes.
2. **What would be lost?** Remove the most praised interaction from an attempt where it mattered. Identify what becomes materially different beyond an animation, line, payout or star. If points, artistry, story or sensory experience are the goal, explain the skill, expression, interpretation or discovery involved in earning that payoff. A higher total alone proves only that scoring works.
3. **Why continue?** At the first natural stopping point, identify a specific unresolved player goal visible *before* retrying. Test the next attempt or passage. Did it demand a changed plan, finer control, a new interpretation or a discovery? If replay happened solely to finish the review, say so. Do not credit the player with the critic's curiosity about untested features.
4. **State the design verdict.** Choose Rethink the core loop, Rework the opening, Refine or Insufficient evidence. Identify where the main problem lives, the strongest contrary evidence and what would overturn the judgment. A short, easy, linear or expressive game can sustain meaningful play. This is a design recommendation with no numeric cap.

When redesign is indicated, lead Tier 0 with the failing interaction, one small playable experiment changing what the player does, and a test that could disprove the proposed fix. Preserve what worked. New instructions, additional rewards or presentation polish alone cannot resolve missing agency.

### Decide what earned a score

Before writing the verdict, map **every numeric score** to run IDs and a specific observation in its section. Screenshots substantiate visible details only. Menus, promises, asset counts, tests, sign-offs and other builds cannot substitute for playing a feature. A failed attempt can prove a blocker, never the quality of what lies beyond it. In a swarm use the coordinator's recorded play and identify who played.

Use `Unscored — <missing evidence>` for insufficient coverage, `Out of scope (focused pass)` for excluded areas and `N/A — <reason>` only for genuinely inapplicable dimensions. Keep useful partial findings. Never assign a default, zero, estimate or score range to unknowns. Name the exact next test. Scope observations to the devices, modes and stages exercised. Withhold a composite dimension when a material part is untested.

- **Fun & Meaningful Gameplay** is the critic's own assessment of the appeal of playing. Give a direct answer to “Is this worth playing, and why?” Ground it in the run record. State who the interaction suits and the strongest reason to quit. Never claim to measure human feelings or predict audience behavior.
- **Commit to a first impression before optimizing.** At the first natural stopping point, record whether the game has earned another turn, what specifically invites it and what already feels exhausted. For a self-contained experience judge whether the ending repays the time invested. Preserve this note in the report. After the required replay, explain what changed that judgment. Distinguish a hook the game offered from a challenge the reviewer invented to complete the test.
- **Challenge the praise.** Pick an ordinary stretch away from the best moment. Describe what makes doing the work itself satisfying, tense, funny, expressive or surprising once the instructions are understood. Compare it to the strongest stretch and the simplest tested approach. Explain whether the strongest reason to play is central, optional or rare. If the argument reduces to successful inputs, responsive feedback, different rewards or the existence of a harder route, it has established functionality alone. When ordinary play is observed to be rote, say so and score the weakness. Reserve unscored for missing evidence.
- **Fun scoring.** Give separate evidence-based findings for immediate enjoyment, sustained decision or execution depth, and longevity or payoff at the intended length. Score the experience holistically on the commercial ladder, with greatest weight on representative play after learning. Explain how frequent and meaningful each pleasure or frustration is. An easy opening affects onboarding and balance first. Charge it to Fun only for demonstrated effects on enjoyment. No automatic penalty for optional depth, a bypass, defeat or a design verdict. Require active representative play, comparison of approaches and a repeated or changed demand for a numeric Fun score. Missing endings limit scope. A tutorial alone cannot establish the loop. Never reward predicted future depth.
- **Balance & Pacing** requires active play under representative demands and contrasting outcomes or challenge states. **Replayability & Retention** requires returning to play and observing what changes or repeats. Score demonstrated replay design only. Actual retention needs player data.
- **Originality** requires using the distinguishing mechanic. **Onboarding** requires the actual first-run path through handoff or a demonstrated failure. Judge visual and interface dimensions in their live states, including play under load. **Effects, feel and audio** require triggering the actions and assessing their feedback, including listening if sound is material. An audio request proves delivery only. **Loading** requires measured runs. Never infer physical device feel from emulation.
- **Market value** requires demonstrated core play, progression where present, and direct use of any selling points relied upon. Keep price comparisons conditional. Withhold pricing and purchase recommendations when coverage is incomplete.
### Three independent judgments

Record the intended product and its player-visible promise first. Lock these answers independently before combining them. Use the same ten dimensions and section 5 editorial standard in every full review. Every specialist submits an independent maturity assessment with counterevidence before seeing peers.

1. **Is it fun?** Use dimension 1. Lead with the ordinary action worth repeating, what changed when mastered, and the best reason to stop.
2. **Is it well made?** Evaluate execution, consistency and friction using dimensions 2 through 9. Report Craft as their arithmetic mean only if every applicable dimension has evidence. Otherwise answer qualitatively for the tested portion and list gaps. Keep market value separate. Do not count the same weakness repeatedly without distinct consequences.
3. **Is it finished?** Audit the sold or implied scope independently of quality. For each row show Pass, Gap, Unknown or N/A with reason, run and direct evidence, materiality, and a falsifying test. A sparse but complete short game may pass. A beautiful fragment may fail. Never use age, version numbers, project status, labels, effort, price, playtime alone, genre feature counts or an easy win as proof.

| Completion check | Test via player actions |
|---|---|
| Core interactions | Use the central tools independently, observe response, error and recovery. Identify actual stubs or broken promises. |
| Content and variety | Sample distinct early and later situations, alternate routes or modes. Check whether advertised variety changes play or leads to placeholders. |
| Progression and rewards | Earn and use a reward or unlock, test carryover and the next demand where applicable. |
| Production coverage | Compare menus, ordinary play, later states and results for unfinished assets, missing feedback or placeholder flows. Judge intentional minimalism on its own terms. |
| Experience arc | Follow start through a representative full cycle and its aftermath. Seek closure and restart. Verify the end of a promised finite campaign for a full campaign pass. For ongoing games verify repeat cycles, evolving goals and return. |
| Shipping essentials | Exercise entry, controls, pause/settings, failure, retry, persistence after reopening where expected, supported platforms and advertised critical modes. Record reproducible blockers and separate test limitations. |

Report **Finished / Unfinished / Undetermined** for this edition. Finished requires affirmative evidence across all material promises, a coherent end-to-end experience and no material gaps. Unfinished requires a demonstrated material omission or reproducible release blocker, even if other checks are unknown. Undetermined means material coverage is missing without decisive contrary evidence. A lost run, unvisited ending, unavailable partner or tool limitation is unknown. Minor defects alone do not fail completeness. For a demo or slice assess its own arc and separately state what it proves of the full product. Never convert slice completion to a full-game pass.

Give the closest supported maturity stage, confidence, strongest contrary case and exact evidence that would change it. Prototype demonstrates a mechanic. Vertical slice delivers a representative segment with bounded breadth. Alpha has a connected loop with observable major systems or content missing. Beta has an end-to-end arc with substantial unresolved production or stability gaps. Release candidate presents a coherent shippable arc with remaining verification or minor issues. Commercially complete requires Finished. Use Unknown if stages cannot be distinguished. These are player-facing assessments, never inferred internal milestones. Do not infer a stage solely from the portion reached.

**Overall AAA Readiness** is a gated commercial verdict. Unfinished means Blocked, with no numeric overall or launch endorsement. Undetermined means Unscored. Only for Finished, full coverage of applicable modes and platforms, and all applicable dimensions supported, report 0.50 × Fun + 0.40 × Craft + 0.10 × Market Value. If market value genuinely does not apply, renormalize remaining weights. Use unrounded means, show arithmetic and round once to one decimal. Fun below the commercial standard cannot be rescued for a recommendation by polish. Show useful supported dimensions even when the overall is unavailable. Keep readiness distinct from how rewarding the game is.

### Defend high scores

Write the ordinary play diagnosis before looking for a number. For each score at 8.0 or above, include a compact challenge in that section. Name the specific player problem a genre leader solves, show comparable performance under pressure or on repeat here, give the strongest observed objection and explain why the next lower band understates the evidence. For 9.0 or above identify a repeatable advantage over the named leader and where it breaks down. If the case fails, use the highest demonstrated band. If underlying coverage is missing, withhold the score. Apply this to individual dimensions even when the composite is unavailable.

For Fun, distinguish discovering the rule from playing after understanding it. Reuse the obvious strategy in a different situation and record what had to change. An 8 requires sustained involvement after novelty fades, a concrete adaptation with a meaningful consequence, and a convincing answer to the strongest tested objection. Show both runs. For a finite experience test a different passage or a changed approach that exposes comparable depth. For expressive games test the range and consequences of intentional expression. More content, sharper feedback, bigger rewards, faster repetition and technical polish alone earn no extra Fun points. Evaluate each game on its playable merits regardless of age or production budget.

### Commercial benchmarks

Before scoring, anchor your 10-point ruler with **three named reference tiers** in this exact genre (do **not** use Metacritic scores, which compress into 70–85):
- **~9.0 Benchmark (Genre Leader / Overwhelmingly Positive):** Name 2–3 commercial leaders players happily pay full price for (e.g., *Thronefall*, *Factorio*, *Bad North*, *Brawl Stars*).
- **~7.0 Benchmark (Solid Shipped Indie / Mostly–Very Positive):** Name 1–2 real, feature-complete shipped indies with full menus, shipped art, and playable viewports, but visible polish or pacing flaws.
- **~4.5 Benchmark (Game-Jam / Early Prototype / Mixed):** A functional playable build with placeholder/procedural art, missing screens (no title or results screen), or broken secondary viewports.

Compare what players actually do and why it stays interesting against those benchmarks. Use the commercial ladder only for eligible scores. A working prototype is a reference point, never a default. Apply each anchor to the dimension being judged.

- **`1.0`:** Completely missing or non-functional (absent feature, crash, or totally unusable).
- **`2.0–3.9`:** Stubbed or severely broken (barebones tech proof, major blockers, unplayable core flows).
- **`4.0–4.9`:** Rough prototype with missing foundations (placeholder/fallback art, missing title/settings/results screens, broken secondary viewports, thin feedback).
- **`5.0`:** Working prototype baseline — something real is there in prototype fashion and playable on the main path, but clearly unfinished.
- **`5.1–5.9`:** Strong prototype showing clear craft in parts, still missing shipped assets, shell screens, or multi-viewport readiness.
- **`6.0–6.9`:** Feature-complete early indie with real shipped art and full basic shell, but rough edges or clear launch risks.
- **`7.0–7.9`:** Solid commercial indie with real craft, held back from top-tier leaders by specific, fixable gaps.
- **`8.0–8.9`:** Top-tier commercial quality genuinely competitive with named genre leaders; supported by repeatable evidence.
- **`9.0–9.9`:** Award-caliber standout rivaling the best games in its genre.
- **`10.0`:** Absolute AAA, top-of-the-genre, award-winning, genre-defining benchmark.
- **Anchor self-check:** Before finalizing scores, compare each dimension directly against your own `~4.5` prototype anchor and the `1–10` ladder above. If a dimension still exhibits defining prototype defects (fallback/missing assets, missing front-end or end screens, broken secondary viewports, or severe friction), it must score below `5.0` — do not float it into the `5s` or `6s` just because the build boots cleanly.
- **Evidence discipline.** Write `None observed` when appropriate. Absence of defects earns no automatic points. Respect platform exclusions and owner sign-offs without awarding or deducting points for untested areas.

1. **Fun & Meaningful Gameplay** — Lead with the independent design verdict, first impression and ordinary route. Explain how the replay affected the judgment.
2. **Balance & Pacing** — Pressure, downtime, challenge curve, fairness, recovery and rhythm.
3. **Originality & Design Identity** — Hook clarity, mechanical distinctiveness and differentiation from peers.
4. **Visual Polish — Game World** — Cohesion, readability, materials, animation and art direction.
5. **Visual Polish — UI, HUD & Typography** — Menu-vs-gameplay consistency, layout collisions across viewports, text legibility, and cheap tells.
6. **Special FX, Tactile Feel & Audio** — Feedback on key verbs, visual payoff, and audible feedback. Identify what was heard directly and separate owner sign-off.
7. **Replayability & Retention** — Session arc, progression cadence, variety, and "one more run" pull.
8. **Ease of Use & Onboarding** — How cleanly a cold player grasps the controls and rules without stalling.
9. **Loading & Platform Readiness** — Measured cold-load weight, request count, asset bottlenecks, and target-device fit.
10. **Market Value, Pricing & Platform Placement** — Judge the demonstrated value of the tested experience. Offer pricing or launch advice only when Section 4 permits it.

## 5. Editorial standard for every review mode

Write for someone deciding whether to buy the game and the team deciding what to improve. Give the reader a coherent account of playing it. Apply this standard to the first draft, including work delegated to Astra or another reviewer. Pass these instructions to each critic. In a swarm, synthesize one voice across the report.

- **Open full reviews with the design verdict and route comparison.** Explain what the observed first run asks of the player, where it loses momentum and whether the core loop warrants redesign. Avoid population claims from individual runs. For focused reviews lead with the tested experience. State coverage limits up front. Give a buying judgment only when eligible. Never invent first-person enthusiasm or purchase intent.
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

Read the text-only draft with the images and evidence lines hidden. Can a reader follow the key moments, understand each score and explain the proposed fixes? Rewrite passages that depend on filenames, repeat the scorecard or read like test notes. Check that the simplest observed approach appears alongside the best moment. If removing the highlight leaves the stated score unjustified, reassess the ordinary route. Reject any number lacking the required play evidence, recalculate eligibility and remove unsupported recommendations. Then verify every reference against the staged captures and request logs. Confirm the archive retains the same findings, numbers, qualifications, evidence references and actions as the illustrated report. Preserve verified scores and never invent player experience.

## 6. Report / Artifact Format

Write the full report as a markdown document (`<game-slug>_critique.md`) — in Antigravity, save it as a user-facing sidebar artifact in the conversation's artifact directory; in Claude Code or Codex, save it (and its `evidence/` screenshots) in a clean non-tracked report folder (or wherever the user specifies) so the repo stays clean — with the following structure:

1. **Title & Build Header:** Build commit/branch, sync status against the remote (e.g., `up to date with origin/main`, or why it could not be synced), **Platform Scope** (`Desktop-only`, `Mobile-only`, or `Desktop + Mobile`), **Review Mode** (`Single Agent`, `Focused Deep Dive (<area>)`, or `Specialist Swarm`), **Skill Version** (always print `Skill: blind-game-critique v4.0` matching this file's `metadata.version` field so test runs are traceable), automated check summary, and live browser console error count.
2. **Executive Verdict and Scorecard:** Open with three separate answers, the completion matrix, stage, confidence and decisive counterevidence. In swarm mode add the four specialists’ findings and the judge’s resolution of disputed bands after the play record. Follow the opening verdict and route comparison with the named benchmarks and a 5-column 10-point scorecard table across all criteria plus an overall readiness bottom row:
   - Exact columns: `| Dimension | Score | Verdict | Biggest Strength | Biggest Gap to AAA |`
   - Only format eligible numeric scores to **one decimal place** (e.g., `7.4 / 10`, `8.2 / 10` — never whole numbers) and use Section 4 status labels elsewhere, including the overall row.
   - Keep `Verdict` short and punchy (2–5 words, e.g., `Flagship differentiator`, `Strong, close`, `Biggest launch risk`).
   - Make `Biggest Strength` specific and concrete (what genuinely hits commercial quality today).
   - Make `Biggest Gap to AAA` pinpoint the single highest-leverage blocker holding that dimension back from an AAA score.
   - Include a bold final row for `Overall AAA Readiness` following Section 4. Place the play record immediately below the table.
3. **Verification Boundary (`> [!IMPORTANT]`):** Explicitly separate (a) **Observed Live** (viewports, cold-load capture, test runs), (b) **Owner-Verified** (any human-only checks signed off in `OWNER_VERIFIED.md` or the user's prompt, with date/commit — do not flag these as unverified gaps or launch blockers unless a concrete defect is observed live or the user asks for a re-check), and (c) **Unverified** (remaining human-only checks not yet signed off, such as audio mix by human ear, physical touch/controller feel, real mobile device memory, or outside human playtesting).
4. **Locked Owner Decisions (if any):** Record non-negotiable choices specified in the user's request or in `OWNER_VERIFIED.md`, and do not recommend reversing them.
5. **Deep-Dive Sections:** Give each reviewed dimension a heading with its score or evidence status. Follow the opening assessment with **What hits commercial quality** and **What holds it back from 9.0+**. Embed key captures inline (`![Caption](/absolute/path/to/evidence/file.png)`) and make every cited capture filename a clickable link to its staged file in `evidence/` (`[file.png](file:///absolute/path/to/evidence/file.png)` in Antigravity, `[file.png](evidence/file.png)` in local reports — never unlinked backticks or numeric shorthand) using the editorial standard above. Honor the focused-pass and no-defect rules.
6. **Prioritized Action Plan:** Use **one continuous sequential numbering across all tiers** (`1, 2, 3, …` — never restart at `1` on a new tier) so every item has a unique number (e.g., "item 9" instead of "Tier 2, item 3"):
   - **Tier 0 — Must-Fix Before Launch** (prioritize demonstrated failures of agency, engagement or payoff alongside access blockers. If none surfaced write `None observed in tested scope`)
   - **Tier 1 — High-Impact Improvements** (prioritize stronger gameplay over cosmetic refinements)
   - **Tier 2 — Post-Launch / V1.1 Multipliers** (retention hooks, expansion levers, marketing kits)
7. **Technical Appendix:** Include the measurement details and limitations from Section 5.
   - **Cold-Load Asset Table:** Measured top assets from the request log, with transfer size, when each was fetched, whether it is already loaded on demand, and concrete optimization targets only for assets that are not.

After writing the artifact, also save a **text-only** archive copy (all embedded screenshot image markup stripped, and all clickable screenshot links `[filename.png](...)` unwrapped to plain `filename.png` so no local `file:///` or broken relative paths enter git, while keeping the full text, scorecard, asset table, evidence references, and action plan) to `critiques/YYYY-MM-DD_<model-slug>_<short-hash>.md` in the target repository root so the repo keeps a lightweight, searchable history of critiques without bloating git with images. **Always commit and push that archive file to the target repository's default branch** — if you ran inside a clean temporary worktree (or if the main checkout is dirty, diverged, or on another branch), write the archive file inside a clean detached worktree off `origin/<default-branch>`, stage **only** that single `critiques/...md` file (never touch or commit unrelated working-tree changes), commit (`docs(critiques): archive blind critique (<short-hash>)`), push `HEAD:<default-branch>`, and remove the temporary worktree cleanly. If pushing is blocked (offline, no remote, or branch protection), keep the file in `critiques/` and tell the user it could not be pushed. Never read `critiques/` before conducting a review.

After saving both, point the user directly to the visual artifact in chat without re-summarizing the full report.
