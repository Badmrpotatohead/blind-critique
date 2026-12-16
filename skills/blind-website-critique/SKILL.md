---
name: blind-website-critique
version: "3.1"
description: >-
  Conduct a blind, visitor-experience-only critique of a website (marketing
  site, landing page, studio or company site, portfolio, storefront, or content
  site) on its latest live production build or deployed URL and deliver a
  visual sidebar artifact with embedded headless screenshots, measured load,
  web-vital, SEO, and GEO (AI discoverability) metrics, commercial benchmarks,
  and a tiered action plan. Use when the user asks for a website critique,
  landing page review, conversion audit, brand site review, or best-in-class
  evaluation of a standalone website.
---

# Blind Website Critique

Evaluate a website strictly from what a real first-time visitor sees, reads, clicks, and experiences in a production build of the latest target commit (or an explicitly requested live URL) — never from briefs, copy decks, internal history, or raw implementation details. Present the complete critique as a visual markdown artifact modeled on an executive best-in-class brand and conversion review.

## 1. Strict Blindness Rules (Non-Negotiable)

1. **Judge only the live visitor experience.** Every critique point must trace back to something visible, readable, interactive, or measurable in the built or deployed website.
2. **Do not read internal history or planning artifacts.** Never open or rely on brand briefs, PRDs, copy docs, design specs, audit folders (`context/`, `docs/`, `audits/`, `plans/`, `critiques/`, `COMPLETION_LOG*`), git commit history, changelogs, prior critiques, or developer rationale comments.
3. **Never surface unshipped or hidden routes/sections.** Do not recommend publishing unlinked draft pages, staging routes, commented-out sections, or hidden feature toggles found in source code.
4. **Never critique raw internal config or code choices.** Do not judge CMS schemas, component architecture, CSS frameworks, or build internals from source code; evaluate speed, visual craft, SEO markup, and reliability only from the rendered live site, DOM, and network output.
5. **Limit source inspection to operational steps.** Only read `package.json`, build configs, or `.env.example` to discover how to pull, build, test, and serve the production site locally (or locate the live URL), or inspect runtime wiring after observing a concrete bug live.
6. **Honor `OWNER_VERIFIED.md` (sole owner sign-off ledger).** If an `OWNER_VERIFIED.md` file exists in the target repository root, you may read it strictly to record human-only checks the owner has already verified (such as real-device mobile feel, screen-reader audit, live contact/form/checkout email delivery, video/audio quality by human ear, or locked brand/copy decisions) with their sign-off date or commit. Do not read any other internal docs.

## 2. Review Mode Selection (Single Agent, Focused Deep Dive, or Specialist Swarm)

Before syncing or building, determine the **Review Mode**:

