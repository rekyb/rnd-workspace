# Research Plan: SEA Puzzle Mobile Game Player Profile

- **Status:** Approved (Principal Researcher approve-with-fixes, all fixes applied; user approved 2026-12-19)
- **Type:** litreview
- **Goal it serves:** an evidence-based player profile for mobile puzzle games in ID, PH, VN, TH and MY (block puzzle in focus) to inform the target audience and age rating, theme and art direction, ad targeting, and monetization fit of the user's block-puzzle game.
- **Store platform:** Google Play primary, iOS secondary (carried over from the prior SEA studies).

## Decisions this study informs

A player profile is descriptive. Under the workspace mandate it yields a structural `F#` only where it **amends a named prior finding**; a persona card, demographic table or theme list alone is decision support, never an `F#`. Each decision's path and its likely verdict are stated here, before gathering.

1. **D1 — Target audience and age rating.** **The one decision with a clear structural path.** Prior SEA F4 and F7 and growth F2 (which absorbed growth F3) are each written as conditional on the audience decision: the age-screen exceptions to the play-first first board, and "contextual ads only for players under the threshold or of unknown age … conditional on the audience decision" (growth SYNTHESIS, F2). Resolving that conditional decides whether an age-screen node, a consent node and a contextual-only ad path exist in the first-run flow. **Lever:** System Architecture & Flow Topology. **Amends:** prior SEA F4, prior SEA F7, growth F2.
   - **D1 is partly a legal test the team's own choices feed.** PP Tunas Art. 4(2) treats any one indicator as sufficient, and three are the operator's own choices: ads aimed at children, design elements appealing to children, and substantial similarity to products proven to be used by children [prior-SEA]. Google Play Families also says child-oriented imagery can affect Google's audience assessment [prior-SEA]. So **D2 (theme and art) and D3 (ad targeting) are inputs to D1**, not only separate decisions.
   - **Conservative default, stated now:** if child play is not determinable from literature, treat the game as **mixed-audience**: a neutral age screen, and contextual ads only for under-threshold or unknown-age players, per the prior Families and PP Tunas claims. Whether *our* game is "likely accessed by children" is a legal self-assessment for counsel plus the team's D2 and D3 choices; literature supplies base rates only.
2. **D2 — Theme and art direction.** Visual style and tone are surface-level under the mandate. **Expected verdict: `No-Go: Low Research Leverage`**, with the profile carried as decision support. Exceptions that would make it structural: (a) the theme becomes the meta and return structure, amending prior SEA F2; (b) the D2 → D1 coupling above, which is recorded under D1.
3. **D3 — Ad targeting and creatives.** Audience targeting and platform choice are media-buying parameters; growth F1 and F2 already own the creative → store page → first board path. **Expected verdict: decision support** (No-Go for an `F#`), unless a segment needs a different path topology (for example a per-segment custom store listing that lands on a different first board), which would amend growth F2.
4. **D4 — Monetization fit.** Monetization design is out of scope and prior SEA F5 owns its topology. D4 can **inform** F5 but not redesign it. **Expected verdict: decision support**, unless the profile amends F5; the one plausible amendment is a parental-consent purchase path for minors, which runs through D1.

## Research questions

Each question has a stable ID, carried into `evidence.md` claims and the synthesis coverage table. IDs are never renumbered and never reused. See `.claude/references/coverage-contract.md`.

**Note on method:** player profiles here come from third-party surveys (online panels skew urban, younger and more connected), market-intelligence audience estimates (modelled), ad-platform audience insights (self-interested) and academic motivation research (rarely SEA). The study describes what is published; it cannot describe the players of a game that does not exist. Where a prior study already verified a sub-answer, it is reused and not re-gathered; each `Method` cell says which part is reuse and what the gather run targets.

