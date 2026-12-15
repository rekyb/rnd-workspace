# Research Plan: SEA Casual Block-Puzzle Games — Market and Design

- **Status:** Approved (Principal Researcher approve-with-fixes, all fixes applied; user approved 2026-12-15)
- **Type:** litreview
- **Goal it serves:** Evidence for four decisions on the user's own original casual block-puzzle game for Southeast Asia: core loop and meta layer, where monetization sits, onboarding and difficulty, and which countries to launch in.
- **Store platform:** Google Play (Android) is the primary target and iOS is secondary (confirmed by the user, 2026-12-15). It decides which payment methods (Q9) and which store policies (Q10) are researched first.

## Research questions

Each question has a stable ID, carried into the `evidence.md` claims and the synthesis
coverage table. See `.claude/references/coverage-contract.md`.

**Note on method:** Q2–Q4 ask how block puzzles are *designed*. Literature can answer
them only through developer postmortems, talks, analytics write-ups and academic design
research. Watching the games first-hand is deferred to a follow-up benchmark study.

| ID | Question | Decision it informs | Method that will answer it | Answerable by this study? |
|---|---|---|---|---|
| Q1 | Which block-puzzle formats (see the format labels under Inclusion criteria) lead downloads and revenue in the five SEA markets, 2022–2026? Who are the leading publishers, and how dense is the competition per format? | Loop, launch | Run A: angles A1, A2 | Partial. Revenue by format and by country is mostly paywalled. Ranks are available, shares mostly are not. |
| Q2 | Which core-loop mechanics are documented as associated with retention or engagement, answered separately for endless and level-based formats, with no transfer of evidence between them? Mechanics: placement rules, line clears, combos and streaks, scoring, game-over conditions, piece generation. Which meta layers? Meta layers: level or journey mode, collection, decoration, events, daily challenges. | Loop | Run A: angles A3, A4 | Partial. No controlled evidence on the effect of a mechanic or meta layer. Association only, often from a single title. Watching the games first-hand is deferred to a benchmark. |
| Q3 | Where do block-puzzle games place ads? This covers interstitial frequency, rewarded revive or continue, and banners. What does their IAP sell: ad removal, boosters or currency? Is any effect of ad load on retention documented? | Monetization | Run A: angles A3, A5 | Partial. The effect of ad load on retention is published almost only in vendor case studies. Revenue mix by format is paywalled. The hyper-casual to hybrid-casual shift is reused from the prior study, not re-gathered. |
| Q4 | What onboarding and difficulty practice is documented for block or casual puzzle games, answered separately for endless and level-based formats? This covers the tutorial approach and first-session goals (time to first line clear, time to first level complete, first-session length) and their association with D1. It also covers the difficulty curve, dynamic difficulty adjustment (DDA), "fair" or rescue piece generation, and session pacing. | Onboarding | Run A: angles A3, A4, A6 | Partial. Evidence specific to block puzzles is likely thin. The DDA and flow literature is general, not block-specific. First-session goal benchmarks are rarely published. |
| Q5 | What new retention and session evidence exists for puzzle-genre and block-puzzle games (D1/D7/D30, session length, sessions per day)? The SEA and Indonesia all-genre medians are reused from the prior study as `[prior: S#]`. | Loop, launch | Run A: angle A5 | Partial. Splits by genre exist only at global level. Benchmarks specific to block puzzles, and per-country puzzle benchmarks, are likely unavailable. |
| Q6 | How do the five markets compare on mobile-game downloads, revenue, player numbers and the puzzle or casual share of downloads? Which SEA markets are documented as soft-launch or test markets for casual games, and why? | Launch | Run B: angles A1, A7 | Partial. Downloads and revenue per country exist only as modelled estimates. Puzzle share per country is rarely published. Soft-launch market practice is practitioner opinion. |
| Q7 | How do the five markets compare on device and network constraints? This covers Android share, entry-tier price share, RAM and storage distribution, install-size sensitivity, mobile download speed, 4G coverage, and data cost per GB. | Launch, loop | Run B: angle A7 | Partial. The prior study found no RAM or storage distribution for any country. Entry-tier price share is published per country only where a tracker's press release gives it. Per-GB data cost must be read at the source. Install-size sensitivity exists only as a global proxy. |
| Q8 | What is the eCPM by country and by format (rewarded, interstitial, banner) for the five markets? | Monetization, launch | Run B: angles A5, A7 | Partial. Per-country eCPM by format sits mostly in gated vendor tools. Free figures are vendor-sourced and not market-representative. |
| Q9 | How do the five markets compare on payments? This covers the Google Play payment methods per country (e-wallets, carrier billing, vouchers), account ownership (population-level), typical in-game spend, and payer behaviour. | Monetization, launch | Run B: angles A7, A8 | Partial. Player-level spend and payer rates per country are thin. Account ownership is population-level, not player-level. |
| Q10 | What regulation applies to shipping a casual puzzle game in each of the five markets? This covers game licensing or registration, age rating, rules on loot boxes and random rewards, gambling-like mechanics, child protection, and personal-data law. For Vietnam it also covers whether a foreign developer may publish to Vietnamese users directly, and which ministry now administers game licensing. | Launch, monetization | Run C: angle A9 | Partial. Primary texts are in Vietnamese, Thai and Malay and may be readable only by machine translation. PH or TH may have no game-specific licensing regime, so some cells will record absences. Examiner practice on paid random rewards is unlikely to be published. |
| Q11 | What localization factors are documented per country? This covers language expectations for the UI and store listing, and cultural or seasonal themes. | Launch | Run B: angles A7, A10 | Partial. Measured effects of localization are rarely published, so expect case-level and qualitative evidence. |
| Q12 | How will SEA players respond to *our* block-puzzle concept, difficulty curve and monetization placement? | All | Playtest, usability test, or soft-launch A/B | **No — deferred to a playtest or usability study once a prototype exists, and to soft-launch data.** Literature cannot predict how an unbuilt game will be received. |

