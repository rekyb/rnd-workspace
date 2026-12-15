# Research Plan: Indonesian Casual Mobile Gamer Usage Behavior

- **Status:** Approved (Principal Researcher approve-with-fixes, fixes applied; user approved 2026-12-15)
- **Type:** litreview
- **Goal it serves:** Evidence on how Indonesian casual mobile gamers play, pay, and what they play on, to decide genre, session/loop design, monetization model, and device targets for the user's own casual game.

## Research questions

Each question gets a stable ID, carried into `evidence.md` claims and the synthesis
coverage table. See `.claude/references/coverage-contract.md`.

| ID | Question | Decision it informs | Method that will answer it | Answerable by this study? |
|---|---|---|---|---|
| Q1 | Which casual sub-genres (puzzle, match-3, merge, idle/tycoon, word, casual sim, hyper-casual) lead Indonesian downloads, active users, and revenue? How has that mix shifted 2021–2026, and how dense is the competition (local vs foreign publisher share) per sub-genre? | Genre | Run A: angles A1, A2 | Partial. Free sources give download and top-chart genre composition. Revenue and active-user splits by casual sub-genre for Indonesia are mostly paywalled and will appear only as all-genre or SEA-proxy figures. |
| Q2 | Who is the Indonesian casual mobile player (age, gender, region, urban/rural, income band), and how does that profile differ from midcore players? | Genre, all | Run A: angles A1, A3 | Partial. National gamer demographics are published (APJII, market-intel summaries). A casual-vs-midcore split and income bands are rarely published for Indonesia. |
| Q3 | Which themes, settings, and localization factors (Bahasa Indonesia, local culture, religious and seasonal content such as Ramadan/Lebaran) are documented as associated with casual game adoption or engagement in Indonesia? | Genre | Run A: angles A2, A6 | Partial. Expect qualitative and case-level evidence (localization studies, Ramadan/Lebaran event coverage), not measured adoption effects. Low-to-medium confidence. |
| Q4 | Why do Indonesian casual players play (relaxation, filling idle time, social connection, competition, rewards), as measured by motivation or uses-and-gratifications studies? | Genre, loop | Run A: angle A6 | Partial. Indonesian motivation / uses-and-gratifications studies exist, but their samples skew to students and midcore titles. Motivation data not drawn from casual players is labelled all-genre. |
| Q5 | When, where, and how long do they play: session length, sessions per day, time-of-day peaks, and play contexts (commute, waiting, before sleep)? | Loop | Run A: angles A1, A4, A6 | Partial. Indonesia-specific session length and frequency is rarely free. Expect SEA or global casual benchmarks (labelled proxy) plus self-reported play contexts. |
| Q6 | What retention and churn patterns apply to casual games in Indonesia/SEA (D1/D7/D30 benchmarks, the top stated uninstall reasons)? | Loop, device | Run A: angle A4 | Partial. Retention benchmarks are published by genre at global or APAC level, rarely for Indonesia plus casual. Uninstall reasons come from survey or vendor data. |
| Q7 | How do Indonesian casual players respond to ads vs in-app purchases: rewarded-video acceptance, interstitial tolerance, Indonesia eCPM by ad format, payer conversion, typical IAP transaction size in IDR, ARPU/ARPPU? | Monetization | Run B: angles A1, A4, A5 | Partial. Ad-format attitudes and eCPM come mostly from vendors (flagged vendor-sourced). Payer conversion and ARPPU for Indonesian casual games are mostly paywalled. ARPU is available only as all-genre modelled estimates. |
| Q8 | Which payment rails do players use for in-game spend (e-wallets such as GoPay/OVO/DANA, carrier billing, Google Play balance/vouchers, top-up resellers), and what share of players are unbanked or card-less? | Monetization | Run B: angles A5, A3 | Partial. The payment rails used for game spend are well documented. The unbanked/card-less share is population-level (Bank Indonesia, World Bank Findex), not player-level, and is labelled so. |
| Q9 | What device and network constraints do players have: Android vs iOS share, price tier and RAM/storage distribution, 4G coverage, data-quota behaviour and per-GB data cost, sensitivity to install/download size (install conversion vs APK size; global data labelled proxy), and preference for offline play? | Device | Run B: angle A3 | Partial. Device, OS, price-tier and network data are well covered. Stated preference for offline play has little data. |
| Q10 | What regulatory constraints apply to a casual game shipped in Indonesia: game age-rating rules (IGRS / Permenkominfo 2/2024), electronic-system-operator (PSE) registration, and rules touching loot boxes, gambling-like mechanics, and child users? | Monetization, launch | Run B: angle A7 | Yes |
| Q11 | How will Indonesian players respond to *our* specific game concept, loop, and price points? | Genre, loop, monetization | Concept test, usability test, or soft-launch A/B | **No. Deferred** to a usability study or soft-launch test once a concept exists. Literature can describe the market, not predict how an unbuilt game will be received. |