| ID | Question | Decision | Method that will answer it | Answerable by this study? |
|---|---|---|---|---|
| Q1 | What is the age and gender mix of mobile puzzle players, per market and (where it exists) per puzzle sub-genre, block included? | D1, D3 | **Reuse:** Indonesian gender direction for casual and puzzle preference [prior-ID]. **Gather (Run A):** age bands and gender for puzzle players in all five markets, ID age split; angles A1, A2, A3. | Partial — gender direction exists for ID only; age bands for puzzle players per market are likely thin; block-specific demographics likely No. |
| Q2 | How many children (under 13) and teens (13 to 17) play mobile games, and puzzle games in particular, in each market; is block puzzle a child-likely genre? | D1 | **Reuse:** PP Tunas and Families indicators and age rules [prior-SEA]. **Gather (Run A, first):** angle A4 (child-online sources) and angle A10 (national probability surveys). | Partial: genre-level child-play base rates, if any, from child-online and national sources. Block-specific child play: likely No. Whether *our* game is "likely accessed by children" is a legal self-assessment that literature cannot decide; it goes to counsel plus the team's own D2 and D3 choices. |
| Q3 | What income, urban/rural and device profile do puzzle players have? | D1, D4 | **Reuse:** device floor, networks, payment rails and Findex account ownership [prior-SEA][prior-ID]. **Gather (Run A):** any puzzle- or casual-player income and urban/rural split; angles A2, A3. | Partial — puzzle-specific income figures: likely No. Device floor from prior reuse; income and urban/rural likely all-gamer or all-population only. |
| Q4 | Why do people play mobile puzzle games, and do motivations differ by age or gender? | D1, D2 | **Reuse:** Jakpat 2025 play reasons and the Semarang idle-time context [prior-ID]. **Gather (Run B):** puzzle-specific motivation research, global and SEA; angles A5, A6. | Partial — motivation models are global (often Western) and partly self-selected samples; SEA puzzle-specific motivation evidence is likely thin. |
| Q5 | When, where and how long do puzzle players play? | D1, D4 | **Reuse:** Indonesian time of day and day of week [prior-ID]; SEA regional session medians (GameAnalytics: about 5.5-minute sessions, 4.09 sessions a day, all-genre) [prior-SEA]. **Gather (Run C):** puzzle-specific figures and figures for PH, VN, TH, MY only. | Partial — SEA figures are mostly all-genre self-report; puzzle session data is global vendor data. |
| Q6 | How does puzzle-player spending compare with all gamers, how do puzzle players feel about rewarded versus forced ads, and what do PH, VN, TH and MY players spend? | D4 | **Reuse:** Indonesian IAP incidence and spend brackets [prior-ID]; ad-load effects [prior-SEA]. **Gather (Run C):** puzzle-vs-all spend, rewarded-vs-forced ad attitudes, non-ID spend; angles A2, A3, A7. | Partial — payer and spend data are vendor or panel; puzzle-specific SEA spend likely No. |
| Q7 | Which themes, settings and visual styles appear among, and are preferred by, puzzle players, including local SEA themes? | D2 (→ D1) | **Reuse:** Ramadan, Tet and Songkran windows and motifs, Thai cultural sensitivity [prior-SEA]; the growth handoff's note that the local-theme differentiator is "analyst opinion only". **Gather (Run B):** angles A6, A8. | Partial: theme prevalence and stated preference, labelled by construct. Measured player response: No, deferred to the Q10 creative test. |
| Q8 | What is the age and gender make-up of each platform's audience per market, and is there puzzle-player-specific media use? | D3 | **Reuse:** per-market platform ad reach (DataReportal Digital 2026) [prior-GR]. **Gather (Run C):** age and gender breakdown of platform audiences per market; any puzzle-player media-use data; angles A2, A9. | Partial — age and gender splits per platform exist in DataReportal-type sources (ad audiences, not users); puzzle-player media use is likely survey-level only or No. |
| Q9 | Are there distinct puzzle-player segments, and how large is each? Hypotheses to test, not frames: an older, relaxation-seeking segment; a younger, challenge-seeking segment; an idle-time filler segment. | D1, D2, D3 | **Gather (Run B):** angles A5, A6, A1. | Partial — segmentation models are vendor or global and mostly drawn from match-3, word or merge players; SEA sizes likely No; block-specific segments likely No. |
| Q10 | How will *our* concept's theme and core land with each segment in the five markets? | D1, D2 | Concept survey, playtest, creative test | **No — deferred to a concept survey and playtest once a concept exists.** Literature cannot measure reactions to an unbuilt game. |