## Provided corpus
- None yet; all sources are to be found. The user may put PDFs or reports in `corpus/`
  (gitignored), including free reports behind a sign-up form that the harness cannot
  reach.
- **Prior study reused:** `research/2026-12-15-indonesia-casual-mobile-gamer-behavior/evidence.md`
  (S1–S210).
  - Reused claims are cited as `[prior: S#]`.
  - They carry the labels, corrections and quarantine status the prior study had
    *after* its Peer Review actions (for example S92's corrected row), not their
    pre-review state.
  - Claims refuted or quarantined there stay quarantined here.
  - Prior claims keep their all-genre and casual-construct labels and are never
    relabelled as block-puzzle evidence.
  - Indonesia cells in the comparison table are marked as prior-study cells and keep
    their prior confidence.
  - Q3 reuses the hybrid-casual shift (prior F1, [S30][S31], R6–R8). Q5 reuses the SEA
    and Indonesia all-genre retention medians.

## Harness runs
Three runs, so that no single run spreads thin across eleven questions. All three write
into one `evidence.md`.
- **Run A, design (Q1–Q5):** genre, loop, monetization placement, onboarding and
  difficulty, retention. This is the run to watch, because it has the thinnest evidence
  base.
- **Run B, country comparison (Q6–Q9, Q11):** Philippines, Vietnam, Thailand, Malaysia.
  Indonesia is reused from the prior study.
- **Run C, regulation (Q10):**
  - The four new countries.
  - For Indonesia, the prior study's open Q10 items:
    - the PP Tunas text, not read;
    - the Permen Komdigi 9/2026 text, not read;
    - IARC-to-IGRS conversion on Google Play, unconfirmed;
    - whether PP Tunas applies to a game not built for children.

## Search angles
- **A1. Market intelligence (free tiers and press summaries):** Sensor Tower (country and
  SEA reports, State of Mobile), the AppMagic blog, GameAnalytics, and Statista free pages.
  data.ai is now part of Sensor Tower and is cited only as a historical source.
  Example queries: "block puzzle downloads 2025", "puzzle genre SEA 2025". Never pay or
  register; reports behind a form are listed as `gated — not accessed`.
- **A2. Chart composition by country:** published analyses of the Google Play top-free and
  top-grossing charts for PH, VN, TH and MY, and the publishers of the leading block
  puzzles.
- **A3. Developer postmortems and talks:** free GDC Vault talks; interviews in Pocket
  Gamer.biz and Mobilegamer.biz; Deconstructor of Fun; free Naavik articles (the paid
  tier is out of bounds); GameRefinery (now part of Liftoff) blog write-ups on
  block-puzzle and hybrid-casual design and monetization.
- **A4. Academic game-design research:** Google Scholar, ACM DL (CHI PLAY, FDG) and
  IEEE CoG papers on puzzle-game engagement, block-placement and tetromino games,
  combos and reward schedules, and player modelling.
- **A5. Ad-network and analytics benchmarks:** reports from AppLovin, Unity/ironSource,
  Liftoff, Moloco, Adjust, AppsFlyer and GameAnalytics that break out the puzzle genre or
  SEA. Topics: retention, eCPM by country and format, ad placement.
- **A6. Difficulty and onboarding research:** peer-reviewed literature on dynamic
  difficulty adjustment (DDA) and flow, and FTUE and tutorial research for casual games.
- **A7. National digital data:** DataReportal country reports, GSMA, Opensignal and
  Ookla, StatCounter, IDC/Counterpoint/Canalys country releases, Cable.co.uk data
  pricing, and e-Conomy SEA (Google/Temasek/Bain).
- **A8. Payments:** Google Play payment methods by country (Play Console help), World
  Bank Findex 2025, central bank statistics, and the payments chapter of e-Conomy SEA.
- **A9. Regulation (primary texts first):**
  - **Store policy as a primary source for all five markets:** the Google Play
    Developer Program Policy (odds disclosure for randomized items, the Families policy
    and ads in Families apps, Data safety), plus the App Store Review Guidelines for the
    secondary platform.
  - **Vietnam:** Decree 147/2024/ND-CP and related rules on electronic-game licensing,
    who administers them after the 2025 ministry reorganisation, and whether a foreign
    publisher may publish directly.
  - **Philippines:** relevant game or content rules, and the Data Privacy Act
    (RA 10173).
  - **Thailand:** the PDPA, and any rules on games or content.
  - **Malaysia:** the Online Safety Act 2025, the PDPA, and content classification.
  - **Indonesia:** the open items listed under Run C.
  - **Sources:** official gazettes and ministry sites first. Law-firm summaries from
    the firm's own free website serve as corroboration. Lexology articles that require
    registration, and subscription translations of Vietnamese law, are
    `gated — not accessed`.
- **A10. Localization:** localization vendors and academic sources on adapting mobile
  games to SEA languages and cultures, and guidance on localizing store listings.

## Inclusion criteria
- **Recency:** published 2022–2026, for all questions including Q1. Older sources only for
  foundational academic constructs (flow, DDA) or regulatory history, labelled as such.
- **Format label (required on every block-puzzle claim):** each claim takes exactly one of:
  - `endless-grid`: score-chasing placement, e.g. 8x8 or 10x10, wood-block;
  - `level-grid`: placement with levels or an adventure mode;
  - `sliding/jam`: colour-block or block-jam movement puzzles;
  - `tetromino`;
  - `mixed/unspecified`.

  Where a vendor's genre figure is used, also record whose taxonomy it is (Sensor Tower,
  AppMagic, GameRefinery/Liftoff, and so on). Figures from different taxonomies are
  never summed, or compared as one population.
