# Synthesis: SEA block-puzzle game growth (market trajectory and player acquisition)

- **Type:** litreview
- **Date:** 2026-12-19
- **Goal:** evidence on growth for casual block-puzzle games in the five SEA markets (Indonesia, Philippines, Vietnam, Thailand, Malaysia), in two senses: the market's trajectory, to inform **D1 (genre and format choice)**, and how games in the genre acquire players, to inform **D2 (launch and growth plan)**. The user has no game yet.
- **Evidence base:** `evidence.md` `## Verified claims` only (191 verified claims across Q1 to Q11; 79 refuted or weak claims reproduced at the end and never used as findings; 55 declared gaps; 29 researcher inferences kept apart from the claims) and `sources.md` (S1..S178, all `found`, accessed 2026-12-18; gated, blocked and HTTP-error rows are never cited as support). Claims reused from the two closed December studies are cited `[prior-SEA: S#]` and `[prior-ID: S#]` and keep those studies' post-peer-review labels. `corpus/` was empty, so the form-gated trend reports named in the plan's Run A precondition were not accessed and the one-wave fallback rule applies throughout Q1 to Q3. Google Play is the primary store, iOS secondary.
- **Verdict:** Go (D2); No-Go: Low Research Leverage (D1).
  - **D2 (acquisition): Go.** Two structural implications on the player's path from ad or store page to the first board and back, both Low after peer review (2026-12-19): creative-to-first-board fidelity, a Med core-gameplay floor plus a Low first-board hypothesis (F1), and the acquisition path as one ordered sequence of states with a 200 MB install threshold (F2). F3 (the order of consent and permission asks) was folded into F2 at peer review and is kept as a retired stub. The UA economics, KPI gates, publisher terms and channel figures are decision support inside them, per `PLAN.md`.
  - **D1 (genre and format): No-Go: Low Research Leverage.** The trajectory evidence ranks sub-genres and describes concentration; it does not change or qualify the prior SEA study's F1 (decide the format first; a turn-based 3-piece placement core with a level layer as a separately testable mode). F1 stands unamended. No `F#` is issued for D1, and `/draft-prd` may not cite D1.
  - **Business read for D1, recorded separately from the research verdict (per `PLAN.md` M1):** block puzzle grew in downloads and IAP globally in 2025, but each block format is led by one title at the top. That the IAP growth signals sit with the adjacent Sort and flow sub-genres by 2026 is researcher inference (Low to Med): it joins a verified Sort series [S4][S3][S2] to a Q3 2026 level [S5] through two differently scoped top-10 lists. The data does not settle whether a new entrant has room (see Theme 3). This is a business judgement for the user, not a research finding.

## TL;DR

- **D1 decision support: block growth is two different markets under one label.** Downloads are led by one ad-only title with an endless-grid core and a level mode (*Block Blast!*: about 356M to 368M installs in 2025, modelled, #1 globally [S2]; #1 in TH and PH and #2 in ID in Q1 2025 [prior-SEA: S10]). The block sub-genre's 2025 IAP spike (about $183M in Sensor Tower's taxonomy via Naavik, after a roughly 2,900% rise) was about 75% one jam title [prior-SEA: S26]; reading the spike as a sliding/jam event is researcher inference from that share. The IAP-only firm figures exclude the endless-grid leader, which sells no IAP [prior-SEA: S34][prior-SEA: S25]. Confidence Med for each level; no per-country, per-format trend exists (one Sensor Tower SEA wave, Q1 2025), so Q1 is `Unanswered` as a trend question and these are levels.
- **D1 decision support: the adjacent growth sits in Sort and flow titles.** Sort grew across three AppMagic waves (x12 in H1 2024, x5.6 in 2024 in Tier-1 West, +116% in 2025) [S4][S3][S2], and by Q3 2026 six of AppMagic's top-10 hybridcasual puzzles by IAP were flow or conveyor games [S5] (Med; IAP only; the x12 and x5.6 waves are Tier-1 West and the +116% has unstated scope). Screw is revenue up, downloads down, with two hits [prior-SEA: S26][prior-SEA: S25].
- **D2: two independent rule-makers set a core-gameplay fidelity floor, and it binds the player's path.** Google Play requires store media that "reflect your app's actual experience" [S78], Google Ads bars ad-to-app inconsistency [S77], and the UK ASA bans game ads that show mechanics not in the game or present a minor mode as core gameplay, with disclaimers not curing the mismatch [S79][S80], while allowing an ad to focus on one part of a game if that part works as shown [S82] (Med for the floor and for its binding force in SEA; UK is a reference point, not SEA law). No traceable figure measures the retention cost of a misleading ad; the circulating 32% vs 14% D1 figure is quarantined as untraceable [S75]. F1 holds every creative to that floor and tests the first board as their shared referent, a Low hypothesis.
- **D2: free store tools have documented mechanics and no published effect sizes.** Pre-registration runs up to 90 days per country with auto-install up to 200 MB on cellular for opted-in devices [S42]; store listing experiments can optimise for pre-registration clicks [S41]; up to 50 custom store listings target countries or keywords [S39][S40] (Med each; first-party). No 2022 to 2026 source gives an organic install share, a featuring lift or an experiment lift for casual games. F2 orders these into one entry path, fed by F1's creative test traffic.
- **D2: paid UA installs cost a fraction of the US level in all five markets and pay back slowly.** Android puzzle CPI in Q3 2026 fell into a $0.22 to $0.29 band (VN, ID, PH) and a $0.61 to $0.69 band (TH, MY), against $4.81 in the US [prior-SEA: S49] (Low; one vendor, one wave; the two-band split is researcher inference); casual D7 ROAS averaged about 5% and Android casual D30 ROAS 15% on one ad network [S27][S29] (Low). The one block publisher that credits a channel credits paid UA run at short-term negative ROI [S15][prior-SEA: S36] (Med that it says so; single-title). For a team with no UA budget, paid scale is decision support for later, not the launch channel (**design inference**, Low).
- **D2: the order of asks around the first board is now a legal and platform constraint.** Android 13+ ships notifications off until a runtime grant, and Google recommends asking in context, later [S175]; Apple bars gating or rewarding tracking consent [S174]; Vietnam's PDPL (in force 1 Jan 2026) treats silence as no consent [S155][S156] (High for in force); Android Privacy Sandbox is deprecated [S169][S170][S171][S172] (High). F2 places these asks as states on the acquisition path after the first board (F3 was folded into F2 at peer review).
- **Biggest caveat.** Nearly every UA, creative and organic figure is vendor client-base data from a firm that sells the channel it measures, capped at Med or Low. Q5's per-country puzzle CPI rests on one AppsFlyer page, Q8's reach on one DataReportal edition, and Q4's block channel credit on one publisher's self-report. Every regulatory point is a literature summary: confirm with local counsel before launch. Q12 (how *our* concept acquires players) is unanswered by design, and Q1 is unanswered as a trend question.

## Research questions — coverage

| Q# | Question | Status | Where answered | Confidence |
|---|---|---|---|---|
| Q1 | Block-puzzle downloads and revenue 2022 to 2026, global and per market, per format; growth, plateau or decline | Unanswered | **Reason:** the question asks for a trajectory, and no trend is verified. Under the plan's one-wave fallback (gated trend reports not accessed; `corpus/` empty) every verified claim is a level: global block growth in 2025 (downloads and IAP, three firms, never joined), one same-series SEA rank trend for one title, one Sensor Tower SEA wave of block sub-genre ranks (Q1 2025). The only cross-wave direction for block ("rose in every wave found") is a researcher inference. Also missing: any MY block data; any method-stated ad revenue; level-grid and tetromino series. **Destination:** `## Evidence gaps for primary research`, row "Per-country, per-format block trajectory". The levels stay as D1 decision support (Verdict, TL;DR, Theme 1); no `F#`, because D1 is `No-Go: Low Research Leverage`. Changed at peer review (2026-12-19) from `Partial`. | Med for the global levels (modelled, one firm each); none for any trend |
| Q2 | Adjacent sub-genres (sort, screw, sliding/jam) and where block sits | Partial | **No `F#` (D1 No-Go).** Decision support in the TL;DR and Theme 2. Global and Tier-1 West sub-genre sizes and stated changes; block is the smallest of Block, Screw and Sort by 2025 IAP in one taxonomy. Missing: any per-country sub-genre trend (`Unanswered` cell); any sub-genre ad revenue. Declared deviation: this `Partial` names the D1 No-Go and its decision-support location in place of an `F#`; contract amendment raised in `## Gaps & caveats`. | Med (global and Tier-1 West proxy, IAP only) |
| Q3 | Concentration and saturation or headroom signals | Partial | **No `F#` (D1 No-Go).** Decision support in the Verdict's business read and Theme 3. Top-title shares (snapshots from three firms, never joined), launch counts and hit rates for non-block sub-genres, labelled analyst opinion. Missing: concentration over time from one firm (`Unanswered`); any SEA-level concentration; block-only launch counts or hit rates. Declared deviation: this `Partial` names the D1 No-Go and its decision-support location in place of an `F#`; contract amendment raised in `## Gaps & caveats`. | Med for snapshots; analyst opinion labelled as such |
| Q4 | How 2022 to 2026 chart entrants got there (timing, publisher type, channel, differentiator) | Partial | F1 (decision support: the credited channel and publisher routes) and F2 (decision support: no organic block-puzzle launch case in the corpus); D1 decision support in Theme 4. Two block cases (one paid-UA self-report, one publisher-backed jam title), a publisher funnel base rate, a non-block postmortem. Missing: launch-to-chart interval for any block title (launch year unresolved); any SEA-headquartered block studio account; any failed-launch postmortem. Survivorship bias stands; no organic block-puzzle case. | Med for what publishers say; Low as evidence of cause |
| Q5 | Paid UA cost: CPI by country and trend, ROAS and payback, minimum budgets | Partial | F2 (decision support: payback, and why the organic path carries the launch); F1 only points to the per-country CPI table. Per-country acquisition table. Android puzzle CPI for all five (one wave), an all-gaming CPI series for 2024 and 2025, casual ROAS from one network. Missing: iOS puzzle CPI for any of the five; a puzzle CPI trend; any SEA ROAS or payback; a dollar test or scale budget. | Low (single vendor per sub-answer) |
| Q6 | Organic channels and their install share; Google Play programs; pre-registration; ratings | Partial | F2. First-party mechanics of experiments, custom listings and pre-registration; program eligibility; ratings direction. Missing: any 2022 to 2026 organic install share for casual or puzzle; any measured lift from listings, experiments or featuring; current Accelerator eligibility. | Med for mechanics; Low for every effect |
| Q7 | Creative formats, pre-build creative testing, creative-to-first-session fidelity, rating prompts, misleading-ad policy | Partial | F1 (core-gameplay floor and first-board hypothesis; creative testing as decision support), F2 (rating prompt placement as the closing step of the path). Creative-format shares, the fidelity principle from two rule-makers, the In-App Review rules. Missing: any quantitative retention, uninstall or rating effect of misleading creatives (the circulating figure is quarantined); a first-party no-build CPI test account; any SEA creative data; ad-network creative policies. | Med for the fidelity floor (Play and Google Ads policies, single-source cap; ASA a UK reference point); Med for prompt rules; Low for format effects |
| Q8 | Social, creator and community channels; share and invite loops | Partial (plan: split) | F1 (creator content carries the fidelity duty and per-market disclosure), per-country acquisition table. **Platform reach: Partial**, all five markets from one dataset. **SEA creator cost and effect for games: Unanswered** (no game rate card or measured effect; destination `## Evidence gaps for primary research`). **Share loops:** definitions only, no measured effect; no current `F#` (destination `## Evidence gaps for primary research`). | Med for reach (one dataset); Low for creators and share loops |
| Q9 | Publishing routes, deal terms and prototype-to-scale KPI gates | Partial | F1 (decision support: the entry routes all ask for real gameplay). Entry routes, self-published gates, challenge terms. Missing: any standard revenue-share, recoup or IP terms; current first-party gates for puzzle with network and geo; whether publishers test in SEA. | Low (self-published) |
| Q10 | *(In-product growth mechanisms)* | Withdrawn | Withdrawn at plan review: answered by prior SEA F2, F4, F8. Its new items moved to Q7, Q8 and Q11. No claims. | n/a |
| Q11 | Acquisition-specific regulation and platform policy new to this study | Partial | Constraints inside F1 and F2 (F3 folded into F2 at peer review, 2026-12-19), and the per-country acquisition table (never a standalone `F#`). Influencer and advertising rules for all five, consent and data rules for all five, platform rules. Missing: primary texts of Law 75/2025, the CMCF Code and Guidelines, EPI and the ASC Code; any ad-ID-specific rule (absence not confirmed in all five); VN influencer penalties. | High for VN Law 75/2025 and PDPL being in force and for Sandbox deprecation; Med elsewhere |
| Q12 | How *our* concept will acquire players (CPI, store conversion, creative performance, organic pull) | Unanswered | Deferred by design in `PLAN.md`: literature cannot price acquisition for an unbuilt game. Destination `## Evidence gaps for primary research` (creative test on the real first board, store listing experiments under pre-registration, soft launch). | n/a |

## Theme 1 — Block growth is real, but downloads and IAP describe two different formats (Q1)

- The three firms define "Block" differently: Sensor Tower 2023 counts only endless-grid line-clear games; Sensor Tower data as used by Naavik for 2025 counts Color Block Jam; AppMagic's Block Puzzle includes Block Blast!, Color Block Jam, Car Jam and Gecko Out. Figures across taxonomies are never compared (confidence: Med) [S1][prior-SEA: S26][prior-SEA: S25]
- Global block downloads rose in every wave found, an aggregate that is researcher inference across three verified levels: Sensor Tower reports a "steady increase" from Q1 2022 to Q1 2023 with revenue declining [S1]; downloads rose 39.4% in 2025 in Sensor Tower's taxonomy [prior-SEA: S26]; AppMagic calls Block Puzzle the fastest-growing hypercasual sub-genre of 2025 in revenue and downloads [S2]. Different definitions, so a direction signal, not one series (confidence: Med for each underlying claim; the aggregate is researcher inference) [S1][prior-SEA: S26][S2]
- The 2025 IAP spike sits with sliding/jam titles (researcher inference from the share figures that follow): Block IAP about $183M after a roughly 2,900% rise with Color Block Jam about 75% of it (Sensor Tower via Naavik) [prior-SEA: S26]; Block Puzzle IAP x12 in H1 2025 [prior-SEA: S21] and $213M in 2025 [prior-SEA: S22] (AppMagic; not comparable with Naavik's figure); Color Block Jam earned $25M in Q1 2025 against $175K in Q4 2024 [prior-SEA: S24] (confidence: Med; IAP only; modelled)
- The endless-grid download leader sells no IAP, so every IAP-only block figure above excludes it (confidence: Med; single-title) [prior-SEA: S34][prior-SEA: S25]
- *Block Blast!* had about 356M to 368M installs in 2025, up from about 216M to 222M in 2024, and was #1 in global downloads (confidence: Med; modelled; single-title) [S2][S15]
- One same-series SEA trend exists, for one title: *Block Blast!* was in the SEA and PH download top 10 in Jan to Aug 2024, then #2 in SEA, #1 in TH and PH and #2 in ID in Q1 2025, and absent from VN's top 10 in both waves (confidence: Med; Sensor Tower SEA series) [prior-SEA: S12][prior-SEA: S10]. A different firm (DianDian) has it in SEA's download top 3 for the year to Q1 2026, with a Vietnam-published listing the fastest-rising game in SEA in Q1 2026 (confidence: Med; not joined to the Sensor Tower series) [prior-SEA: S5]
- One wave of block sub-genre ranks (a level, not a trend): "Puzzle | Block" was #10 in SEA downloads, #7 in TH, #8 in ID, #9 in PH and outside VN's top 10 in Q1 2025, and in no revenue top 10; no MY figure (confidence: Med) [prior-SEA: S10]
- SEA all-genre context, two waves of one series: game downloads fell from more than 2.1B (Q1 2023) to 1.93B (Q1 2025) while IAP rose from about $590M to $625M (confidence: Med) [S9][prior-SEA: S10]
- By Q3 2026, AppMagic's top hybridcasual puzzle by IAP was a flow title (*Pixel Flow!*, Sort in AppMagic's taxonomy), and 6 of the top 10 were flow or conveyor games (confidence: Med; landing page only) [S5]

## Theme 2 — Adjacent sub-genres: Sort sustains growth, Screw narrows, the old trio declines (Q2)

- Sort grew across three AppMagic waves: x12 revenue in H1 2024 [S4], $112M (x5.6) with 178M installs in CY2024 [S3] (both Tier-1 West), and +116% in 2025 (scope not stated) [S2]. Not strictly one series (confidence: Med; IAP only, with AppMagic noting a "quite substantial" ad share missed) [S4][S3][S2]
- In Sensor Tower's 2025 taxonomy, Block (about $183M) < Screw (over $206M) < Sort (about $280M) by IAP; Block downloads rose 39.4% while Screw's fell about 12% (confidence: Med) [prior-SEA: S26]
- Sort spreads revenue: "over a dozen games reliably generating between $5M and $15M annually each" (confidence: Med) [prior-SEA: S26]. Screw has "two meaningfully successful titles" (confidence: Med) [prior-SEA: S25]
- The old puzzle trio (Match-3, Merge-2, Blast) fell from 95% to 80% of puzzle IAP and from above 75% to below 25% of puzzle installs; share is "flowing toward Hybridcasual Puzzles: Sort, Block, and Screw" (confidence: Med) [prior-SEA: S25]. Blast "took a steep nosedive around the start of 2023 and never came back up" (confidence: Med) [S12]
- Hybrid casual was "the only segment that saw meaningful IAP revenue growth (+20% YoY)" in 2025 (confidence: Med; summary of a gated report) [S8]

## Theme 3 — Concentration: one title at the top of each block format; analysts disagree on headroom (Q3)

- Color Block Jam took about 75% of Block IAP in 2025 (Sensor Tower via Naavik), against about 45% for Screwdom in Screw and about 18% for Magic Sort in Sort (confidence: Med) [prior-SEA: S26]; over 80% of global block IAP in Feb to Apr 2025 per another reading (confidence: Med) [prior-SEA: S18]. Snapshots from different firms, never a trend
- On downloads, *Block Blast!* was the only block title in the ID and PH Google Play top-10 snapshots (Feb 2025) and the leader in TH and PH in Q1 2025; a second block title appears only in ID and TH download-growth lists (confidence: Med) [prior-SEA: S6][prior-SEA: S7][prior-SEA: S10]
- Launch volume is high and hit rates low in the adjacent sub-genres: over 2,000 Sort + Block projects launched in H1 2025 [prior-SEA: S21]; in Tier-1 West 2024, 6 of 227 Sort launches (2.6%) passed $50K monthly revenue [S3] (confidence: Med; no block-only figure)
- Analyst opinion, labelled: block is "a ruthless, winner-takes-all monopoly" but "this data doesn't necessarily mean the door is closed" (Naavik) [prior-SEA: S26]; "the first generation is basically exhausted" (endless/score) while "we will keep seeing new hits in the third generation" (themed jams) (Deconstructor of Fun) [prior-SEA: S34]; the hybridcasual puzzle segment is "far from consolidated" (AppMagic) [S5] (confidence: Med that the authors hold these views; no data support)

## Theme 4 — Chart entrants: funded operators, paid UA or publisher scale; failures undocumented (Q4)

*Survivorship caveat: only titles that reached the charts are written up. These are cases, not rates.*

- *Block Blast!*'s publisher credits paid UA: "Block Blast's growth has heavily relied on user acquisition", with "short-term negative ROI for long-term user growth" accepted; organic, TikTok and featuring are not mentioned (confidence: Med that it says so; single-title, self-reported) [S15][prior-SEA: S36]. Its documented TikTok activity is a sponsored tie-in after it was already #1 (confidence: Low) [S16]
- Color Block Jam is publisher-backed (Gybe Games, published by Rollic); first prototype June 2024, a global chart within about 9 to 12 months; credited differentiators are the mechanic and early challenge; no acquisition channel is credited (confidence: Med; single-title) [S18][prior-SEA: S10][prior-SEA: S16]
- Voodoo's funnel: about 1,000 prototypes a year, "only about 0.4%" reach full launch, "just one of them typically becomes a hit" (confidence: Med that Voodoo states it; self-published) [S23]
- A non-block puzzle postmortem: first-test D1 of about 25% hid strong US and weak non-English retention, and localising into 18 languages raised D1 "up to 40%"; trending-IP creatives to cut CPI "didn't bring a positive result" (confidence: Med; single-title; riddle puzzle; 2021 data) [S25]
- *Block Out!* reached AppMagic's hybridcasual puzzle top 10 with 28.9M+ downloads, its UA credited to playables and "AI hooks imitating real-life clips" (confidence: Med; single-title; landing page) [S5]

## Theme 5 — Paid UA in SEA: cheap installs on Android, slow payback, single-vendor levels (Q5)

*Every figure is vendor client-base data, not market-representative. Format for every claim: mixed/unspecified.*

- AppsFlyer Android **puzzle** CPI, Q3 2026: ID $0.26, PH $0.29, VN $0.22, TH $0.61, MY $0.69; no iOS puzzle row for any of the five (confidence: Low; one vendor, one wave) [prior-SEA: S49]
- Adjust all-gaming CPI rose 2024 → 2025 in all five (chart-read; for example TH ≈$0.12 → ≈$0.20) and APAC $0.21 → $0.27 (+29%); global puzzle ≈$0.54 → ≈$0.75 (confidence: Low; platform-pooled; AppLovin-owned vendor) [prior-ID: S210]
- AppsFlyer's Indonesia Android puzzle paid cohort: D1 33.59%, D7 10.37% (confidence: Low) [prior-SEA: S49]. Indonesia paid-cohort payer rate, all gaming: iOS 2.26%, Android 0.45% (confidence: Low) [prior-SEA: S49]
- Casual D7 ROAS averaged 5.7% (APAC 5.3%) on one network [S27]; casual D30 ROAS in 2024 was 47% on iOS and 15% on Android [S29] (confidence: Low; Liftoff group; the 2024 and 2025 editions are not one series)
- A D30 payback test "will have to run at least 60 days" (confidence: Low; practitioner) [S30]
- Puzzle's share of AppsFlyer-measured UA spend fell in Q3 2026 vs Q2 in ID (−46.5%) and VN (−39.0%) (confidence: Low; share, not dollars) [prior-SEA: S49]

## Theme 6 — Organic store tools: documented mechanics, no effect sizes (Q6)

- Google calls organic traffic "usually the largest or second largest source" of listing visits and installs (confidence: Low; 2018 definition page) [S37]
- Store listing experiments test icon, graphics, screenshots and localized descriptions against up to 2 variants, with the target metric settable to install clicks or **pre-registration clicks**, and under-powered results reading "Draw" (confidence: Med) [S41]
- Up to 50 custom store listings, targeted by country, user state or search keyword; one custom listing per country at a time (confidence: Med) [S39][S40]
- Pre-registration: per country, up to 90 days; at launch, opted-in devices auto-install up to 200 MB over cellular (Wi-Fi only from 200 MB to 2 GB); one optional pre-registration reward; conversions counted within 14 days and "isn't guaranteed"; personal accounts created after 13 Nov 2023 must first meet app-testing requirements (confidence: Med) [S42]. Two non-casual cases report about 50% and close to 60% of pre-registrants installing (confidence: Low; 2019) [S43][S44]
- Ratings move store conversion in the same direction in two sources with conflicting sizes (3★ → 4★ about +46% in one 2024 agency dataset; about +89% in a 2015 intent survey) (confidence: Low) [S54][S55][S56]
- Google Play programs open to SEA studios: the Indie Games Accelerator (education and mentorship, no cash or featuring stated; 2024 cohort included studios from ID, PH and VN, none from TH or MY) [S45][S46] and Google Play x Unity (Indonesia) [S38] (confidence: Med). The Indie Games Fund editions found are not open to SEA, and no SEA or Asia-Pacific Festival edition was found (absence not confirmed for 2023 to 2026) (confidence: Med) [S48][S49][S50][S51][S52]

## Theme 7 — Creatives and fidelity: one core-gameplay principle from two rule-makers, no measured retention cost (Q7)

- Puzzle has the highest share of video ads of any genre, 83.5% of creatives; advertisers ran 123 active creatives per month on average (confidence: Med; one vendor dataset; global) [S59]. Playables were about 5% of game creatives in 2025 (confidence: Low) [S60][S61]
- Playables "pre-qualify players for post-click quality" (Sensor Tower) [S64] and vendors report IPM and ROAS lifts in single-advertiser cases (confidence: Low; vendors that sell playable inventory) [S62][S61][S63]
- Unity: read IPM for early creative tests and D7 ROAS at scale; a creative can win on IPM and lose on ROAS when it attracts players the game does not retain (confidence: Med) [S66][S67]. A marketability test decides whether "development should continue" (confidence: Med for the framing; no thresholds) [S32]. Teams should not celebrate a low CPI before retention is proven (confidence: Low) [S69]
- **Two independent rule-makers set one core-gameplay principle:** Google Play requires store screenshots and videos that "reflect your app's actual experience" [S78]; the UK ASA requires mechanics shown to exist in the game, bars presenting a minor mode as core gameplay, and rules that "Not all images represent actual gameplay" small print does not cure a mismatch [S79] (confidence: Med; each rule is single-source capped, they govern different surfaces under different enforcement, and only Google Play binds in the five markets; recalibrated from High at peer review) [S78][S79]
- The ASA applied it to puzzle ads in Nov 2026: a match-3 ad showing elements not in the game was banned, while a cinematic opener followed by real core gameplay was cleared [S80][S81]; a store listing was banned alongside an ad for showing a bonus stage as core gameplay [S81]; the standard covers playable ads and TikTok videos [S82][S83] (confidence: Med; UK)
- Google Ads Misrepresentation disallows "Inconsistencies between the ad and the landing page/app" and enforces by account suspension (confidence: Med) [S77]
- Players of games flagged as fake report "felt manipulation, negative emotions such as frustration and anger"; the authors name gameplay disguise and ruleset distortion among five gaps (confidence: Med; one academic study; no retention figures) [S71]
- For ads shown **inside** games (not UA creatives), one exposure to a disruptive ad feature raised churn 6 to 7%, and casual gamers were 30 to 50% more likely to churn after one (confidence: Med; five non-SEA countries; AdMob co-authored) [S73]
- Google Play's In-App Review API: trigger "after a user has experienced enough"; no pre-question such as "Do you like the app?"; no button to trigger it; a time-bound quota may suppress repeat dialogs (confidence: Med) [S76]

## Theme 8 — Social, creators and share loops: majority reach on three platforms, effects unmeasured (Q8)

- TikTok, Facebook and YouTube carry large ad audiences in all five markets (ad-audience estimates, all-population, Oct 2025; per-market figures in the acquisition table). TikTok is stated against adults, Facebook and YouTube against total population, so "a majority of adults on all three in every market" is researcher inference. Instagram is weak in VN (11.4%) and PH (22.9%); Zalo (VN, 78.3M MAU) and LINE (TH, 56M MAU) are the national messengers (confidence: Med; one dataset) [S84][S85][S86][S87][S88]
- TikTok's SEA game cases are paid launch campaigns by large publishers of non-casual games (confidence: Low; vendor) [S91][S92][S93][S94]. The one casual case pairing creators with a result reports engagement, not installs (confidence: Low) [S95]
- Documented organic TikTok breakouts are single non-SEA titles (one with no SEA country in its top 10 download markets) (confidence: Med; survivorship) [S96][S97]
- Indonesian creator rates (all categories, not games): nano Rp400k to 2M per video (confidence: Low; one vendor) [S100]; Vietnamese KOC and KOL fees, not games (confidence: Low) [S101][S102]
- K-factor is invites per user × conversion per invite, and K > 1 is rare in mobile games; organic uplift from paid campaigns or chart rank is a separate effect (confidence: Low; definitions, no measured game data) [S110][S111][S112]

## Theme 9 — Publisher routes: hyper-casual gates do not fit puzzle; entry is by real gameplay (Q9)

*Every gate is self-published (interest: appearing selective yet attainable).*

- Hyper-casual-era gates: Supersonic CPI under $0.30 with D1 38%+ (2021) [S31]; Voodoo lowered its rule of thumb to 45% D1, 13% D7 and $0.20 CPI [S117] (confidence: Low)
- Voodoo states no minimum thresholds and cites a hit **puzzle** game that launched at US$1.60 CPI, 22% D7 and 30-minute playtime (confidence: Low; survivorship) [S118]. SayGames: "we do not rely on CPI during early evaluation" (confidence: Med as a stated stance) [S119]
- Entry for a team with no live game: SayGames asks for a **gameplay video** (no build) [S120]; Supersonic accepts video footage if the game is not live and lets developers "retain ownership of your IP" [S130]; Homa Lab returns "marketability test results from ad campaigns" [S127] (confidence: Low to Med; self-published)
- Public revenue-share figures are challenge or jam terms only: 55% (CrazyLabs challenge, 2022) [S123][S124] and 50% with a $200,000 prize pool (Homa Jam, 2022) [S126], base not stated (confidence: Med)
- One SEA case: an Indonesian 3D puzzle passed 3M downloads after a publishing deal with an Accelerator mentor (confidence: Low; single-title; first-party) [S46]

## Theme 10 — Acquisition regulation and platform rules (Q11)

*Every point: checked 2026-12-18; confirm with local counsel before launch.*

- Vietnam's amended Advertising Law (Law 75/2025/QH15) took effect on 1 Jan 2026 (confidence: High) [S135][S136][S137]; influencers must disclose advertising before and during promotion, must not promote products "they have not personally used or clearly understood", and bear legal liability (confidence: Med) [S135][S138]. Reused: Decree 147/2024 bars advertising an unlicensed game (confidence: Med) [prior-SEA: S122]
- Malaysia's CMCF Influencer Guidelines apply from 1 Dec 2026: disclosure wherever an influencer received payment or benefit, with "ad", "paid partnership", "iklan" accepted and "sp", "collab" or bio-only disclosure not (confidence: Med; binding force unclear) [S143][S144]
- Thailand's influencer-disclosure amendment is a **draft**, not in force [S145][S146]; the PH ASC influencer clause and an ID influencer statute were not found (absence not confirmed) (confidence: Med) [S148][S149][S152][S153]
- Vietnam's PDPL took effect on 1 Jan 2026 and reaches foreign processors (confidence: High) [S155][S156]; "Silence or non-response is not considered to be valid consent" (confidence: Med) [S155]. Indonesia's PP 33/2026 (from 16 Jan 2027) requires consent separate from general terms (confidence: Med) [S159][S160]. The PH NPC holds a soft opt-in invalid (confidence: Med) [S161][S162]. No ad-ID-specific rule was found in any of the five (absence not confirmed) [S155][S157][S161][S163][S165]
- Android Privacy Sandbox APIs are deprecated and scheduled for removal (confidence: High) [S169][S170][S171][S172]. Play requires the advertising ID in place of other identifiers for ads, zeroed on deletion (confidence: Med) [S173]
- Apple ATT: an untracked device's advertising identifier is all zeros; gating functionality on, or incentivising, tracking consent is not allowed; a pre-prompt explanation is allowed (confidence: Med) [S174]
- Android 13+: notifications are off by default on new installs until the user grants `POST_NOTIFICATIONS`; Google recommends waiting (for example the third or fourth launch) and asking in context from a user action (confidence: Med) [S175]
- Google Play's App Promotion policy makes developers responsible for their ad networks and affiliates (confidence: Med) [S177]

### Per-country acquisition table (PH, VN, TH, MY, ID)

CPI cells carry their definition and data period and are **not ranked across definitions**. The CPI column is Android only: no iOS puzzle CPI was found for any of the five markets (declared gap). Reach is all-population ad audience (DataReportal Digital 2026, one dataset), not gamers. "Prior" marks a cell reused from a closed December study. Every regulatory cell: checked 2026-12-18; confirm with local counsel before launch.

| Market | Android puzzle CPI (AppsFlyer, Q3 2026, "CPI in $", paid vs blended not stated) | All-gaming CPI 2024 → 2025 (Adjust, platform-pooled, chart-read ±$0.02) | Social reach (Oct 2025) and messenger | Organic and program signals | Advertising and influencer rule | Consent and data rule |
|---|---|---|---|---|---|---|
| **PH** | $0.29 (Low) [prior-SEA: S49] | ≈$0.07 → ≈$0.10 (Low) [prior-ID: S210] | Facebook 95.8M (81.9%), TikTok 64.0M (81.8% of adults), YouTube 59.6M, Instagram 26.9M [S85] | 2024 Accelerator: 1 PH studio [S46]; alumni case 10M downloads in a year (Low) [S46]. Creator rates not found. Prior PH CPI +88% claim stays Low and unused [prior-SEA: S32] | ASC self-regulation plus the Consumer Act; influencer label clause **absence not confirmed** [S148][S149] | Data Privacy Act; soft opt-in not valid consent [S161][S162] |
| **VN** | $0.22 (Low) [prior-SEA: S49] | ≈$0.04 → ≈$0.06 (Low) [prior-ID: S210] | Facebook 79.0M (77.6%), TikTok 76.1M (flagged implausible above 100% of adults), YouTube 62.1M, Instagram 11.7M; Zalo 78.3M MAU [S86] | 2024 Accelerator: 3 VN studios [S46]. KOC/KOL fees, not games (Low) [S101][S102] | Law 75/2025 in force (High) [S135][S136][S137]; influencer duties (Med) [S135]; offshore advertisers via a VN provider (Med) [S139]; **prior:** no ads for an unlicensed game [prior-SEA: S122] | PDPL 91/2025 in force (High) [S155][S156]; silence is not consent; penalties up to 5% of revenue for unauthorised transfers [S155]; Decree 356/2025 [S156] |
| **TH** | $0.61 (Low) [prior-SEA: S49] | ≈$0.12 → ≈$0.20 (Low) [prior-ID: S210] | TikTok 56.6M (96.3% of adults), Facebook 51.5M, YouTube 47.2M, Instagram 20.6M; LINE 56M MAU [S87] | 2024 Accelerator: no TH studio [S46]. Creator rates not found | Consumer Protection Act false-advertising rules in force [S147]; influencer disclosure amendment **draft** [S145][S146] | PDPC consent guidelines (explicit consent) [S163][S164]; **prior:** minors under 20 for data consent [prior-SEA: S157][prior-SEA: S158] |
| **MY** | $0.69 (Low) [prior-SEA: S49] | ≈$0.12 → ≈$0.16 (Low) [prior-ID: S210] | TikTok 30.7M (flagged implausible above 100% of adults), YouTube 23.6M, Facebook 23.0M, Instagram 16.1M [S88] | 2024 Accelerator: no MY studio [S46]. Creator rates not found. No block-puzzle market data in any wave (Q1 gap) | Content Code 2022 covers influencers (Med) [S140][S141][S142]; CMCF Influencer Guidelines from 1 Dec 2026 [S143][S144]; **prior:** Gaming Sub-Code draft, effect expected 2027 [prior-SEA: S168] | PDPA right to stop direct-marketing processing [S165][S166]; **prior:** 2024 amendments in force by 1 Jun 2025 [prior-SEA: S173] |
| **ID** | $0.26 (Low); paid puzzle cohort D1 33.59% / D7 10.37% [prior-SEA: S49] | ≈$0.04 → ≈$0.06 (Low); IPM 8.58 [prior-ID: S210] | TikTok 180M (88.9% of adults, volatile), YouTube 151M, Facebook 121M, Instagram 108M [S84] | 2024 Accelerator: 4 ID studios [S46]; Google Play x Unity (Indonesia) [S38]; **prior:** Best Made in Indonesia awards [prior-ID: S26][prior-ID: S28]. Nano creator video Rp400k to 2M (Low; not games) [S100] | EPI self-regulation (Low; machine-translated) [S150][S151]; no Komdigi ad-label rule found (**absence not confirmed**) [S152][S153]; **prior:** ads aimed at children are a PP Tunas indicator [prior-SEA: S185] | UU 27/2022 in force [S157][S158]; PP 33/2026 from 16 Jan 2027, consent separate from terms [S159][S160] |

## Design implications

Each implication names its Structural Lever(s) per `PLAN.md`'s mapping (D2: **Flow Topology** for the player's path from creative or store page to install, first board and return; **Time-to-Aha** for the fidelity between what the creative or store page shows and what the first session delivers). UA economics, KPI gates, deal terms, budgets and CPI tables are **decision support** inside an `F#`, never a lever. Sentences that do not trace to a verified claim are labelled **design inference**. Confidence is no higher than the weakest essential supporting claim. Regulation appears only as constraints. These implications extend, and do not replace, the prior SEA study's F1 (D1 only), F4, F5, F7 and F8, which they cite by name.

