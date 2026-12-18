# Research Plan: SEA Block-Puzzle Game Growth — Market Trajectory and Player Acquisition

- **Status:** Approved (Principal Researcher approve-with-fixes, all fixes applied; user approved 2026-12-18)
- **Type:** litreview
- **Goal it serves:** Evidence on growth for casual block-puzzle games in the five SEA markets, in two senses: the market's trajectory (to inform the genre and format choice) and how games in the genre acquire players (to inform the launch and growth plan). The user has no game yet.
- **Store platform:** Google Play (Android) primary, iOS secondary, carried over from the SEA block-puzzle study (user decision, 2026-12-15).

## Decisions this study informs

1. **D1 — Genre and format choice:** whether block puzzle has growth room in the five
   markets, and which format (endless-grid, level-grid, sliding/jam, mixed) is growing.
   The prior SEA study's F1 already fixed the core (a turn-based 3-piece placement core,
   with a level layer as a separately testable mode). Market trajectory cannot create a
   new core interaction paradigm; at most it confirms, qualifies or forks F1's format
   choice.
2. **D2 — Launch and growth plan:** which acquisition channels and which
   soft-launch-to-scale path a small team with no existing game and no UA budget can
   use, and what the player's path from ad or store page to the first board must look
   like.

## Research questions

Each question has a stable ID, carried into the `evidence.md` claims and the synthesis
coverage table. IDs are never renumbered and never reused; a dropped question becomes a
`Withdrawn` row. See `.claude/references/coverage-contract.md`.

**Note on method:** "growth" here is measured by third parties. Download and revenue
trajectories are modelled estimates from market-intelligence firms, and the prior SEA
study found the main free trend sources form-gated. UA economics (CPI, ROAS, payback)
come almost entirely from ad networks and attribution vendors whose data is their own
client base. The study can describe what is published; it cannot measure the user's own
acquisition costs, which exist only once creatives or a build are tested.

### Part A — Market trajectory (D1)

| ID | Question | Decision | Method that will answer it | Answerable by this study? |
|---|---|---|---|---|
| Q1 | How have block-puzzle downloads and revenue (IAP, and ad revenue where published) moved over 2022–2026, globally and in the five markets, separately per format? Is the trend growth, plateau or decline? | D1 | Run A: angles A1, A2, plus gated reports the user supplies to `corpus/` | Partial — global or SEA puzzle-genre waves possible. **Per-format, per-country trend likely No**; expect single snapshots only. Ad revenue is rarely published. |
| Q2 | How have the puzzle sub-genres that share block puzzle's player or core (sort, screw, sliding/jam) moved over the same period, and where does block puzzle sit among them (rising, flat, falling)? Word and merge only if a single source covers them alongside block. | D1 | Run A: angles A1, A3 | Partial — global proxy will carry most of it. **Per-country sub-genre trend likely No.** |
| Q3 | How concentrated is the block-puzzle market (share held by the top title or top publishers)? What saturation or headroom signals are published (new-title chart entries, analyst calls)? Puzzle CPI trend is answered under Q5, not here. | D1 | Run A: angles A1, A3 | Partial — concentration likely one snapshot; **change over time likely No**. "Headroom" is analyst opinion, labelled as such. |
| Q4 | How did block-puzzle and adjacent puzzle titles that entered the charts in 2022–2026 get there: time from launch to chart entry, publisher type (indie, studio, publisher-backed), the channel credited (paid UA, organic, featuring, social), and the differentiator credited (format, theme, mechanic)? | D1, D2 | Run A: angles A2, A3, A4 | Partial — **chart-entry timing likely No** (chart history is gated); publisher type and credited channel from postmortems and chart-composition analyses only. Survivorship bias: failures are undocumented. |

### Part B — Player acquisition (D2)