- **Regulation currency (Q10):** a rule counts if it is *in force as of the access
  date*. Record each rule's status and the date it was checked. Every regulatory
  implication is marked "confirm with local counsel before launch".
- **Translation rule (Q10):** a primary text not in English is cited from its official
  gazette or ministry source. A reading made by machine translation is labelled
  **machine-translated** and capped at Medium, unless a law-firm summary corroborates it.
- **Negative-finding rule (Q10):** where no specific rule is found, record the sources
  and search path checked and label the finding **absence not confirmed**. Never state
  it as "no regulation applies".
- **Scope labels:** every figure is labelled with its scope: the country, **SEA proxy**,
  **APAC proxy** or **global proxy**. A proxy is never stated as a country fact. Data
  is labelled **all-genre** or **puzzle-genre** unless it is specific to block puzzles.
- **Method stated:** a market figure needs a named firm and a stated method, or it is
  Low at most. Modelled figures are labelled **modelled estimate** and capped at Medium
  unless corroborated. Projections are labelled **forecast**.
- **Vendor bias:** these are flagged **vendor-sourced**:
  - ad-network and SDK claims about ad tolerance, ad placement and retention;
  - publisher self-reports;
  - vendor case studies.

  Benchmarks drawn from a vendor's own client base are labelled not market-representative.
- **Single-title rule:** a postmortem, case study or press figure about one game is
  labelled **single-title**. A genre-level claim needs evidence from at least two titles
  from at least two publishers. Several sources about the same title count as one title.
  Single-title evidence may appear in an implication only as a labelled case.
- **Single-wave rule:** every claim drawn from one survey wave or one vendor dataset
  counts as one source, even across questions. The synthesis names each question whose
  answer rests on a single wave or a single dataset.
