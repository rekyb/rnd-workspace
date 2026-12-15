# Research: Indonesian Casual Mobile Gamer Usage Behavior

- **Status:** Closed
- **Closed:** 2026-12-15
- **Type:** litreview
- **Started:** 2026-12-15
- **Researcher:** Claude (acting Senior UI/UX Designer)
- **Coverage:** Q1,Q2,Q3,Q4,Q5,Q6,Q7,Q8,Q9,Q10 partial · Q11 unanswered (deferred to primary research: concept test, then soft launch)

## Goal
Build an evidence-based picture of how Indonesian casual mobile gamers play, pay, and
what they play on, as **input to a build decision**: the user is developing their own
casual mobile game for this market. The synthesis must inform four decisions:

1. **Genre / concept choice:** which casual genres and themes this audience prefers.
2. **Session & core-loop design:** session length, frequency, play contexts, and return
   patterns, which set loop pacing and retention mechanics.
3. **Monetization model:** ad tolerance vs IAP willingness, payment rails, spend levels,
   and the regulatory limits on monetization mechanics.
4. **Device & tech constraints:** device tier, storage, data and connectivity limits,
   which set build-size, performance, and offline targets.

Findings must be structural (genre fit, loop topology, monetization architecture,
platform constraints), per the workspace high-impact mandate. Surface-level UI advice is
out of scope.

## Scope
- **In:** Indonesian casual and hyper-casual mobile players (puzzle, match-3, merge,
  idle/tycoon, word, casual simulation, hyper-casual arcade). Market reports, platform
  analytics summaries, government/industry association data, and peer-reviewed studies,
  2021–2026. SEA-level data only where it carries an Indonesia breakdown or is clearly
  labelled as a proxy.
- **Out:** midcore/hardcore genres (MOBA, battle royale) except as contrast; PC/console;
  esports; user acquisition channels and CPI (separate study); primary research (no surveys or interviews are fielded from here); paid
  reports we cannot access for free (only their free summaries are used).

## Corpus & questions
- **Provided corpus:** none yet. Drop any PDFs or reports into `corpus/` (gitignored).
- **Research questions:** Q1–Q11 in `PLAN.md`.

## Log
- 2026-12-15 — research created (type: litreview). Type and the four target decisions confirmed with the user.
- 2026-12-15 — PLAN.md reviewed by the Principal Researcher (Mode A): approve-with-fixes. All fixes applied. User approved the plan.
- 2026-12-15 — Evidence gathered via /gather-evidence: Run A (Q1–Q6) and Run B (Q7–Q10), six researcher passes plus one gap-fill round (Q1 genre split; Q7/Q8 eCPM and payments). Results: 209 sources (all `found`; 49 rows mark gated, unreachable, or snippet-only items), 160 verified claims, 29 declared gaps, 100 refuted/weak claims quarantined. Coverage: Q10 strong; Q1, Q2, Q4, Q5, Q7, Q8, Q9 partial; Q3 and Q6 thin.
- 2026-12-15 — Synthesis written (type: litreview): 7 themes, 7 design implications (F1–F7), with a coverage table for Q1–Q11 (Q1–Q10 partial, Q11 unanswered by design). The Principal Researcher QA pass (Mode B) ran: ready-with-flags, 17 items flagged. The author resolved 16 against `evidence.md`. One remains open for `/review-research`: deciding the target age rating, and the overlap between implications.
- 2026-12-15 — PDF export of the synthesis written to `SYNTHESIS.pdf` for preview.
- 2026-12-15 — Retention follow-up (user question: does MOBA retain best?): added SEA all-genre D1/D7/D28 [S92], Indonesia all-genre D1 21% (new source S210), and global genre splits to evidence.md, the synthesis (Theme 4, F4, Q6 row) and the PDF. Q6 moves from Thin to Partial. No source gives MOBA retention for Indonesia or SEA.
- 2026-12-15 — Peer review recorded via /review-research (Skeptic, Domain Expert and Evidence Auditor, moderated by the Principal Researcher in Mode C). Verdicts: 0 Robust, 7 Strengthen, 0 Unsupported; readiness Go. User approved all 40 actions, which were applied (46 text replacements):
  - F1 restated as hybrid-casual;
  - F6 folded into F5 as a stub;
  - offline (F7) and the evening layer (F3) downgraded to Low;
  - S92 source status corrected;
  - 7 coverage rows refreshed, with no status change;
  - references.md created (R1–R14).
- 2026-12-15 — Research closed. Coverage: Q1–Q10 partial, Q11 unanswered (deferred by design). Design principles harvested into research/PATTERNS.md (Principal Designer, Mode P). A follow-on SEA block-puzzle study is planned as separate research.