- If the user already named a mode in their prompt (e.g., "single agent", "quick pass", "focus only on the hero and conversion", "swarm", "specialist team"), use that mode directly without asking.
- If running unattended, scheduled, or non-interactively, default directly to **Single Agent** without blocking.
- Otherwise, in an interactive chat where no mode was specified, ask briefly which mode the user wants before starting:
  1. **Single Agent (Default)** — One critic walks the full website and produces the complete 9-dimension scorecard and action plan (fastest for routine checks).
  2. **Focused Deep Dive** — One critic drills step-by-step into 1–2 user-chosen areas (e.g., above-the-fold messaging & conversion, editorial & responsive polish, navigation & inner pages, or speed/SEO/GEO/share readiness) to catch cross-viewport or funnel friction that broad passes miss. Score only the inspected dimension(s) and mark uninspected dimensions `Out of scope (focused pass)`.
  3. **Specialist Swarm (4 Specialists + Coordinator)** — Best for major launches, rebrands, or post-redesign audits. The coordinator performs git sync, builds the production bundle **once** (or verifies the target URL), captures live screenshots and cold-load metrics via a **single** browser stream (offloaded to an own Orbit `browser.test@1` compute node when available, or strictly 1 sequential local headless browser at a time — **never** launch multiple concurrent headless browsers on the user's primary machine), and then dispatches **4 parallel blind specialist analysts** over the staged captures and telemetry (all bound by Section 1 Strict Blindness Rules; never rebuild per agent):
     - **Pod 1 — Positioning, Copy & Conversion Funnel:** Above-the-fold first-5-seconds clarity, headline/subhead punch, scroll narrative, objection handling, CTA hierarchy, pricing/offer clarity, and lead-capture, contact, or checkout flow across target viewports.
     - **Pod 2 — Navigation, Inner Pages & Trust Signals:** Header/footer navigation, mobile drawer/menu, key inner pages (about, pricing, product/services, case studies, blog/docs, legal, 404), social proof, credibility evidence, broken links, and form validation/error states.
     - **Pod 3 — Art Direction, Typography & Responsive Craft:** Brand distinctiveness, visual hierarchy, editorial rhythm, imagery/media quality, spacing, alignment, overflow/clipping, sticky headers, and scroll/hover polish across every in-scope viewport.
     - **Pod 4 — Speed, Web Vitals, Accessibility, SEO & GEO:** Cold-load weight, FCP/LCP/CLS visual stability, image/font/video optimization, keyboard/focus and contrast legibility, semantic headings and alt text, page titles/meta descriptions, canonical/robots/sitemap, Open Graph / Twitter share cards, and GEO / AI discoverability (raw no-JS HTML readability, `/llms.txt`, `robots.txt` AI crawler access, valid `JSON-LD` structured data, and quotable fact clarity).
     - **Coordinator Synthesis:** Evaluates holistic dimensions (**Positioning, Messaging & First-5-Seconds Clarity**, **Conversion Architecture & Funnel Friction**, **Trust, Proof & Credibility Signals**), deduplicates overlapping findings, resolves contradictions where a specialist asks for extra badges, banners, or copy that dilute editorial restraint, and writes the single unified scorecard, report, and archive.

## 3. Preparation & Live Capture (Headless Only)

1. **Target & sync to the latest commit (when local):** When critiquing a local repository, always critique the newest commit on the remote default branch built and served locally — never substitute a public production deployment URL unless the user explicitly asks to review that URL. Only critique a public URL when no local repo is provided or when the user explicitly requests it; if both exist, check whether the deployed commit matches the remote default branch and call out any mismatch up front instead of silently critiquing a stale deployment.
   - Run `git fetch` (never skip it; without it you cannot tell whether the checkout is behind).
   - Determine the target: if the user explicitly asked to critique a named branch or their uncommitted local edits, critique that exact target. Otherwise, the target is **always the latest remote default branch** (`git symbolic-ref refs/remotes/origin/HEAD`, e.g. `origin/main`).
   - **Never stop to ask branch, dirty-tree, or divergence questions when targeting the remote default branch:**
     - If the local checkout is already on the default branch, has no uncommitted tracked changes (`git status --porcelain --untracked-files=no` is empty), and is up to date or fast-forwardable (`git pull --ff-only`), sync and build directly there.
     - Otherwise — if the local checkout is on a feature branch, detached HEAD, has uncommitted changes, or has diverged from the remote default branch — **do not switch branches, stash, reset, merge, or ask the user**. Automatically create a clean temporary detached worktree directly at the latest `origin/<default-branch>` (reusing/linking `node_modules` or installing dependencies cleanly without modifying the user's checkout), build and critique from that temporary worktree, and remove it cleanly when done.
     - Only stop and ask about git state if `git fetch` fails (offline/auth error) or if the user explicitly requested a specific local branch whose state is ambiguous.
   - Confirm the built commit matches the target commit (`git rev-parse HEAD` vs `origin/<default-branch>`). Do not read commit messages, diffs, or logs to form opinions; use git only to establish which commit you are critiquing.
   - Note the branch, short commit hash, and sync status (e.g., `up to date with origin/main`), or the live deployment URL and timestamp, for the artifact header only.
2. **Build & automated checks (when local):** Run the project's production build and automated test/typecheck/lint suite to record pass/fail status and bundle size.
3. **Determine target platform scope & capture headlessly (Single-Browser / Remote-First Rule):** Before testing viewports, determine whether the site targets **Desktop-only**, **Mobile-only**, or **Desktop + Mobile** (default for all public websites) from the user's request, `OWNER_VERIFIED.md`, or explicit live cues. **Never launch multiple headless browsers in parallel on the user's primary machine.** First check `orbit_compute_nodes`: if an own remote computer advertises `browser.test@1`, offload capture there via `orbit_compute_submit` (passing `site_dir` for a local production build or `url` for a live URL, then fetching `result.json` + `captures.zip`). Otherwise, open the deployed URL or serve the built production output locally and drive it with **at most one** sequential headless browser at a time — never manipulate visible desktop windows.
   - **Desktop + Mobile:** Test and score desktop (`1440×900` or `1280×800`), compact laptop (`1024×640`), and mobile portrait (`390×844`) at full weight.
   - **Desktop-only:** Test and score desktop (`1440×900` or `1280×800`) and compact laptop (`1024×640`) at full weight. Do **not** dock scores or file Tier 0 blockers for mobile phone viewports — record mobile as out-of-scope in the Verification Boundary.
   - **Mobile-only:** Test and score mobile portrait (`390×844`) and landscape (`844×390`) at full weight; treat desktop as out-of-scope.
   - Walk the actual cold-visitor path from an empty cache:
     1. Above-the-fold hero on desktop, compact laptop, and mobile portrait (exact first-5-seconds impression before scrolling)
     2. Full-page scroll walkthrough of the homepage (section cadence, visual storytelling, social proof, pricing/offer, footer)
     3. Primary conversion action (CTA destination, contact/waitlist/newsletter form, booking flow, or cart/checkout path up to live payment submission)
     4. Key inner pages reachable from primary navigation and footer (product/services, pricing, about, portfolio/case studies, blog/docs, FAQ, legal/privacy, plus an invalid path to inspect the 404 experience)
     5. Interactive states: mobile navigation drawer, dropdowns, tabs/accordions, modals, carousels, form validation/error states, and anchor/internal links
     6. Live DOM, SEO, GEO (AI Discoverability) & Share inspection on rendered and raw responses:
        - **SEO & Share:** `<title>`, meta description, canonical URL, heading hierarchy (`h1`–`h3`), `alt` text coverage, `og:*` and `twitter:*` tags (confirming referenced share images return HTTP 200), favicon, `robots.txt` / `sitemap.xml`, broken images (`naturalWidth === 0`), and dead links.
        - **GEO & AI Accessibility:** Fetch raw HTML without executing JavaScript (e.g., `fetch`/`curl`) to verify whether core value prop, facts, pricing, and links are readable by non-JS AI crawlers/fetchers rather than trapped behind an empty SPA shell, canvas, or click-only drawer; check `/llms.txt` (and `/llms-full.txt` if present) for clean Markdown structure and valid links; inspect `robots.txt` for AI search/retrieval crawler rules (`OAI-SearchBot`, `ChatGPT-User`, `PerplexityBot`, `Claude-SearchBot`, `ClaudeBot`, `GPTBot`); validate `<script type="application/ld+json">` Schema.org entities (`Organization`, `SoftwareApplication`, `Product`, `FAQPage`, `Offer`, etc.) against visible copy; and evaluate whether key facts (what it is, who it is for, pricing, differentiators) are stated in clean, direct, quotable text with semantic HTML (`<main>`, `<article>`, lists/tables) free of hidden-text leaks.
   - Record real cold-load network & web-vital metrics: total transfer bytes, decoded bytes, request count, largest blocking assets, FCP / LCP / CLS / interactive readiness, failed network requests (4xx/5xx), broken images, and any browser console or uncaught page errors.
4. **Stage evidence for the report:** Save or copy every screenshot you cite into an `evidence/` folder alongside the critique report (in Antigravity, `<artifactDir>/evidence/`) so every embedded image and clickable screenshot link resolves cleanly.

## 4. Evaluation Rubric — Adversarial Visitor & Conversion-Lead Frame

Evaluate as a **skeptical first-time visitor, prospective customer, and rival creative/growth director**. Before scoring, anchor your 10-point ruler with **three named reference tiers** in this exact website category (e.g., SaaS marketing, indie studio, agency/portfolio, DTC storefront, or editorial/content):
- **~9.0 Benchmark (Category Leader):** Name 2–3 best-in-class commercial websites in this exact niche that set the bar for brand clarity, craft, and conversion (e.g., Stripe, Linear, Vercel, Apple, Teenage Engineering, or top studios/storefronts matching the site's domain).
- **~7.0 Benchmark (Solid Shipped Site):** Name 1–2 real, credible shipped websites with clear positioning, solid responsive layouts, and clean execution, but visible visual, speed, or conversion gaps.
- **~4.5 Benchmark (Template / Early Draft Site):** A working site with generic template or AI-slop styling, vague copy, weak proof, broken mobile/compact framing, or missing metadata and inner states.

On every dimension, ask: *if I landed here cold from a link or search result right next to the 9.0 leaders, would I trust this brand and take the primary action — or bounce in ten seconds?*

Score each dimension out of 10 to **one decimal place** (e.g., `4.3 / 10`, `8.4 / 10` — never whole-integer scores) using **commercial parity**, never school grades (where 70% is a polite C). Start every dimension at **`5.0`** (working draft / baseline site) — **never treat `5.0` as a floor**. Every point above `5.0` must be **earned** with visible, shipped commercial-grade evidence; deduct below `5.0` whenever core foundations are missing or broken:
- **`1.0`:** Completely missing or non-functional (broken page, crash, blank render, or totally unusable).
- **`2.0–3.9`:** Stubbed or severely broken (placeholder copy, dead primary CTAs/forms, major layout collapse, broken assets).
- **`4.0–4.9`:** Rough draft / generic template with missing foundations (vague positioning, generic styling, broken mobile/compact viewports, dead ends, missing metadata/proof).
- **`5.0`:** Working baseline site — real content and basic layout are live on the main path, but clearly unfinished.
- **`5.1–5.9`:** Strong early site showing real craft in parts, still missing shipped polish, proof, inner-page consistency, or multi-viewport readiness.
- **`6.0–6.9`:** Complete launched website with cohesive branding and working flows, but rough edges or clear conversion/trust risks.
- **`7.0–7.9`:** Solid commercial website with real editorial and visual craft, held back from category leaders by specific, fixable gaps.
- **`8.0–8.9`:** Top-tier commercial quality genuinely competitive with named category leaders; ready to drive paid traffic and launch with pride.
- **`9.0–9.9`:** Award-caliber standout rivaling the best sites in its category.
- **`10.0`:** Absolute top-of-the-category, award-winning, category-defining benchmark.
- **Anchor self-check:** Before finalizing scores, compare each dimension directly against your own `~4.5` draft/template anchor and the `1–10` ladder above. If a dimension still exhibits defining draft/template defects (placeholder or generic AI-slop UI/copy, broken mobile/compact layouts, dead links/forms, or severe trust gaps), it must score below `5.0` — do not float it into the `5s` or `6s` just because the site loads cleanly.
- **Anti-nitpick, platform-scope & owner-verified rules:** Never invent findings just to fill a template — if a dimension genuinely matches category leaders with no observed defects, write `None observed` in the gap column and award `8.5+`. Never dock scores for viewports outside the site's declared platform scope. Any human-only check signed off in `OWNER_VERIFIED.md` or the prompt counts as verified and must never dock a score. If no true launch blockers exist, write `None — launch-ready` under Tier 0.

1. **Positioning, Messaging & First-5-Seconds Clarity** — Whether a cold visitor immediately grasps who the site is for, what is offered, why it stands apart, and what action to take without decoding vague slogans.
2. **Copywriting, Narrative Flow & Scannability** — Editorial voice, specificity over filler, section-to-section storytelling down the scroll, headline/subhead hierarchy, and effortless skimmability.
3. **Art Direction, Brand Identity & Visual Craft** — Aesthetic distinctiveness, typography, color contrast, bespoke craft vs. generic template/AI-slop tells, media/imagery quality, and visual cohesion.
4. **Layout Integrity & Responsive Craft** — Above-the-fold framing, spacing rhythm, alignment, overflow/clipping, sticky-header behavior, and mobile/compact-laptop ergonomics across every in-scope viewport.
5. **Conversion Architecture & Funnel Friction** — Primary vs. secondary CTA clarity, pricing/offer presentation, objection handling, lead-capture/contact/checkout friction, and smooth handoff into the desired action.
6. **Trust, Proof & Credibility Signals** — Concrete evidence backing claims (real product visuals, demos, work samples, testimonials, logos, pricing/team transparency, legal/contact clarity) and absence of broken links or live errors.
7. **Information Architecture, Navigation & Inner Pages** — Header/footer clarity, mobile menu ergonomics, content findability, consistency across secondary pages, and graceful 404/edge-state handling.
8. **Performance, Load Speed & Core Web Vitals** — Measured cold-load transfer weight, request count, image/font/video bottlenecks, FCP/LCP/CLS visual stability, and smooth scroll/interaction responsiveness.
9. **Accessibility, SEO, GEO (AI Discoverability) & Share Readiness** — Text contrast, keyboard/focus usability, semantic headings and image `alt` text, titles/meta descriptions, Open Graph / Twitter share previews, favicon, crawlability (`robots.txt`, `sitemap.xml`), and AI readiness (raw no-JS HTML readability, `/llms.txt`, AI crawler access rules, valid `JSON-LD` structured data, and clear, self-contained, quotable facts that AI assistants and agents can extract accurately).

## 5. Report / Artifact Format

Write the full report as a markdown document (`<site-slug>_critique.md`) — in Antigravity, save it as a user-facing sidebar artifact in the conversation's artifact directory; in Claude Code or Codex, save it (and its `evidence/` screenshots) in a clean non-tracked report folder (or wherever the user specifies) so the repo stays clean — with the following structure:

1. **Title & Build Header:** Target URL or build commit/branch, sync status against the remote (if local, e.g., `up to date with origin/main`, or why it could not be synced), **Platform Scope** (`Desktop-only`, `Mobile-only`, or `Desktop + Mobile`), **Review Mode** (`Single Agent`, `Focused Deep Dive (<area>)`, or `Specialist Swarm`), **Skill Version** (always print `Skill: blind-website-critique v3.1` matching this file's `version` field so test runs are traceable), automated check summary (if local), and live browser console / failed-network / broken-image error count.
2. **Executive Scorecard Table:** Benchmarks named up front, followed by a 5-column 10-point scorecard table across all criteria plus an overall readiness bottom row:
   - Exact columns: `| Dimension | Score | Verdict | Biggest Strength | Biggest Gap to Best-in-Class |`
   - Always format `Score` to **one decimal place** (e.g., `7.4 / 10`, `8.2 / 10` — never whole numbers) for every dimension and the overall row.
   - Keep `Verdict` short and punchy (2–5 words, e.g., `Category standout`, `Strong, close`, `Biggest conversion risk`).
   - Make `Biggest Strength` specific and concrete (what genuinely hits commercial quality today).
   - Make `Biggest Gap to Best-in-Class` pinpoint the single highest-leverage blocker holding that dimension back from top-tier commercial quality.
   - Include a bold final row for `Overall Commercial Readiness` summarizing the composite score, overall verdict, top standout strength, and top priority gaps.
3. **Verification Boundary (`> [!IMPORTANT]`):** Explicitly separate (a) **Observed Live** (viewports, cold-load & web-vital capture, pages and conversion flows inspected, raw no-JS HTML / SEO / GEO / share tag checks, test runs), (b) **Owner-Verified** (any human-only checks signed off in `OWNER_VERIFIED.md` or the user's prompt, with date/commit — do not flag these as unverified gaps or launch blockers unless a concrete defect is observed live or the user asks for a re-check), and (c) **Unverified** (remaining checks not yet signed off, such as real-device touch/mobile feel, screen-reader audit, live email/CRM/checkout delivery, search-engine and AI-assistant live citation/ranking behavior, analytics, or real-visitor conversion testing).
4. **Locked Owner Decisions (if any):** Record non-negotiable choices specified in the user's request or in `OWNER_VERIFIED.md`, and do not recommend reversing them.
5. **Deep-Dive Sections:** One section per rubric dimension with embedded key screenshots (`![Caption](/absolute/path/to/evidence/file.png)`), what hits commercial quality, and concrete defects tied to specific captures. **Make every cited screenshot clickable** wherever a capture is referenced (in prose, defect notes, or the Action Plan) — never leave bare filenames in backticks or shorthand numbers like `(10, 42)`: in Antigravity artifacts, use `[file.png](file:///absolute/path/to/evidence/file.png)` (using forward slashes on Windows and `%20` for any spaces); in standalone local reports (Claude Code / Codex), use `[file.png](evidence/file.png)`. Verify every linked file exists in `evidence/`.
6. **Cold-Load Asset, Web Vitals, SEO & GEO Discoverability Table:** Measured top assets with size, FCP/LCP/CLS readings, request/error notes, SEO/Open Graph check results, and GEO/AI-readability status (raw no-JS HTML completeness, `/llms.txt`, `robots.txt` AI crawler policy, `JSON-LD` schemas), plus concrete optimization targets.
7. **Prioritized Action Plan:** Use **one continuous sequential numbering across all tiers** (`1, 2, 3, …` — never restart at `1` on a new tier) so every item has a unique number (e.g., "item 9" instead of "Tier 2, item 3"):
   - **Tier 0 — Must-Fix Before Launch** (broken links/forms/images, severe mobile/layout collisions, unclear or obstructed primary CTA, major trust killers, missing critical metadata; write `None — launch-ready` if no true blockers exist)
   - **Tier 1 — High-Impact Polish** (raises perceived brand quality, visual craft, and conversion a full grade)
   - **Tier 2 — Post-Launch / Growth Multipliers** (deeper proof/case studies, content/SEO expansion, interactive demos, funnel experiments)

After writing the artifact, also save a **text-only** archive copy (all embedded screenshot image markup stripped, and all clickable screenshot links `[filename.png](...)` unwrapped to plain `filename.png` so no local `file:///` or broken relative paths enter git, while keeping the full text, scorecard, asset/discoverability table, evidence references, and action plan) to `critiques/YYYY-MM-DD_<model-slug>_<short-hash>.md` in the target repository root (when critiquing a local repo) so the repo keeps a lightweight, searchable history of critiques without bloating git with images. **Always commit and push that archive file to the target repository's default branch** — if you ran inside a clean temporary worktree (or if the main checkout is dirty, diverged, or on another branch), write the archive file inside a clean detached worktree off `origin/<default-branch>`, stage **only** that single `critiques/...md` file (never touch or commit unrelated working-tree changes), commit (`docs(critiques): archive blind critique (<short-hash>)`), push `HEAD:<default-branch>`, and remove the temporary worktree cleanly. If pushing is blocked (offline, no remote, or branch protection), keep the file in `critiques/` and tell the user it could not be pushed. Never read `critiques/` before conducting a review.

After saving both, point the user directly to the visual artifact in chat without re-summarizing the full report.