| ID | Question | Decision | Method that will answer it | Answerable by this study? |
|---|---|---|---|---|
| Q5 | What does paid user acquisition cost for puzzle and casual games in the five markets: CPI by country, platform and genre; the trend over 2022–2026; and the published LTV, ROAS or payback benchmarks against which a campaign scales? What minimum budget do practitioners cite for a test or a scale campaign? | D2 | Run B1: angles A5, A6 | Partial — per-country puzzle CPI is vendor-sourced and often gated; ROAS and payback benchmarks are vendor client-base data; budget figures are practitioner opinion. |
| Q6 | What organic channels are documented for casual and puzzle games, and what share of installs do they deliver: store search and ASO (including localized store listings), Google Play editorial featuring and programs open to SEA developers (Indie Games Festival, Accelerator, Best of awards), pre-registration, and the effect of ratings and reviews on store conversion? | D2 | Run B2: angles A6, A7 | Partial — organic install shares are vendor-sourced; the effect of featuring is reported per title; Google Play program eligibility is answerable from first-party pages. |
| Q7 | How do puzzle games use ad creatives and store pages to acquire players: creative formats (video, playable); creative testing before or during production (CPI or "market" tests on a concept with no build); the gap between what the creative or store page shows and the first session ("fake" or misleading ads) and its documented effect on retention and uninstalls; rating prompts and their effect on store conversion; and store and ad-network policies on misleading creatives? (Absorbs the new items from withdrawn Q10.) | D2 | Run B1: angles A5, A8 | Partial — creative-to-retention effects are vendor case studies; pre-production CPI testing is practitioner practice, not measured. Policy text is answerable from first-party pages. |
| Q8 | What social, creator and community channels are documented for casual games in the five markets: TikTok and short-video organic reach, creator or influencer campaigns (cost and reported effect), referral and share loops inside games, and community platforms? | D2 | Run B2: angles A6, A9 | Split — **platform reach per country: Partial** (DataReportal). **SEA creator cost and effect: likely No** (vendor case studies only). In-game share loops: little measured evidence. |
| Q9 | What publishing routes are open to a developer with no game: hybrid-casual and puzzle publishers that fund prototypes or run CPI tests (including SEA and Vietnamese publishers), the deal terms published (revenue share, KPI gates), and the prototype-to-test-to-scale gates they state (CPI, D1, D7, playtime, ROAS thresholds)? | D2 | Run B2: angles A3, A10 | Partial — publishers' KPI thresholds are self-published marketing; deal terms are rarely public. |
| Q10 | *(Which in-product growth mechanisms are associated with installs or re-engagement: store-page-to-first-session path, rating prompts, share and invite, re-engagement, re-targeting?)* | — | — | **Withdrawn — first-session and return design were answered by the prior SEA study (F2, F4, F8).** Its new items moved: rating prompts and the store-page match to the first board into Q7; share and invite into Q8; the Android 13+ notification permission into Q11 as a constraint. ID retired, not reused. |
| Q11 | What regulation and store policy that is **new to this study** constrains acquisition in the five markets and on the two stores: advertising and influencer-disclosure rules; consent and data rules that bind attribution and ad tracking (PDP laws, Android Privacy Sandbox, Apple ATT); the Android 13+ notification permission; and store policy on ads and deceptive behaviour? Items already in the prior SEA study (VN Decree 147 including advertising an unlicensed game, PP Tunas, Google Play Families, MY draft Sub-Code) are reused as `[prior-SEA]` cells, not re-gathered. | D2 | Run C: angle A12 | Partial — primary texts are in local languages; absences are recorded as "absence not confirmed". |
| Q12 | How will *our* concept acquire players: its CPI, store conversion, creative performance and organic pull in the five markets? | D2 | CPI or creative test, store listing experiment, soft launch | **No — deferred to a pre-production creative/CPI test once a concept exists, then to soft-launch data.** Literature cannot predict the cost of acquiring players for an unbuilt game. |

## Provided corpus
- None yet; all sources are to be found. The user may put PDFs or reports in `corpus/`
  (gitignored), including free reports behind a sign-up form the harness cannot reach.
