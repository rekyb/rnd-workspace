# Research: SEA Block-Puzzle Game Growth — Market Trajectory and Player Acquisition

- **Status:** Closed
- **Closed:** 2026-12-19
- **Type:** litreview
- **Started:** 2026-12-18
- **Researcher:** Claude (acting Senior UI/UX Designer)
- **Coverage:** Q2,Q3,Q4,Q5,Q6,Q7,Q8,Q9,Q11 partial (Q2,Q3 as D1 decision support under No-Go, no F#) · Q1 unanswered (trend not verifiable; gated reports) · Q12 unanswered (deferred to creative test, then soft launch) · Q10 withdrawn
- **Verdict:** Go (D2); No-Go: Low Research Leverage (D1)

## Goal
Build an evidence base on **growth** for casual block-puzzle games in Southeast Asia,
in two senses, as input to two decisions the user has not yet made. The user has **no
game yet**: this study comes before the build, not after it.

1. **Market trajectory → genre and format choice.** Is block puzzle (and which format of
   it) still growing in the five SEA markets, or saturating? How do downloads and
   revenue trend for block puzzle and for the casual and puzzle sub-genres around it,
   and how have recent entrants reached the charts? This informs whether to build a
   block puzzle at all, and in which format.
2. **Player acquisition → launch and growth plan.** How do games in this genre acquire
   players: paid UA and its economics (CPI, payback), organic channels (store search,
   featuring, pre-registration), ad creatives, social and influencer channels, publisher
   deals, and the soft-launch-to-scale path, and what of this a small team with no
   existing game and no UA budget can reach. This informs the go-to-market plan.

Findings must be structural, per the workspace high-impact mandate: they shape the
format choice, the acquisition funnel from ad or store page to the first board, and the
soft-launch gate sequence. A growth ranking or a channel list alone is decision support,
not a finding. Market-only results that move no structural lever are carried as
decision support inside an `F#`, or the study ends in a No-Go verdict for that decision.

## Scope
- **In:**
  - casual block-puzzle games on mobile (endless-grid, level-grid, sliding/jam,
    tetromino, mixed), with casual and puzzle sub-genres (match-3, merge, sort, screw,
    word, hybrid-casual) as context where block-specific data does not exist;
  - five SEA markets: Indonesia, Philippines, Vietnam, Thailand and Malaysia;
  - global data as labelled **global proxy** where SEA data is missing;
  - market reports, ad-network, attribution and analytics benchmarks, store
    documentation, publisher and developer postmortems and talks, academic research on
    app-store and ad-driven acquisition, and primary legal texts and store policies,
    2022–2026.
- **Out:**
  - core loop, difficulty, onboarding and in-game monetization design (answered by the
    closed SEA block-puzzle study; reused, not re-gathered);
  - the user's tycoon game (a separate project);
  - Singapore, Myanmar, Cambodia, Laos, Brunei and Timor-Leste, except as reference
    points;
  - PC, console and web games;
  - primary research (no surveys, interviews, CPI tests or soft launches are fielded
    from here);
  - paid reports and tools (only their free summaries are used);
  - recreating any specific existing game: we study the genre, and the game is the
    user's own design.

## Corpus & questions
- **Provided corpus:** none yet. Put any PDFs or reports in `corpus/` (gitignored).
- **Prior studies reused:**
  - `research/2026-12-15-sea-casual-block-puzzle-games` (`evidence.md`, S1–S229);
  - `research/2026-12-15-indonesia-casual-mobile-gamer-behavior` (`evidence.md`, S1–S210).
- **Research questions:** Q1–Q12 in `PLAN.md` (Q10 withdrawn at plan review; Q12 deferred to a creative/CPI test and soft launch).

## Log
- 2026-12-18 — research created (type: litreview). Goal confirmed with the user: growth in both senses (market trajectory and player acquisition); SEA five markets plus global benchmarks as labelled proxies; block puzzle in focus with casual as context; feeds both the genre/format choice and the launch and growth plan; the user has no game yet.
- 2026-12-18 — PLAN.md reviewed by the Principal Researcher (Mode A): approve-with-fixes. All 6 must-fixes and 10 should-fixes applied (Q10 withdrawn, Run B split into B1/B2, D1 restated as amend-prior-F1-or-No-Go, vendor-bias confidence caps, Run A gated-report precondition).
- 2026-12-18 — User approved the plan.
- 2026-12-18 — Evidence gathered (/gather-evidence, run by hand from the command file): seven research passes over the four plan runs (A, B1, B2, C), no gap-fill round; `corpus/` empty, so gated reports were not accessed. sources.md holds 178 new sources (all `found`; 12 gated, ISP-blocked or HTTP-error rows never cited as support) plus 16 prior-study sources re-read under their prior IDs. evidence.md holds 191 verified claims (Q1 24, Q2 15, Q3 11, Q4 16, Q5 17, Q6 18, Q7 22, Q8 24, Q9 11, Q11 33), 79 refuted or weak claims quarantined, 55 declared gaps, 29 researcher inferences kept apart from the claims, and a single-dataset register. EVIDENCE.pdf rendered for reading.
- 2026-12-19 — Synthesis written (/synth-findings, type litreview): 10 themes, 3 design implications (F1 creative-to-first-board fidelity, F2 store page as a tested entry node, F3 consent and permission asks after the first board), a per-country acquisition table. Split verdict: Go (D2); No-Go: Low Research Leverage (D1), so no F# for D1 and the prior SEA F1 stands unamended. Coverage: Q1-Q9 and Q11 Partial, Q10 Withdrawn, Q12 Unanswered (deferred). Principal Researcher QA (Mode B) ran: readiness revise, 14 items flagged, 3 prose auto-fixes.
- 2026-12-19 — Peer review recorded (/review-research: Skeptic, Domain Expert, Evidence Auditor, moderated by the Principal Researcher, Mode C). Verdicts: 0 Robust, 2 Strengthen (F1, F2), 1 Strengthen (fold) (F3 into F2), 0 Unsupported. D2 Go and D1 No-Go: Low Research Leverage confirmed. All 49 actions applied on user approval: F1 split into a Med core-gameplay floor and a Low first-board hypothesis (headline Medium to Low); F2 rewritten as one ordered acquisition path with a 200 MB install threshold, F3 folded in and kept as a retired stub; Q1 to Unanswered, Q2 and Q3 Partial with a coverage-contract amendment raised; all 14 Mode B QA items resolved; S74 venue corrected in sources.md and evidence.md; evidence.md line 173 High to Med; references.md (R1 to R6) created.
- 2026-12-19 — Research closed. Coverage: Q2–Q9 and Q11 partial, Q1 unanswered (trend), Q12 unanswered (deferred by design), Q10 withdrawn. Verdict: Go (D2); No-Go: Low Research Leverage (D1). Design principles harvested into research/PATTERNS.md (Principal Designer, Mode P).
- 2026-12-19 — `HANDOFF-game-designer.md` updated (after close) with the player-profile study (`research/2026-12-19-sea-puzzle-mobile-game-player-profile`): player profile, mixed-audience default and age-and-consent screen, art and creative cautions, added validation steps. No finding in this study changed.
