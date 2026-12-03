# Design team: debate, synthesis, prototype, audit

Use it for any frontend task the user calls a redesign, a new screen family or "make it feel like <app>", or whenever TEAM.md says `Design team: always`. A one-screen tweak uses the plain mockup step in `task.md` instead. Docs and mockups only until the user picks; no app code.

## 0. Setup (once per project, recorded in TEAM.md)

- **Lenses.** 3 to 5 designers, each with one lead design skill. Any installed design skill can be a lens. A proven set (2026-12): `design-taste-frontend` (taste), `hallmark` (anti-generic audit), `high-end-visual-design` + `brandkit` (visual), `motion` (interaction), a design-system reference such as Astryx (`astryx` plugin + CLI, reference only, never beside shadcn).
- **Shared skills** every designer loads: the project's lead frontend skill, plus a web-platform guide if installed (`modern-web-guidance`: search, then retrieve, one guide per capability, and cite it).
- **Inspiration catalogues** (optional): 21st.dev MCP (`21st-dev/magic-mcp`) for search and inspiration only; `generate` needs a paid plan, so ask first. A key is read from the user's settings or a secret file; never printed.
- **Model.** Designers and the builder run on a mid-tier model (for example Sonnet) unless TEAM.md says otherwise. The orchestrator synthesizes.
- Vet every skill before install (`security.md`). The frontend side never uses a minimal-code discipline.

## 1. Brief

The orchestrator writes `docs/design/mockups/NN-<slug>/BRIEF.md`: the user's goal in their words, areas in scope with file paths, links to earlier rounds and decisions, hard rules (DESIGN.md tokens, familiar patterns, tap and text floors, no invented data, "needs backend" flags, docs only), tools, and the two round formats below.

## 2. Round 1: proposals (parallel)

One agent per lens, all at once. Each writes `r1-<lens>.md` (~1000 words): what's wrong today (file refs), proposed structure (ASCII wireframe at phone width, one desktop line), what makes it lively without noise, the familiar pattern borrowed, needs backend, open questions.

The orchestrator then **verifies** any factual claim the designers make about the code or data (git, grep), and appends a "Verified after round 1" section to the brief. Corrections the user needs go to the user.

## 3. Round 2: critique (resume the same agents)

Each reads every other `r1-*.md` and writes `r2-<lens>.md` (~500 words): steal, disagree and why, what everyone missed, top 5 must-haves. Hand them the conflicts round 1 raised to resolve.

## 4. Synthesis

The orchestrator writes `SYNTHESIS.md`: agreed by all, bugs found (fix regardless), split decisions as a table (for / against, by lens), gaps, needs backend. Splits go to the user **one question at a time** (`grill.md`); a small side-by-side HTML demo beats words when the user asks to see options. Record each answer under "<user>'s decisions (date)".

## 5. Prototype

One builder agent builds **one** self-contained clickable HTML prototype in `prototype/index.html` (no CDN for app code): hash routes for every screen, a controls bar (phone / desktop width, light / dark, reduced motion, fail-next-action, any demo toggles the user asked for, jump-to menu). Use the project's real tokens. Split decisions the user hasn't settled sit behind a switch.

## 6. Checks

1. Audit pass (for example `hallmark audit`) against the prototype: generic patterns, floors, invented copy or features. The builder fixes.
2. Playwright on every route at phone and desktop width, light and dark: no console errors, no horizontal scroll, tap targets and text sizes at the floor, screenshots in `prototype/shots/`.
3. The orchestrator looks at the screenshots itself and lists the rough spots honestly.

## 7. Pick and port

Show the user the prototype and the open questions. Their pick is saved; DESIGN.md gets the durable decisions; the card gets frontend lanes that must match the prototype, and backend cards for each "needs backend" item. Backend first, then frontend.

## Cost note

A full round is about 11 agent runs (5 + 5 + builder). Say so in the plan gate. For a small task, use 3 lenses and skip round 2.