## Provided corpus
- None yet; all sources are to be found. Before `/gather-evidence` runs, the user may put
  PDFs or reports into `corpus/` (gitignored). That includes form-gated free reports the
  harness cannot reach (see A1/A4).

## Harness runs
The harness runs twice to avoid shallow, single-source coverage across ten questions.
Both runs write into one `evidence.md`.
- **Run A, play behaviour:** Q1–Q6.
- **Run B, pay and constraints:** Q7–Q10.

## Search angles
- **A1. Market intelligence (free tiers and press summaries):** Newzoo, Sensor Tower,
  data.ai (now part of Sensor Tower), Niko Partners, GameAnalytics, and Statista free
  pages. Example queries: "Indonesia mobile games market report 2024/2025", "Indonesia
  casual game downloads genre". Use only free summaries, blog posts and press releases;
  never pay or register for a paid tier. Free reports behind an email form are out of
  the harness's reach, so no details are entered on anyone's behalf. List them in
  `sources.md` as `gated — not accessed`; the user can then add them to `corpus/` as
  `provided` sources.
- **A2. Top charts and genre composition:** published analyses of the Indonesian Google
  Play top-grossing and top-free charts by genre, coverage of Indonesian-made casual
  hits, and local vs foreign publisher share.
- **A3. National digital and device data:** the APJII internet-user survey, BPS
  Statistik Telekomunikasi, the Google–Temasek–Bain e-Conomy SEA report, GSMA Mobile
  Economy Asia Pacific, Opensignal/Ookla Indonesia reports, StatCounter device share,
  and per-GB data-price comparisons.
- **A4. Ad-network and analytics benchmarks:** AppsFlyer, Adjust, AppLovin, Unity
  (ironSource), Liftoff and Google AdMob reports that break out Indonesia or SEA for
  casual/hyper-casual retention, ad engagement and eCPM. Form-gated reports are handled
  as in A1.
- **A5. Payments:** Bank Indonesia payment statistics, the payments chapter of e-Conomy
  SEA, coverage of the Codashop/UniPin top-up market, Google Play announcements of
  Indonesian payment methods (carrier billing, e-wallets), and World Bank Findex.
- **A6. Academic literature:** Google Scholar, Garuda, SINTA-indexed journals and
  Scopus/OpenAlex, searched in English **and Bahasa Indonesia** (for example "perilaku
  bermain game mobile", "motivasi bermain game kasual", "uses and gratifications game
  mobile"). Covers uses-and-gratifications, motivation, play habits and localization
  studies with Indonesian samples. Record each study's sample (students, genre played,
  n). Studies framed around addiction are not used as evidence of play motivation.
- **A7. Regulation:** primary texts from Kominfo, now Komdigi (Permenkominfo 2/2024 on
  game classification, PSE registration rules, and any child-protection rules issued
  after 2/2024), plus summaries from the Indonesian Game Association (AGI), law firms
  and reputable trade press.

## Inclusion criteria
- **Recency:** published 2021–2026. Earlier sources are used only for regulatory history
  or foundational academic constructs, labelled as such.
- **Pandemic period:** behaviour, session and download data from 2021 to early 2022 is
  labelled **pandemic-period** and is never used alone to establish a 2021–2026 trend
  (Q1, Q5).
- **Regulation currency (Q10):** the test is whether a rule is *in force as of the access
  date*, not when it was published. Record each rule's status and the date it was
  checked. Every regulatory implication is marked "confirm with Indonesian counsel
  before launch".
- **Region:** Indonesia-specific data preferred. SEA-level figures are admissible only
  when labelled **"SEA proxy"** and are never stated as Indonesia fact.
