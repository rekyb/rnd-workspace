# Research: Profile & Achievements in Tycoon Games

- **Status:** Closed
- **Type:** benchmark
- **Started:** 2026-12-15
- **Closed:** 2026-12-15
- **Researcher:** Claude (acting Senior UI/UX Designer)
- **Coverage:** Q1,Q2,Q3,Q4,Q5,Q6 partial · Q7,Q8 unanswered (deferred to primary research)

## Goal
Benchmark how management/tycoon games structure the player's **profile** and
**achievement** surfaces: where the profile and achievements live in the information
architecture, how records, collections and achievements relate to one another, and how
progress toward the next goal is shown.

This is **input to a build decision**: the profile and achievement redesign of
**Warung Tycoon** (Android, portrait, offline roguelite shop-tycoon; repo
`warung-tycoon-game`, GDD v3.81). Today Warung Tycoon has **Prestasi** (Hall of Fame:
*Rekor* per location and *Semua warung* run history), **Pelanggan** (customer
collection), a **streak** pill, and a **Beta Tester** badge, but **no player profile**
and no achievement system as such. `/review-research` judges the synthesis against this
goal.

## Scope
**In scope (UX and IA only)**
- Where profile and achievement surfaces sit in the navigation, and how the player reaches them.
- How records (personal bests), collections, and achievements are grouped or separated.
- How locked, in-progress, and earned states are shown, including progress toward the next goal.
- What composes a player profile in a single-player / offline-first tycoon game (identity, stats, showcase).
- The route from an unlock moment to the surface that keeps it (as far as stills can show it).

**Out of scope**
- Game mechanics: which achievements exist, reward values, balance, economy, star thresholds.
- Visual styling, colour, copy tweaks (Direct Design Track).
- Building or prototyping anything (a later `/draft-prd` in `design/` owns that).
- Online/social systems Warung Tycoon does not have (live leaderboards, friends), except as context.

## Platforms to benchmark
- [x] **Warung Tycoon** (baseline, our product): current Hub, Prestasi, Pelanggan, streak and Beta Tester screens from the repo's PlayMode snapshots
- [x] **Hay Day** (mainstream mobile tycoon/farm)
- [x] **Idle Miner Tycoon** (mainstream idle tycoon)
- [x] **Monopoly GO** (profile with player-chosen showcase achievements)
- [x] **Good Pizza, Great Pizza** (shop sim, day-based)
- [x] **Warung Simulator: Tycoon** (AGS Creative; Indonesian direct competitor)
- [x] **Warteg Simulator** (Perlium; Indonesian direct competitor)

## Log
- 2026-12-15 — research created (type: benchmark). Goal confirmed by the user; platform families chosen: mainstream mobile tycoon + Indonesian direct competitors (plus own baseline).
- 2026-12-15 — PLAN.md drafted; Principal Researcher Mode A returned 4 must-fixes, all applied (plus 3 should-fixes). Awaiting user approval.
- 2026-12-15 — PLAN.md approved by the user (no gameplay-video source). Next: capture.
- 2026-12-15 — Method change (user): Chrome extension not connected; gallery screenshots skipped, external platforms sourced from documentary internet sources (help centres, patch notes, wikis, listings, reviews). Q3 → Partial. See PLAN.md `## Method change`.
- 2026-12-15 — Documentary capture done for the 6 external platforms (references.md, flow.md, notes.md each; sources logged). Contingency check passed: all 4 mainstream platforms have a documented profile or achievement surface. Baseline pending regenerated snapshots.
- 2026-12-15 — Baseline captured: current-build snapshots regenerated in Unity (63/63 snapshot tests passed); the 2026-12-12 set predated the UI revamp and was replaced. 21 screens + flow.md + notes.md. Capture complete; next: /synth-findings.
- 2026-12-15 — SYNTHESIS.md written (type: benchmark; 7 features F1–F7; verdict Go; coverage Q1–Q6 partial, Q7–Q8 unanswered by design). Principal Researcher Mode B QA ran: 30 em-dashes removed, 7 external sources logged in references.md, 14 inline flags in SYNTHESIS.md + 1 in hay-day/notes.md (mainly overclaimed scope words, F1/F2/F4/F5 thesis exceptions, F6 reframe, F7 citation errors). Readiness: resolve flags before /review-research.
- 2026-12-15 — Peer review recorded (`/review-research`): Skeptic + Domain Expert + Evidence Auditor, moderated by the Principal Researcher (Mode C). Verdicts: 0 Robust, 6 Strengthen (F1, F2, F3, F4, F5, F7), 1 Unsupported (F6, retired in place in Gaps; routing content moved to F3). All 18 actions applied on user approval; all 14 Mode B flags resolved; coverage Q1, Q2, Q4, Q5 confidence lowered, Q3 enriched, Q6 re-pointed to F3; R8–R10 added to references.md. Go confirmed on the first-party Warung inventory. Blockers before a PRD: F4 needs a run-based desk follow-up; F5 + F7 need the Play Games sign-in fact confirmed.
- 2026-12-15 — research closed (`/close-research`). Patterns harvested into `research/PATTERNS.md` by the Principal Designer (Mode P). Removed from the active registry.