## Provided corpus
- None yet; all sources are to be found. The user may put PDFs or free reports behind sign-up forms into `corpus/` (gitignored).
- **Prior studies reused** (verified claims, not re-gathered; claims keep their post-peer-review labels; prior quarantined claims stay quarantined; prior `references.md` R# items are **not** reusable evidence and must be re-gathered as S# before citing):
  - `[prior-ID: S#]` (S1 to S210): `research/2026-12-15-indonesia-casual-mobile-gamer-behavior/evidence.md`. Reused for Q1 (gender direction: Jakpat 2023 and 2025, Rakuten Insight 2022), Q3 (devices), Q4 (play reasons, Semarang idle-time sample), Q5 (time of day, day of week), Q6 (IAP incidence, spend brackets).
  - `[prior-SEA: S#]` (S1 to S229): `research/2026-12-15-sea-casual-block-puzzle-games/evidence.md`. Reused for Q2 (PP Tunas Art. 4(2) indicators, Google Play Families, VN under-18 rules, TH data minors), Q3 (devices, networks, payment rails, Findex), Q5 (SEA regional session medians), Q6 (ad-load effects), Q7 (seasonal windows and motifs, Thai sensitivity).
  - `[prior-GR: S#]` (S1 to S178): `research/2026-12-18-sea-block-puzzle-game-growth/evidence.md`. Reused for Q8 (DataReportal Digital 2026 platform reach for all five markets).
- **Known quarantined items the gather run will meet again (stay quarantined unless re-verified at a primary):** Niko Partners "about 43% of SEA gamers are women" and its 2020 "49% of Indonesian mobile gamers are women"; the Snapcart casual/puzzle gender split; Rakuten snippets that were not read at source [prior-ID quarantine list].
- **Source identity:** the Jakpat 2025 wave (reported with n = 590, 1,203 and 811 across its releases) is **one source** across Q1, Q4, Q5 and Q6, with its 15-to-44 age floor recorded.

## Harness runs
Three runs, so that no single run spreads thin. All write into one `evidence.md`.
- **Run A, who plays (Q1 to Q3).** Q2 first, because it feeds D1, the one decision with a clear structural path.
- **Run B, why and what appeals (Q4, Q7, Q9).**
- **Run C, play, spend and media (Q5, Q6, Q8).** Gather only what the reuse does not cover.

## Search angles
- **A1. Market-intelligence audience data:** free summaries of Newzoo, Niko Partners (SEA and female gamers), Sensor Tower audience and demographic posts, AppMagic, data.ai archive; Statista free pages. Never pay or register.
- **A2. Country gamer surveys:** Jakpat and Populix (ID), Rakuten Insight (ID, PH, VN, TH, MY), Decision Lab and Q&Me (VN), YouGov (TH, MY, PH), Milieu Insight (SEA), Kantar and Google gaming reports for SEA. Local-language terms: "survei pemain game puzzle" and "survei gamer perempuan" (ID); "khảo sát người chơi game" (VN); "ผลสำรวจเกมเมอร์" (TH); "tinjauan pemain permainan mudah alih" and "kaji selidik pemain game" (MY); "survey ng mga manlalaro ng mobile games" (PH).
- **A3. Ad-platform audience insights:** Meta / Facebook Gaming genre and audience reports (puzzle player studies; likely pre-2022, label "outside window"), Think with Google APAC gaming insights, TikTok for Business gaming audience reports, AppLovin, Unity and ironSource player reports. Flag vendor interest.
- **A4. Children and teens, child-online sources:** UNICEF and ECPAT SEA reports, Disrupting Harm country reports (note: they sample internet-using children aged 12 to 17 and cover all online activities, not game genres), national child online surveys, Google Play Families documentation. Indonesian terms: "anak bermain game online survei", "penggunaan gawai anak".
- **A5. Player-motivation research:** Quantic Foundry gamer motivation model and puzzle-genre posts (label **self-selected, not representative**); academic work on casual and puzzle motivation (self-determination theory, uses and gratifications), including SEA academic journals (Garuda, ThaiJO, MyCite, Philippine e-journals).
- **A6. Puzzle-genre analyses:** GameRefinery / Liftoff genre motivation data, Deconstructor of Fun, Naavik, Mobilegamer.biz, AppMagic blog on puzzle audiences and themes.
- **A7. Spending and ad attitudes:** AppsFlyer, Adjust, GameAnalytics payer data; Deloitte and AdMob player surveys; SEA consumer surveys on in-app spending and attitudes to ads.
- **A8. Theme and art:** analyses of puzzle theme and art trends, store-listing studies, case material on locally themed SEA casual games (for example Google Play Best Made in Indonesia picks). Record construct per claim.
- **A9. Media use per market:** DataReportal 2026 age and gender audience breakdowns, We Are Social, platform usage by age and gender per market.
- **A10. National probability surveys (Q2):** BPS (Indonesia: Susenas / Statistik Telekomunikasi), PSA (Philippines), GSO (Vietnam), Thai NSO household ICT survey, DOSM (Malaysia ICT use). Check whether each actually reports gaming by age, including school-age children, before relying on it.

## Inclusion criteria
- **Recency:** published 2022 to 2026; older material only if labelled "outside window" and never stated as current. Motivation models older than 2022 may be admitted as foundational constructs, labelled as such.
- **Method stated:** a survey figure needs a named firm, sample size, sample frame (online panel, age range, country) and fieldwork date; without them it is Low at most. Online-panel samples are labelled **online panel** (urban, connected skew). Self-selected samples (for example Quantic Foundry) are labelled **self-selected, not representative**.
- **Scope labels:** country, **SEA proxy**, **APAC proxy** or **global proxy**; **all-gamer**, **casual**, **puzzle-genre** or **block-specific**. A proxy is never stated as a country fact; an all-gamer figure is never stated as a puzzle-player fact.
- **Sub-genre label:** `puzzle sub-genre: match-3 | word | merge | sort | block | other`. **A sibling sub-genre's audience figure is never stated as a block-puzzle fact.**
- **Construct labels:** state what was asked (plays, prefers, top genre, spent time on). Figures measuring different constructs are never combined or ranked against each other (the prior-ID lesson on "casual" vs "puzzle" preference). For themes (Q7), a second construct label is required: `prevalence | stated preference | measured response`, never mixed across claims.
- **Age bands:** record each source's age floor (13+, 15+, 16+, 18+); a source with an 18+ floor is never used to estimate under-18 play.
- **Vendor bias:** ad-network, platform, attribution and panel-vendor claims are flagged **vendor-sourced** with the vendor's interest; a single vendor's client-base or own-audience metric is capped at Med, and at Low when no second source agrees. Same-owner groups count as one source: AppLovin + Adjust; Unity + ironSource; Liftoff + Vungle + GameRefinery; Sensor Tower + data.ai; Google (Think with Google, AdMob, Play); Meta (Facebook Gaming, Instagram); TikTok + Pangle; Mobvista + Mintegral. A platform's report on its own audience is capped like any vendor claim.
- **Single-wave rule:** one survey wave or dataset counts as one source across questions.
- **Independence:** High needs at least two independent sources; two articles quoting one survey count as one.
- **Read status:** snippet-only reads are capped at Med; gated sources are never cited as support.
- **Children:** child-play figures must state the age range measured and the method (parent-reported vs child-reported).
- **Inference labelling:** any sentence in a design implication that does not trace to an `evidence.md` claim is labelled **design inference**; quarantined claims never reappear.
- **IP boundary:** themes and styles are described at genre level; no specific game's art or characters are used as a template.

## Risks
- **Online-panel skew:** most SEA gamer surveys are online panels (urban, younger, better connected), so the profile may miss rural and lower-income players. Mitigation: label every panel figure; use national statistics (A10) for population context.
- **Puzzle-specific scarcity:** much published data is all-gamer, and most puzzle-audience data is match-3, word or merge. Mitigation: construct, scope and sub-genre labels; the no-transfer rule.
- **Child data:** surveys rarely include under-16s by genre. Mitigation: A4 and A10, age-floor labels; an honest `Unanswered` for the child question is acceptable and triggers the conservative default stated under D1.
- **Vendor self-interest:** platform audience reports favour their own channels. Mitigation: vendor labels, same-owner grouping and caps.
- **Per-market thin spots:** Malaysia had no Sensor Tower spotlight in the prior SEA study; Thailand's sources are mostly in Thai; Vietnam's ban on cross-border game provision makes its profile secondary until a publisher route exists.
- **The profile may move no lever:** D2, D3 and D4 are expected to end as decision support or No-Go (see Decisions); this is an acceptable outcome, not a failure.

## Success criteria (what "done" looks like)
- Every answerable question (Q1 to Q9) has at least two independent verified sources in `evidence.md`, or an explicit `Partial` / `Unanswered` coverage entry with its reason. Q10 stays deferred.
- Every claim carries an honest confidence label, its citation IDs, and its scope, sub-genre, construct, age-floor and sample labels.
- Refuted or weak claims are quarantined and never promoted to findings; the known prior quarantined items stay quarantined unless re-verified at a primary.
- The synthesis includes a **per-country profile table** (ID, PH, VN, TH, MY) with an explicit cell for every gap and prior-study cells marked; every cell carries construct, age-floor and sample labels. **The table is decision support and never an `F#`.**
- **A Go verdict for any decision needs an `F#` that names the prior finding it amends** (prior SEA F2, F4, F5, F7; growth F1, F2) and its Structural Lever, using the canonical lever names (System Architecture & Flow Topology; Cognitive Load & Mental Models; Value Delivery & Time-to-Aha; Core Interaction Paradigm). Decisions the profile does not move record `No-Go: Low Research Leverage`, with the profile result carried as decision support. Split verdicts are recorded per decision in the README, for example `- **Verdict:** Go (D1); No-Go: Low Research Leverage (D2, D3, D4)`.
- D1's child-audience answer is stated plainly, including "not determinable from literature" if that is the result, with the conservative default stated under D1.

## Principal Researcher review
**Mode A, 2026-12-19. Verdict: approve-with-fixes.**

Strengths noted: Q10 deferred honestly; the method note says what panels, modelled data and vendor reports cannot show; the persona-card risk anticipated with split-verdict wording ready; inclusion criteria carry the prior lessons (construct labels, age floors, single-wave rule, vendor caps, child-play method); no `Answerable?` cell overclaims `Yes`; scope boundaries against the two closed SEA studies stated.

All five must-fixes applied:
- **M1:** each decision's structural path named as an amendment to a prior finding (D1 amends prior SEA F4, F7 and growth F2 on Flow Topology); D2 expected No-Go; D3 and D4 expected decision support unless they amend growth F2 or prior SEA F5; success criterion that a Go needs an `F#` naming the prior finding it amends; canonical lever names.
- **M2:** D1 reframed as partly a legal test fed by D2 and D3 (PP Tunas Art. 4(2) indicators, Families imagery); Q2's `Answerable?` rewritten; the conservative mixed-audience default stated now.
- **M3:** sub-genre label and the no-transfer rule added; Q9's segments reworded as hypotheses to test.
- **M4:** Q4, Q5, Q6, Q7, Q8 and Q1 narrowed to what the prior studies did not verify; reuse completed in `## Provided corpus`; each `Method` cell names reuse vs gather.
- **M5:** Q7 construct mismatch fixed: prevalence and stated preference only; measured response deferred to the Q10 creative test; theme construct label added.

All ten should-fixes applied:
- **S1:** `## Harness runs` added (A: Q1 to Q3, Q2 first; B: Q4, Q7, Q9; C: Q5, Q6, Q8).
- **S2:** quarantine carry-forward named; Jakpat 2025 as one source with its age floor; prior R# not reusable; prior S# ranges stated.
- **S3:** angle A10 (national probability surveys) added for Q2; Disrupting Harm's sampling noted.
- **S4:** same-owner list extended (Google, Meta, TikTok + Pangle, Mobvista + Mintegral); own-audience reports capped.
- **S5:** Quantic Foundry labelled self-selected; Meta puzzle studies labelled likely outside window.
- **S6:** Malay and Filipino terms and Indonesian child-play terms added.
- **S7:** per-market thin spots added to `## Risks`.
- **S8:** Q3's `Answerable?` rewritten.
- **S9:** D4 informs prior SEA F5 but cannot redesign it.
- **S10:** the per-country table declared decision support, with construct, age-floor and sample labels per cell.

**User approval:** approved 2026-12-19.

> Next: run `/gather-evidence` to run the deep-research harness over this plan and
> write the verified evidence.md + sources.md, before /synth-findings.