- **Methodology stated:** market figures must come from a named firm that states its
  method or sample (panel, SDK telemetry, store data, survey n). Figures with no stated
  method get **low confidence** at most.
- **Modelled vs observed:** market-size, ARPU and revenue figures from modelled sources
  (for example Statista Market Insights, or Newzoo and Sensor Tower estimates) are
  labelled **modelled estimate**. Projections for years after the access date are
  labelled **forecast** and are never stated as observed. A modelled figure gets
  **Medium confidence** at most unless an observed source corroborates it.
- **Academic:** peer-reviewed (Scopus, or SINTA 1–4) or a reputable university
  repository. Student theses are admissible only as low-confidence support and never
  as the sole source for a claim.
- **Secondary press:** news and blog coverage is admissible only when it quotes a
  traceable primary source. Cite the primary where it can be reached.
- **Independence:** a **high-confidence** claim needs ≥2 independent sources. Two
  articles quoting the same report count as one.
- **Vendor bias:** these are flagged **vendor-sourced**:
  - ad-network and monetization vendors' ad-tolerance claims;
  - SDK vendors' retention benchmarks;
  - top-up resellers' (Codashop, UniPin) claims about their own share and about which
    payment methods are popular.

  Benchmarks drawn from a vendor's own client base are labelled not market-representative.
- **Casual vs all games:** data on "all mobile games" is never stated as casual-specific.
  It is labelled **all-genre** unless the source splits by genre.

## Success criteria (what "done" looks like)
- Every answerable question (Q1–Q10) has ≥2 independent verified sources in
  `evidence.md`, or an explicit `Partial` / `Unanswered` coverage entry that gives the
  reason.
- Every claim carries an honest confidence label and `[S#]` IDs. SEA-proxy, all-genre,
  modelled-estimate, forecast, pandemic-period and vendor-sourced figures are labelled
  as such.
- Refuted or weak claims are quarantined in `evidence.md` and never promoted to findings.
- The synthesis ends in **structural design implications** that cover all four
  decisions (genre, loop, monetization, device). Where evidence is too thin for a
  decision, the synthesis says so and the gap goes to `## Evidence gaps for primary
  research`, which also feeds the deferred Q11.
- Each design implication (`F#`) names at least one Structural Lever from
  `coverage-contract.md`:
  - **Genre:** Core Interaction Paradigm, Cognitive Load.
  - **Session and loop:** Flow Topology, Time-to-Aha.
  - **Monetization:** Flow Topology (where ads and IAP sit in the loop) and Core
    Interaction Paradigm (opt-in rewarded vs forced interstitial).
  - **Device:** Time-to-Aha (download size and first-load time before the first moment
    of value) and Flow Topology (offline and reconnect state transitions).

  Regulatory findings (Q10) appear only as constraints inside a monetization or loop
  implication, never as standalone findings.

## Principal Researcher review
**Mode A, 2026-12-15. Verdict: approve-with-fixes.**

Strengths:
- Every question maps to one of the four decisions.
- Q11 is deferred correctly.
- The proxy, all-genre, independence and vendor-bias rules are strong.

Five must-fixes, all applied:
1. Every `Answerable?` value is now an honest `Partial` with its reason, replacing
   "Yes (expect partial)". Q10 stays `Yes`.
2. Q3 asks about association, not causation. Q6 no longer names one uninstall reason
   in advance.
3. Each decision is mapped to the Structural Levers, and regulation appears only as a
   constraint.
4. A rule labels modelled estimates and forecasts.
5. eCPM and IDR transaction size are now part of Q7.

Should-fixes, all applied:
- install size and data cost added to Q9;
- the regulation currency rule;
- the pandemic-period label;
- handling for form-gated reports;
- Bahasa Indonesia search terms;
- a wider vendor-bias rule;
- a declared-gap option per decision;
- two harness runs;
- competitive density folded into Q1, and user acquisition/CPI put out of scope in the
  README.

The reviewer also flagged a pipeline issue: `/gather-evidence` looks for the heading
`## Key research questions`, but this plan uses `## Research questions`, as the template
does. When the harness runs, it reads the table under the heading that is actually here.

**User approval:** approved 2026-12-15.

> Next: run `/gather-evidence` to run the deep-research harness over this plan and
> write the verified evidence.md + sources.md, before /synth-findings.