- **Run A precondition:** before Run A starts, ask the user to download the form-gated
  free reports into `corpus/`. Those known from the prior SEA study: Sensor Tower *State
  of Mobile 2026* [prior-SEA: S203], the AppMagic Casual Report [prior-SEA: S206], and
  the GameAnalytics benchmark report [prior-SEA: S213]; plus earlier waves of the same
  series where available (State of Mobile 2023–2025, Sensor Tower SEA reports 2022–2024).
  Without them, Q1–Q3 run on press summaries and the fallback rule applies.
- **Prior studies reused** (verified claims, not re-gathered):
  - SEA block-puzzle study, `research/2026-12-15-sea-casual-block-puzzle-games/evidence.md`
    (S1–S229), cited as `[prior-SEA: S#]`. Reused for: the Q1 2025 Sensor Tower SEA and
    country downloads and sub-genre ranks, the block subgenre IAP size, the format
    taxonomy, SEA eCPM, payment rails, and the per-country regulation (Q11 baseline).
  - Indonesia study, `research/2026-12-15-indonesia-casual-mobile-gamer-behavior/evidence.md`
    (S1–S210), cited as `[prior-ID: S#]`. Reused for: Indonesian download and revenue
    figures, the hyper-casual to hybrid-casual shift, the install-size proxy, and
    Indonesian regulation.
  - Reused claims keep the labels, corrections and quarantine status they had *after*
    each study's peer review. Claims quarantined there stay quarantined here. The SEA
    study's declared CPI gaps (no readable current PH CPI; PH CPI +88% claim at Low) are
    carried as the starting point for Q5, not re-asserted.
  - **Prior `references.md` items (R#) are not reusable evidence.** They validated
    labelled rationales only (for example the ID study's R7, AppsFlyer 2024, Android CPI
    +48%). Re-gather any such item into `evidence.md` as an S# before citing it.

## Harness runs
Four runs, so that no single run spreads thin. All four write into one `evidence.md`.
- **Run A, market trajectory (Q1–Q4).** Watch for time-series gaps: the prior studies
  hold one quarter (Q1 2025) of SEA ranks, so a trajectory needs earlier and later waves
  of the same series. **Fallback rule:** a series with only one wave is a level, never a
  trend, and the trend cell for it goes to `Unanswered` with its reason.
- **Run B1, paid acquisition and creatives (Q5, Q7).** The most vendor-dependent run.
- **Run B2, organic, social and publishers (Q6, Q8, Q9).**
- **Run C, acquisition-specific regulation and policy (Q11).** Only rules new to this
  study; product regulation is reused from the prior studies.

## Search angles
- **A1. Market intelligence, time series:** Sensor Tower SEA and State of Mobile reports
  across waves (2022 to 2026), AppMagic blog and quarterly reports, GameAnalytics,
  Naavik (free articles), Statista free pages, DianDian Data. Query for the same series
  across years so trends compare like with like. data.ai is historical only. Never pay or
  register; gated reports are listed as `gated — not accessed` unless the user supplies
  them to `corpus/`.
- **A2. Chart-composition analyses:** published analyses of Google Play top-free and
  top-grossing charts per country over time, and new-entrant lists (serves Q1 and Q4).
- **A3. Analyst and practitioner write-ups:** Deconstructor of Fun, Mobilegamer.biz,
  PocketGamer.biz (blocked by an ISP filter in the prior study; use mirrors or syndicated
  copies only where they are the same article), GameRefinery/Liftoff blog, Naavik, Game
  Developer, free GDC Vault talks; publisher interviews with block and puzzle studios.
- **A4. Developer postmortems:** indie and studio postmortems of puzzle launches
  (Reddit r/gamedev only where a post cites figures, developer blogs, conference talks),
  labelled single-title and self-reported.
- **A5. UA and creative benchmarks:** AppsFlyer (Performance Index, State of Gaming App
  Marketing), Adjust, Liftoff Mobile Gaming Apps Report, Moloco, AppLovin, Unity/ironSource,
  Mintegral, TopOn, Sensor Tower ad intelligence, SocialPeta/AppGrowing (free summaries)
  for CPI by country and genre, ROAS, creative trends.
- **A6. Organic and ASO:** AppTweak, MobileAction, AppFollow, SplitMetrics, Google Play
  Console help (store listing experiments, custom store listings, pre-registration,
  ratings, in-app review API), Google Play Academy, Think with Google APAC.
- **A7. Google Play programs and featuring:** first-party pages for Indie Games Festival
  (Asia/SEA editions), Indie Games Accelerator, Best of Play awards, Best Made in
  Indonesia; reported effects on featured titles.
- **A8. Creative and misleading-ad policy:** Google Ads and Google Play policy on
  misrepresentation, ASA (UK) rulings on mobile-game ads as a documented reference
  point, ad-network creative policies; academic or press studies on "fake" game ads.
- **A9. Social and creator channels in SEA:** TikTok for Business APAC and gaming case
  studies, creator-marketing vendors with SEA data, e-Conomy SEA, DataReportal per
  country for platform reach. Search in local languages too, for example "harga
  endorse TikTok game" / "rate card KOL" (Bahasa Indonesia), "giá KOL TikTok game"
  (Vietnamese), "ราคา influencer เกม" (Thai).
- **A10. Publishers:** first-party pages of hybrid-casual and puzzle publishers (Rollic,
  SayGames, Homa, Supersonic, Voodoo, CrazyLabs, Azur, and SEA/Vietnamese publishers
  such as iKame, Amanotes, OneSoft) stating their prototype or test process and KPI gates;
  press on deal terms.
- **A12. Acquisition-specific regulation and policy** (A11 retired with Q10; its Android
  13+ notification-permission part moved here):
  - **Store and platform policy (primary):** Google Play Developer Program Policy (ads,
    deceptive behaviour, User Data), Google Ads policy, Android Privacy Sandbox status,
    Android 13+ notification permission, Apple ATT and App Store Review Guidelines.
  - **Per market:** ID (advertising and influencer rules, UU PDP consent for tracking);
    PH (Ad Standards Council, influencer disclosure, Data Privacy Act); VN (Advertising
    Law and its amendment on influencers, PDP Law consent); TH (CPB advertising rules,
    influencer disclosure, PDPA); MY (Communications and Multimedia Content Code
    advertising provisions, PDPA). Search in local languages too, for example "aturan
    endorsement influencer iklan" (ID), "quy định quảng cáo người có ảnh hưởng" (VN),
    "กฎหมายโฆษณา อินฟลูเอนเซอร์" (TH).
  - **Sources:** official gazettes and ministry sites first; law-firm summaries from the
    firm's own free site as corroboration; registration-gated pages are
    `gated — not accessed`.

## Inclusion criteria
- **Recency:** published 2022–2026. For trajectory questions (Q1–Q3), each data point
  carries its period; a trend needs at least two waves of the **same** series from the
  same firm. Points from different firms are never joined into a trend line. A single
  wave is a level, not a trend.
- **Data period:** UA figures date fast (CPI moves quarter to quarter). Every UA claim
  records the period its data covers, not only the publication date.
- **Format label (required on every block-puzzle claim):** exactly one of
  `endless-grid`, `level-grid`, `sliding/jam`, `tetromino`, `mixed/unspecified`, as in
  the prior study. Vendor genre figures also record whose taxonomy it is; figures from
  different taxonomies are never summed or compared as one population.
- **Revenue stream label:** every revenue figure is labelled **IAP only**, **ad only**
  or **IAP + ad**. An IAP-only figure is never used to judge an ad-funded title (the
  prior study's Theme 2 lesson).
- **Scope labels:** country, **SEA proxy**, **APAC proxy** or **global proxy**. A proxy
  is never stated as a country fact. **all-genre**, **casual**, **puzzle-genre** or
  block-specific.
- **UA metric definitions:** CPI, CPA, ROAS and payback are recorded with their
  definition as the source states it (paid only vs blended, D7 vs D30 ROAS, iOS vs
  Android, which ad network). Figures with different definitions are never compared.
- **Method stated:** a market figure needs a named firm and stated method, or it is Low
  at most. Modelled figures are labelled **modelled estimate** and capped at Medium
  unless corroborated. Projections are labelled **forecast**.
- **Vendor bias (sets confidence, not only a label):**
  - Ad-network, attribution, ASO-tool and publisher claims are flagged
    **vendor-sourced**; benchmarks from a vendor's own client base are labelled **not
    market-representative**.
  - A vendor client-base UA metric (CPI, ROAS, payback, organic share) is capped at
    **Medium**, and at **Low** when only one vendor reports it.
  - Vendors under one owner count as one source: AppLovin with Adjust; Unity with
    ironSource; Mobvista with Mintegral; Liftoff with Vungle; Sensor Tower with data.ai.
  - Where the vendor gains from the claim (an ad network on paid-UA ROAS, an ASO tool on
    organic lift, a publisher on its own KPI gates), the direction of that interest is
    recorded next to the claim. A publisher's stated KPI gate is **self-published**.
- **Single-title and survivorship:** a postmortem, case study or press figure about one
  game is labelled **single-title**. A genre-level claim needs at least two titles from
  at least two publishers; several sources on one title count as one. Any "how
  successful games grew" claim states that failures are undocumented.
- **Single-wave rule:** one survey wave or one vendor dataset counts as one source,
  across questions. The synthesis names each question resting on a single dataset.
- **Academic:** peer-reviewed, or a reputable preprint labelled as such.
- **Secondary press:** admissible only when it quotes a traceable primary source.
- **Independence:** High confidence needs at least two independent sources; two articles
  quoting one report count as one.
- **Read status:** a claim read only from a search snippet is capped at Medium. A source
  marked `gated — not accessed` is never cited as support.
- **Regulation (Q11):** in force as of the access date, with the status and check date
  recorded; machine-translated readings labelled and capped at Medium unless a law-firm
  summary corroborates; absences labelled **absence not confirmed**; every regulatory
  point carries "confirm with local counsel before launch".
- **Inference labelling:** any sentence in a design implication that does not trace to
  an `evidence.md` claim is labelled **design inference** and never carries a confidence
  above its weakest supporting claim. Quarantined claims never reappear in an
  implication.
- **IP boundary:** the synthesis describes genres, channels and patterns. It never uses
  one game's art, creatives, levels or branding as a template.

## Risks
- **Form-gated reports:** the main free trend sources (State of Mobile, AppMagic Casual
  Report, GameAnalytics) were form-gated in the prior study, and PocketGamer.biz was
  blocked by an ISP filter. Mitigation: the Run A precondition and the fallback rule.
- **Vendor dominance in Run B:** nearly every UA figure comes from a firm that sells UA,
  attribution or ASO. Mitigation: the vendor-bias confidence caps and ownership rule.
- **Local-language sources:** Q8 creator pricing and Q11 rules sit largely in
  Indonesian, Vietnamese and Thai. Mitigation: local-language search terms;
  machine-translation labels and caps.
- **Survivorship bias in Q4:** only titles that reached the charts are written up.
  Mitigation: the single-title and survivorship rule; Q4 findings are cases, not rates.
- **Fast-dating UA figures:** a 2023 CPI may not describe 2026. Mitigation: record the
  data period, prefer 2025–2026 data, and never trend across firms.
- **D1 may yield no structural finding** (see Success criteria).

## Success criteria (what "done" looks like)
- Every answerable question (Q1–Q9, Q11) has at least two independent verified sources
  in `evidence.md`, or an explicit `Partial` / `Unanswered` coverage entry with its
  reason. Q10 stays `Withdrawn`; Q12 stays deferred.
- Trajectory claims (Q1–Q3) state their series, firm and periods; no trend is drawn
  across firms; single-wave cells are levels, not trends.
- Every claim carries an honest confidence label, its `[S#]`, `[prior-SEA: S#]` or
  `[prior-ID: S#]` IDs, its scope, stream, format and data-period labels.
- Refuted or weak claims are quarantined and never promoted to findings.
- The synthesis ends in **structural design implications**, each naming at least one
  Structural Lever from `coverage-contract.md`:
  - **D1 (genre and format):** D1 yields a structural implication **only if** the
    trajectory evidence changes or qualifies the prior SEA F1 format choice (for
    example, shifting from an endless-grid core to a level or jam core). It then amends
    F1 as a new `F#` on the Core Interaction Paradigm lever, with the trajectory
    evidence as decision support inside it. If the evidence only ranks markets or
    sub-genres, D1 records **`No-Go: Low Research Leverage`** and the trajectory result
    goes to decision support in the TL;DR. A finding that block puzzle is *saturated*
    is a **business** result, not a research No-Go; the two verdicts are recorded
    separately.
  - **D2 (acquisition):** **Flow Topology** for the player's path only (creative or
    store page → install → first board → return), and **Time-to-Aha** for the fidelity
    between what the creative or store page shows and what the first session delivers.
    The studio's prototype → creative test → soft launch → scale gate sequence, its KPI
    thresholds, channel budgets, deal terms and CPI tables are **decision support**
    carried inside those `F#`s, never a lever and never an `F#` of their own.
- **Split verdicts:** if the two decisions reach different verdicts, the README records
  both, for example `- **Verdict:** Go (D2); No-Go: Low Research Leverage (D1)`.
  `/draft-prd` may cite D2's `F#`s but not a D1 No-Go.
- Regulatory findings (Q11) enter only as constraints inside an implication.
- The synthesis includes a per-country acquisition table (PH, VN, TH, MY, ID) covering
  CPI, organic and social channel signals and acquisition regulation, with an explicit
  cell for every gap and prior-study cells marked. Each CPI cell carries its definition
  and data period; cells with different definitions are not ranked against each other.

## Principal Researcher review
**Mode A, 2026-12-18. Verdict: approve-with-fixes.**

Strengths noted: Q12 deferred honestly; reuse claims verified against the prior studies
on disk; the study fills the UA/CPI gap both prior studies scoped out; strong trend rules
(same series, same firm; IAP-only never judges an ad-funded title); the D1 No-Go risk
stated up front.

All six must-fixes applied:
- **M1:** D1 restated as able to yield a structural implication only by amending the
  prior SEA F1 format choice, else No-Go; a saturation result is a business verdict,
  recorded separately from the research verdict.
- **M2:** the studio gate sequence taken off the Flow Topology lever; Flow Topology kept
  for the player's path, Time-to-Aha for creative-to-first-session fidelity; the gate
  sequence and KPIs are decision support.
- **M3:** Q1 and Q3 `Answerable?` rewritten for gated trend sources; Run A precondition
  (user supplies gated reports to `corpus/`) and the one-wave fallback rule added.
- **M4:** vendor-bias rule now sets confidence (Medium cap, Low for a single vendor),
  same-owner vendors count as one, and the vendor's interest is recorded.
- **M5:** Q10 withdrawn (answered by prior SEA F2/F4/F8); rating prompts and the
  store-page match folded into Q7, share loops into Q8, the notification permission into
  Q11; angle A11 retired.
- **M6:** Run B split into B1 (Q5, Q7) and B2 (Q6, Q8, Q9).

All ten should-fixes applied:
- **S1:** Q4 marked chart-entry timing likely No; angle A2 moved to it.
- **S2:** Q2 narrowed to sort, screw and sliding/jam; per-country trend likely No.
- **S3:** Q8 `Answerable?` split by platform reach and creator cost.
- **S4:** puzzle CPI trend removed from Q3, answered under Q5.
- **S5:** prior `references.md` R# items must be re-gathered as S# before citing.
- **S6:** `## Risks` section added.
- **S7:** local-language search terms added to A9 and A12.
- **S8:** split-verdict README form stated.
- **S9:** Q11 limited to rules new to this study; prior items reused as `[prior-SEA]`.
- **S10:** CPI cells carry definition and period, and are not ranked across definitions.

**User approval:** approved 2026-12-18.

> Next: run `/gather-evidence` to run the deep-research harness over this plan and
> write the verified evidence.md + sources.md, before /synth-findings.
