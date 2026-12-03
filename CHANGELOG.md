# Changelog

## 0.2.0 (2026-12-03)

- **Design team** for redesigns (`references/design-team.md`): several designers, one design skill each, debate in two rounds; the orchestrator verifies their claims and synthesizes; the user settles splits one question at a time; then one clickable prototype, an audit pass and Playwright checks before the pick.
- Task step 4 offers it for redesigns; Setup and Adopt ask once and record the lenses in TEAM.md.
- Skill notes for `hallmark`, the Astryx plugin (reference only) and the 21st.dev MCP (search only unless the user pays).

## 0.1.0 (2026-11-23)

First public release.

- **Five modes**, picked automatically:
  - **Setup:** idea to docs to a wave plan.
  - **Adopt:** an existing repo.
  - **Task:** grill, card, "go", lanes, gates, review.
  - **Resume:** finish an unfinished card.
  - **Audit:** `psgs audit`, on any repo.
- **Six roles**, each with its own model and effort level: Orchestrator, Backend, Frontend, Researcher, Checker, Reviewer.
- **Presets:** Claude only, Codex only, Mixed.
- **Dispatch ladder:** native subagent, then provider CLI, then handoff file. Covers Claude Code, Codex, OpenCode, Hermes Agent and T3 Code.
- **Security built in:**
  - agent rules and a sensitive-path guard
  - a secret scan at every gate
  - supply-chain vetting before installs
  - private findings
  - a 14-area pre-release audit with human checks
  - stack notes for Postgres/Supabase, Firebase, MongoDB, SQL with an ORM, and Expo
- **Design:**
  - a style-direction question
  - design-system tiers: shadcn on Base UI or Radix, or Astryx (beta); add-ons; decorative; tools
  - mockups behind a variant switcher
  - `DESIGN.md` always created
- **Token rules (strict or light)** and optional `oc` web reads.
- **Vetting:** every recommended skill was checked on 2026-11-23 (notes in `SPEC.md`).