- **Academic:** peer-reviewed (journal or conference), or a reputable preprint labelled
  as such.
- **Secondary press:** admissible only when it quotes a traceable primary source.
- **Independence:** High confidence needs ≥2 independent sources. Two articles quoting
  one report count as one.
- **Read status:** a claim read only from a search snippet is capped at Medium. A source
  marked `gated — not accessed` is never cited as support.
- **Inference labelling:** any sentence in a design implication that does not trace to
  an `evidence.md` claim is labelled **design inference**. It never carries a confidence
  above its weakest supporting claim. A claim quarantined in `evidence.md` may not
  reappear anywhere in an implication, including its headline.
- **IP boundary:** sources are used to understand the genre. The synthesis describes
  mechanics and patterns. It never uses one game's specific art, levels or branding as
  a template.

## Success criteria (what "done" looks like)
- Every answerable question (Q1–Q11) has ≥2 independent verified sources in
  `evidence.md`, or an explicit `Partial` / `Unanswered` coverage entry that gives the
  reason.
- Every claim carries an honest confidence label, its `[S#]` or `[prior: S#]` IDs, its
  scope labels, and a format label where it is about block puzzles.
- Refuted or weak claims are quarantined and are never promoted to findings.
- The synthesis ends in **structural design implications** that cover all four
  decisions. A decision may instead be declared under-evidenced, with the gap carried to
  `## Evidence gaps for primary research`. The synthesis may also end with a
  **"No-Go: Low Research Leverage"** verdict if a decision yields no structural
  implication.
- Each implication (`F#`) names at least one Structural Lever from `coverage-contract.md`:
  - **Loop and meta:** Core Interaction Paradigm, Flow Topology.
  - **Monetization placement:** Flow Topology (where ads and IAP sit in the loop) and
    Core Interaction Paradigm (opt-in vs forced).
  - **Onboarding and difficulty:** Time-to-Aha, Cognitive Load.
  - **Country and launch:** the per-country table and any ranking are decision support,
    carried as evidence inside an `F#`. That `F#`'s lever is either Flow Topology
    (payment, age-gating and localization paths per market) or Time-to-Aha (device
    floor, size of the first download). A ranking by downloads or eCPM alone is not an
    `F#`.
- Regulatory findings (Q10) enter only as constraints inside an implication, never as
  standalone findings.
- The synthesis includes a per-country comparison table (PH, VN, TH, MY, ID) covering
  Q6–Q10, with an explicit cell for every gap and the Indonesia cells marked as
  prior-study cells.

## Principal Researcher review
**Mode A, 2026-12-15. Verdict: approve-with-fixes.**

Strengths:
- the plan is built around the four decisions;
- Q12 is deferred honestly;
- the method note is candid that Q2–Q4 are design questions literature can answer only
  second-hand;
- the rules on scope, vendor bias, single titles and gated sources answer the
  predecessor's peer-review weaknesses;
- the plan is split into three runs.

All five must-fixes are applied:
- **M1:** Q10 changed to `Partial`, with a real primary-source path: Google Play and App
  Store policy as primary sources, the translation, negative-finding and registration
  rules, the Vietnam licensing questions, and Indonesia pointed at the prior study's
  open items.
- **M2:** block-puzzle format labels and taxonomy recording added. Q2 and Q4 are now
  answered separately for endless and level-based formats.
- **M3:** reused prior evidence inherits its peer-reviewed state and quarantine.
- **M4:** inference-labelling and single-wave rules added.
- **M5:** single-title rule strengthened to require two titles from two publishers.

All ten should-fixes are applied:
- **S1:** Q7 changed to `Partial`, with RAM/storage and install size added.
- **S2:** `Answerable?` cells normalised to "Partial — what is missing".
- **S3:** Q3 slimmed, Q8 narrowed to eCPM, payer behaviour moved to Q9.
- **S4:** Q5 narrowed to new evidence, with prior medians reused.
- **S5:** soft-launch market practice added to Q6, and the lever mapping for decision 4
  stated.
- **S6:** store platform stated as an assumption to confirm.
- **S7:** No-Go exit added.
- **S8:** source hygiene for data.ai, Naavik, Lexology and GameRefinery.
- **S9:** date range unified at 2022–2026.
- **S10:** "first-session goal" defined in Q4.

**User approval:** approved 2026-12-15. Store platform confirmed: Google Play primary, iOS secondary.

> Next: run `/gather-evidence` to run the deep-research harness over this plan and
> write the verified evidence.md + sources.md, before /synth-findings.