**D1 (genre and format): `No-Go: Low Research Leverage`.** No `F#`. The trajectory evidence (Themes 1 to 4) ranks formats and sub-genres and describes concentration; none of it changes the prior SEA F1 core or its format fork. No verified claim at Med or above moves the SEA evidence toward one branch of that fork: the download side points to an endless-grid core with a level mode [prior-SEA: S10], the IAP side to jam titles (global, IAP only) [prior-SEA: S26], prior F1 already holds that fork, and what would tip it is analyst opinion [prior-SEA: S34] and researcher inference. At most the evidence sharpens the fork F1 already asks the user to decide first: the endless-grid side is a downloads market led by one ad-only title, and the sliding/jam side is an IAP market led by one title (**design inference** from Themes 1 and 3). The business read is in the Verdict block at the top of this file. A citing PRD records nothing for D1.

1. **F1 — Creative-to-first-board fidelity: every creative shows real core gameplay that exists in the build (the floor), and the first board is tested as the shared referent of ad, playable, store media and creator video (the hypothesis).**
   - **Lever:** Value Delivery & Time-to-Aha (the hypothesis: the shorter the distance from first open to the state a creative depicts, the sooner the first session confirms what was shown); System Architecture & Flow Topology (creative → store page → install → first board as one path with one referent, not separately authored promises). The floor alone is a creative-production constraint, not a lever; it is carried here because the hypothesis builds on it.
   - **Evidence (floor):** Google Play requires store media that "reflect your app's actual experience" [S78] (Med); Google Ads bars "Inconsistencies between the ad and the landing page/app" and enforces by suspension [S77] (Med); Play holds developers responsible for their ad networks and affiliates [S177] (Med). These bind in all five markets: store surfaces through Play Metadata, ad surfaces only through [S77] and [S177]. The UK ASA sets the same core-gameplay test for ads, applied it to puzzle ads and to a store listing in Nov 2026, cleared a cinematic opener followed by real core play, and applies it to playables and TikTok videos [S79][S80][S81][S82][S83] (Med; UK reference point, not SEA law). Its scope: "an ad may focus on one part of a game, but what it shows must match how that part works" [S82][S83]. The two rule-makers converge on one principle across different surfaces and enforcement (Med; `evidence.md` recalibrated from High at peer review). External corroboration: Apple App Store Review Guideline 2.3 asks that screenshots and previews accurately reflect the app's core experience [ref: R2, see references.md], a second platform owner on iOS store surfaces; it adds corroboration and raises no label. No rule-maker sets a first-board referent; all set a core-gameplay floor.
   - **Evidence (hypothesis):** "first board" appears in no verified claim; the referent rests on the Q7 researcher inference that the first session should deliver the mechanic and difficulty the creative shows. Players of fake-ad games report "felt manipulation, negative emotions such as frustration and anger" [S71] (Med; 15 titles, qualitative, no retention figures). A creative can win on IPM and lose on ROAS when it attracts players the game does not retain [S66][S67] (Med; vendor). Playables are framed as pre-qualifying players [S64] (Low). Mechanism, transferred by inference: expectation-confirmation theory models continued use as a function of confirmed pre-use expectations [ref: R1, see references.md] (online banking, not games). **No traceable quantitative evidence** links a misleading or later-mode creative to lower D1, D7, ratings or uninstalls; the circulating 32% vs 14% D1 figure is quarantined [S75].
   - **Counter-evidence:** a recent block entrant credits its UA to playables and "AI hooks imitating real-life clips" [S5] (Med; single-title; landing page). Thirty interviewed players keep playing games whose ads misrepresent them [S74] (Low; abstract only), with motivations that include curiosity and easy entertainment [ref: R4, see references.md]. "Fakeness is a fluid state" [S71]. A mismatch does not by itself end play, which is why the payoff stays a hypothesis.
   - **Decision support carried here (not levers):**
     - *Creative testing.* The documented sequence is creative → CPI, IPM or CTR → retention and playtime on a prototype → ROAS at scale [S32][S66][S68][S69]; only the first step runs without a build, and a concept test on a creative the first session cannot match measures the creative, not the game (**design inference**). Android puzzle CPI levels for the five markets are in the per-country table (Low).
     - *Publisher entry.* SayGames asks for a gameplay video and Supersonic for video footage when no game is live [S120][S130] (Low to Med); so the publisher route also starts from real gameplay of the first board. Puzzle titles can pass at gates far above hyper-casual CPI bars (US$1.60 CPI in Voodoo's one example) [S118] (Low). Public revenue shares are 50 to 55% challenge terms, base unstated [S123][S124][S126].
     - *Chart entrants.* The one block title that credits a channel credits paid UA at short-term negative ROI [S15][prior-SEA: S36] (single-title); a recent block entrant credits playables and hooks imitating real-life clips [S5] (single-title). That every documented entrant is a funded operator and that failures are undocumented is the Q4 researcher inference: an absence in the sources, not proof.
   - **Recommendation:**
     - Floor: every creative, playable, store screenshot and creator video depicts a mechanic and a board state that exist in the build and work as shown [S77][S78][S177]. This is a creative-brief rule and a PRD constraint row, not a slice.
     - Hypothesis: author creatives *from* the first board, so the depicted state sits at distance zero from first open. The prior SEA F4 scripts the opening tray(s) "so a line clear is reachable within the first few placements and the opening run cannot end in a game over"; a creative may show that reachable clear and never promise a guaranteed one. (**design inference** from the Q7 researcher inference; the prior F4 rule is quoted as written.)
     - Build the playable ad as a slice of the shipped first-board code, so the playable and the first session share one interaction. (**design inference**; vendor framing [S64].)
     - Allow a non-gameplay opener (cinematic or theme) only as clearly separate from gameplay and followed by real core play, the pattern the ASA cleared [S80]. Use a fail-state creative only where the fail state is real gameplay [S80] (the recency-excluded 2020 "70 to 80% of winning creatives show a fail" guidance [S70] is not used).
     - Run any pre-build concept test only on creatives that the planned first session can deliver, read IPM as a creative signal, and do not read it as a game result before a prototype retention read [S66][S69].
     - Brief creators on the real build: Vietnam bars influencers from promoting products "they have not personally used or clearly understood" [S135], and the ASA applies the same standard to TikTok videos [S82] (UK). Creator content is therefore another surface of the same referent, with a per-market disclosure label (see the constraint).
   - **Constraint (Q11):** Google Ads Misrepresentation [S77], Play Metadata [S78] and App Promotion [S177] apply in all five markets. VN: Decree 147/2024 bars advertising an unlicensed game [prior-SEA: S122]; that creatives and creator posts count as such advertising is **design inference** (Decree 147 plus Law 75/2025) and a question for counsel. Law 75/2025 disclosure and liability for creators [S135]. MY: disclosure labels from 1 Dec 2026, not "sp" or bio-only [S143]. TH draft disclosure rule may pass [S145]. A single in-post label set meeting MY's format would cover the stated formats (**design inference**). The creative policies of the ad networks carrying SEA spend are not in the corpus (see `## Gaps & caveats`). Confirm with local counsel before launch.
   - **Validation:** in the soft launch, tag install cohorts by creative and read D1, D7 and first-session length against the **distance from first open to the depicted state** (time, sessions or levels), as a gradient across creatives rather than two arms; a first-board creative is distance zero, and every creative in the test meets the floor. Hold the prior F4 scripted opening stable across arms. Set the primary metric and the minimum detectable effect before launch. The per-creative cohort read is Android-first, because ATT zeroes the identifier of untracked iOS players [S174] (**design inference**). Before that, a moderated playtest in which players see the creative and then play the first session, with a post-session expectation-match question and time to the depicted moment. A Play store listing experiment comparing screenshot sets drawn from the first board against sets drawn from later content, on install clicks.
   - **Confidence:** Low. Med for the floor (Play and Google Ads policies under the single-source cap; ASA a UK reference point; Apple 2.3 external corroboration only); Low for the first-board hypothesis, which no traceable figure measures and which is **design inference**.

2. **F2 — The acquisition path as one ordered sequence of states: per-market store listing → pre-registration → launch-day auto-install (opted-in devices) → first board → consent state at a natural break → value moment → notification ask, with the base install held at or under 200 MB.**
   - **Lever:** System Architecture & Flow Topology (the ordered path from store page to the return step, with the store revisit removed for opted-in pre-registrants and the consent and notification asks placed as states on the path); Value Delivery & Time-to-Aha (no ask stands between install and the first board). The first-run order of consent and notification asks was folded in from F3 at peer review (2026-12-19).
   - **Scope:** Android (Google Play). The evidence holds no iOS auto-install-by-size mechanic; iOS enters this path only through its ATT and consent states.
   - **Dependency on F1:** a team with no live game has one documented traffic source, F1's pre-build creative test. Routing its clicks to a per-market custom listing [S39][S40] with pre-registration open [S42] gives the listing experiment its sample and a pre-registration conversion read; without that traffic, experiments read "Draw" [S41] (**design inference**). "No UA budget" therefore means a small paid test budget.
   - **Evidence (path):** pre-registration mechanics: up to 90 days per country, Play notification at launch, auto-install up to 200 MB over cellular for opted-in devices, one optional reward, 14-day conversion window [S42] (Med). Experiments can target pre-registration clicks, with up to 2 variants and under-powered "Draw" results [S41] (Med). Up to 50 custom listings by country or keyword, with Google advising translation into every language of the target country [S39][S40] (Med). Pre-registrants installed at about 50 to 60% in two non-casual cases [S43][S44] (Low; 2019). Organic is "usually the largest or second largest source" of installs [S37] (Low; 2018). In one non-block riddle puzzle, localising the game raised D1 from about 25% to up to 40% [S25] (Med; single-title; 2021 data; game localisation, not listing localisation, and confounded by country mix: the blended first-test D1 hid strong US and weak non-English retention). Ratings move conversion in one direction with conflicting sizes [S54][S55][S56] (Low). In-App Review rules: after enough experience, no pre-filter question, no button, a time-bound quota [S76] (Med).
   - **Evidence (ask states, folded from F3):** Android 13+ notifications are off by default until a runtime grant; apps targeting 13+ control when the dialog appears; Google recommends waiting and asking in context from a user action [S175] (Med). Apple bars gating or rewarding tracking consent, zeroes the identifier without permission, and allows a pre-prompt explanation [S174] (Med). Play requires the advertising ID for ads and zeroes it on deletion [S173] (Med). Privacy Sandbox is deprecated [S169][S170][S171][S172] (High). VN PDPL is in force [S155][S156] (High) and treats silence as no consent [S155] (Med). ID PP 33/2026 (from 16 Jan 2027) requires consent separate from general terms [S159][S160] (Med). PH: soft opt-in is not valid consent [S161][S162] (Med). TH: explicit consent in practitioner readings [S163][S164] (Med). MY: a right to stop direct-marketing processing [S165][S166] (Med). No ad-ID-specific rule in any of the five (absence not confirmed) [S155][S157][S161][S163][S165]. Reused: Families rules bar AAID transmission for children or unknown-age users [prior-SEA: S181] (Med). External validation, which qualifies the effect of ordering and raises no label: Android runtime permission decisions turned mainly on whether users expected the app to need the permission (157 participants, six weeks, about 84% of requests granted) [ref: R5, see references.md], and rationales shaped decisions more than timing, with upfront rationales strongest and timing's effect limited once a rationale is present (473 participants, mockups) [ref: R6, see references.md]. Neither covers games, SEA or the Android 13 notification permission.
   - **Decision support carried here (not levers):** paid UA pays back slowly (casual D7 ROAS about 5%, Android casual D30 ROAS 15%, one network [S27][S29]; a D30 test needs at least 60 days [S30]), so for a team with no UA budget the organic store path is the only path the team can afford. The corpus holds no case of an organic path carrying a block launch (the Q4 researcher inference: an absence in the sources, not proof), and paid UA is a later, gated decision (**design inference**, Low). Google Play programs open to SEA studios now: the Indie Games Accelerator and Google Play x Unity (Indonesia) [S45][S46][S38]; no featuring effect was found for any title.
   - **Recommendation:**
     - Open pre-registration per full-launch market and run store listing experiments with pre-registration clicks as the target metric, fed by F1's creative test traffic, so the store page is a tested entry node before any player installs. (**design inference** from [S41][S42].)
     - Keep pre-registration out of soft-launch markets, or make it an explicit decision by the user: an open pre-registration in a soft-launch market auto-installs the test build for the launch-day cohort. PLAN and the prior SEA study propose PH and ID as soft-launch markets, pending the user's decision. (**design inference**.)
     - Hold the base install at or under 200 MB, so opted-in pre-registrants on eligible devices auto-install over cellular at launch without a store revisit. Auto-install does not open the game; the prior SEA F4 rule (the first placement comes before any prompt) closes the last step to the first board. This makes the prior SEA F8 first-download budget a hard threshold set by a platform mechanic. (**design inference** from [S42].)
     - Give each launch market its own custom store listing in the local language and localise the first session to match. The prior SEA F7 already localises listings and A/B-tests them with experiments; F2 adds that the listing and the first session share a language, so the path does not switch language at install (**design inference**; the localisation evidence is one confounded non-block title [S25]).
     - Place tracking and ad-personalisation consent as its own state with an active choice, never inside Terms, never pre-ticked and never inferred from silence, at a natural break after the first board (the end of the first run), not straight after the first placement. One module built to the strictest reading (VN, PH, and ID from 2027) serves all five. Do not initialise ad-ID collection or personalised ads before that choice; the prior SEA F5 already keeps interstitials out of the first session, so no first-session ad waits on it. (**design inference** from [S155][S161][S159]; folded from F3.)
     - On iOS, show an explanation before the ATT prompt, offer nothing for consent, and plan iOS acquisition measurement on the assumption that most players are untracked [S174]. Build Android attribution on the advertising ID and an MMP SDK, not on Sandbox APIs [S169][S173].
     - Ask for the Android 13+ notification permission only after a value moment, from a player action that makes the reason plain (for example, after a daily goal is met, or at the third or fourth launch as Google suggests) [S175]. This places the return step's enabling ask after the player has a reason to return. (**design inference** on placement.)
     - For players whose age is under the threshold or unknown, transmit no advertising ID and serve contextual ads only [prior-SEA: S181]; conditional on the audience decision the prior study leaves to the user.
     - Close the path with the single in-app review ask after a completed value moment (a cleared run or a won level), never behind a "Do you like the game?" pre-filter and never on a button [S76]. The quota is time-bound (repeated calls in a short period, for example under a month, may show no dialog), so treat it as one ask per quota window and place it deliberately. (**design inference** on placement; the rules are [S76].)
   - **Constraint (Q11):** a personal developer account created after 13 Nov 2023 must meet app-testing requirements before pre-registration [S42]. Children's Google accounts under 13 are excluded from auto-install [S42]. In VN, whether a pre-registration listing before a licence counts as advertising an unlicensed game [prior-SEA: S122] is a counsel question (**design inference**). Store media must reflect the actual experience [S78] (F1). VN PDPL penalties up to 5% of prior-year revenue for unauthorised cross-border transfers [S155]; ID PP 33/2026 not yet in force on 2026-12-18 [S159]; TH data-consent minority runs to under 20 [prior-SEA: S157]. Confirm with local counsel before launch.
   - **Validation:** store listing experiments on pre-registration clicks per full-launch market, fed by F1's creative test traffic (set the minimum detectable effect in Console before the run, and read a "Draw" as under-powered, not as a null); pre-registration-to-install conversion within 14 days from Play Console; Play Console acquisition reports for the organic search and explore share of installs, since no published share exists; a soft-launch 2×2 of notification-ask timing (first session vs after the third launch) by rationale (shown vs not shown) on grant rate and D7 and D30 return, because a timing null cannot be read without the rationale arm [ref: R6]; a consent-screen comprehension check in the prototype playtest (can players say what they agreed to); per-market counsel review of the consent module before any data processing starts; an A/B of review-ask placement (after the first cleared run vs after the third session) on ratings volume, average rating and D7.
   - **Confidence:** Low. The mechanics are Med (first-party, single-source cap); the ask-state rule inventory is Med, with High for VN PDPL being in force and for Sandbox deprecation; every effect size is Low or absent, and the path's benefit and the order of asks are **design inference**.

3. **F3 — Consent and permission asks sequenced after the first board: retired at peer review (2026-12-19) and folded into F2. The ID is kept and never reused.**
   - **Why retired:** every evidence line is Q11, and `PLAN.md` admits Q11 "only as constraints inside an implication"; this synthesis's own Q11 row said "never a standalone `F#`". The usable-privacy literature places the measurable effect of permission asks mainly in the rationale, which is copy for the Direct Design Track [ref: R5][ref: R6]. The structural content is narrower: where the consent state and the notification ask sit on the path, which is one part of F2's Flow Topology. It is not marked `Unsupported`, because its rule inventory is grounded (first-party pages and law-firm readings; High for VN PDPL being in force and for Sandbox deprecation) and it is not a surface tweak.
   - **Where its content went:** to **F2**: the consent state and its placement (now at a natural break after the first board), the ad-ID initialisation rule, iOS ATT and Android attribution, the notification ask, the under-age and unknown-age rule, the ask-state evidence inventory, the Q11 constraints, and the validation (now a 2×2 of timing by rationale).
   - **For a citing PRD:** record F3 in §2.1 as `Retired upstream` ("peer review folded F3 into F2, 2026-12-19"), and dispose of the content through F2.

## Refuted / weak claims

Reproduced from `evidence.md`; none is used as a finding above.

**Q1**
- [Q1] Block Blast! "crossed 30 million installs per month" from early 2025 (Deconstructor of Fun): no data source named; Low; also quarantined in the prior study. Not used as support. [prior-SEA: S34]
- [Q1] Block Blast! 2025 installs, 368M (AppMagic, full read) vs 356.2M (PocketGamer.biz, snippet, blocked): unresolved; state as a range. [S2][prior-SEA: S207]
- [Q1] Sensor Tower 2023 "Block" (endless-grid, no rotation) vs Sensor Tower 2025 "Block" (includes Color Block Jam) read as one trend: rejected; same firm but different definitions; two levels with a direction signal. [S1][prior-SEA: S26]
- [Q1] AppMagic Q3 2026 full top-10 rank order (Block Out! #2, Magic Sort! #3, Color Block Jam #5): search-summary only, not on the fetched page; Low. [S5]
- [Q1] Indonesia 2025 game downloads: +8% (AppMagic) vs −7.9% (prior-ID, Katadata/Sensor Tower attribution): contradicted; different firms; never joined. [S2][prior-ID: S95]
- [Q1] DianDian Q1 2026 SEA totals (downloads −0.81% QoQ, +8.6% YoY; revenue −0.77% QoQ, +0.9% YoY): search summary only, not re-read; Low. [prior-SEA: S5]
- [Q1] "Puzzle block downloads rose 181% QoQ in SEA, driven largely by Block Blast!" (GameDev Reports, snippet): conflicts with the Sensor Tower PDF's SEA +75.1% (181% is the Thailand figure); likely misattributed. [prior-SEA: S9][prior-SEA: S10]
- [Q1] Block Blast! "Best Puzzle Game, No.1 in 40+ markets": stays quarantined (prior study, vendor press releases).

**Q2**
- [Q2] Puzzle IAP 2025 totals conflict within and across firms: AppMagic $8.2B (Casual Report summary) vs AppMagic $8.7B ("Casual Puzzles in 2026") vs Sensor Tower/Naavik $10B vs Sensor Tower *State of Gaming 2026* summary "$14.4 billion" (ambiguous whether revenue or growth). Likely scope and taxonomy differences; no single puzzle market size is claimed. [prior-SEA: S22][S12][prior-SEA: S26][S8]
- [Q2] Block 2025 IAP, $213M (AppMagic) vs about $183M (Sensor Tower/Naavik): different taxonomies; never compared. [prior-SEA: S22][prior-SEA: S26]
- [Q2] Sort x12 (H1 2024) vs x5.6 (FY2024): different periods of one firm, not a conflict; the FY2025 +116% has unstated scope, so the three are not strictly one series. [S4][S3][S2]

**Q3**
- [Q3] FoxData "Sand Blast" case (clones such as Setris Sand Block Puzzle, Sandy Blocks, Sand Bricks "none broke through"): snippet-only, vendor content; Low; not used. [S13]
- [Q3] "Multiple Block titles near the top of download charts at once is now relatively normal" (Demirel via Mobidictum): snippet only; Low. [S14]
- [Q3] Color Block Jam share 75% / >80% / 84% / about 60% (derived): different firms, taxonomies, periods and bases; never one figure or a trend. [prior-SEA: S26][prior-SEA: S18][prior-SEA: S24]
- [Q3] "376 Screw launches in H1 2025": search summary only; Low. [prior-SEA: S21]

**Q4**
- [Q4] Block Blast! launch year: 2021 (Hungry Studio press release and PocketGamer.biz, snippets) vs 3 Apr 2022 (IGDB via Discord, snippet) vs 23 Sep 2022 (GamePressure, snippet) vs 2022 (AppMagic-based search summary); the 2021 founding year may be conflated with launch. Unresolved; launch-to-chart time cannot be computed. (no S# for the IGDB, GamePressure and summary snippets)
- [Q4] Block Blast! #5 in US 2023 downloads (about 14M, Sensor Tower via PocketGamer.biz): snippet only, page ISP-blocked; Low. The inferred 1 to 3 year climb rests on it. [S17]
- [Q4] Block Blast! 2024 installs: about 216M (AppMagic via Mobilegamer.biz) vs 222M (AppMagic via the 2025 chart): minor conflict within one firm's reporting; unreconciled. [S15][S2]
- [Q4] Global Games Forum interview date: Apr 2025 (prior row) vs 4 Sep 2025 (Run A notes). Unresolved; does not change the content. [prior-SEA: S36]
- [Q4] Color Block Jam "$100m first-year bookings" and "150k/day": headline and podcast snippet only; not used. [S19]
- [Q4] Rollic "1,000 games a month" ideation: headline only, blocked; not used. [S19]
- [Q4] Color Block Jam "close to half, but less than half" of Rollic's business: GamesBeat interview returned HTTP 403; snippet only; not used. (no S#; URL not recorded)
- [Q4] Vita Mahjong "bait and switch" ads (marlvel.ai) and FoxData's creative attribution: single third-party analyses, unread; not used. [S21] (marlvel.ai: no S#)
- [Q4] Block Blast! organic TikTok popularity among teenagers (maf.ad UA blog): third-party observation, snippet only, no figures; not a publisher-credited channel; not used. (no S#)
- [Q4] iKame Screwdom "$3M to $15M per month" labelled "IAP revenue … (IAP + Ads)": internally inconsistent on stream; stream unspecified; never used to judge an ad-funded title. [S20]

**Q5**
- [Q5] PH Android CPI +88% ($0.57 → $1.08): source still ISP-blocked; no underlying firm, period or definition found; stays Low/unverified; never joined to the AppsFlyer or Adjust series. [prior-SEA: S32]
- [Q5] Liftoff 2025 report casual CPI iOS $1.41 / Android $0.14 (Feb 2024–Feb 2025): search snippets only (Statista summary, rocketshiphq); the full report is gated; an implausible 4 to 5x drop from the 2024 edition (iOS $4.83 / Android $0.65) suggests a **methodology change** (2025 edition co-made with Singular). Liftoff 2024 → 2025 is not a trend. [prior-ID: S83][S27]
- [Q5] "D7 ROAS 20–40% healthy; D30 ROAS 80–100%+ signals LTV-positive scaling" (Admiral Media KPI page): snippet only; no genre, region or definition; agency interest; inconsistent in scale with Liftoff's averages. Low, unverified. (no S#; URL not recorded)
- [Q5] Homa Games test gates (hyper-casual CPI < $0.40, D1 > 35%, D3 > 15%; hybrid-casual CPI < $1.0; creative 1–2 days, CPI test 2–3 days) vs another Homa page (CPI < $0.60, D1 > 25%, D0 playtime > 800 s): **conflicting**, snippet-only, page redirects to an unread Notion site, dates unknown. Not used as support. [S36]
- [Q5] Soft-launch staging "technical stage about 100–500 downloads in Tier 3 (India, Philippines), retention stage about 1,000–2,000 in Tier 1": Google Slides deck seen as a snippet, author and date unknown; unverified. (no S#)
- [Q5] "The Philippines is used in about half of soft-launch campaigns": snippet of a 2018 article; outside window. [prior-SEA: S30]
- [Q5] Business of Apps figures (global casual CPI $0.98; casual iOS $2.23 / Android $0.63; NAMER $3.59, EMEA $0.90, LATAM $0.55): second-hand, page not reached, source and period unconfirmed; the $2.23 matches Liftoff 2024's puzzle CPI, suggesting a mislabelled re-quote. Not used. (no S#)
- [Q5] AppsFlyer State of App Marketing in Asia 2025 (Indonesia 7.7%, Philippines 5.3% of UA spend in sample): snippet only; unverified. [prior-ID: S31]
- [Q5] AppTweak median game CPI $4.63 (US Apple Search Ads, 2025): snippet only, US only; not used. (no S#)
- [Q5] AppsFlyer Q3 2026 page internal inconsistency: payer-rate note says "Hypercasual is excluded" while the table shows hypercasual rows; lowers trust in the page's editing (CPI cells unaffected). [prior-SEA: S49]
- [Q5] Liftoff 2024 internal inconsistency: data period Apr 2023–Apr 2024 (methodology) vs Mar 2023–Mar 2024 (CPI page). [S27]
- [Q5] Supersonic's CPI < $0.30 / D1 ≥ 38% used as a current test budget or SEA bar: rejected; 2021, hyper-casual, no budget or geo (kept under Q9 as a labelled out-of-window gate). [S31]

**Q6**
- [Q6] "Featuring requests give more than twice the explore acquisitions; median +106% (about 6,000 events, Nov 2023–Jan 2024, Google data)": found only in an ASO-agency summary attributed to Google; Google primary not located; agency URL not named. Unverified. (no S#)
- [Q6] "Editorially-driven discovery brings one-third of game installs on Google Play" (attributed to Google): third-hand search summary, no primary. Unverified. (no S#)
- [Q6] "Search = 58% of Google Play installs": SEO roundup with no primary cited, snippet only. Unverified. [S57]
- [Q6] "Search = 27% of Google Play installs" across one publisher's 25 games: 2021, single publisher; outside window. [S58]
- [Q6] Rating 3★ → 4★ conversion effect: +89% vs "up to 92%" (Alchemer, two pages, 2015 origin) vs about +46% (NP Digital 2024): conflicting magnitudes; direction agreed, size unknown. [S55][S56][S54]

**Q7**
- [Q7] "Truthful-gameplay ads retain 32% at D1 vs 14% for fake-gameplay ads; D7 11% vs 1.5%": traced via a Segwise blog to an ExpertBeacon article; no original study, method, sample or period. **Untraceable; quarantined.** [S75]
- [Q7] Supersonic creative guidance (four creative variants per marketability test; first 3–5 s decisive; "70–80% of the most successful creatives show a fail situation"; Stacky Dash CPI $0.41 → $0.28): published 26 Dec 2020, outside window; self-published, Unity-owned. Not used. [S70]
- [Q7] "Playables are 13.3% of game ad impressions in 2025, about double 2024" (attributed to Sensor Tower) and Apptica's "playable score 191 in 2025, +16% vs 164 in 2024": search-summary only; the Sensor Tower figure was not found in the readable report text. Unverified. [S64] (Apptica: no S#)
- [Q7] A LinkedIn claim that playables are 54% of estimated impressions for certain titles: an individual's post, no dataset. Excluded. (no S#)
- [Q7] Unity/DREST "IPM +78% (Feb–Jun 2025)" with playables: single-title vendor case, no baseline, fashion game. Excluded. (no S#)

**Q8**
- [Q8] Indonesia TikTok reach 108M (18+, Digital 2025, early 2025, down 15.1% YoY) vs 180M (18+, Digital 2026, Oct 2025): cross-edition jump the source itself says is unsafe to compare; use only Digital 2026 change figures. A "−57.4M in one quarter" drop seen in a search summary was not verified. [S89][S90][S84]
- [Q8] SEA creator rates vs US: 65–75% below (one vendor guide) vs 50–70% below (another); a claim that VN and PH rates rise 20–30% a year: vendor marketing, no method, attribution via search summary. Conflicting, Low. [S104][S105]
- [Q8] Global nano TikTok creator rates: about US$50–200 per video (Influencer Marketing Hub, Awisee) vs US$500–2,000 (impact.com, US base): conflict up to 10x; different market bases; not reconcilable. [S106][S107][S108]
- [Q8] Indonesia mid-tier definition: Olakses 50k–500k at Rp5–25M per post vs Seefluencer's narrower mid-tier at Rp2.5–7M: tier definitions conflict, so prices cannot be compared. [S100] (Seefluencer: no S#)
- [Q8] Stacky Dash "100k downloads a day via TikTok": snippet only, year unknown, the developer also ran heavy Facebook paid UA; not usable as an organic case. [S98]
- [Q8] Puzzlit 2026 TikTok "explosion": aggregator snippet, creator-seeded (not organic). Unverified. [S99]
- [Q8] Gamer population counts (ID 150M+ vs about 185M; PH 45M vs >170M, the latter above PH's population): out of scope and likely misreported; not cited. (no S#)
- [Q8] DataReportal VN and MY TikTok reach above 100% of adults: flagged by the source as possibly implausible; a ceiling of ad inventory, not penetration. [S86][S88]
- [Q8] Fruit Mountain as a **mobile** case: NBC does not state the platform; not cited as a mobile case. [S97]

**Q9**
- [Q9] "Homa's March 2026 submission terms give an exclusive window and require IP assignment": single non-primary snippet; unverified (contrast Supersonic, "retain ownership of your IP"). [S133]
- [Q9] "SayGames D1 bar about 35%+": a development-services vendor blog (galaxy4games.com), not SayGames; contradicted by SayGames' own June 2026 statement that it uses no fixed thresholds. Rejected. (no S#)
- [Q9] CrazyLabs' process as reported in trade press (video marketability CTR test first with a 3–4% CTR benchmark, then a build CPI test with CPI first and D1 and playtime always measured; CLIK dashboard): read only as snippets of ISP-blocked PocketGamer.biz pages (2020–2022, hyper-casual era) and crazylabs.com/publishing returned HTTP 403; blocked pages are not used as support. Weak. [S121][S122][S129]
- [Q9] Crazy Trends Challenge "55 percent revenue share" and US$500,000 bonus: snippet of a blocked page; the 55% figure is supported separately by the 2022 GameRefinery challenge sources. [S125]
- [Q9] Gamezebo illustrative deal (80% to publisher before UA recoup, 50/50 after): an illustrative model, not a named publisher's terms; HTTP 403, snippet only. Not used. [S134]
- [Q9] CrazyLabs "CPI up to US$0.8 with promising retention/ARPU" for a publishing program: PocketGamer.biz snippet, page blocked, date unclear. Unverified. (no S#; URL not recorded)
- [Q9] Hybrid-casual retention "benchmarks" (D1 35–60%, D7 12–25%) from SEO and vendor blogs (appsamurai, studiokrew, gametactics): disagree with one another, cite no data. Excluded. (no S#)
- [Q9] Rollic "$100M hybrid-casual hit by ideating 1,000 games a month": blocked, headline only; not read. [S19]
- [Q9] Homa CPI-test thresholds: conflicting across two Homa pages (see Q5). [S36]

**Q11**
- [Q11] Thailand: an OCPB notification requiring labels on AI-generated advertising ("Image created by AI") is reported as in effect; date and scope not readable (snippet only). Unverified. [S154]
- [Q11] Vietnam: influencers face potential **criminal** liability (one summary) vs "legal liability" (fetched Tilleke page): conflict unresolved; criminal exposure unverified. [S135]
- [Q11] Malaysia: Content Code 2022 effective 30 May 2022 (registration) vs 9 Jun 2022: minor, unresolved. [S140][S141][S142]
- [Q11] Malaysia: legal force of the 2026 Influencer Guidelines (registered under the Code or advisory only): not stated by the fetched article. [S143]
- [Q11] Indonesia: crypto-influencer certification under POJK 6/2026: crypto press only; not relevant to games; unverified. (no S#)
- [Q11] Vietnam: "behavioural and usage-tracking data on digital platforms" listed as sensitive data under Decree 356: CMP vendor snippet only (interest in stricter consent). Unverified. [S168]
- [Q11] Vietnam: "social media platforms must allow users to opt out of tracking" and "advertising providers must not sublease personal-data services": one snippet, source unclear, possibly pre-final text. Unverified. (no S#)
- [Q11] Philippines: an NPC "2024 Advisory on Online Tracking and Behavioral Advertising", cited only by a CMP vendor blog (flexyconsent); Legal 500 says the NPC has only an advisory opinion. Contradicted; unverified. [S161] (flexyconsent: no S#)
- [Q11] Thailand: "PDPC treats ad identifiers and device fingerprints as personal data": CMP vendor snippets only, no PDPC document. Unverified. (no S#)
- [Q11] Malaysia: a 2014 regulator proposal requiring consent before direct-marketing use was never gazetted. Not a rule. (no S#)
- [Q11] Google Ads Misrepresentation page "gameplay footage or screenshots can't be altered to deceive users" and "look must be consistent with the game": a fetch-tool paraphrase, not in quoted page text; possibly extrapolated from "manipulated media". **Do not cite.** [S77]
- [Q11] Search Engine Land's "10 remaining Sandbox APIs" count: consistent with the first-party list, but the exact Android subset is not explicit. Minor. [S171][S169]
- [Q11] Apple's EU-specific expanded ATT prompt (iOS/iPadOS 27.2+): not relevant to SEA; not verified. [S174]
- [Q11] IGRS auto-issuance via Google Play: stays quarantined as in the prior study. [prior-SEA: S195][prior-SEA: S197]

## Evidence gaps for primary research

| Gap | Why the literature cannot close it | Proposed method | Feeds |
|---|---|---|---|
| Q12: CPI, store conversion and creative performance of *our* concept in the five markets | Acquisition cost for an unbuilt game is unpredictable from literature (deferred by design) | A creative test on the real first board (playable and video) in one or two candidate markets; store listing experiments during pre-registration; soft-launch cohort reads | F1, F2 |
| Retention cost of creative-to-first-session mismatch | No traceable quantitative study; the circulating figure is quarantined [S75] | Soft-launch cohorts by creative (first-board creative vs compliant later-mode creative) on D1, D7, first-session length | F1 |
| Organic install share (search vs explore) and the lift from experiments, custom listings and featuring for casual games | No 2022 to 2026 source with a disclosed method | Own Play Console acquisition reports and store listing experiment results per market | F2 |
| Pre-registration conversion for casual games | Only two 2019 non-casual cases | Own Play Console pre-registration conversions (14-day window) per market | F2 |
| Notification-ask timing and consent-screen effects | No source measures either for games; two non-game permission studies (R5, R6) put the effect mainly in the rationale | Soft-launch 2×2 of ask timing by rationale; playtest comprehension check | F2 |
| SEA creator cost and install effect for games | No game rate card or measured creator effect in any of the five | A small tracked creator pilot (nano tier) in one market with per-creator links, read on installs and D7 | F1 |
| Share-loop and messenger (Zalo, LINE, Messenger) conversion | Definitions only; no measured game data | Instrument share and invite events in soft launch and read conversion per channel | No current `F#` (Q8 share loops) |
| iOS puzzle CPI, SEA ROAS and payback, network-level SEA puzzle CPI | Not published free | Own soft-launch spend, or gated reports the user supplies to `corpus/` | F2 decision support |
| Per-country, per-format block trajectory (two waves of one firm); MY block data | Gated reports not accessed; Q1 is `Unanswered` and this row is its destination | The user supplies Sensor Tower *State of Mobile SEA* waves and the AppMagic Casual Report to `corpus/`, then a gap-fill run | D1 decision support |
| Standard publisher terms (revenue-share base, recoup, IP) and whether publishers test in SEA | Not published | Direct inquiries to two or three publishers with a gameplay video of the first board | F1 decision support |

## Sources table (S1..Sn)

Mirrors `sources.md` (S1..S178). All rows are provenance `found` and were accessed 2026-12-18; URLs are in `sources.md`. Notes are reproduced as logged, including the `gated — not accessed`, `blocked` and HTTP-error labels; rows carrying them are never cited as support above. Prior-study sources keep their prior IDs (`[prior-SEA: S#]`, `[prior-ID: S#]`) and are listed in those studies' `sources.md`.

| ID | Source | Notes |
|---|---|---|
| S1 | Sensor Tower, *The State of Puzzle Games* (2023), investgame.net mirror | Full read (local PDF text extraction). Mirror of a Sensor Tower report; modelled estimates, IAP only; Sensor Tower 2023 "Block" taxonomy (drag bricks, line clear, no rotation). Charts on pp. 9 and 14 could not be mapped to sub-genres from text. Vendor-sourced (Sensor Tower + data.ai group). |
| S2 | GameDev Reports, "AppMagic: Mobile Market Landscape in 2026", 6 Feb 2026 | Full read. Secondary summary of AppMagic data (modelled estimates). |
| S3 | GameDev Reports, "AppMagic: Casual Games Tier-1 West performance in 2024", 7 Feb 2025 | Full read. AppMagic, Tier-1 West (US, UK, AU, CA, FR, DE), IAP only ("IAA revenue is not included"). |
| S4 | Mobidictum, "AppMagic H1 24 Report reveals top genres in mobile gaming", 21 Aug 2024 | Full read. Secondary summary of AppMagic, Tier-1 West. |
| S5 | AppMagic, "Top 10 Hybridcasual Puzzles Q3 2026" | Landing page full read; the full report ("over 30 slides") was not accessed (gated — not accessed). Full rank list seen only in a search summary. Page text says "Q3 2023" for Block Out! downloads, an apparent typo for Q3 2026. |
| S6 | Baijing (白鲸出海) / Sensor Tower, July 2025 overseas-publisher download chart, 13 Aug 2025 | Full read; charts are images. Chinese-language republication of a Sensor Tower column. |
| S7 | Baijing / Sensor Tower, October 2025 global top 10, 12 Nov 2025 | Full read; charts are images. Chinese-language republication of a Sensor Tower column. |
| S8 | GameDev Reports, "Sensor Tower: State of Gaming 2026", 19 Mar 2026 | Full read of the summary. The underlying Sensor Tower report is gated. A "$14.4 billion" puzzle figure is ambiguous in the summary text. |
| S9 | Sensor Tower JP blog, "State of Mobile Games in SEA 2023 report" | Full read (Japanese-language); charts are images. Sensor Tower SEA report series, Q1 2023 wave. |
| S10 | Sensor Tower blog, "Top mobile games in Southeast Asia for October 2022 by downloads" | Full read of text; full top 10 is an image. |
| S11 | Sensor Tower, *State of Mobile Southeast Asia 2026* (full report, game section) | gated — not accessed (form). Its blog summary is [prior-ID: S33]. |
| S12 | AppMagic, "Casual Puzzles in 2026", 28 May 2026 | Full read. AppMagic modelled estimates, IAP only; includes analyst opinion. |
| S13 | FoxData, "Is Sand Blast the next Block Blast?…" (2025) | Snippet-only. Vendor-sourced (ASO/data firm). Not used as support. |
| S14 | Mobidictum, A. Demirel commentary on block titles in download charts | Snippet-only. Not used as support. |
| S15 | Mobilegamer.biz, "Block Blast maker Hungry Studio A/B tested its way to the top of the charts", 14 Jan 2025 | Full read. Publisher interview (self-reported); installs from AppMagic (modelled estimate). Single-title. |
| S16 | Business Wire, "Block Blast Brings Its Relaxing Mobile Play Experience to TikTok US Super Wish Season", Mar 2026 | Snippet-only. Publisher press release (vendor-sourced). |
| S17 | PocketGamer.biz, "Monopoly Go topped 2023 download and revenue charts in the US" | Blocked (ISP filter, certificate redirect to internetbaik.telkomsel.com); snippet-only. |
| S18 | Mobidictum, "Gybe Games and Rollic share the success story of Color Block Jam", 16 Jun 2025 | Full read. Developer and publisher self-report; single-title. |
| S19 | PocketGamer.biz, "How Rollic scored a $100m hybridcasual hit by ideating 1,000 games a month" | Blocked (ISP filter); headline and snippet only. Not used as support. |
| S20 | Matej Lancaric (Brutally Honest), "iKame case study: Scaling from Hanoi to Global Charts", 2 Sep 2025 | Free portion read in full (Run A); UA and creative sections behind paywall, gated — not accessed. Run B2 saw it as snippet-only. Analyst newsletter. |
| S21 | FoxData, "How Vita Mahjong Stayed #1 in the U.S. App Store…" | Snippet-only. Vendor-sourced (ASO/data firm). |
| S22 | YouAppi, Vita Mahjong case study | Snippet-only. Vendor-sourced (CTV/UA vendor) case study. |
| S23 | Voodoo, "Voodoo's Secret Sauce: From 0 to 250M Hybridcasual Revenue in 3 Years", 3 Jun 2024 | Full read (linked case study shows teaser only, not read). Publisher self-published. |
| S24 | Baijing (白鲸出海), DianDian SEA quarterly chart series (Q2/Q3 2026) | Snippet-only (Chinese-language); articles not fetched. DianDian taxonomy. |
| S25 | Azur Games blog, "Developing a puzzle game after we decided to postpone it because of the metrics", 18 May 2022 | Full read. Publisher postmortem (self-reported); data period 2021. |
| S26 | Game Developer, "Developing a hyper-casual project that got turned down by a publisher because of the metrics" | Snippet-only; date not confirmed. Developer self-report. |
| S27 | Liftoff, "2024 Casual Gaming Apps Report" (PDF via PR Newswire) | Full PDF text. Vendor-sourced (Liftoff + Vungle; ad network); Accelerate DSP campaigns only; client base, not market-representative. Data period stated as Apr 2023–Apr 2024 and as Mar 2023–Mar 2024 (internal inconsistency). |
| S28 | Admiral Media, "Mobile game marketing benchmarks" | Full read. Vendor-sourced (UA agency); own campaigns, no region stated. |
| S29 | Liftoff, "Must-Know Highlights From the 2025 Casual Gaming Apps Report" | Full read of highlights page. Vendor-sourced (Liftoff + Vungle, with Singular). The full 2025 report is [prior-ID: S83], gated — not accessed. |
| S30 | a16z (Joshua Lu), "Play to Win: Mobile Game Soft Launch Best Practices", 17 Oct 2023 | Full read. VC practitioner opinion. |
| S31 | Supersonic, "The 3 most important KPIs for testing your hyper-casual prototype", 24 Aug 2021 | Full read. Outside the 2022–2026 window. Self-published publisher gate; Unity + ironSource group. |
| S32 | Unity Learn, "How to run marketability tests for your prototypes" (ex-ironSource academy), updated 4 Aug 2026 | Text page read; metrics are in a video that was not accessible. Vendor-sourced (Unity + ironSource). |
| S33 | Statista, global CPI of casual gaming apps by genre and platform | gated — not accessed. |
| S34 | Statista, monthly CPI of casual gaming apps by platform | gated — not accessed. |
| S35 | Statista, Asia gaming app costs per user by platform | gated — not accessed. |
| S36 | Homa Games support, "Prototyping for hyper casual" | Snippet-only; page redirects to a Notion site that returned no content. Self-published; date unknown. Not used as support (conflicting thresholds). |
| S37 | Android Developers Blog, "New organic acquisition insights now in the Play Console", Aug 2018 | Snippet-only. First-party; outside window (2018). |
| S38 | Android Developers Blog, "Notes from Google Play: a look back at the tools that powered your growth in 2025", Dec 2025 | Full read. First-party, self-interested ("Internal Google data"). |
| S39 | Google Play Console, "Custom store listings" | Snippet-only. First-party. |
| S40 | Play Console Help, custom store listings (answer 9867158) | Snippet-only. First-party. |
| S41 | Play Console Help, "Run A/B tests on your store listing" (answer 6227309) | Full read. First-party. |
| S42 | Play Console Help, "Set up pre-registration" (answer 9084187) | Full read. First-party. |
| S43 | Google Play Console, "Nexon finds success with pre-registration rewards" | Snippet-only. First-party case study; data 2019 (outside window); single-title. |
| S44 | Android Developers, "Panzerdog boosts retention and conversions" | Snippet-only. First-party case study; 2019; single-title. |
| S45 | Google Play, "Grow your indie game with help from Google Play" (indie programs page) | Full read (redirect from play.google.com/console/about/programs/indiegames/). First-party. |
| S46 | Google Keyword (Asia), "Google Play's Indie Games Accelerator selects its biggest Asia-Pacific cohort yet", 12 Mar 2024 | Full read. First-party, self-interested; alumni outcomes are single-title. |
| S47 | Google Developers Blog, "Launching the Indie Games Accelerator in Asia" (2018) | Snippet-only. Outside window (2018). |
| S48 | Google Developers Blog, "Google Play Indie Games Festival: Finalists revealed", Jul 2022 | Snippet-only. First-party. |
| S49 | Google Keyword, "Check out the highlights from the Indie Games Festival" (2021) | Snippet-only. Outside window (2021). |
| S50 | Android Developers Blog, "The winners of Google Play Indie Games Festival", Jul 2020 | Snippet-only. Outside window (2020). |
| S51 | Google Keyword, "Supporting 10 indie game studios in Latin America" (Indie Games Fund 2025) | Snippet-only. First-party. |
| S52 | Android Developers Blog, "Google Play launches the first Indie Games Fund in Africa" | Snippet-only. First-party. |
| S53 | Android Developers Blog, "#WeArePlay: meet game creators who…", Nov 2025 | Snippet-only. First-party; single-title. |
| S54 | Neil Patel / NP Digital, "App downloads vs ratings" (Apr 2024) | Snippet-only. Vendor-sourced (marketing agency); method not disclosed. |
| S55 | Alchemer, "Mobile App Ratings and Reviews: 2022 Benchmarks" | Snippet-only. Vendor-sourced (sells ratings-prompt tools); figures rest on 2015 Apptentive survey work. |
| S56 | MarTech, "App Store Ratings: A Single Star Jump Can Mean 340% More Downloads" (2015) | Snippet-only. Outside window (2015); origin of the Apptentive figures. |
| S57 | DigitalApplied, "App Store Optimization (ASO) statistics 2026" | Snippet-only; no primary cited. Not used as support. |
| S58 | Asodesk blog, organic user acquisition in gaming (2021) | Out of period (2021), single publisher. Not used as support. |
| S59 | GameDev Reports, "SocialPeta and Reforged Labs: Mobile Game Creative Trends in 2025", 2 Jan 2026 | Full read of the newsletter summary (not the report). Vendor-sourced (SocialPeta sells ad intelligence); single dataset. |
| S60 | Mobvista XMP, "2025 Global Mobile Gaming UA Trends & Strategy" report | Snippet-only. Vendor-sourced (Mobvista + Mintegral; sells playable inventory). |
| S61 | Admiral Media, "Playable ads vs video ads" | Snippet-only. UA agency quoting Mobvista XMP and Liftoff data (second-hand). |
| S62 | Moloco blog, "Ad formats driving success in gaming: Playable, Video Ads and End cards" | Full read; undated. Vendor-sourced (DSP); single-advertiser cases. |
| S63 | Unity blog, "The power of play: Unlocking growth with playables" | Snippet-only. Vendor-sourced (Unity + ironSource); single-title case. |
| S64 | Sensor Tower, *State of Game Advertising 2025* (PDF mirror on investgame.net) | Snippet-only; chart figures not extractable. Third-party mirror. Sensor Tower + data.ai group. |
| S65 | Sensor Tower blog, "Puzzle games creative trends" (with Meta), Feb 2025 | Full read of blog page only. The 50+ page report (via Meta) was not opened; gating not checked. |
| S66 | Unity, "What is creative testing? A guide for mobile game creatives" | Snippet-only. Vendor-sourced (Unity + ironSource). |
| S67 | Unity, "Growing hyper casual games" | Snippet-only. Vendor-sourced (Unity + ironSource). |
| S68 | Game World Observer, "What is marketability?" (ByteBrew guest column), 22 Sep 2023 | Full read. Practitioner opinion; vendor-sourced (ByteBrew sells analytics). |
| S69 | GameAnalytics, "What marketability means in games" | Snippet-only. Vendor-sourced (analytics). |
| S70 | Supersonic, "Building and improving creatives for marketability testing: a hyper-casual developer's guide", 26 Dec 2020 | Read; excluded on recency (2020). Self-published; Unity + ironSource group. Not used as support. |
| S71 | Penn State News, "Five ways 'fake' mobile games fail to meet advertised expectations", Jan 2025 | Full read of university press release (paper in *Proc. ACM HCI* not read). Academic. |
| S72 | NSF PAR record of the Penn State paper | Not opened. Listed for traceability; not cited as support. |
| S73 | Deloitte press release, "Quality Drives Value: A Look into Mobile Gaming Ads" (with Google AdMob), 10 Jun 2025 | Full read of press release. Vendor co-authored (AdMob sells in-app ad monetisation); single dataset; no SEA country. |
| S74 | Moradzadeh, S., Oh, J. S., Gui, X., Kou, Y., "Fake Game but Real Play: Exploring Player Motivations and Coping Strategies with Fake Games", *Proceedings of the ACM on Human-Computer Interaction* 9(6), 606-636, 2025 (Crossref record 10.1145/3748616) | Crossref record (bibliographic data and abstract) read at peer review (2026-12-19); full text not read (Penn State listing HTTP 403). The earlier label "Mindtrek 2025 paper" was wrong and is corrected. Academic (journal); qualitative; references.md R4. |
| S75 | Segwise blog, "Fake ads and mobile gaming…" | Read. Traces the "32% vs 14% D1" figure to an ExpertBeacon article; no primary study. Not used as support. |
| S76 | Android Developers, "Google Play In-App Reviews API" | Full read. First-party. |
| S77 | Google Ads Policy Help, "Misrepresentation" (answer 6020955) | Full read (Run B1 and Run C). First-party policy. |
| S78 | Play Console Help, "Metadata" policy (answer 9898842) | Full read. First-party policy. |
| S79 | ASA (UK), "Don't hate the player, hate the game(play): misleading gameplay in videogame ads", 22 Aug 2024 | Full read. UK regulator primary; reference point, not SEA law. |
| S80 | ASA Ruling on King.com Ltd (Farm Heroes Saga), 4 Nov 2026 | Full read. UK regulator primary ruling. |
| S81 | Mobilegamer.biz, "ASA bans misleading mobile game ads from King, Scopely, Dark War Survival publisher and more", 4 Nov 2026 | Full read. Secondary press quoting ASA rulings (Scopely, Omnilojo, Vistrex rulings not opened). |
| S82 | ASA Ruling on Century Games Pte Ltd (Kingshot) | Snippet-only; ruling page not opened. |
| S83 | PPC Land, "UK watchdog bans 3 Kingshot mobile game ads over misleading gameplay" | Snippet-only. Secondary press on S82. |
| S84 | DataReportal (Kepios), *Digital 2026: Indonesia* | Full read. Republishes platforms' self-reported ad-reach figures; data Oct 2025. One dataset with S85–S88. |
| S85 | DataReportal, *Digital 2026: Philippines* | Full read. Same dataset as S84. |
| S86 | DataReportal, *Digital 2026: Vietnam* | Full read. Same dataset as S84. |
| S87 | DataReportal, *Digital 2026: Thailand* | Full read. Same dataset as S84. |
| S88 | DataReportal, *Digital 2026: Malaysia* | Full read. Same dataset as S84. |
| S89 | DataReportal, *Digital 2025: Indonesia* | Snippet-only (search summary). Earlier edition; Kepios warns against cross-edition comparison. |
| S90 | detikInet, "Daftar jumlah pengguna media sosial Indonesia terbaru…" | Snippet-only; Indonesian, machine-summarised. |
| S91 | TikTok for Business, "VNG Revelation" case study | Snippet-only. Vendor-sourced (TikTok); paid campaign; single-title. |
| S92 | TikTok for Business, "VNG Gunny Origin" case study | Snippet-only. Vendor-sourced (TikTok); single-title. |
| S93 | TikTok for Business, "ABI Game Studio" case study | Snippet-only. Vendor-sourced (TikTok/Pangle); single-title. |
| S94 | TikTok for Business, "VLTK1M" case study | Snippet-only. Vendor-sourced (TikTok); single-title. |
| S95 | TikTok for Business, "Staple Games" case study | Full read. Vendor-sourced (TikTok); single-title; no year or market stated. |
| S96 | Mobilegamer.biz, "Bacon: The Game hits 18.5m downloads after going viral on TikTok", 11 Aug 2022 | Full read. Developer self-report; AppMagic download graphs (modelled estimate); single-title. |
| S97 | NBC News, TikTok Live streamers and indie games (Fruit Mountain), 17 Apr 2024 | Full read. Views only; platform not stated. |
| S98 | PocketGamer.biz, "How TikTok helped Stacky Dash achieve 100,000 downloads a day" | Not fetched (PocketGamer.biz ISP-blocked); snippet-only. Not used as support. |
| S99 | mwm.ai, "Puzzlit: puzzles made social explodes", 13 Apr 2026 | Snippet-only; aggregator. Not used as support. |
| S100 | Olakses, "Rate Card KOL Indonesia 2026", 9 Sep 2026 | Full read (Indonesian, via machine summary). Vendor-sourced (sells KOL services); attributes table to a "Snippet" benchmark with no method. |
| S101 | Brands Vietnam / UpBase, KOC/KOL booking budget article | Snippet-only (HTTP 403 on fetch); Vietnamese, machine-summarised. Vendor-sourced. |
| S102 | Brands Vietnam / REVU, factors in TikTok KOL pricing | Snippet-only; Vietnamese, machine-summarised. Vendor-sourced. |
| S103 | Brands Vietnam / ACCESSTRADE, "KOC Ambassador" in the game industry | Snippet-only; Vietnamese. Vendor-sourced. |
| S104 | ContentGrip, "Influencer marketing cost: global vs Asia" | Snippet-only. Vendor marketing; no method. Not used as support. |
| S105 | ContentGrip, "Influencer marketing rate card 2026" | Snippet-only. Vendor marketing; no method. Not used as support. |
| S106 | Influencer Marketing Hub, TikTok influencer rates | Snippet-only. Vendor-sourced. |
| S107 | Awisee, "TikTok influencer rates" | Snippet-only. Vendor-sourced. |
| S108 | impact.com, TikTok influencer pricing guide | Snippet-only. Vendor-sourced; US base. |
| S109 | Jakarta Post, "Booming creator economy gives new hope to recovering Asian firms", 5 Aug 2022 | Snippet-only. Secondary press citing Meltwater. |
| S110 | Tenjin glossary, "K-factor" | Snippet-only. Vendor-sourced (attribution). |
| S111 | Adjust glossary, "K-factor" | Snippet-only. Vendor-sourced (AppLovin + Adjust group). |
| S112 | Playio blog, "Viral coefficient and organic uplift in mobile games" | Snippet-only. Vendor-sourced. |
| S113 | GameAnalytics, "Referral marketing for mobile games" | Snippet-only. Vendor-sourced (analytics). |
| S114 | Deloitte, "The Southeast Asian esports market: Let's play 2024" | Snippet-only. Consultancy; esports audience. |
| S115 | KrASIA, "5 key takeaways about e-sports in Indonesia from Vero and Decision Lab" | Snippet-only. Secondary press; survey year not confirmed. |
| S116 | e27, "Southeast Asia's gaming boom is bigger than you think…", 18 Apr 2026 | Snippet-only. Opinion. |
| S117 | GameAnalytics, "How Voodoo diversified and lowered game product KPIs" (updated 17 Mar 2025) | Full read. Relays Voodoo's self-published gates; data period effectively pre-2022. |
| S118 | Voodoo, "A Snackable Guide to Partnering with Voodoo" | Full read. Self-published. Byline 15 Nov 2023 vs page metadata 14 Dec 2026 (unresolved). |
| S119 | SayGames blog, "Why SayGames believes hybrid games need a different publishing model", 22 Jun 2026 | Full read. Self-published. |
| S120 | SayGames, "Publishing" | Full read. Self-published. |
| S121 | PocketGamer.biz, "A deep dive into CrazyLabs' transparency" | Blocked (ISP filter); snippet-only. Self-published process via trade press, 2020–2022. |
| S122 | PocketGamer.biz, "The hypercasual publishing process: the story of Phone Case DIY" | Blocked (ISP filter); snippet-only. |
| S123 | European Gaming, "Mobile game developers can get a 55% revenue share in a new challenge by GameRefinery and CrazyLabs", 15 Mar 2022 | Snippet-only. Secondary press on challenge terms. |
| S124 | GameRefinery, "GameRefinery and CrazyLabs launch a new mobile advertising challenge…" | Snippet-only. GameRefinery is Liftoff-owned (Liftoff + Vungle group). |
| S125 | PocketGamer.biz, "Get 55 percent rev share in the Crazy Trends challenge by CrazyLabs" | Blocked (ISP filter); snippet-only. |
| S126 | Homa, "The new Homa Jam offers participants a 50% publishing revenue share", 3 May 2022 | Full read. Self-published jam terms. |
| S127 | Homa Lab, "Submissions and Creatives" | Full read. Self-published. |
| S128 | Homa, publishing page | HTTP 404, not accessed. |
| S129 | CrazyLabs, publishing page | HTTP 403, not accessed. |
| S130 | Supersonic, home page | Full read. Self-published; Unity + ironSource group. |
| S131 | Gamigion, "Google's biggest event in Vietnam: Think Apps APAC" | Snippet-only. Secondary press. |
| S132 | Rollic, home page ("join our publishing community") | Snippet-only. No process or terms. |
| S133 | yespress.io, Homa submission terms | Snippet-only; non-primary. Not used as support. |
| S134 | Gamezebo, "The economics of mobile game publishing" | HTTP 403; snippet-only; illustrative model. Not used as support. |
| S135 | Tilleke & Gibbins, "Vietnam Amends Key Aspects of Advertising Law", 9 Jul 2025 | Full read (via fetch summariser; quotes as given). Law-firm summary; primary text not read. |
| S136 | DFDL, "Vietnam: Navigating the Amended Advertising Law – Insights for Businesses" | Snippet-only. Law firm. |
| S137 | Andersen Vietnam, "Laws That Entered into Force as of 1 January 2026" | Snippet-only. Law firm. |
| S138 | VietNamNet, "Online influencers face tighter rules in Vietnam's ad overhaul" | Snippet-only. Press. |
| S139 | DFDL, "Vietnam: Navigating the Amended Advertising Law – Practical Insights for Businesses" | Snippet-only. Law firm. |
| S140 | Baker McKenzie InsightPlus, "Malaysia: New Content Code effective from 30 May 2022" | Snippet-only. Law firm. |
| S141 | Allen & Gledhill, "Content Forum revises Communications and Multimedia Content Code" | Snippet-only. Law firm. |
| S142 | Skrine, "The new and updated Content Code 2022" (Aug 2022) | Snippet-only. Law firm. |
| S143 | The Star, "Influencers now have to own up to any benefit received", 4 Dec 2026 | Full read. Press; CMCF primary text not read. |
| S144 | Business Today (MY), influencer guidelines article, 3 Dec 2026 | Snippet-only. Press. |
| S145 | Tilleke & Gibbins, "Thai Consumer Protection Overhaul to Address Digital Commerce and Influencer Marketing", 17 Sep 2026 | Full read. Law firm; describes a draft bill. |
| S146 | Baker McKenzie, "Thailand: Proposed amendments to Thailand's Consumer Protection Act" | Snippet-only. Law firm. |
| S147 | The Nation, "OCPB issues stern warning to influencers and online sellers over exaggerated ads" | Snippet-only. Press. |
| S148 | Chambers practice guide (SyCipLaw contribution), Philippines advertising | Snippet-only. Law-firm practice guide. |
| S149 | AVIA, "Philippines 2024 Advertising Matrix" | Snippet-only. Industry association. |
| S150 | UNAIR e-journal (Notaire), article on influencer advertising in Indonesia | Snippet-only; Indonesian, machine-translated reading. Academic. |
| S151 | UIN Malang journal article on influencer advertising | Snippet-only; Indonesian, machine-translated reading. Academic. |
| S152 | Kumparan, "Mencermati Regulasi untuk Influencer…" | Snippet-only; Indonesian, machine-translated. Press. |
| S153 | DealStreetAsia, "Indonesia tightens rules for financial influencers" | Snippet-only. Press. |
| S154 | Tilleke & Gibbins, "Thailand's Advertising Guidelines Targeting AI-Generated Content" | Snippet-only; date and scope not readable. Not used as support. |
| S155 | CMS, "Demystifying Vietnam's New Laws Regulating Data…", 26 Sep 2025 | Full read. Law firm. |
| S156 | FPF Issue Brief, "Making Sense of Vietnam's Latest Data Protection and Governance Regime", Jan 2026 | Snippet-only. Policy think tank. |
| S157 | Chambers, *Data Protection & Privacy 2026: Indonesia* | Snippet-only. Law-firm practice guide. |
| S158 | ASEAN Briefing, Indonesia PDP Law guide | Snippet-only. Advisory firm. |
| S159 | RSM Indonesia, Client Alert, "PP 33/2026: Six Implementation Priorities before 16 January 2027" | Snippet-only. Advisory firm. |
| S160 | PwC Indonesia, Digital Trust Newsflash 2026-12 | Snippet-only. Advisory firm. |
| S161 | Legal 500 (Gorriceta Africa Cauton & Saavedra), "Philippines – Cookies & Similar Technologies" | Snippet-only. Law firm. |
| S162 | Baker McKenzie Global Data and Cyber Handbook, Philippines, "Cookies, Online Tracking and Direct Marketing" | Snippet-only. Law firm. |
| S163 | Tilleke & Gibbins, "Thailand Issues Guidelines on PDPA Consent and Notification Requirements" | Snippet-only. Law firm. |
| S164 | Tilleke & Gibbins, "Thailand Opens Public Consultation on New PDPA Guidelines" | Snippet-only. Law firm. |
| S165 | Chambers, *Data Protection & Privacy 2026: Malaysia* | Snippet-only. Law-firm practice guide. |
| S166 | Baker McKenzie, "Malaysia: New Personal Data Protection Guidelines", May 2026 | Snippet-only. Law firm. |
| S167 | Baker McKenzie, "Malaysia: Proposed new regulatory framework against unsolicited commercial communications", Aug 2025 | Snippet-only. Law firm; final status unknown. |
| S168 | Uniconsent, "Vietnam PDPL" | Snippet-only. Vendor-sourced (consent-management seller; interest in stricter consent). Not used as support. |
| S169 | Google Privacy Sandbox, "Update on Plans for Privacy Sandbox Technologies", 17 Oct 2025 | Full read. First-party. |
| S170 | Google Privacy Sandbox blog index (updated 17 Dec 2026) | Full read. First-party. |
| S171 | Search Engine Land, "Google officially shuts down Privacy Sandbox" | Snippet-only. Trade press. |
| S172 | AdExchanger, Google retires Topics, PAAPI and other Privacy Sandbox APIs | Snippet-only. Trade press. |
| S173 | Play Console Help, "Advertising ID" (answer 6048248) | Full read. First-party; page date not captured. |
| S174 | Apple Developer, "User Privacy and Data Use" | Full read. First-party. |
| S175 | Android Developers, "Notification runtime permission" | Full read. First-party. |
| S176 | Play Console Help, "Ads" policy (answer 9857753) | Full read. First-party policy. |
| S177 | Play Console Help, "App Promotion" policy (answer 9899004) | Snippet-only. First-party policy. |
| S178 | Android Developers Blog, "Developer tips and guides: Common policy violations", Oct 2020 | Snippet-only. First-party guidance; outside window (2020). |

## Gaps & caveats

- **Free sources only; gated trend reports not accessed.** `corpus/` was empty, so Sensor Tower *State of Mobile* 2023 to 2026, *State of Mobile SEA 2026*, the AppMagic Casual Report and the Liftoff 2025 report were not read. Q1 to Q3 run on press summaries, landing pages and prior-study claims under the one-wave fallback rule: per-country trends are `Unanswered` cells.
- **Taxonomies differ.** Sensor Tower 2023, Sensor Tower via Naavik and AppMagic define "Block" differently; figures are never summed, compared or joined into a trend. Block IAP figures from 2025 onward are dominated by sliding/jam; every IAP-only figure excludes the ad-only endless-grid leader.
- **Vendor dominance.** Nearly every UA, creative and organic figure comes from a firm that sells the channel it measures (attribution, ad networks, ASO and creator agencies, Google on its own surfaces). Client-base metrics are capped at Med, at Low for a single vendor, and the vendor's interest is recorded on each claim.
- **Single-dataset register.** Q5 per-country puzzle CPI rests on one AppsFlyer page, the five-market CPI trend on one Adjust report, ROAS on one ad network; Q8 reach on one DataReportal edition, ID creator cost on one vendor and SEA TikTok cases on TikTok; Q1 per-country block ranks on one Sensor Tower SEA wave; Q4's block channel credit on one publisher; Q7's creative-format share on SocialPeta and its churn effect on Deloitte/AdMob.
- **Survivorship.** Every Q4 case is a title that reached the charts; failed block-puzzle launches are undocumented. No SEA-headquartered block studio account was found.
- **Global and UK proxies for D2.** No Q7 source gives SEA figures. The fidelity rulings are UK (ASA) and serve as a reference point; the binding rules in the five markets are the global Google Play and Google Ads policies plus local advertising law.
- **Snippet-only and machine-translated regulation.** Much of the Q11 evidence is law-firm summaries or snippets; primary texts of Law 75/2025, the CMCF Code and Guidelines, EPI and the ASC Code were not read; Vietnamese- and Thai-language searches were not run. Absences are "absence not confirmed". Nothing here is legal advice.
- **D1 has no `F#`; Q1 is `Unanswered`, and Q2 and Q3 are `Partial` without one.** Q1 asks for a trajectory and no trend is verified, so it is `Unanswered` with a reason and a destination. Q2 and Q3 have verified partial answers held as D1 decision support; the coverage contract requires a `Partial` row to name an `F#`, and under a `No-Go: Low Research Leverage` verdict for D1 there is none to name. Each row names the verdict and where its decision support sits instead. **Contract amendment recommended** (raised at peer review, 2026-12-19; this study does not edit the contract): Vocabulary 2 should let a `Partial` row under a recorded No-Go name the verdict and its decision-support location in place of an `F#`. Until then, the rows are the record.
- **Dependence on the prior SEA study.** F1 and F2 reuse the prior SEA F4 (play-first board, scripted opening tray), F5 (no interstitials in the first session), F7 (localized listings tested with experiments) and F8 (first-download budget). If those findings change, these implications must be re-read.
- **Dates.** UA figures are Q3 2026 (AppsFlyer) and 2024 to 2025 (Adjust, Liftoff) and date fast. Regulatory statuses were checked on 2026-12-18; TH's disclosure rule is a draft, MY's Influencer Guidelines took effect 1 Dec 2026 with unclear binding force, and ID's PP 33/2026 starts 16 Jan 2027.
- **Unanswered:** Q1 as a trend question (levels kept as D1 decision support) and Q12, by design; within Q8, SEA creator cost and effect for games, and share-loop conversion (no current `F#`).
- **F3 retired by fold, not by retraction.** Peer review (2026-12-19) folded F3 into F2 and kept its ID as a stub in `## Design implications`, following the prior SEA study's F6. The coverage contract defines `Unsupported` as its only retirement marker and has no value for a grounded finding that lost its standalone lever; the fold-marker amendment the prior study recommended is raised again. Until then, a Mode S check reads the F3 stub as a defined `F#`, not as silence.
- **Ad-network creative policies not in the corpus.** The creative policies of the networks that carry SEA spend (Meta, TikTok, AppLovin, Unity, Mintegral) were not gathered. F1's floor binds on store surfaces in all five markets through Play Metadata, and on ad surfaces only through Google Ads Misrepresentation and Play App Promotion.
- **External references.** `references.md` (R1 to R6) holds sources found at peer review. None went through this study's verification, none raises a label, and none is cited as an `evidence.md` claim.

## Principal Researcher QA (2026-12-19)

Mode B (synthesis QA), with the B0 coverage checks and the Impact & Leverage Gate. Read: `README.md`, `PLAN.md`, `evidence.md`, `sources.md`, and the prior SEA study's `## Design implications` (for the reused F1, F4, F5, F7 and F8).

**Checks run**
- **B0 coverage.** Q1 to Q12 each have exactly one row; no row is missing. No `Answered` row exists. No `Status` is more generous than the plan's `Answerable?` (Q8 keeps the plan's split; Q10 stays `Withdrawn`; Q12 stays `Unanswered` with a reason and a destination). Two problems: Q1 to Q3 are `Partial` with no `F#` (item 1, a declared contract deviation), and the Q8 row credits F2 with content F2 does not contain (item 2).
- **Traceability.** Every Theme bullet and every F1 to F3 evidence line was checked against `## Verified claims`, with matching `[S#]`, `[prior-SEA: S#]` and `[prior-ID: S#]` IDs. No confidence label is higher than the one in `evidence.md`. Four statements are researcher inferences or arithmetic presented as findings without a label (item 4). Two absences and one regulatory quote are stated more strongly than the source (items 5 and 6).
- **Quarantine.** No refuted or weak claim is used as support. The 32% vs 14% figure [S75], the 2020 Supersonic fail-creative guidance [S70] and the PH CPI +88% claim [prior-SEA: S32] appear only with explicit "quarantined", "not used" or "unused" wording.
- **Verbatim mirrors.** `## Refuted / weak claims` matches `evidence.md` exactly, and all 178 rows of `## Sources table` match `sources.md` (source and notes columns), checked by script.
- **Prior-study references.** Prior SEA F1 (format first; turn-based 3-piece core, level layer as a separately testable mode), F4 (no gate before the first placement, with VN registration and age-screen exceptions) and F5 (no interstitials in the first session) are cited accurately, with one exception: F1's recommendation misstates prior F4's opening-tray rule (item 8). The preamble's list of prior findings is wrong (item 7).
- **Design-inference labels.** Present on every recommendation that goes beyond a claim, except the VN creator-post extension in F1's constraint (item 9).
- **Impact & Leverage Gate.** F1 (Time-to-Aha; Flow Topology) and F2 (Flow Topology; Time-to-Aha) each map to D2's lever mapping in `PLAN.md`: creative and store-page fidelity, and the store-page-to-first-board path. Neither is a surface tweak. UA economics, KPI gates, deal terms and CPI tables sit inside them as decision support, as the plan requires. F3 maps to Flow Topology and Cognitive Load and passes on its narrower content, but it conflicts with the plan's rule that Q11 enters only as constraints (item 12). The gate does not require `No-Go` for D2.
- **D1 and the split verdict.** Applied as `PLAN.md` requires. The trajectory evidence ranks sub-genres and describes concentration but does not change or qualify the prior SEA F1, so D1 records `No-Go: Low Research Leverage` with no `F#`, and the saturation and headroom read is kept apart as a business judgement (M1). The split verdict line uses the plan's form. The study `README.md` does not yet carry the `Verdict:` line; `PLAN.md` and the coverage contract place it there, and this pass does not edit the README.
- **Per-country acquisition table.** CPI definitions and periods are stated in the headers, prior-study cells are marked, and no cells are ranked across definitions. Two gaps lack an explicit cell (item 13).

**Prose pass (B2)**
- 3 rewrites: the D1 paragraph's "If anything it sharpens" became "At most it sharpens"; a broken pointer to a nonexistent `## Overview` section became "the Verdict block at the top of this file"; the Theme 8 heading's "reach is near-universal", an unsupported intensifier, became "majority reach on three platforms", which is what its first bullet states. No finding, number, citation or label changed.
- 0 em-dashes removed. None occurs in the research prose. The 14 that remain are left on purpose: the coverage-table heading and the ten Theme headings, which follow the workspace's template forms, and the bold prefixes on F1 to F3, which follow the coverage contract's litreview `F#` form. Changing them could break set comparisons over `F#`. The em-dashes inside `## Sources table` (the logged "gated, not accessed" label) are kept verbatim from `sources.md`.

**External validation (B4).** Not run. The brief for this pass did not ask for `references.md`, and every rationale in this litreview already rests on cited sources from `evidence.md`. No external citation has been added. `/review-research`'s Domain Expert can add one if the panel wants it.

**Flagged for resolution (14, see the inline callouts)**
1. Coverage table, Q1 to Q3: `Partial` with no `F#` under the D1 No-Go. Declared, but the contract has no value for it; accept with a contract amendment or re-status.
2. Coverage table, Q8 row (and the share-loop row of `## Evidence gaps for primary research`): credits F2 with share and creator-link landing that F2 does not contain.
3. TL;DR, paid-UA bullet: "cheap per install in four of the five markets" does not trace; the evidence gives a three-market low band and a TH/MY band.
4. TL;DR bullet 1, Theme 1 bullets 2 and 3, Theme 8 bullet 1: `evidence.md` researcher inferences stated as findings with no label.
5. Theme 6 (Festival "not open to SEA") and F2 ("no featuring effect is published"): absences stated as fact; the evidence says not found, absence not confirmed.
6. Theme 10 and F1 recommendation: the VN influencer rule is quoted without "or clearly understood", which turns it into a use requirement.
7. Design implications preamble: lists prior F1, F4, F7 and F8; the body uses F1, F4, F5 and F8.
8. F1 recommendation: misstates prior SEA F4 as "guarantees an early line clear"; prior F4 says "reachable".
9. F1 constraint: "creatives and creator posts included" extends the Decree 147 claim without a design-inference label.
10. F1 confidence: "High ... as a binding constraint" exceeds the evidence for SEA (Med), and a Medium headline exceeds the synthesis's own weakest-essential-claim rule while the Time-to-Aha payoff is Low.
11. F2 recommendations: the In-App Review quota is stated as "one ask", and auto-install as covering all pre-registrants; [S76] and [S42] support neither.
12. F3: an implication built only on Q11, which conflicts with the plan's rule that Q11 enters only as constraints and with the synthesis's own Q11 row; decide whether to keep, fold or recast as a prior-F4 amendment.
13. Per-country acquisition table: no explicit gap cell for PH creator rates or for iOS puzzle CPI in any market.
14. TL;DR, Sort bullet: two of the three Sort waves are Tier-1 West but carry the label "global proxy".

**Readiness: revise.** No row is missing and the D2 findings clear the Impact & Leverage Gate, so this is not a No-Go for D2. D1's `No-Go: Low Research Leverage` is correctly applied. Resolve items 1, 2, 10 and 12 before `/review-research`, because they bear on coverage status, confidence and the shape of the `F#` set. Items 3 to 9, 11, 13 and 14 are targeted wording and label fixes and can be resolved in the same pass.

**Resolution (2026-12-19, peer review).** All 14 items are disposed in `## Peer Review` (Moderator ruling 11); the inline callouts were removed by the actions that resolved them, and this record stays as written.

## Peer Review

### Debate of 2026-12-19 (litreview; moderated by the Principal Researcher, Mode C)

- **Panel:** Skeptic / Methodologist, Domain Expert / Contextualist, Evidence Auditor / Steelman, run chained so each later seat read the earlier ones.
- **Judged against:** the README `## Goal`. The user has no game and faces two decisions: D1 (genre and format) and D2 (launch and growth plan). The bar is whether a designer could act on each `F#` without being misled about what the evidence shows, with UA economics, KPI gates, deal terms and CPI tables kept as decision support inside an `F#` (PLAN, M2).
- **Calibration rule (litreview):** a confidence label may only move to match `evidence.md` and PLAN's rules. An implication carries the confidence of its weakest essential claim. Researcher inferences in `evidence.md` are labelled as such wherever they appear. External sources (`references.md`, R1 to R6) validate a labelled rationale; none raises a label or stands in for an `evidence.md` claim.
- **Readiness:** Go (D2) stands; D1's `No-Go: Low Research Leverage` is confirmed. 0 Robust, 2 Strengthen (F1, F2), 1 Strengthen (fold) (F3, folded into F2 and kept as a retired stub), 0 Unsupported. All 14 Mode B QA items are disposed (ruling 11). Apply on approval; actions 1 to 4 (the S74 venue correction and the `evidence.md` line 173 recalibration) must land with action 40, because F1's new evidence lines cite them.

### Skeptic / Methodologist

- **F1 overreaches from a compliance rule to a retention mechanism.** Google Play [S78] and the ASA [S79][S80] require real core gameplay; neither requires the *first board*. The ASA's *Kingshot* reading allows an ad that "may focus on one part of a game" [S82][S83], and F1's own validation uses a "compliant later-mode creative" as the control. The step from compliance to first-board fidelity is the Time-to-Aha payoff, which nothing measures (the only figure is quarantined [S75]). Fix: split into a floor (Med) and a hypothesis (Low, design inference), headline Low, and name the counter-evidence (Block Out! [S5], the S74 study of players who keep playing misrepresented games, Penn State's "fakeness is a fluid state" [S71]).
- **F2's central recommendation is underpowered by the study's own premise.** With no live game and no UA budget, store listing experiments will mostly read "Draw" [S41]. No corpus case shows an organic path carrying a block launch; [S25] is game localisation, riddle puzzle, 2021, confounded by country mix. Localized listings are already prior SEA F7, the install budget prior F8. Narrow F2 to what is new: pre-registration as the pre-launch entry node and 200 MB as the auto-install threshold.
- **F3 is fatal as a standalone `F#` under the approved plan** ("Regulatory findings (Q11) enter only as constraints inside an implication"). Fold its first-run ordering into F2's path and retire the ID by the prior study's F6 stub convention. Reject options (a) and (c).
- **QA item 2:** drop F2 from the Q8 row rather than backfill a share-link recommendation to fill a coverage cell. **D1:** the No-Go holds; state why in one sentence and label the 2026 half of the business read as researcher inference. **Q1:** can honestly be `Unanswered`.

### Domain Expert / Contextualist

- **"Same standard" does not hold at High.** [S78] and [S79] converge on a principle but differ in surface (store media vs ads), enforcement (platform contract vs UK self-regulatory code) and reach. Med for convergence and for binding force in SEA. Apple App Store Review Guideline 2.3 (R2) is a second store-surface rule on iOS; it says "core experience", not first session. All three rule-makers set a core-gameplay floor; none sets a first-board referent.
- **F1's hypothesis has a named mechanism:** expectation-confirmation theory (R1). The variable is the distance from first open to the depicted state, so validation should read D1 and D7 as a gradient over that distance, not two arms. Transfer limit: online banking, not games. The per-creative cohort read is Android-first because ATT zeroes the iOS identifier [S174].
- **F2:** the only documented traffic source for a team with no live game is F1's pre-build creative test; route it to a per-market custom listing with pre-registration open. Auto-install removes the store revisit; it does not open the game. Pre-registration in a soft-launch market auto-installs a test build for the launch cohort. F2 is Android-only. The review ask is the weakest part and leaves the headline.
- **F3:** fold, with a second reason. In the usable-privacy literature the measurable effect of permission asks sits mainly in the rationale (R5, R6), which is copy; the structural remainder is one step of F2's topology. Carry a 2×2 (timing × rationale) into F2's validation and place the consent state at a natural break, not straight after the first placement.
- External sources E1 to E6 supplied; flagged the S74 venue conflict.

### Evidence Auditor / Steelman

- About 60 citations grep-checked against `## Verified claims`; quarantine holds (S75, S70, prior-SEA S32 appear only as excluded). Seven problems QA did not flag: (A) F1 omits the part-of-game half of the [S82][S83] claim; (B) "first board" appears in no verified claim and rests on the Q7 researcher inference; (C) TL;DR's "the only fidelity rule in the corpus" is wrong, since F1 lists four fidelity-bearing rules; (D) TL;DR drops the opt-in condition on auto-install; (E) F1's "funded operators only; failures undocumented" is the Q4 researcher inference, unlabelled; (F) `evidence.md` line 173's High is inconsistent with its two Med components; (G) S74's venue is wrong.
- **S74 verified:** the Crossref record `sources.md` logs is a *Proceedings of the ACM on Human-Computer Interaction* 9(6) journal article (2025), four authors, not a Mindtrek paper. Claim content stands at Low.
- **Steelmen:** F1 survives as a Med core-gameplay floor plus a Low first-board hypothesis read as a distance gradient, one launch-PRD slice gated on the soft-launch read. The folded F2 survives as one ordered path of state transitions plus one hard build threshold; it fails the gate if written as a list of store settings.
- **Coverage:** Q1 `Unanswered` now; Q2 and Q3 `Partial` only with the amendment raised in the same pass; Q4 cites F2; Q5 marks F1 as a pointer; Q7's F2 credit holds while the review ask stays in F2's body; Q8 drops F2; Q11 names F1 and F2. F3 retires by the F6 stub, not `Unsupported`.

### Moderator rulings on the contested points

1. **F1: floor and hypothesis (QA items 8, 10; Auditor A, B, E).** All three seats agree. **Ruling:** F1 is rewritten as two tiers in one `F#`. *Floor* (Med): every creative, playable, store screenshot and creator video depicts real core gameplay that exists in the build and works as shown [S77][S78][S177], binding in the five markets; the ASA rulings [S79][S80][S81][S82][S83] are the UK reference pattern, quoted with the part-of-game half. The floor alone is a creative-brief rule and a PRD constraint row, not a lever. *Hypothesis* (Low, design inference): making the first board the shared referent of ad, playable, store media and creator video raises D1 and D7, read as a gradient over the distance from first open to the depicted state. The structural content, and the reason F1 passes the gate, is that coupling: one referent, and a playable cut from shipped first-board code. The headline confidence becomes **Low** under the weakest-essential-claim rule. The prior SEA F4 is quoted as written ("reachable", not "guarantees"). The "funded operators" line is labelled the Q4 researcher inference.
2. **"Same standard" and `evidence.md` line 173 (QA item 10a; Domain Expert; Auditor F).** The two rule-makers converge on a principle across different surfaces and enforcement, and each component is Med under the single-source cap. **Ruling:** the synthesis carries Med for the floor and for its binding force in SEA, and `evidence.md` line 173 is recalibrated from High to Med at source with the reason inline (action 4), so the synthesis and the evidence file agree. Lowering a label is within the calibration rule; no label is raised. Apple 2.3 (R2) enters as external corroboration only.
3. **F1 counter-evidence.** Block Out!'s credited "AI hooks imitating real-life clips" [S5] and the S74 study of players who keep playing misrepresented games are named in F1 as counter-evidence. S74 is cited only for what `evidence.md` line 168 states (Low). The abstract's motivation and coping detail ("curiosity and easy entertainment", "adaptive and reconciled play") stays in `references.md` R4 and is cited as `[ref: R4]`, not added to `evidence.md`, because it did not go through this study's verification.
4. **F2: narrowing and fold-in path (QA items 2, 5, 11).** **Ruling:** F2's headline becomes one ordered path of state transitions plus one hard build threshold: per-market store listing → pre-registration → launch-day auto-install for opted-in devices → first board → consent state at a natural break → value moment → notification ask; base install at or under 200 MB. Localized listings credit prior SEA F7, the install budget prior SEA F8. F2 states its dependency on F1's creative test for traffic (without it experiments read "Draw" [S41]), the soft-launch and pre-registration conflict (design inference; the user's decision), Android-only scope, the [S25] country-mix confound, and that the corpus holds no case of an organic path carrying a block launch (Q4 researcher inference). Auto-install is corrected: it removes the store revisit for opted-in devices and does not open the game; prior F4's play-first rule closes the last step. The review ask leaves the headline and stays in the body as the closing step, one ask per quota window. No share-link content is backfilled into F2.
5. **F3: retirement form (QA item 12).** All three seats recommend option (b) and the prior F6 stub convention. **Ruling:** F3 is folded into F2 and kept as a retired stub, numbered item 3 in `## Design implications`, not the inline-bold `Unsupported` form in `## Gaps & caveats`. Reasons: (a) `Unsupported` means not grounded or a surface tweak; F3's rule inventory is grounded (first-party pages and law-firm readings; High for VN PDPL in force and Sandbox deprecation), so `Unsupported` would state a weakness the evidence does not have; (b) the numbered item keeps the litreview `F#` form, so a set comparison over `F#` still finds F3 and nothing is renumbered; (c) it follows the prior SEA F6 stub (2026-12-16); (d) the stub tells a citing PRD to record `Retired upstream`. Option (a) is rejected because it rewrites an approved plan rule after the evidence; option (c) because it edits a closed study's finding from outside it. The fold-marker contract amendment is raised again in `## Gaps & caveats`; this review does not edit the contract.
6. **Q1: `Unanswered` vs `Partial`.** The Domain Expert and Auditor say `Unanswered` now; the Skeptic offered it as the honest option. Q1 asks for a trajectory; under the plan's one-wave fallback every verified claim is a level, and the only cross-wave direction for block is a researcher inference. **Ruling:** Q1 becomes `Unanswered`, with its reason (trend not verifiable; gated reports not accessed) and its destination (the existing `## Evidence gaps for primary research` row on per-country, per-format trajectory). The levels stay as D1 decision support. A status less generous than the plan's `Partial` needs no justification under Vocabulary 2; the row says what changed.
7. **Q2 and Q3: `Partial` with the amendment raised (QA item 1).** Both have verified partial answers held as D1 decision support. **Ruling:** keep `Partial`, add the declared deviation to each row, and raise the contract amendment in `## Gaps & caveats` in this pass: Vocabulary 2 should let a `Partial` row under a recorded No-Go name the verdict and the decision-support location in place of an `F#`. Re-statusing them to `Unanswered` would understate verified content.
8. **Row edits Q4, Q5, Q7, Q8, Q11.** Q4 cites F2 (decision support: no organic block-puzzle case) and adds "no organic block-puzzle case" to its survivorship line. Q5 drops F1 to a pointer to the per-country CPI table. Q7 keeps its F2 credit (the review ask stays in F2's body) and its confidence moves from High to Med for the fidelity floor. Q8 drops F2 and stays `Partial` on F1; the share-loop gap's `Feeds` cell becomes "No current `F#`". Q11 names F1 and F2. No row is more generous than PLAN's `Answerable?`.
9. **S74 venue (Auditor G; Domain Expert).** The Auditor and I both opened the Crossref record `sources.md` already logs: *Proceedings of the ACM on Human-Computer Interaction* 9(6), 606-636, 2025, authors Moradzadeh, Oh, Gui, Kou. **Ruling:** correct the metadata labels in `sources.md` (S74), `evidence.md` line 168 and the `## Sources table` mirror (actions 1 to 3). These are bibliographic labels, not claim content: the claim text is unchanged, the read status becomes "abstract only (Crossref record)", and the confidence stays Low. The Domain Expert's E4 author list (two authors) is corrected to four in `references.md`.
10. **E1 to E6 into `references.md`.** **Admission rule** (as in the prior SEA study): a source enters only if its full text, its official page or its catalogue record was actually opened, and it supports only what that opened text shows. All six pass: E1, E3 and E4 by Crossref records (opened by the moderator; E4 also by the Auditor), E2 by the Apple guidelines page (read by the Domain Expert, 2026-12-19), E5 and E6 by their USENIX presentation pages with abstracts (opened by the moderator; the 157-participant, 84%, 473-participant and "timing limited when rationales are present" figures match). They become R1 to R6. None raises a label. R1 (other domain) is a named mechanism for a Low hypothesis; R5 and R6 qualify the folded F3 content and shape F2's 2×2 validation. Recorded in passing: the Crossref record dates R3 (the paper behind [S71]) to Oct 2024, while `evidence.md` gives the Jan 2025 press-release date; no claim depends on the date, so no action.
11. **Disposition of the 14 Mode B QA items.** Every inline callout is removed by the action that resolves it; the QA record stays and gains a resolution line (action 49).
    1. Q1 to Q3 `Partial` with no `F#`: Q1 to `Unanswered`; Q2 and Q3 stay `Partial` with the deviation declared and the amendment raised (rulings 6, 7; actions 16 to 18, 24, 46).
    2. Q8 credits F2 with share-link content: F2 dropped from the Q8 row and the share-loop `Feeds` cell; no backfill (actions 22, 25, 44).
    3. "Cheap per install in four of the five markets": restated as the two bands against the US Android puzzle reference, the split labelled researcher inference (actions 12, 13).
    4. Researcher inferences stated as findings: labelled in TL;DR bullet 1, Theme 1 bullets 2 and 3, and Theme 8 bullet 1; the business read's 2026 half labelled too (actions 5, 6, 7, 26 to 28, 32, 33).
    5. Absences stated as fact: Festival "absence not confirmed for 2023 to 2026"; "no featuring effect was found for any title" (actions 29, 30, 41).
    6. VN influencer rule truncated: "or clearly understood" restored in Theme 10 and F1 (actions 34, 35, 40).
    7. Preamble's prior-finding list: corrected to prior F1 (D1 only), F4, F5, F7 and F8 (action 39).
    8. Prior F4 misstated as "guarantees": quoted as written (action 40).
    9. VN creator-post extension unlabelled: marked design inference and routed to counsel (action 40).
    10. F1 confidence: floor Med, headline Low, `evidence.md` line 173 recalibrated (actions 4, 10, 21, 31, 40).
    11. In-App Review quota and auto-install overstated: one ask per quota window; opted-in eligible devices only; auto-install does not open the game (actions 11, 41).
    12. F3 conflicts with the plan's Q11 rule: option (b), folded into F2 and retired as a stub (actions 23, 41, 42, 43, 48).
    13. Missing gap cells: "Creator rates not found" in PH; an iOS puzzle CPI gap note above the table (actions 36 to 38).
    14. Sort "global proxy" label: replaced with the waves' actual scopes (actions 8, 9).
12. **D1 No-Go.** All three seats confirm it: no verified claim at Med or above moves the SEA evidence toward one branch of prior SEA F1's fork. **Ruling:** the No-Go stands; the D1 paragraph gains that sentence (action 39), and the 2026 Sort and flow half of the business read is labelled researcher inference (action 5). The split verdict line in `README.md` is unchanged.

### Impact & Leverage Gate

| F# | Structural Lever | Gate result |
|---|---|---|
| F1 | Value Delivery & Time-to-Aha; System Architecture & Flow Topology | Pass, on the hypothesis: one referent shared by ad, playable, store media and the first session, with the playable cut from shipped first-board code. The core-gameplay floor alone is a compliance constraint, not a lever, and is carried inside F1 as such. |
| F2 | System Architecture & Flow Topology; Value Delivery & Time-to-Aha | Pass, as one ordered path of state transitions from store page to the return step plus one hard build threshold (200 MB). It would fail if written as a list of store settings; the rewrite keeps it a path. The review ask passes only as the path's closing step. |
| F3 | Flow Topology and Cognitive Load, claimed | Fails as a standalone `F#`: every evidence line is Q11, which PLAN admits only as constraints, and the measurable effect of the asks sits mainly in rationale copy (R5, R6). Its structural remainder (where the consent state and the notification ask sit) is one step of F2's path. Folded into F2 as a retired stub; grounded and not a surface tweak, so not `Unsupported`. |

No surviving finding is a surface-level UI, colour, button or micro-copy change. **No-Go (Low Research Leverage) for D2 was considered and rejected:** F1 and F2 each change a path the build owns (what the first session must deliver against every creative; the order of states from store page to return). The weak point is confidence, not leverage: both headline at Low, which the labels now state. **D1 keeps `No-Go: Low Research Leverage`.**

### Strengthened findings

| Finding | Verdict | Confidence Δ | Action |
|---|---|---|---|
| F1 (Creative-to-first-board fidelity) | Strengthen | ↓ (headline Medium becomes Low; fidelity standard High becomes Med for the floor and its binding force in SEA) | Recalibrate confidence and narrow the claim: split into a Med core-gameplay floor and a Low first-board hypothesis (design inference, read as a distance gradient, ECT as external mechanism); quote [S82]'s part-of-game scope; name counter-evidence ([S5], [S74], R4); quote prior F4 as written; restore the VN phrase; label the creator-post extension and the funded-operators line; Android-first measurement; ad-network policy gap declared (actions 4, 10, 21, 31, 40, 48). |
| F2 (Store page as a tested entry node) | Strengthen | unchanged (Low) | Narrow the claim to one ordered acquisition and first-run path with a 200 MB threshold; credit prior F7 and F8; declare the dependency on F1's test traffic, the soft-launch conflict, Android-only scope and the [S25] confound; correct auto-install; absorb F3's consent and notification states with a 2×2 validation (R5, R6); review ask as the closing step (actions 11, 14, 41, 43, 47). |
| F3 (Consent and permission asks after the first board) | Strengthen (fold) | n/a (content keeps its labels in F2) | Fold into F2; keep the ID as a retired stub; re-point Q11 and the consent and notification gap to F2 (actions 14, 23, 42, 43, 48). |

### Actions to apply

Each action names its target file, quotes the original wording verbatim, and gives the replacement. Every Original block is one or more whole lines that occur exactly once in its file (checked by script against the files as of 2026-12-19), and the actions do not overlap, so they can be applied in order with an exact-match check. "Delete" actions remove the quoted line and the blank line directly above it. The em-dashes inside `F#` prefixes are kept because the coverage contract's litreview form requires them.

**Sources and evidence metadata**

1. **Target:** `sources.md`. Row S74 (ruling 9). Bibliographic label and read status only.

Original (`sources.md`):
```text
| S74 | Mindtrek 2025 paper on "fake" games (Crossref record 10.1145/3748616) | https://api.crossref.org/works/10.1145%2F3748616 | found | 2026-12-18 | Snippet-only; paper not identified by URL or read. Academic (conference). |
```
Replace with:
```text
| S74 | Moradzadeh, S., Oh, J. S., Gui, X., Kou, Y., "Fake Game but Real Play: Exploring Player Motivations and Coping Strategies with Fake Games", *Proceedings of the ACM on Human-Computer Interaction* 9(6), 606-636, 2025 (Crossref record 10.1145/3748616) | https://api.crossref.org/works/10.1145%2F3748616 | found | 2026-12-18 | Crossref record (bibliographic data and abstract) read at peer review (2026-12-19); full text not read (Penn State listing HTTP 403). The earlier label "Mindtrek 2025 paper" was wrong and is corrected. Academic (journal); qualitative; references.md R4. |
```

2. **Target:** `evidence.md`. Line 168, the Q7 S74 claim (ruling 9). Venue and read-status labels only; the claim content and the Low label are unchanged.

Original (`evidence.md`):
```text
- [Q7] A 2025 Mindtrek paper interviewed 30 players about why they keep playing games whose ads misrepresent them, defining fake games by "misleading advertising (external referent) and perceived inauthenticity in gameplay (internal referent)". (confidence: Low; academic (conference) · qualitative · snippet-only) [S74]
```
Replace with:
```text
- [Q7] A 2025 paper in *Proceedings of the ACM on Human-Computer Interaction* 9(6) interviewed 30 players about why they keep playing games whose ads misrepresent them, defining fake games by "misleading advertising (external referent) and perceived inauthenticity in gameplay (internal referent)". (confidence: Low; academic (journal) · qualitative · abstract only (Crossref record; venue corrected from "Mindtrek" at peer review 2026-12-19)) [S74]
```

3. **Target:** `SYNTHESIS.md`. `## Sources table (S1..Sn)`, row S74 (mirror of action 1).

Original (`SYNTHESIS.md`):
```text
| S74 | Mindtrek 2025 paper on "fake" games (Crossref record 10.1145/3748616) | Snippet-only; paper not identified by URL or read. Academic (conference). |
```
Replace with:
```text
| S74 | Moradzadeh, S., Oh, J. S., Gui, X., Kou, Y., "Fake Game but Real Play: Exploring Player Motivations and Coping Strategies with Fake Games", *Proceedings of the ACM on Human-Computer Interaction* 9(6), 606-636, 2025 (Crossref record 10.1145/3748616) | Crossref record (bibliographic data and abstract) read at peer review (2026-12-19); full text not read (Penn State listing HTTP 403). The earlier label "Mindtrek 2025 paper" was wrong and is corrected. Academic (journal); qualitative; references.md R4. |
```

4. **Target:** `evidence.md`. Line 173, the two-rule-maker claim (ruling 2). Label recalibrated from High to Med; claim text unchanged.

Original (`evidence.md`):
```text
- [Q7] **Two independent rule-makers set the same fidelity standard:** Google Play requires store screenshots and videos that "reflect your app's actual experience" [S78], and the UK ASA requires game ads to show mechanics that exist and not to present a minor mode as core gameplay, with disclaimers not curing a mismatch [S79]. (confidence: High; Google Play (global) + UK · all-genre · first-party policy and regulator primary · in force, checked 2026-12-18 · confirm with local counsel before launch) [S78][S79]
```
Replace with:
```text
- [Q7] **Two independent rule-makers set the same fidelity standard:** Google Play requires store screenshots and videos that "reflect your app's actual experience" [S78], and the UK ASA requires game ads to show mechanics that exist and not to present a minor mode as core gameplay, with disclaimers not curing a mismatch [S79]. (confidence: Med, recalibrated from High at peer review 2026-12-19: [S78] and [S79] are each Med under the single-source cap, govern different surfaces (store media vs ads) under different enforcement, and only [S78] binds in the five markets, so they converge on one principle rather than set one rule; Google Play (global) + UK · all-genre · first-party policy and regulator primary · in force, checked 2026-12-18 · confirm with local counsel before launch) [S78][S79]
```

**Verdict and TL;DR**

5. **Target:** `SYNTHESIS.md`. Verdict block, business read for D1 (QA item 4; ruling 12).

Original (`SYNTHESIS.md`):
```text
  - **Business read for D1, recorded separately from the research verdict (per `PLAN.md` M1):** block puzzle grew in downloads and IAP globally in 2025, but each block format is led by one title at the top, and the IAP growth signals sit with the adjacent Sort and flow sub-genres by 2026. The data does not settle whether a new entrant has room (see Theme 3). This is a business judgement for the user, not a research finding.
```
Replace with:
```text
  - **Business read for D1, recorded separately from the research verdict (per `PLAN.md` M1):** block puzzle grew in downloads and IAP globally in 2025, but each block format is led by one title at the top. That the IAP growth signals sit with the adjacent Sort and flow sub-genres by 2026 is researcher inference (Low to Med): it joins a verified Sort series [S4][S3][S2] to a Q3 2026 level [S5] through two differently scoped top-10 lists. The data does not settle whether a new entrant has room (see Theme 3). This is a business judgement for the user, not a research finding.
```

6. **Target:** `SYNTHESIS.md`. TL;DR bullet 1 (QA item 4; ruling 6).

Original (`SYNTHESIS.md`):
```text
- **D1 decision support: block growth is two different markets under one label.** Downloads are led by one ad-only title with an endless-grid core and a level mode (*Block Blast!*: about 356M to 368M installs in 2025, modelled, #1 globally [S2]; #1 in TH and PH and #2 in ID in Q1 2025 [prior-SEA: S10]). IAP growth is a sliding/jam event: the block sub-genre's 2025 IAP spike (about $183M in Sensor Tower's taxonomy via Naavik, after a roughly 2,900% rise) was about 75% one jam title [prior-SEA: S26]. The IAP-only firm figures exclude the endless-grid leader, which sells no IAP [prior-SEA: S34][prior-SEA: S25]. Confidence Med for each level; no per-country, per-format trend exists (one Sensor Tower SEA wave, Q1 2025).
```
Replace with:
```text
- **D1 decision support: block growth is two different markets under one label.** Downloads are led by one ad-only title with an endless-grid core and a level mode (*Block Blast!*: about 356M to 368M installs in 2025, modelled, #1 globally [S2]; #1 in TH and PH and #2 in ID in Q1 2025 [prior-SEA: S10]). The block sub-genre's 2025 IAP spike (about $183M in Sensor Tower's taxonomy via Naavik, after a roughly 2,900% rise) was about 75% one jam title [prior-SEA: S26]; reading the spike as a sliding/jam event is researcher inference from that share. The IAP-only firm figures exclude the endless-grid leader, which sells no IAP [prior-SEA: S34][prior-SEA: S25]. Confidence Med for each level; no per-country, per-format trend exists (one Sensor Tower SEA wave, Q1 2025), so Q1 is `Unanswered` as a trend question and these are levels.
```

7. **Target:** `SYNTHESIS.md`. Delete the QA item 4 callout under TL;DR bullet 1.

Original (`SYNTHESIS.md`):
```text
> [Principal Researcher] QA item 4 (also Theme 1 and Theme 8, see the callouts there). "IAP growth is a sliding/jam event" is listed in `evidence.md` under *Researcher inferences (not evidence)*, not under `## Verified claims`. The supporting figure (Color Block Jam about 75% of 2025 block IAP) is verified; the characterisation is not. Label it researcher inference, or restate it as the verified share.
```
Replace with: (delete this line and the blank line above it)

8. **Target:** `SYNTHESIS.md`. TL;DR bullet 2 (QA item 14).

Original (`SYNTHESIS.md`):
```text
- **D1 decision support: the adjacent growth sits in Sort and flow titles.** Sort grew across three AppMagic waves (x12 in H1 2024, x5.6 in 2024 in Tier-1 West, +116% in 2025) [S4][S3][S2], and by Q3 2026 six of AppMagic's top-10 hybridcasual puzzles by IAP were flow or conveyor games [S5] (Med; IAP only; global proxy). Screw is revenue up, downloads down, with two hits [prior-SEA: S26][prior-SEA: S25].
```
Replace with:
```text
- **D1 decision support: the adjacent growth sits in Sort and flow titles.** Sort grew across three AppMagic waves (x12 in H1 2024, x5.6 in 2024 in Tier-1 West, +116% in 2025) [S4][S3][S2], and by Q3 2026 six of AppMagic's top-10 hybridcasual puzzles by IAP were flow or conveyor games [S5] (Med; IAP only; the x12 and x5.6 waves are Tier-1 West and the +116% has unstated scope). Screw is revenue up, downloads down, with two hits [prior-SEA: S26][prior-SEA: S25].
```

9. **Target:** `SYNTHESIS.md`. Delete the QA item 14 callout.

Original (`SYNTHESIS.md`):
```text
> [Principal Researcher] QA item 14. The scope label "global proxy" does not fit two of the three Sort waves: x12 (H1 2024) [S4] and x5.6 (2024) [S3] are Tier-1 West, and the 2025 +116% [S2] has unstated scope. Theme 2 labels them correctly; align the TL;DR label (for example "Tier-1 West and unstated scope; IAP only").
```
Replace with: (delete this line and the blank line above it)

10. **Target:** `SYNTHESIS.md`. TL;DR bullet 3 (QA item 10; ruling 2; Auditor C).

Original (`SYNTHESIS.md`):
```text
- **D2: the only fidelity rule in the corpus is set by two independent rule-makers, and it binds the player's path.** Google Play requires store media that "reflect your app's actual experience" [S78], and the UK ASA bans game ads that show mechanics not in the game or present a minor mode as core gameplay, with disclaimers not curing the mismatch [S79][S80] (High for the standard; UK is a reference point, not SEA law). No traceable figure measures the retention cost of a misleading ad; the circulating 32% vs 14% D1 figure is quarantined as untraceable [S75]. F1 makes the first board the referent of every creative.
```
Replace with:
```text
- **D2: two independent rule-makers set a core-gameplay fidelity floor, and it binds the player's path.** Google Play requires store media that "reflect your app's actual experience" [S78], Google Ads bars ad-to-app inconsistency [S77], and the UK ASA bans game ads that show mechanics not in the game or present a minor mode as core gameplay, with disclaimers not curing the mismatch [S79][S80], while allowing an ad to focus on one part of a game if that part works as shown [S82] (Med for the floor and for its binding force in SEA; UK is a reference point, not SEA law). No traceable figure measures the retention cost of a misleading ad; the circulating 32% vs 14% D1 figure is quarantined as untraceable [S75]. F1 holds every creative to that floor and tests the first board as their shared referent, a Low hypothesis.
```

11. **Target:** `SYNTHESIS.md`. TL;DR bullet 4 (QA item 11; Auditor D; ruling 4).

Original (`SYNTHESIS.md`):
```text
- **D2: free store tools have documented mechanics and no published effect sizes.** Pre-registration runs up to 90 days per country with auto-install up to 200 MB on cellular [S42]; store listing experiments can optimise for pre-registration clicks [S41]; up to 50 custom store listings target countries or keywords [S39][S40] (Med each; first-party). No 2022 to 2026 source gives an organic install share, a featuring lift or an experiment lift for casual games. F2 turns these into one tested entry path.
```
Replace with:
```text
- **D2: free store tools have documented mechanics and no published effect sizes.** Pre-registration runs up to 90 days per country with auto-install up to 200 MB on cellular for opted-in devices [S42]; store listing experiments can optimise for pre-registration clicks [S41]; up to 50 custom store listings target countries or keywords [S39][S40] (Med each; first-party). No 2022 to 2026 source gives an organic install share, a featuring lift or an experiment lift for casual games. F2 orders these into one entry path, fed by F1's creative test traffic.
```

12. **Target:** `SYNTHESIS.md`. TL;DR bullet 5 (QA item 3).

Original (`SYNTHESIS.md`):
```text
- **D2: paid UA is cheap per install in four of the five markets and slow to pay back.** Android puzzle CPI in Q3 2026 was $0.22 (VN) to $0.69 (MY) [prior-SEA: S49] (Low; one vendor, one wave); casual D7 ROAS averaged about 5% and Android casual D30 ROAS 15% on one ad network [S27][S29] (Low). The one block publisher that credits a channel credits paid UA run at short-term negative ROI [S15][prior-SEA: S36] (Med that it says so; single-title). For a team with no UA budget, paid scale is decision support for later, not the launch channel (**design inference**, Low).
```
Replace with:
```text
- **D2: paid UA installs cost a fraction of the US level in all five markets and pay back slowly.** Android puzzle CPI in Q3 2026 fell into a $0.22 to $0.29 band (VN, ID, PH) and a $0.61 to $0.69 band (TH, MY), against $4.81 in the US [prior-SEA: S49] (Low; one vendor, one wave; the two-band split is researcher inference); casual D7 ROAS averaged about 5% and Android casual D30 ROAS 15% on one ad network [S27][S29] (Low). The one block publisher that credits a channel credits paid UA run at short-term negative ROI [S15][prior-SEA: S36] (Med that it says so; single-title). For a team with no UA budget, paid scale is decision support for later, not the launch channel (**design inference**, Low).
```

13. **Target:** `SYNTHESIS.md`. Delete the QA item 3 callout.

Original (`SYNTHESIS.md`):
```text
> [Principal Researcher] QA item 3. "Cheap per install in four of the five markets" does not trace. AppsFlyer's Android puzzle CPI splits into a $0.22 to $0.29 band (VN, ID, PH) and a $0.61 to $0.69 band (TH, MY), which is three markets, and `evidence.md` records that split as a researcher inference. "Cheap" also needs a reference point (for example US Android puzzle $4.81 [prior-SEA: S49]). Restate as the two bands, or say which comparison makes four markets cheap.
```
Replace with: (delete this line and the blank line above it)

14. **Target:** `SYNTHESIS.md`. TL;DR bullet 6 (F3 fold; ruling 5).

Original (`SYNTHESIS.md`):
```text
- **D2: the order of asks around the first board is now a legal and platform constraint.** Android 13+ ships notifications off until a runtime grant, and Google recommends asking in context, later [S175]; Apple bars gating or rewarding tracking consent [S174]; Vietnam's PDPL (in force 1 Jan 2026) treats silence as no consent [S155][S156] (High for in force); Android Privacy Sandbox is deprecated [S169][S170][S171][S172] (High). F3 sequences these asks after the first board.
```
Replace with:
```text
- **D2: the order of asks around the first board is now a legal and platform constraint.** Android 13+ ships notifications off until a runtime grant, and Google recommends asking in context, later [S175]; Apple bars gating or rewarding tracking consent [S174]; Vietnam's PDPL (in force 1 Jan 2026) treats silence as no consent [S155][S156] (High for in force); Android Privacy Sandbox is deprecated [S169][S170][S171][S172] (High). F2 places these asks as states on the acquisition path after the first board (F3 was folded into F2 at peer review).
```

15. **Target:** `SYNTHESIS.md`. TL;DR biggest caveat (ruling 6).

Original (`SYNTHESIS.md`):
```text
- **Biggest caveat.** Nearly every UA, creative and organic figure is vendor client-base data from a firm that sells the channel it measures, capped at Med or Low. Q5's per-country puzzle CPI rests on one AppsFlyer page, Q8's reach on one DataReportal edition, and Q4's block channel credit on one publisher's self-report. Every regulatory point is a literature summary: confirm with local counsel before launch. Q12 (how *our* concept acquires players) is unanswered by design.
```
Replace with:
```text
- **Biggest caveat.** Nearly every UA, creative and organic figure is vendor client-base data from a firm that sells the channel it measures, capped at Med or Low. Q5's per-country puzzle CPI rests on one AppsFlyer page, Q8's reach on one DataReportal edition, and Q4's block channel credit on one publisher's self-report. Every regulatory point is a literature summary: confirm with local counsel before launch. Q12 (how *our* concept acquires players) is unanswered by design, and Q1 is unanswered as a trend question.
```

**Coverage table**

16. **Target:** `SYNTHESIS.md`. Coverage row Q1 (ruling 6; QA item 1).

Original (`SYNTHESIS.md`):
```text
| Q1 | Block-puzzle downloads and revenue 2022 to 2026, global and per market, per format; growth, plateau or decline | Partial | **No `F#`, by design: D1 is `No-Go: Low Research Leverage`.** Decision support in the Verdict, the TL;DR and Theme 1. Answered as levels: global block growth in 2025 (downloads and IAP, three firms, never joined), one same-series SEA rank trend for one title, one Sensor Tower SEA wave of block sub-genre ranks (Q1 2025). Missing: any per-country, per-format **trend** (one-wave fallback: `Unanswered` for the trend cell); any MY block data; any method-stated ad revenue; level-grid and tetromino series. | Med for the global levels (modelled, one firm each); none for per-country trends |
```
Replace with:
```text
| Q1 | Block-puzzle downloads and revenue 2022 to 2026, global and per market, per format; growth, plateau or decline | Unanswered | **Reason:** the question asks for a trajectory, and no trend is verified. Under the plan's one-wave fallback (gated trend reports not accessed; `corpus/` empty) every verified claim is a level: global block growth in 2025 (downloads and IAP, three firms, never joined), one same-series SEA rank trend for one title, one Sensor Tower SEA wave of block sub-genre ranks (Q1 2025). The only cross-wave direction for block ("rose in every wave found") is a researcher inference. Also missing: any MY block data; any method-stated ad revenue; level-grid and tetromino series. **Destination:** `## Evidence gaps for primary research`, row "Per-country, per-format block trajectory". The levels stay as D1 decision support (Verdict, TL;DR, Theme 1); no `F#`, because D1 is `No-Go: Low Research Leverage`. Changed at peer review (2026-12-19) from `Partial`. | Med for the global levels (modelled, one firm each); none for any trend |
```

17. **Target:** `SYNTHESIS.md`. Coverage row Q2 (ruling 7; QA item 1).

Original (`SYNTHESIS.md`):
```text
| Q2 | Adjacent sub-genres (sort, screw, sliding/jam) and where block sits | Partial | **No `F#` (D1 No-Go).** Decision support in the TL;DR and Theme 2. Global and Tier-1 West sub-genre sizes and stated changes; block is the smallest of Block, Screw and Sort by 2025 IAP in one taxonomy. Missing: any per-country sub-genre trend (`Unanswered` cell); any sub-genre ad revenue. | Med (global proxy, IAP only) |
```
Replace with:
```text
| Q2 | Adjacent sub-genres (sort, screw, sliding/jam) and where block sits | Partial | **No `F#` (D1 No-Go).** Decision support in the TL;DR and Theme 2. Global and Tier-1 West sub-genre sizes and stated changes; block is the smallest of Block, Screw and Sort by 2025 IAP in one taxonomy. Missing: any per-country sub-genre trend (`Unanswered` cell); any sub-genre ad revenue. Declared deviation: this `Partial` names the D1 No-Go and its decision-support location in place of an `F#`; contract amendment raised in `## Gaps & caveats`. | Med (global and Tier-1 West proxy, IAP only) |
```

18. **Target:** `SYNTHESIS.md`. Coverage row Q3 (ruling 7; QA item 1).

Original (`SYNTHESIS.md`):
```text
| Q3 | Concentration and saturation or headroom signals | Partial | **No `F#` (D1 No-Go).** Decision support in the Verdict's business read and Theme 3. Top-title shares (snapshots from three firms, never joined), launch counts and hit rates for non-block sub-genres, labelled analyst opinion. Missing: concentration over time from one firm (`Unanswered`); any SEA-level concentration; block-only launch counts or hit rates. | Med for snapshots; analyst opinion labelled as such |
```
Replace with:
```text
| Q3 | Concentration and saturation or headroom signals | Partial | **No `F#` (D1 No-Go).** Decision support in the Verdict's business read and Theme 3. Top-title shares (snapshots from three firms, never joined), launch counts and hit rates for non-block sub-genres, labelled analyst opinion. Missing: concentration over time from one firm (`Unanswered`); any SEA-level concentration; block-only launch counts or hit rates. Declared deviation: this `Partial` names the D1 No-Go and its decision-support location in place of an `F#`; contract amendment raised in `## Gaps & caveats`. | Med for snapshots; analyst opinion labelled as such |
```

19. **Target:** `SYNTHESIS.md`. Coverage row Q4 (ruling 8).

Original (`SYNTHESIS.md`):
```text
| Q4 | How 2022 to 2026 chart entrants got there (timing, publisher type, channel, differentiator) | Partial | F1 (decision support: the credited channel and publisher routes); D1 decision support in Theme 4. Two block cases (one paid-UA self-report, one publisher-backed jam title), a publisher funnel base rate, a non-block postmortem. Missing: launch-to-chart interval for any block title (launch year unresolved); any SEA-headquartered block studio account; any failed-launch postmortem. Survivorship bias stands. | Med for what publishers say; Low as evidence of cause |
```
Replace with:
```text
| Q4 | How 2022 to 2026 chart entrants got there (timing, publisher type, channel, differentiator) | Partial | F1 (decision support: the credited channel and publisher routes) and F2 (decision support: no organic block-puzzle launch case in the corpus); D1 decision support in Theme 4. Two block cases (one paid-UA self-report, one publisher-backed jam title), a publisher funnel base rate, a non-block postmortem. Missing: launch-to-chart interval for any block title (launch year unresolved); any SEA-headquartered block studio account; any failed-launch postmortem. Survivorship bias stands; no organic block-puzzle case. | Med for what publishers say; Low as evidence of cause |
```

20. **Target:** `SYNTHESIS.md`. Coverage row Q5 (ruling 8).

Original (`SYNTHESIS.md`):
```text
| Q5 | Paid UA cost: CPI by country and trend, ROAS and payback, minimum budgets | Partial | F1 and F2 (decision support), per-country acquisition table. Android puzzle CPI for all five (one wave), an all-gaming CPI series for 2024 and 2025, casual ROAS from one network. Missing: iOS puzzle CPI for any of the five; a puzzle CPI trend; any SEA ROAS or payback; a dollar test or scale budget. | Low (single vendor per sub-answer) |
```
Replace with:
```text
| Q5 | Paid UA cost: CPI by country and trend, ROAS and payback, minimum budgets | Partial | F2 (decision support: payback, and why the organic path carries the launch); F1 only points to the per-country CPI table. Per-country acquisition table. Android puzzle CPI for all five (one wave), an all-gaming CPI series for 2024 and 2025, casual ROAS from one network. Missing: iOS puzzle CPI for any of the five; a puzzle CPI trend; any SEA ROAS or payback; a dollar test or scale budget. | Low (single vendor per sub-answer) |
```

21. **Target:** `SYNTHESIS.md`. Coverage row Q7 (rulings 2, 8; QA item 10).

Original (`SYNTHESIS.md`):
```text
| Q7 | Creative formats, pre-build creative testing, creative-to-first-session fidelity, rating prompts, misleading-ad policy | Partial | F1 (fidelity, creative testing as decision support), F2 (rating prompt placement). Creative-format shares, the fidelity standard from two rule-makers, the In-App Review rules. Missing: any quantitative retention, uninstall or rating effect of misleading creatives (the circulating figure is quarantined); a first-party no-build CPI test account; any SEA creative data. | High for the fidelity standard; Med for prompt rules; Low for format effects |
```
Replace with:
```text
| Q7 | Creative formats, pre-build creative testing, creative-to-first-session fidelity, rating prompts, misleading-ad policy | Partial | F1 (core-gameplay floor and first-board hypothesis; creative testing as decision support), F2 (rating prompt placement as the closing step of the path). Creative-format shares, the fidelity principle from two rule-makers, the In-App Review rules. Missing: any quantitative retention, uninstall or rating effect of misleading creatives (the circulating figure is quarantined); a first-party no-build CPI test account; any SEA creative data; ad-network creative policies. | Med for the fidelity floor (Play and Google Ads policies, single-source cap; ASA a UK reference point); Med for prompt rules; Low for format effects |
```

22. **Target:** `SYNTHESIS.md`. Coverage row Q8 (QA item 2; ruling 8).

Original (`SYNTHESIS.md`):
```text
| Q8 | Social, creator and community channels; share and invite loops | Partial (plan: split) | F1 (creator content carries the fidelity duty and per-market disclosure), F2 (a share or creator link lands on the store-page path), per-country acquisition table. **Platform reach: Partial**, all five markets from one dataset. **SEA creator cost and effect for games: Unanswered** (no game rate card or measured effect; destination `## Evidence gaps for primary research`). **Share loops:** definitions only, no measured effect. | Med for reach (one dataset); Low for creators and share loops |
```
Replace with:
```text
| Q8 | Social, creator and community channels; share and invite loops | Partial (plan: split) | F1 (creator content carries the fidelity duty and per-market disclosure), per-country acquisition table. **Platform reach: Partial**, all five markets from one dataset. **SEA creator cost and effect for games: Unanswered** (no game rate card or measured effect; destination `## Evidence gaps for primary research`). **Share loops:** definitions only, no measured effect; no current `F#` (destination `## Evidence gaps for primary research`). | Med for reach (one dataset); Low for creators and share loops |
```

23. **Target:** `SYNTHESIS.md`. Coverage row Q11 (F3 fold; ruling 5).

Original (`SYNTHESIS.md`):
```text
| Q11 | Acquisition-specific regulation and platform policy new to this study | Partial | Constraints inside F1, F2 and F3, and the per-country acquisition table (never a standalone `F#`). Influencer and advertising rules for all five, consent and data rules for all five, platform rules. Missing: primary texts of Law 75/2025, the CMCF Code and Guidelines, EPI and the ASC Code; any ad-ID-specific rule (absence not confirmed in all five); VN influencer penalties. | High for VN Law 75/2025 and PDPL being in force and for Sandbox deprecation; Med elsewhere |
```
Replace with:
```text
| Q11 | Acquisition-specific regulation and platform policy new to this study | Partial | Constraints inside F1 and F2 (F3 folded into F2 at peer review, 2026-12-19), and the per-country acquisition table (never a standalone `F#`). Influencer and advertising rules for all five, consent and data rules for all five, platform rules. Missing: primary texts of Law 75/2025, the CMCF Code and Guidelines, EPI and the ASC Code; any ad-ID-specific rule (absence not confirmed in all five); VN influencer penalties. | High for VN Law 75/2025 and PDPL being in force and for Sandbox deprecation; Med elsewhere |
```

24. **Target:** `SYNTHESIS.md`. Delete the QA item 1 callout under the coverage table.

Original (`SYNTHESIS.md`):
```text
> [Principal Researcher] QA item 1 (Q1, Q2, Q3 rows). The coverage contract's Vocabulary 2 requires a `Partial` row to name an `F#`; these three name none, because D1 is `No-Go: Low Research Leverage`. The deviation is declared in `## Gaps & caveats` and every row gives its reason, so the questions are accounted for. The contract has no value for "answered as decision support under a No-Go", so a human has to choose: accept the rows as recorded and raise the contract amendment, or re-status them under the current vocabulary. Status left unchanged.
```
Replace with: (delete this line and the blank line above it)

25. **Target:** `SYNTHESIS.md`. Delete the QA item 2 callout under the coverage table.

Original (`SYNTHESIS.md`):
```text
> [Principal Researcher] QA item 2 (Q8 row). The row says F2 covers "a share or creator link lands on the store-page path", and `## Evidence gaps for primary research` routes the share-loop and messenger gap to F2. F2 as written contains no share, invite or creator-link content: its recommendations are pre-registration, the 200 MB install, per-market listings and the review ask. Either add the share-link landing (for example a custom store listing as the destination of creator and share links, marked design inference) to F2, or drop F2 from the Q8 row and the gap row's `Feeds` cell.
```
Replace with: (delete this line and the blank line above it)

**Themes and the per-country table**

26. **Target:** `SYNTHESIS.md`. Theme 1, bullet 2 (QA item 4).

Original (`SYNTHESIS.md`):
```text
- Global block downloads rose in every wave found: Sensor Tower reports a "steady increase" from Q1 2022 to Q1 2023 with revenue declining [S1]; downloads rose 39.4% in 2025 in Sensor Tower's taxonomy [prior-SEA: S26]; AppMagic calls Block Puzzle the fastest-growing hypercasual sub-genre of 2025 in revenue and downloads [S2]. Different definitions, so a direction signal, not one series (confidence: Med) [S1][prior-SEA: S26][S2]
```
Replace with:
```text
- Global block downloads rose in every wave found, an aggregate that is researcher inference across three verified levels: Sensor Tower reports a "steady increase" from Q1 2022 to Q1 2023 with revenue declining [S1]; downloads rose 39.4% in 2025 in Sensor Tower's taxonomy [prior-SEA: S26]; AppMagic calls Block Puzzle the fastest-growing hypercasual sub-genre of 2025 in revenue and downloads [S2]. Different definitions, so a direction signal, not one series (confidence: Med for each underlying claim; the aggregate is researcher inference) [S1][prior-SEA: S26][S2]
```

27. **Target:** `SYNTHESIS.md`. Delete the QA item 4 callout in Theme 1.

Original (`SYNTHESIS.md`):
```text
> [Principal Researcher] QA item 4 (continued). The three underlying claims are verified at Med, but the aggregate "rose in every wave found" is `evidence.md`'s first Q1 researcher inference. Label the aggregate as researcher inference (it can then carry no label above Med). The same applies to the next bullet's lead clause, "The 2025 IAP spike is a sliding/jam event", which is the second Q1 researcher inference.
```
Replace with: (delete this line and the blank line above it)

28. **Target:** `SYNTHESIS.md`. Theme 1, bullet 3 (QA item 4).

Original (`SYNTHESIS.md`):
```text
- The 2025 IAP spike is a sliding/jam event: Block IAP about $183M after a roughly 2,900% rise with Color Block Jam about 75% of it (Sensor Tower via Naavik) [prior-SEA: S26]; Block Puzzle IAP x12 in H1 2025 [prior-SEA: S21] and $213M in 2025 [prior-SEA: S22] (AppMagic; not comparable with Naavik's figure); Color Block Jam earned $25M in Q1 2025 against $175K in Q4 2024 [prior-SEA: S24] (confidence: Med; IAP only; modelled)
```
Replace with:
```text
- The 2025 IAP spike sits with sliding/jam titles (researcher inference from the share figures that follow): Block IAP about $183M after a roughly 2,900% rise with Color Block Jam about 75% of it (Sensor Tower via Naavik) [prior-SEA: S26]; Block Puzzle IAP x12 in H1 2025 [prior-SEA: S21] and $213M in 2025 [prior-SEA: S22] (AppMagic; not comparable with Naavik's figure); Color Block Jam earned $25M in Q1 2025 against $175K in Q4 2024 [prior-SEA: S24] (confidence: Med; IAP only; modelled)
```

29. **Target:** `SYNTHESIS.md`. Theme 6, programs bullet (QA item 5).

Original (`SYNTHESIS.md`):
```text
- Google Play programs open to SEA studios: the Indie Games Accelerator (education and mentorship, no cash or featuring stated; 2024 cohort included studios from ID, PH and VN, none from TH or MY) [S45][S46] and Google Play x Unity (Indonesia) [S38] (confidence: Med). The Indie Games Fund and Festival editions found are not open to SEA (confidence: Med) [S48][S49][S50][S51][S52]
```
Replace with:
```text
- Google Play programs open to SEA studios: the Indie Games Accelerator (education and mentorship, no cash or featuring stated; 2024 cohort included studios from ID, PH and VN, none from TH or MY) [S45][S46] and Google Play x Unity (Indonesia) [S38] (confidence: Med). The Indie Games Fund editions found are not open to SEA, and no SEA or Asia-Pacific Festival edition was found (absence not confirmed for 2023 to 2026) (confidence: Med) [S48][S49][S50][S51][S52]
```

30. **Target:** `SYNTHESIS.md`. Delete the QA item 5 callout in Theme 6.

Original (`SYNTHESIS.md`):
```text
> [Principal Researcher] QA item 5 (also F2). For the Festival, `evidence.md` says no SEA or Asia-Pacific edition was found, with absence not confirmed for 2023 to 2026, and its sources are 2020 to 2022. "Not open to SEA" states the absence as fact. Carry "(absence not confirmed for 2023 to 2026)" here, as the Fund half can stand.
```
Replace with: (delete this line and the blank line above it)

31. **Target:** `SYNTHESIS.md`. Theme 7, the two-rule-maker bullet (ruling 2; mirrors action 4).

Original (`SYNTHESIS.md`):
```text
- **Two independent rule-makers set the same fidelity standard:** Google Play requires store screenshots and videos that "reflect your app's actual experience" [S78]; the UK ASA requires mechanics shown to exist in the game, bars presenting a minor mode as core gameplay, and rules that "Not all images represent actual gameplay" small print does not cure a mismatch [S79] (confidence: High) [S78][S79]
```
Replace with:
```text
- **Two independent rule-makers set one core-gameplay principle:** Google Play requires store screenshots and videos that "reflect your app's actual experience" [S78]; the UK ASA requires mechanics shown to exist in the game, bars presenting a minor mode as core gameplay, and rules that "Not all images represent actual gameplay" small print does not cure a mismatch [S79] (confidence: Med; each rule is single-source capped, they govern different surfaces under different enforcement, and only Google Play binds in the five markets; recalibrated from High at peer review) [S78][S79]
```

32. **Target:** `SYNTHESIS.md`. Theme 8, bullet 1 (QA item 4).

Original (`SYNTHESIS.md`):
```text
- TikTok, Facebook and YouTube each reach a majority of adults in all five markets (ad-audience estimates, all-population, Oct 2025); Instagram is weak in VN (11.4%) and PH (22.9%); Zalo (VN, 78.3M MAU) and LINE (TH, 56M MAU) are the national messengers (confidence: Med; one dataset) [S84][S85][S86][S87][S88]
```
Replace with:
```text
- TikTok, Facebook and YouTube carry large ad audiences in all five markets (ad-audience estimates, all-population, Oct 2025; per-market figures in the acquisition table). TikTok is stated against adults, Facebook and YouTube against total population, so "a majority of adults on all three in every market" is researcher inference. Instagram is weak in VN (11.4%) and PH (22.9%); Zalo (VN, 78.3M MAU) and LINE (TH, 56M MAU) are the national messengers (confidence: Med; one dataset) [S84][S85][S86][S87][S88]
```

33. **Target:** `SYNTHESIS.md`. Delete the QA item 4 callout in Theme 8.

Original (`SYNTHESIS.md`):
```text
> [Principal Researcher] QA item 4 (continued). "Each reach a majority of adults in all five markets" is the first Q8 researcher inference in `evidence.md`, and it is arithmetic: the verified claims give Facebook and YouTube shares of total population (Indonesia Facebook 42.2%), and only TikTok is stated against adults. Label it researcher inference, or cite the per-platform figures as the source states them.
```
Replace with: (delete this line and the blank line above it)

34. **Target:** `SYNTHESIS.md`. Theme 10, Vietnam bullet (QA item 6).

Original (`SYNTHESIS.md`):
```text
- Vietnam's amended Advertising Law (Law 75/2025/QH15) took effect on 1 Jan 2026 (confidence: High) [S135][S136][S137]; influencers must disclose advertising before and during promotion, must not promote products "they have not personally used", and bear legal liability (confidence: Med) [S135][S138]. Reused: Decree 147/2024 bars advertising an unlicensed game (confidence: Med) [prior-SEA: S122]
```
Replace with:
```text
- Vietnam's amended Advertising Law (Law 75/2025/QH15) took effect on 1 Jan 2026 (confidence: High) [S135][S136][S137]; influencers must disclose advertising before and during promotion, must not promote products "they have not personally used or clearly understood", and bear legal liability (confidence: Med) [S135][S138]. Reused: Decree 147/2024 bars advertising an unlicensed game (confidence: Med) [prior-SEA: S122]
```

35. **Target:** `SYNTHESIS.md`. Delete the QA item 6 callout in Theme 10.

Original (`SYNTHESIS.md`):
```text
> [Principal Researcher] QA item 6 (also F1). The verified wording is "promoting products or services they have not personally used or clearly understood" [S135]. The quotation here stops before "or clearly understood", and F1's recommendation turns it into "Vietnam requires influencers to have used the product". The rule is satisfied by use or by clear understanding, so both places overstate it. Restore the full phrase in both.
```
Replace with: (delete this line and the blank line above it)

36. **Target:** `SYNTHESIS.md`. Per-country table, note above the table (QA item 13b).

Original (`SYNTHESIS.md`):
```text
CPI cells carry their definition and data period and are **not ranked across definitions**. Reach is all-population ad audience (DataReportal Digital 2026, one dataset), not gamers. "Prior" marks a cell reused from a closed December study. Every regulatory cell: checked 2026-12-18; confirm with local counsel before launch.
```
Replace with:
```text
CPI cells carry their definition and data period and are **not ranked across definitions**. The CPI column is Android only: no iOS puzzle CPI was found for any of the five markets (declared gap). Reach is all-population ad audience (DataReportal Digital 2026, one dataset), not gamers. "Prior" marks a cell reused from a closed December study. Every regulatory cell: checked 2026-12-18; confirm with local counsel before launch.
```

37. **Target:** `SYNTHESIS.md`. Per-country table, PH row (QA item 13a).

Original (`SYNTHESIS.md`):
```text
| **PH** | $0.29 (Low) [prior-SEA: S49] | ≈$0.07 → ≈$0.10 (Low) [prior-ID: S210] | Facebook 95.8M (81.9%), TikTok 64.0M (81.8% of adults), YouTube 59.6M, Instagram 26.9M [S85] | 2024 Accelerator: 1 PH studio [S46]; alumni case 10M downloads in a year (Low) [S46]. Prior PH CPI +88% claim stays Low and unused [prior-SEA: S32] | ASC self-regulation plus the Consumer Act; influencer label clause **absence not confirmed** [S148][S149] | Data Privacy Act; soft opt-in not valid consent [S161][S162] |
```
Replace with:
```text
| **PH** | $0.29 (Low) [prior-SEA: S49] | ≈$0.07 → ≈$0.10 (Low) [prior-ID: S210] | Facebook 95.8M (81.9%), TikTok 64.0M (81.8% of adults), YouTube 59.6M, Instagram 26.9M [S85] | 2024 Accelerator: 1 PH studio [S46]; alumni case 10M downloads in a year (Low) [S46]. Creator rates not found. Prior PH CPI +88% claim stays Low and unused [prior-SEA: S32] | ASC self-regulation plus the Consumer Act; influencer label clause **absence not confirmed** [S148][S149] | Data Privacy Act; soft opt-in not valid consent [S161][S162] |
```

38. **Target:** `SYNTHESIS.md`. Delete the QA item 13 callout under the table.

Original (`SYNTHESIS.md`):
```text
> [Principal Researcher] QA item 13. `PLAN.md` asks for an explicit cell for every gap. Two are missing: (a) the PH "Organic and program signals" cell gives no creator-rate entry, while TH and MY say "Creator rates not found" (`evidence.md` declares no PH rate card); (b) the table carries Android puzzle CPI only, and the declared gap "iOS puzzle CPI for any of the five markets: not found" appears nowhere in it. Add "Creator rates not found" to PH and an iOS puzzle CPI gap (a column or a note above the table). Otherwise the table meets the criterion: CPI definitions and periods are in the headers, prior cells are marked, and nothing is ranked across definitions.
```
Replace with: (delete this line and the blank line above it)

**Design implications**

39. **Target:** `SYNTHESIS.md`. Preamble, its QA item 7 callout, and the D1 paragraph (QA item 7; ruling 12).

Original (`SYNTHESIS.md`):
```text
Each implication names its Structural Lever(s) per `PLAN.md`'s mapping (D2: **Flow Topology** for the player's path from creative or store page to install, first board and return; **Time-to-Aha** for the fidelity between what the creative or store page shows and what the first session delivers). UA economics, KPI gates, deal terms, budgets and CPI tables are **decision support** inside an `F#`, never a lever. Sentences that do not trace to a verified claim are labelled **design inference**. Confidence is no higher than the weakest essential supporting claim. Regulation appears only as constraints. These implications extend, and do not replace, the prior SEA study's F1, F4, F7 and F8, which they cite by name.

> [Principal Researcher] QA item 7. This list does not match the body. F1 to F3 cite the prior SEA F1 (D1 only), F4, F5 and F8, and `## Gaps & caveats` lists F4, F5 and F8. The prior F7 (per-market flow modules) is never cited, and F5 is cited in F3 but missing here. Correct the list to F1, F4, F5 and F8, or cite prior F7 where it applies (F1's per-market creator constraints are a natural fit).

**D1 (genre and format): `No-Go: Low Research Leverage`.** No `F#`. The trajectory evidence (Themes 1 to 4) ranks formats and sub-genres and describes concentration; none of it changes the prior SEA F1 core or its format fork. At most it sharpens the fork F1 already asks the user to decide first: the endless-grid side of the evidence is a downloads market led by one ad-only title, and the sliding/jam side is an IAP market led by one title (**design inference** from Themes 1 and 3). The business read is in the Verdict block at the top of this file. A citing PRD records nothing for D1.
```
Replace with:
```text
Each implication names its Structural Lever(s) per `PLAN.md`'s mapping (D2: **Flow Topology** for the player's path from creative or store page to install, first board and return; **Time-to-Aha** for the fidelity between what the creative or store page shows and what the first session delivers). UA economics, KPI gates, deal terms, budgets and CPI tables are **decision support** inside an `F#`, never a lever. Sentences that do not trace to a verified claim are labelled **design inference**. Confidence is no higher than the weakest essential supporting claim. Regulation appears only as constraints. These implications extend, and do not replace, the prior SEA study's F1 (D1 only), F4, F5, F7 and F8, which they cite by name.

**D1 (genre and format): `No-Go: Low Research Leverage`.** No `F#`. The trajectory evidence (Themes 1 to 4) ranks formats and sub-genres and describes concentration; none of it changes the prior SEA F1 core or its format fork. No verified claim at Med or above moves the SEA evidence toward one branch of that fork: the download side points to an endless-grid core with a level mode [prior-SEA: S10], the IAP side to jam titles (global, IAP only) [prior-SEA: S26], prior F1 already holds that fork, and what would tip it is analyst opinion [prior-SEA: S34] and researcher inference. At most the evidence sharpens the fork F1 already asks the user to decide first: the endless-grid side is a downloads market led by one ad-only title, and the sliding/jam side is an IAP market led by one title (**design inference** from Themes 1 and 3). The business read is in the Verdict block at the top of this file. A citing PRD records nothing for D1.
```

40. **Target:** `SYNTHESIS.md`. F1, the whole item from its headline to its QA item 10 callout (rulings 1 to 3; QA items 6, 8, 9, 10). The original headline is replaced; the original's decision-support lines for creative testing and publisher entry and its opener and concept-test recommendations are kept verbatim inside the replacement.

Original (`SYNTHESIS.md`):
```text
1. **F1 — Creative-to-first-board fidelity: make the first board the referent of every ad, playable, store screenshot and creator video, so the path from creative to first session delivers what was shown.**
   - **Lever:** Value Delivery & Time-to-Aha (the first session reaches the moment the creative promised); System Architecture & Flow Topology (creative → store page → install → first board as one continuous path with one referent, not three separately authored promises).
   - **Evidence:** the fidelity standard from two independent rule-makers [S78][S79] (High). The ASA applied it to puzzle ads and to a store listing in Nov 2026, cleared a cinematic opener followed by real core play, and applies it to playables and TikTok videos [S80][S81][S82][S83] (Med; UK). Google Ads bars ad-to-app inconsistency with suspension [S77] (Med); Play holds developers responsible for their ad networks and affiliates [S177] (Med). Players of fake-ad games report manipulation and anger [S71] (Med; no retention figures). A creative can win on IPM and lose on ROAS when it attracts players the game does not retain [S66][S67] (Med; vendor). Playables are framed as pre-qualifying players [S64] (Low). **No traceable quantitative evidence** links a misleading creative to lower D1, D7, ratings or uninstalls; the circulating 32% vs 14% D1 figure is quarantined [S75].
   - **Decision support carried here (not levers):**
     - *Creative testing.* The documented sequence is creative → CPI, IPM or CTR → retention and playtime on a prototype → ROAS at scale [S32][S66][S68][S69]; only the first step runs without a build, and a concept test on a creative the first session cannot match measures the creative, not the game (**design inference**). Android puzzle CPI levels for the five markets are in the per-country table (Low).
     - *Publisher entry.* SayGames asks for a gameplay video and Supersonic for video footage when no game is live [S120][S130] (Low to Med); so the publisher route also starts from real gameplay of the first board. Puzzle titles can pass at gates far above hyper-casual CPI bars (US$1.60 CPI in Voodoo's one example) [S118] (Low). Public revenue shares are 50 to 55% challenge terms, base unstated [S123][S124][S126].
     - *Chart entrants.* The one block title that credits a channel credits paid UA at short-term negative ROI [S15][prior-SEA: S36] (single-title); a recent block entrant credits playables and hooks imitating real-life clips [S5] (single-title). Funded operators only; failures undocumented.
   - **Recommendation:**
     - Author creatives *from* the first board, not toward a later mode: every creative, playable, store screenshot and video depicts a mechanic and a board state that the first session reaches. The prior SEA F4's scripted opening tray, which guarantees an early line clear, is the hook the creative shows. (**design inference** from [S78][S79]; the prior F4 rule is reused.)

       > [Principal Researcher] QA item 8. The prior SEA F4 does not say the opening tray "guarantees an early line clear". Its wording is "Script the opening tray(s) so a line clear is reachable within the first few placements and the opening run cannot end in a game over". Quote or paraphrase the prior rule as written: "reachable" is weaker than "guarantees", and a creative promising a guaranteed clear would set a fidelity duty the first session may not meet.
     - Build the playable ad as a slice of the real first board, so the playable and the first session share one interaction. (**design inference**; vendor framing [S64].)
     - Allow a non-gameplay opener (cinematic or theme) only as clearly separate from gameplay and followed by real core play, the pattern the ASA cleared [S80]. Use a fail-state creative only where the fail state is real gameplay [S80] (the recency-excluded 2020 "70 to 80% of winning creatives show a fail" guidance [S70] is not used).
     - Run any pre-build concept test only on creatives that the planned first session can deliver, read IPM as a creative signal, and do not read it as a game result before a prototype retention read [S66][S69].
     - Brief creators on the real build: Vietnam requires influencers to have used the product [S135], and the ASA applies the same standard to TikTok videos [S82] (UK). Creator content is therefore another surface of the same referent, with a per-market disclosure label (see the constraint).

       > [Principal Researcher] QA item 6 (continued). "Vietnam requires influencers to have used the product" overstates [S135], which reads "personally used or clearly understood". See the callout under Theme 10.
   - **Constraint (Q11):** Google Ads Misrepresentation [S77], Play Metadata [S78] and App Promotion [S177] apply in all five markets. VN: no advertising for an unlicensed game, creatives and creator posts included [prior-SEA: S122]; Law 75/2025 disclosure and liability for creators [S135]. MY: disclosure labels from 1 Dec 2026, not "sp" or bio-only [S143]. TH draft disclosure rule may pass [S145]. A single in-post label set meeting MY's format would cover the stated formats (**design inference**). Confirm with local counsel before launch.

     > [Principal Researcher] QA item 9. "No advertising for an unlicensed game, creatives and creator posts included" extends the verified claim, which says only that Decree 147/2024 bars advertising an unapproved game [prior-SEA: S122]. That creator posts count as advertising under it is the researcher inference in `evidence.md` (Q11, Decree 147 plus Law 75/2025). Mark the extension **design inference** and route it to counsel.
   - **Validation:** in the soft launch, tag install cohorts by creative and compare D1, D7 and first-session length for creatives that depict the first board against compliant creatives that depict a later mode of the same game; set the primary metric and the minimum detectable effect before launch. Before that, a moderated playtest in which players see the creative and then play the first session, with a post-session expectation-match question and time to the depicted moment. A Play store listing experiment comparing screenshot sets drawn from the first board against sets drawn from later content, on install clicks.
   - **Confidence:** Medium. High for the fidelity standard as a binding constraint (two rule-makers, Google Play global); Low for the retention payoff, which no traceable figure measures and which is therefore **design inference**.

     > [Principal Researcher] QA item 10. Two calibration problems. (a) `evidence.md` gives High to the claim that two independent rule-makers set the same standard. Its binding force in the five markets rests on the Google Play Metadata and Google Ads policies alone, each Med under the single-source cap, because the ASA is a UK reference point. "High ... as a binding constraint" is therefore more generous than the evidence: say High for the standard, Med for its binding force in SEA. (b) The design-implications preamble sets confidence at no higher than the weakest essential supporting claim. F1's lever is Time-to-Aha, and its payoff is Low design inference, yet the headline is Medium. Either set the headline to Low, or reframe F1 so that its essential support is the compliance case (Med) and treat the retention payoff as the hypothesis the validation tests.
```
Replace with:
```text
1. **F1 — Creative-to-first-board fidelity: every creative shows real core gameplay that exists in the build (the floor), and the first board is tested as the shared referent of ad, playable, store media and creator video (the hypothesis).**
   - **Lever:** Value Delivery & Time-to-Aha (the hypothesis: the shorter the distance from first open to the state a creative depicts, the sooner the first session confirms what was shown); System Architecture & Flow Topology (creative → store page → install → first board as one path with one referent, not separately authored promises). The floor alone is a creative-production constraint, not a lever; it is carried here because the hypothesis builds on it.
   - **Evidence (floor):** Google Play requires store media that "reflect your app's actual experience" [S78] (Med); Google Ads bars "Inconsistencies between the ad and the landing page/app" and enforces by suspension [S77] (Med); Play holds developers responsible for their ad networks and affiliates [S177] (Med). These bind in all five markets: store surfaces through Play Metadata, ad surfaces only through [S77] and [S177]. The UK ASA sets the same core-gameplay test for ads, applied it to puzzle ads and to a store listing in Nov 2026, cleared a cinematic opener followed by real core play, and applies it to playables and TikTok videos [S79][S80][S81][S82][S83] (Med; UK reference point, not SEA law). Its scope: "an ad may focus on one part of a game, but what it shows must match how that part works" [S82][S83]. The two rule-makers converge on one principle across different surfaces and enforcement (Med; `evidence.md` recalibrated from High at peer review). External corroboration: Apple App Store Review Guideline 2.3 asks that screenshots and previews accurately reflect the app's core experience [ref: R2, see references.md], a second platform owner on iOS store surfaces; it adds corroboration and raises no label. No rule-maker sets a first-board referent; all set a core-gameplay floor.
   - **Evidence (hypothesis):** "first board" appears in no verified claim; the referent rests on the Q7 researcher inference that the first session should deliver the mechanic and difficulty the creative shows. Players of fake-ad games report "felt manipulation, negative emotions such as frustration and anger" [S71] (Med; 15 titles, qualitative, no retention figures). A creative can win on IPM and lose on ROAS when it attracts players the game does not retain [S66][S67] (Med; vendor). Playables are framed as pre-qualifying players [S64] (Low). Mechanism, transferred by inference: expectation-confirmation theory models continued use as a function of confirmed pre-use expectations [ref: R1, see references.md] (online banking, not games). **No traceable quantitative evidence** links a misleading or later-mode creative to lower D1, D7, ratings or uninstalls; the circulating 32% vs 14% D1 figure is quarantined [S75].
   - **Counter-evidence:** a recent block entrant credits its UA to playables and "AI hooks imitating real-life clips" [S5] (Med; single-title; landing page). Thirty interviewed players keep playing games whose ads misrepresent them [S74] (Low; abstract only), with motivations that include curiosity and easy entertainment [ref: R4, see references.md]. "Fakeness is a fluid state" [S71]. A mismatch does not by itself end play, which is why the payoff stays a hypothesis.
   - **Decision support carried here (not levers):**
     - *Creative testing.* The documented sequence is creative → CPI, IPM or CTR → retention and playtime on a prototype → ROAS at scale [S32][S66][S68][S69]; only the first step runs without a build, and a concept test on a creative the first session cannot match measures the creative, not the game (**design inference**). Android puzzle CPI levels for the five markets are in the per-country table (Low).
     - *Publisher entry.* SayGames asks for a gameplay video and Supersonic for video footage when no game is live [S120][S130] (Low to Med); so the publisher route also starts from real gameplay of the first board. Puzzle titles can pass at gates far above hyper-casual CPI bars (US$1.60 CPI in Voodoo's one example) [S118] (Low). Public revenue shares are 50 to 55% challenge terms, base unstated [S123][S124][S126].
     - *Chart entrants.* The one block title that credits a channel credits paid UA at short-term negative ROI [S15][prior-SEA: S36] (single-title); a recent block entrant credits playables and hooks imitating real-life clips [S5] (single-title). That every documented entrant is a funded operator and that failures are undocumented is the Q4 researcher inference: an absence in the sources, not proof.
   - **Recommendation:**
     - Floor: every creative, playable, store screenshot and creator video depicts a mechanic and a board state that exist in the build and work as shown [S77][S78][S177]. This is a creative-brief rule and a PRD constraint row, not a slice.
     - Hypothesis: author creatives *from* the first board, so the depicted state sits at distance zero from first open. The prior SEA F4 scripts the opening tray(s) "so a line clear is reachable within the first few placements and the opening run cannot end in a game over"; a creative may show that reachable clear and never promise a guaranteed one. (**design inference** from the Q7 researcher inference; the prior F4 rule is quoted as written.)
     - Build the playable ad as a slice of the shipped first-board code, so the playable and the first session share one interaction. (**design inference**; vendor framing [S64].)
     - Allow a non-gameplay opener (cinematic or theme) only as clearly separate from gameplay and followed by real core play, the pattern the ASA cleared [S80]. Use a fail-state creative only where the fail state is real gameplay [S80] (the recency-excluded 2020 "70 to 80% of winning creatives show a fail" guidance [S70] is not used).
     - Run any pre-build concept test only on creatives that the planned first session can deliver, read IPM as a creative signal, and do not read it as a game result before a prototype retention read [S66][S69].
     - Brief creators on the real build: Vietnam bars influencers from promoting products "they have not personally used or clearly understood" [S135], and the ASA applies the same standard to TikTok videos [S82] (UK). Creator content is therefore another surface of the same referent, with a per-market disclosure label (see the constraint).
   - **Constraint (Q11):** Google Ads Misrepresentation [S77], Play Metadata [S78] and App Promotion [S177] apply in all five markets. VN: Decree 147/2024 bars advertising an unlicensed game [prior-SEA: S122]; that creatives and creator posts count as such advertising is **design inference** (Decree 147 plus Law 75/2025) and a question for counsel. Law 75/2025 disclosure and liability for creators [S135]. MY: disclosure labels from 1 Dec 2026, not "sp" or bio-only [S143]. TH draft disclosure rule may pass [S145]. A single in-post label set meeting MY's format would cover the stated formats (**design inference**). The creative policies of the ad networks carrying SEA spend are not in the corpus (see `## Gaps & caveats`). Confirm with local counsel before launch.
   - **Validation:** in the soft launch, tag install cohorts by creative and read D1, D7 and first-session length against the **distance from first open to the depicted state** (time, sessions or levels), as a gradient across creatives rather than two arms; a first-board creative is distance zero, and every creative in the test meets the floor. Hold the prior F4 scripted opening stable across arms. Set the primary metric and the minimum detectable effect before launch. The per-creative cohort read is Android-first, because ATT zeroes the identifier of untracked iOS players [S174] (**design inference**). Before that, a moderated playtest in which players see the creative and then play the first session, with a post-session expectation-match question and time to the depicted moment. A Play store listing experiment comparing screenshot sets drawn from the first board against sets drawn from later content, on install clicks.
   - **Confidence:** Low. Med for the floor (Play and Google Ads policies under the single-source cap; ASA a UK reference point; Apple 2.3 external corroboration only); Low for the first-board hypothesis, which no traceable figure measures and which is **design inference**.
```

41. **Target:** `SYNTHESIS.md`. F2, the whole item from its headline to its confidence line (ruling 4; F3 content folded per ruling 5; QA items 2, 5, 11, 12). F3's recommendations on iOS ATT and attribution, the notification ask and the age rule are kept verbatim inside the replacement.

Original (`SYNTHESIS.md`):
```text
2. **F2 — The store page as a tested entry node: pre-registration with experiments before launch, auto-install into the first board at launch, localized listings matched to a localized first session, and one review ask placed after a value moment.**
   - **Lever:** System Architecture & Flow Topology (the path store page → pre-registration → launch-day auto-install → first board → review ask, with the store revisit removed); Value Delivery & Time-to-Aha (an auto-installed game opens straight to the first board).
   - **Evidence:** pre-registration mechanics: up to 90 days per country, Play notification at launch, auto-install up to 200 MB over cellular, one optional reward, 14-day conversion window [S42] (Med). Experiments can target pre-registration clicks, with up to 2 variants and under-powered "Draw" results [S41] (Med). Up to 50 custom listings by country or keyword, with Google advising translation into every language of the target country [S39][S40] (Med). Pre-registrants installed at about 50 to 60% in two non-casual cases [S43][S44] (Low; 2019). Organic is "usually the largest or second largest source" of installs [S37] (Low; 2018). In one non-block puzzle, localising raised D1 from about 25% to up to 40% [S25] (Med; single-title). Ratings move conversion in one direction with conflicting sizes [S54][S55][S56] (Low). In-App Review rules: after enough experience, no pre-filter question, no button, quota-limited [S76] (Med).
   - **Decision support carried here (not levers):** paid UA pays back slowly (casual D7 ROAS about 5%, Android casual D30 ROAS 15%, one network [S27][S29]; a D30 test needs at least 60 days [S30]), so for a team with no UA budget the organic store path carries the launch and paid UA is a later, gated decision (**design inference**, Low). Google Play programs open to SEA studios now: the Indie Games Accelerator and Google Play x Unity (Indonesia) [S45][S46][S38]; no featuring effect is published for any title.

     > [Principal Researcher] QA item 5 (continued). `evidence.md` declares the featuring effect "not found" in the sources searched. "Is published for any title" states a universal absence. Write "no featuring effect was found for any title".
   - **Recommendation:**
     - Open pre-registration per launch market and run store listing experiments with pre-registration clicks as the target metric, so the store page is a tested entry node before any player installs. (**design inference** from [S41][S42].)
     - Hold the base install at or under 200 MB, so pre-registrants auto-install over cellular and launch-day players open straight into the first board without a store revisit. This makes the prior SEA F8 first-download budget a hard threshold set by a platform mechanic. (**design inference** from [S42].)
     - Give each launch market its own custom store listing in the local language, and localise the first session to match, since a listing in one language that leads into a first session in another breaks the path (**design inference**; localisation evidence is one non-block title [S25]).
     - Place the single in-app review ask after a completed value moment (a cleared run or a won level), never behind a "Do you like the game?" pre-filter and never on a button [S76]. The quota makes it one ask, so its position in the flow matters more than its frequency. (**design inference** on placement; the rules are [S76].)

       > [Principal Researcher] QA item 11. Two first-party mechanics are stated more strongly than [S76] and [S42] support. (a) The In-App Review quota is time-bound: repeated calls "in a short period (for example under a month) might not always display a dialog", and the quota can change. It does not make the review "one ask" over the game's life. Restate it as one ask per quota window, with placement still the lever. (b) Above, "so pre-registrants auto-install over cellular" applies only to eligible devices whose users opted in to auto-install [S42]; the 200 MB budget removes the store revisit for that subset, not for every pre-registrant. Narrow both sentences; the headline and the lever hold.
   - **Constraint (Q11):** a personal developer account created after 13 Nov 2023 must meet app-testing requirements before pre-registration [S42]. Children's Google accounts under 13 are excluded from auto-install [S42]. In VN, whether a pre-registration listing before a licence counts as advertising an unlicensed game [prior-SEA: S122] is a counsel question (**design inference**). Store media must reflect the actual experience [S78] (F1). Confirm with local counsel before launch.
   - **Validation:** store listing experiments on pre-registration clicks per market (set the minimum detectable effect in Console before the run); pre-registration-to-install conversion within 14 days from Play Console; Play Console acquisition reports for the organic search and explore share of installs, since no published share exists; an A/B of review-ask placement (after the first cleared run vs after the third session) on ratings volume, average rating and D7.
   - **Confidence:** Low. The mechanics are Med (first-party, single-source cap); every effect size is Low or absent, and the path's benefit is **design inference**.
```
Replace with:
```text
2. **F2 — The acquisition path as one ordered sequence of states: per-market store listing → pre-registration → launch-day auto-install (opted-in devices) → first board → consent state at a natural break → value moment → notification ask, with the base install held at or under 200 MB.**
   - **Lever:** System Architecture & Flow Topology (the ordered path from store page to the return step, with the store revisit removed for opted-in pre-registrants and the consent and notification asks placed as states on the path); Value Delivery & Time-to-Aha (no ask stands between install and the first board). The first-run order of consent and notification asks was folded in from F3 at peer review (2026-12-19).
   - **Scope:** Android (Google Play). The evidence holds no iOS auto-install-by-size mechanic; iOS enters this path only through its ATT and consent states.
   - **Dependency on F1:** a team with no live game has one documented traffic source, F1's pre-build creative test. Routing its clicks to a per-market custom listing [S39][S40] with pre-registration open [S42] gives the listing experiment its sample and a pre-registration conversion read; without that traffic, experiments read "Draw" [S41] (**design inference**). "No UA budget" therefore means a small paid test budget.
   - **Evidence (path):** pre-registration mechanics: up to 90 days per country, Play notification at launch, auto-install up to 200 MB over cellular for opted-in devices, one optional reward, 14-day conversion window [S42] (Med). Experiments can target pre-registration clicks, with up to 2 variants and under-powered "Draw" results [S41] (Med). Up to 50 custom listings by country or keyword, with Google advising translation into every language of the target country [S39][S40] (Med). Pre-registrants installed at about 50 to 60% in two non-casual cases [S43][S44] (Low; 2019). Organic is "usually the largest or second largest source" of installs [S37] (Low; 2018). In one non-block riddle puzzle, localising the game raised D1 from about 25% to up to 40% [S25] (Med; single-title; 2021 data; game localisation, not listing localisation, and confounded by country mix: the blended first-test D1 hid strong US and weak non-English retention). Ratings move conversion in one direction with conflicting sizes [S54][S55][S56] (Low). In-App Review rules: after enough experience, no pre-filter question, no button, a time-bound quota [S76] (Med).
   - **Evidence (ask states, folded from F3):** Android 13+ notifications are off by default until a runtime grant; apps targeting 13+ control when the dialog appears; Google recommends waiting and asking in context from a user action [S175] (Med). Apple bars gating or rewarding tracking consent, zeroes the identifier without permission, and allows a pre-prompt explanation [S174] (Med). Play requires the advertising ID for ads and zeroes it on deletion [S173] (Med). Privacy Sandbox is deprecated [S169][S170][S171][S172] (High). VN PDPL is in force [S155][S156] (High) and treats silence as no consent [S155] (Med). ID PP 33/2026 (from 16 Jan 2027) requires consent separate from general terms [S159][S160] (Med). PH: soft opt-in is not valid consent [S161][S162] (Med). TH: explicit consent in practitioner readings [S163][S164] (Med). MY: a right to stop direct-marketing processing [S165][S166] (Med). No ad-ID-specific rule in any of the five (absence not confirmed) [S155][S157][S161][S163][S165]. Reused: Families rules bar AAID transmission for children or unknown-age users [prior-SEA: S181] (Med). External validation, which qualifies the effect of ordering and raises no label: Android runtime permission decisions turned mainly on whether users expected the app to need the permission (157 participants, six weeks, about 84% of requests granted) [ref: R5, see references.md], and rationales shaped decisions more than timing, with upfront rationales strongest and timing's effect limited once a rationale is present (473 participants, mockups) [ref: R6, see references.md]. Neither covers games, SEA or the Android 13 notification permission.
   - **Decision support carried here (not levers):** paid UA pays back slowly (casual D7 ROAS about 5%, Android casual D30 ROAS 15%, one network [S27][S29]; a D30 test needs at least 60 days [S30]), so for a team with no UA budget the organic store path is the only path the team can afford. The corpus holds no case of an organic path carrying a block launch (the Q4 researcher inference: an absence in the sources, not proof), and paid UA is a later, gated decision (**design inference**, Low). Google Play programs open to SEA studios now: the Indie Games Accelerator and Google Play x Unity (Indonesia) [S45][S46][S38]; no featuring effect was found for any title.
   - **Recommendation:**
     - Open pre-registration per full-launch market and run store listing experiments with pre-registration clicks as the target metric, fed by F1's creative test traffic, so the store page is a tested entry node before any player installs. (**design inference** from [S41][S42].)
     - Keep pre-registration out of soft-launch markets, or make it an explicit decision by the user: an open pre-registration in a soft-launch market auto-installs the test build for the launch-day cohort. PLAN and the prior SEA study propose PH and ID as soft-launch markets, pending the user's decision. (**design inference**.)
     - Hold the base install at or under 200 MB, so opted-in pre-registrants on eligible devices auto-install over cellular at launch without a store revisit. Auto-install does not open the game; the prior SEA F4 rule (the first placement comes before any prompt) closes the last step to the first board. This makes the prior SEA F8 first-download budget a hard threshold set by a platform mechanic. (**design inference** from [S42].)
     - Give each launch market its own custom store listing in the local language and localise the first session to match. The prior SEA F7 already localises listings and A/B-tests them with experiments; F2 adds that the listing and the first session share a language, so the path does not switch language at install (**design inference**; the localisation evidence is one confounded non-block title [S25]).
     - Place tracking and ad-personalisation consent as its own state with an active choice, never inside Terms, never pre-ticked and never inferred from silence, at a natural break after the first board (the end of the first run), not straight after the first placement. One module built to the strictest reading (VN, PH, and ID from 2027) serves all five. Do not initialise ad-ID collection or personalised ads before that choice; the prior SEA F5 already keeps interstitials out of the first session, so no first-session ad waits on it. (**design inference** from [S155][S161][S159]; folded from F3.)
     - On iOS, show an explanation before the ATT prompt, offer nothing for consent, and plan iOS acquisition measurement on the assumption that most players are untracked [S174]. Build Android attribution on the advertising ID and an MMP SDK, not on Sandbox APIs [S169][S173].
     - Ask for the Android 13+ notification permission only after a value moment, from a player action that makes the reason plain (for example, after a daily goal is met, or at the third or fourth launch as Google suggests) [S175]. This places the return step's enabling ask after the player has a reason to return. (**design inference** on placement.)
     - For players whose age is under the threshold or unknown, transmit no advertising ID and serve contextual ads only [prior-SEA: S181]; conditional on the audience decision the prior study leaves to the user.
     - Close the path with the single in-app review ask after a completed value moment (a cleared run or a won level), never behind a "Do you like the game?" pre-filter and never on a button [S76]. The quota is time-bound (repeated calls in a short period, for example under a month, may show no dialog), so treat it as one ask per quota window and place it deliberately. (**design inference** on placement; the rules are [S76].)
   - **Constraint (Q11):** a personal developer account created after 13 Nov 2023 must meet app-testing requirements before pre-registration [S42]. Children's Google accounts under 13 are excluded from auto-install [S42]. In VN, whether a pre-registration listing before a licence counts as advertising an unlicensed game [prior-SEA: S122] is a counsel question (**design inference**). Store media must reflect the actual experience [S78] (F1). VN PDPL penalties up to 5% of prior-year revenue for unauthorised cross-border transfers [S155]; ID PP 33/2026 not yet in force on 2026-12-18 [S159]; TH data-consent minority runs to under 20 [prior-SEA: S157]. Confirm with local counsel before launch.
   - **Validation:** store listing experiments on pre-registration clicks per full-launch market, fed by F1's creative test traffic (set the minimum detectable effect in Console before the run, and read a "Draw" as under-powered, not as a null); pre-registration-to-install conversion within 14 days from Play Console; Play Console acquisition reports for the organic search and explore share of installs, since no published share exists; a soft-launch 2×2 of notification-ask timing (first session vs after the third launch) by rationale (shown vs not shown) on grant rate and D7 and D30 return, because a timing null cannot be read without the rationale arm [ref: R6]; a consent-screen comprehension check in the prototype playtest (can players say what they agreed to); per-market counsel review of the consent module before any data processing starts; an A/B of review-ask placement (after the first cleared run vs after the third session) on ratings volume, average rating and D7.
   - **Confidence:** Low. The mechanics are Med (first-party, single-source cap); the ask-state rule inventory is Med, with High for VN PDPL being in force and for Sandbox deprecation; every effect size is Low or absent, and the path's benefit and the order of asks are **design inference**.
```

42. **Target:** `SYNTHESIS.md`. F3, the whole item (ruling 5; QA item 12). Replaced by a retired stub; its content now sits in F2 (action 41).

Original (`SYNTHESIS.md`):
```text
3. **F3 — Consent and permission asks sequenced after the first board: board first, then tracking and data consent as a separate active choice, then the notification ask after a value moment, with the game identical whatever the player answers.**
   - **Lever:** System Architecture & Flow Topology (the order of first-run states: first board → consent → value moment → notification ask); Cognitive Load & Mental Models (one ask at a time, each in context, none bundled with Terms).

     > [Principal Researcher] QA item 12. F3 answers only Q11. `PLAN.md` says "Regulatory findings (Q11) enter only as constraints inside an implication", and this synthesis's own Q11 coverage row says "never a standalone `F#`". F3's evidence is the Q11 inventory, and its first recommendation reuses the prior SEA F4's play-before-any-prompt rule. The structural content new to this study is narrower: consent as its own first-run state after the board, and the notification ask moved to a value moment on the return step, which is inside D2's Flow Topology mapping (first board → return). The gate passes on that narrower content, but the conflict with the plan's rule needs a decision. Options: (a) keep F3, state in the finding why it is a flow-topology implication and not a regulatory one, and amend the Q11 row; (b) fold the first-run ordering into F2's path as a constraint-driven step; (c) record it as an amendment to the prior SEA F4. Peer review should test which one holds.
   - **Evidence:** Android 13+ notifications are off by default until a runtime grant; apps targeting 13+ control when the dialog appears; Google recommends waiting and asking in context from a user action [S175] (Med). Apple bars gating or rewarding tracking consent, zeroes the identifier without permission, and allows a pre-prompt explanation [S174] (Med). Play requires the advertising ID for ads and zeroes it on deletion [S173] (Med). Privacy Sandbox is deprecated [S169][S170][S171][S172] (High). VN PDPL is in force [S155][S156] (High) and treats silence as no consent [S155] (Med). ID PP 33/2026 (from 16 Jan 2027) requires consent separate from general terms [S159][S160] (Med). PH: soft opt-in is not valid consent [S161][S162] (Med). TH: explicit consent in practitioner readings [S163][S164] (Med). MY: a right to stop direct-marketing processing [S165][S166] (Med). No ad-ID-specific rule in any of the five (absence not confirmed) [S155][S157][S161][S163][S165]. Reused: Families rules bar AAID transmission for children or unknown-age users [prior-SEA: S181] (Med).
   - **Recommendation:**
     - Keep the prior SEA F4 rule: the first placement comes before any permission or consent prompt, except where a market rule requires an earlier gate (prior F4's VN registration and age-screen exceptions). (**design inference**, reusing prior F4.)
     - Present tracking and ad-personalisation consent as its own screen with an active choice, never inside Terms, never pre-ticked and never inferred from silence; one module built to the strictest reading (VN, PH, and ID from 2027) serves all five. (**design inference** from [S155][S161][S159].)
     - Do not initialise ad-ID collection or personalised ads before that choice. The prior SEA F5 already keeps interstitials out of the first session, so the consent screen can follow the first board without blocking any ad the first session needs. (**design inference**, linking prior F5.)
     - On iOS, show an explanation before the ATT prompt, offer nothing for consent, and plan iOS acquisition measurement on the assumption that most players are untracked [S174]. Build Android attribution on the advertising ID and an MMP SDK, not on Sandbox APIs [S169][S173].
     - Ask for the Android 13+ notification permission only after a value moment, from a player action that makes the reason plain (for example, after a daily goal is met, or at the third or fourth launch as Google suggests) [S175]. This places the return step's enabling ask after the player has a reason to return. (**design inference** on placement.)
     - For players whose age is under the threshold or unknown, transmit no advertising ID and serve contextual ads only [prior-SEA: S181]; conditional on the audience decision the prior study leaves to the user.
   - **Constraint (Q11):** VN PDPL penalties up to 5% of prior-year revenue for unauthorised cross-border transfers [S155]; ID PP 33/2026 not yet in force on 2026-12-18 [S159]; TH data-consent minority runs to under 20 [prior-SEA: S157]. Confirm with local counsel before launch.
   - **Validation:** a soft-launch A/B of notification-ask timing (first session vs after the third launch) on grant rate and D7 and D30 return; a consent-screen comprehension check in the prototype playtest (can players say what they agreed to); per-market counsel review of the consent module before any data processing starts.
   - **Confidence:** Low for the sequencing benefit, which is **design inference** with no measured effect; Medium for the rule inventory (first-party pages and law-firm readings, single-source and snippet caps), High for VN PDPL being in force and for Sandbox deprecation.
```
Replace with:
```text
3. **F3 — Consent and permission asks sequenced after the first board: retired at peer review (2026-12-19) and folded into F2. The ID is kept and never reused.**
   - **Why retired:** every evidence line is Q11, and `PLAN.md` admits Q11 "only as constraints inside an implication"; this synthesis's own Q11 row said "never a standalone `F#`". The usable-privacy literature places the measurable effect of permission asks mainly in the rationale, which is copy for the Direct Design Track [ref: R5][ref: R6]. The structural content is narrower: where the consent state and the notification ask sit on the path, which is one part of F2's Flow Topology. It is not marked `Unsupported`, because its rule inventory is grounded (first-party pages and law-firm readings; High for VN PDPL being in force and for Sandbox deprecation) and it is not a surface tweak.
   - **Where its content went:** to **F2**: the consent state and its placement (now at a natural break after the first board), the ad-ID initialisation rule, iOS ATT and Android attribution, the notification ask, the under-age and unknown-age rule, the ask-state evidence inventory, the Q11 constraints, and the validation (now a 2×2 of timing by rationale).
   - **For a citing PRD:** record F3 in §2.1 as `Retired upstream` ("peer review folded F3 into F2, 2026-12-19"), and dispose of the content through F2.
```

**Evidence gaps for primary research**

43. **Target:** `SYNTHESIS.md`. Notification and consent row (F3 fold).

Original (`SYNTHESIS.md`):
```text
| Notification-ask timing and consent-screen effects | No source measures either for games | Soft-launch A/B of ask timing; playtest comprehension check | F3 |
```
Replace with:
```text
| Notification-ask timing and consent-screen effects | No source measures either for games; two non-game permission studies (R5, R6) put the effect mainly in the rationale | Soft-launch 2×2 of ask timing by rationale; playtest comprehension check | F2 |
```

44. **Target:** `SYNTHESIS.md`. Share-loop row (QA item 2).

Original (`SYNTHESIS.md`):
```text
| Share-loop and messenger (Zalo, LINE, Messenger) conversion | Definitions only; no measured game data | Instrument share and invite events in soft launch and read conversion per channel | F2 |
```
Replace with:
```text
| Share-loop and messenger (Zalo, LINE, Messenger) conversion | Definitions only; no measured game data | Instrument share and invite events in soft launch and read conversion per channel | No current `F#` (Q8 share loops) |
```

45. **Target:** `SYNTHESIS.md`. Trajectory row, now Q1's destination (ruling 6).

Original (`SYNTHESIS.md`):
```text
| Per-country, per-format block trajectory (two waves of one firm); MY block data | Gated reports not accessed | The user supplies Sensor Tower *State of Mobile SEA* waves and the AppMagic Casual Report to `corpus/`, then a gap-fill run | D1 decision support |
```
Replace with:
```text
| Per-country, per-format block trajectory (two waves of one firm); MY block data | Gated reports not accessed; Q1 is `Unanswered` and this row is its destination | The user supplies Sensor Tower *State of Mobile SEA* waves and the AppMagic Casual Report to `corpus/`, then a gap-fill run | D1 decision support |
```

**Gaps & caveats**

46. **Target:** `SYNTHESIS.md`. The D1 coverage line (rulings 6, 7; QA item 1).

Original (`SYNTHESIS.md`):
```text
- **D1 has no `F#`, so Q1 to Q3 are `Partial` without one.** The coverage contract requires a `Partial` row to name an `F#`; under a `No-Go: Low Research Leverage` verdict for D1 there is none to name. Each row names the verdict and where its decision support sits instead. A contract amendment for questions answered as decision support under a No-Go is recommended; until then, the rows are the record.
```
Replace with:
```text
- **D1 has no `F#`; Q1 is `Unanswered`, and Q2 and Q3 are `Partial` without one.** Q1 asks for a trajectory and no trend is verified, so it is `Unanswered` with a reason and a destination. Q2 and Q3 have verified partial answers held as D1 decision support; the coverage contract requires a `Partial` row to name an `F#`, and under a `No-Go: Low Research Leverage` verdict for D1 there is none to name. Each row names the verdict and where its decision support sits instead. **Contract amendment recommended** (raised at peer review, 2026-12-19; this study does not edit the contract): Vocabulary 2 should let a `Partial` row under a recorded No-Go name the verdict and its decision-support location in place of an `F#`. Until then, the rows are the record.
```

47. **Target:** `SYNTHESIS.md`. Dependence on the prior SEA study (QA item 7).

Original (`SYNTHESIS.md`):
```text
- **Dependence on the prior SEA study.** F1, F2 and F3 reuse the prior SEA F4 (play-first board, scripted opening tray), F5 (no interstitials in the first session) and F8 (first-download budget). If those findings change, these implications must be re-read.
```
Replace with:
```text
- **Dependence on the prior SEA study.** F1 and F2 reuse the prior SEA F4 (play-first board, scripted opening tray), F5 (no interstitials in the first session), F7 (localized listings tested with experiments) and F8 (first-download budget). If those findings change, these implications must be re-read.
```

48. **Target:** `SYNTHESIS.md`. The Unanswered line, followed by three new lines (rulings 5, 6, 10).

Original (`SYNTHESIS.md`):
```text
- **Unanswered:** Q12, by design; within Q8, SEA creator cost and effect for games.
```
Replace with:
```text
- **Unanswered:** Q1 as a trend question (levels kept as D1 decision support) and Q12, by design; within Q8, SEA creator cost and effect for games, and share-loop conversion (no current `F#`).
- **F3 retired by fold, not by retraction.** Peer review (2026-12-19) folded F3 into F2 and kept its ID as a stub in `## Design implications`, following the prior SEA study's F6. The coverage contract defines `Unsupported` as its only retirement marker and has no value for a grounded finding that lost its standalone lever; the fold-marker amendment the prior study recommended is raised again. Until then, a Mode S check reads the F3 stub as a defined `F#`, not as silence.
- **Ad-network creative policies not in the corpus.** The creative policies of the networks that carry SEA spend (Meta, TikTok, AppLovin, Unity, Mintegral) were not gathered. F1's floor binds on store surfaces in all five markets through Play Metadata, and on ad surfaces only through Google Ads Misrepresentation and Play App Promotion.
- **External references.** `references.md` (R1 to R6) holds sources found at peer review. None went through this study's verification, none raises a label, and none is cited as an `evidence.md` claim.
```

**QA record**

49. **Target:** `SYNTHESIS.md`. Insert after the QA record's readiness line (the anchor line stays unchanged).

Anchor (`SYNTHESIS.md`):
```text
**Readiness: revise.** No row is missing and the D2 findings clear the Impact & Leverage Gate, so this is not a No-Go for D2. D1's `No-Go: Low Research Leverage` is correctly applied. Resolve items 1, 2, 10 and 12 before `/review-research`, because they bear on coverage status, confidence and the shape of the `F#` set. Items 3 to 9, 11, 13 and 14 are targeted wording and label fixes and can be resolved in the same pass.
```
Insert after:
```text

**Resolution (2026-12-19, peer review).** All 14 items are disposed in `## Peer Review` (Moderator ruling 11); the inline callouts were removed by the actions that resolved them, and this record stays as written.
```

### Legend

- **Robust:** survives the debate as written. It maps to a Structural UX Lever and is grounded in `evidence.md`.
- **Strengthen:** valuable but flawed. One concrete action applies: narrow the claim, recalibrate confidence, add a caveat, or get corroboration. The finding keeps its `F#`.
- **Strengthen (fold):** the evidence is grounded but the finding has no standalone Structural Lever, so its content moves into another `F#` and its ID stays as a retired stub in `## Design implications`. The ID is never reused; a citing PRD records it as `Retired upstream`.
- **Unsupported:** not grounded enough to stand, or a surface-level UI, colour, button or micro-copy tweak. It moves to `## Gaps & caveats` in the inline-bold form `**F# — <name> — Unsupported:**`, and its ID is retired, never reused.
- **Confidence Δ:** ↑ raised, ↓ lowered, unchanged. For litreview it refers to the explicit confidence label of the implication, which follows its weakest essential claim. External sources (R#) never raise a label.
- **Floor / hypothesis:** a two-tier finding. The floor is the grounded constraint (here Med); the hypothesis is the structural claim the validation tests (here Low, design inference). The headline carries the lower tier.
- **Researcher inference:** an item from `evidence.md`'s `## Researcher inferences (not evidence)`. It is labelled wherever it appears and carries no label above its weakest supporting claim.
- **[ref: R#]:** an external source logged in `references.md`, admitted only if its full text, official page or catalogue record was opened, and used only to validate a labelled rationale.

**Readiness note:** Go (D2) stands and D1's `No-Go: Low Research Leverage` is confirmed; 0 Robust, 2 Strengthen, 1 Strengthen (fold) (F3 into F2), 0 Unsupported, 49 actions; apply on approval, with actions 1 to 4 landing together with action 40.
