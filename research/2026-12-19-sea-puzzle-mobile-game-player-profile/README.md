# Research: SEA Puzzle Mobile Game Player Profile

- **Status:** Closed
- **Closed:** 2026-12-19
- **Type:** litreview
- **Started:** 2026-12-19
- **Researcher:** Claude (acting Senior UI/UX Designer)
- **Coverage:** Q1,Q2,Q3,Q4,Q5,Q6,Q7,Q8 partial (Q1,Q3 to Q8 as D2 to D4 decision support under No-Go, no F#) · Q9 unanswered (no sized segments in literature; → segmentation survey) · Q10 unanswered (deferred to concept survey, playtest and creative test)
- **Verdict:** Go (D1); No-Go: Low Research Leverage (D2, D3, D4)

## Goal
Build an evidence-based **player profile** for mobile puzzle games in the five SEA markets (Indonesia, Philippines, Vietnam, Thailand, Malaysia), with block puzzle in focus: who plays (age and gender mix, children and teens, income and urban/rural, device), why they play, when and how they play, what they spend and how they feel about ads, which themes and visual styles they respond to, and where they can be reached.

It is input to four decisions on the user's own block-puzzle game, which has no build yet:
1. **Target audience and age rating.** The two prior SEA studies left this open, and it decides which child-safety rules apply (PP Tunas in Indonesia, Google Play Families, consent and profiling rules).
2. **Theme and art direction.** Whether the locally flavoured theme proposed in the game-designer handoff fits the core players.
3. **Ad targeting and creatives.** Who the first creative test should be aimed at, and on which platforms.
4. **Monetization fit.** Whether the core player suits an ad-based model with failure-node IAP (prior SEA F5).

Per the workspace mandate, findings must be structural (they reshape the core audience model, the first-session and progression design for that audience, or the acquisition path), not a persona card alone. A profile that moves no structural lever is carried as decision support, or the study ends in a No-Go verdict for that decision.

## Scope
- **In:** mobile puzzle players (match, block, sort, word, merge and other puzzle sub-genres) as the base, with block-puzzle evidence pulled out wherever it exists; casual players as context where puzzle-specific data is missing; the five SEA markets; global data as a labelled proxy; surveys, market-intelligence audience data, platform and ad-network audience insights, and academic player-motivation research, 2022 to 2026.
- **Out:** core-loop, onboarding, difficulty and monetization design (answered by the closed SEA block-puzzle study; D4 may inform prior SEA F5 but not redesign it); acquisition channels and UA economics (answered by the closed SEA growth study); the user's tycoon game; Singapore, Myanmar, Cambodia, Laos, Brunei, Timor-Leste except as reference points; PC and console; primary research (no surveys or interviews fielded from here); paid reports (free summaries only).

## Corpus & questions
- **Provided corpus:** none yet. Put any PDFs or reports in `corpus/` (gitignored).
- **Prior studies reused (verified claims, not re-gathered):**
  - `research/2026-12-15-indonesia-casual-mobile-gamer-behavior` (Indonesian casual player gender direction, play context, spend brackets, devices);
  - `research/2026-12-15-sea-casual-block-puzzle-games` (SEA market shape, devices, payments, regulation);
  - `research/2026-12-18-sea-block-puzzle-game-growth` (platform reach per market, creator channels).
- **Research questions:** Q1 to Q10 in `PLAN.md`.

## Log
- 2026-12-19 — research created (type: litreview). Goal confirmed with the user: a SEA mobile puzzle player profile (block in focus) feeding the target audience and age rating, theme and art direction, ad targeting, and monetization fit; scope is puzzle players with block puzzle pulled out.
- 2026-12-19 — PLAN.md reviewed by the Principal Researcher (Mode A): approve-with-fixes. All 5 must-fixes and 10 should-fixes applied (each decision tied to the prior finding it would amend; D1 the one clear structural path, fed by D2 and D3 through PP Tunas and Families indicators; conservative mixed-audience default stated; sub-genre no-transfer rule; questions narrowed to what prior studies did not verify; three harness runs).
- 2026-12-19 — plan approved by the user; next: /gather-evidence.
- 2026-12-19 — evidence gathered (/gather-evidence, six research passes over Runs A to C). 69 sources (all found; 47 cited as support, 8 gated or blocked); 113 verified claims (74 new, 39 reused from the three prior studies); 69 refuted or weak claims quarantined; 43 declared gaps. Coverage: Q2, Q4, Q5, Q6, Q8 partial; Q1, Q3, Q7 thin; Q9 none (no sized segments); Q10 deferred.
- 2026-12-19 — synthesis written (litreview): 7 themes, 1 design implication (F1, mixed-audience default, Go for D1), D2/D3/D4 recorded as No-Go: Low Research Leverage with decision support; per-country profile table as decision support. Coverage: Q1 to Q8 partial, Q9 and Q10 unanswered. Principal Researcher QA (Mode B) ran: readiness revise, 13 items flagged inline, 1 prose fix. PDF rendered: `SEA-puzzle-player-profile-REPORT.pdf` (19 pages, pre-peer-review draft).
- 2026-12-19 — peer review recorded (Skeptic, Domain Expert, Evidence Auditor; Principal Researcher Mode C): 1 Robust, 12 Strengthen, 0 Unsupported; split verdict unchanged (Go D1; No-Go D2, D3, D4). All 53 actions applied with user approval (44 SYNTHESIS.md, 7 evidence.md incl. one reused MY claim (114 verified), 1 README.md, references.md created with R1 to R7); all 16 QA callouts resolved. PDF regenerated.
- 2026-12-19 — research closed. PATTERNS.md updated by the Principal Designer (Mode P).
