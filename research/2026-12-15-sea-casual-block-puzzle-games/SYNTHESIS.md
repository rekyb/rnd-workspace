# Synthesis: SEA casual block-puzzle games (market and design)

- **Type:** litreview
- **Date:** 2026-12-16
- **Goal:** evidence for four build decisions on the user's own original casual block-puzzle game for Southeast Asia (Indonesia, Philippines, Vietnam, Thailand, Malaysia): core loop and meta, monetization placement, onboarding and difficulty, and country and launch choice.
- **Evidence base:** `evidence.md` `## Verified claims` only (167 verified claims across Q1 to Q11; 66 refuted or weak claims reproduced at the end and never used as findings; 9 declared gaps) and `sources.md` (S1..S229, all `found`, accessed 2026-12-15; gated and blocked rows are never cited as support). Claims reused from the closed Indonesia study are cited `[prior: S#]` and keep that study's post-peer-review labels. Google Play is the primary store, iOS secondary (user decision, 2026-12-15). External sources found at peer review are in `references.md` (R1 to R3); they validate labelled rationales only and never raise a confidence label.
- **Verdict:** Go. All four decisions yield structural implications (loop topology, monetization flow, difficulty and onboarding architecture, per-market purchase, compliance and download paths). The confidence is uneven and is stated per implication: decision 4 is the best evidenced (official store pages, primary legal texts, named data firms), decision 3 has the only causal evidence but from level-based match-type games, and decisions 1 and 2 rest on analyst description and vendor data with **no causal evidence for the endless-grid format at all**. No decision is declared under-evidenced to the point of No-Go; the endless-grid gaps are carried to `## Evidence gaps for primary research`.

## TL;DR

- **Loop and meta (decision 1).** The documented genre loop is turn-based placement of a 3-piece tray on a fixed board, and the documented direction of travel is from endless score-chasing to beatable, goal-based levels [S34] (Med; one analyst outlet; no retention data). No public source links any endless-grid mechanic (combos, streaks, game-over rule, rescue pieces, undo) to retention. The meta-layer evidence (lives, win streaks, a city-builder meta) is from level-based jam games [S35], and the only measured progress-to-retention link is from one level-based colour-matching game [S38]. F1 and F2 are Low.
- **Monetization placement (decision 2).** The download leader, *Block Blast!* (mixed/unspecified: endless core plus a level mode), is ad-only [S25][S2]. Where block puzzles earn IAP, a top IAP earner is the paid continue at failure: Color Block Jam's $4.99 fail offer is over 20% of its IAP (its $1.99 coin pack still drives more first purchases, about 40% against 27%), and the pattern repeats across hybrid-casual puzzles from Rollic, Loom and iKame [S50] (Med; modelled; sliding/jam; single-publisher for block titles). SEA Android eCPM runs at about $1.64 rewarded and $1.18 interstitial for casual games [S97] (Med; vendor-sourced, not market-representative). The EU and NA rewarded figure of $9.17 is for all games, so it is not like-for-like with the SEA casual figure; the like-for-like SEA all-games rewarded figure is $1.80 [S97]. F5 places revenue at the failure node.
- **Onboarding and difficulty (decision 3).** The strongest causal evidence in the study: invisible easing (choosing the board seed, or weighting piece allocation) raised rounds played by 4.4 to 7.9% in one field experiment [S42] and next-day retention by 2.7 points in a 330k-player RCT on lapsing mid-game players, with long-term IAP *rising* through more play and gate purchases while spending on difficulty-relief items fell [S38] (Med; both level-based match-type, not block puzzles; both peer-reviewed; both targeted easing at players at churn risk). Transfer to a level-grid block puzzle is inference; to endless-grid there is no evidence. F3 makes difficulty an invisible system (Low for this build) and F4 makes the first session play-first; the easing trades against F5's failure-node revenue (Cross-implication rule 6).
- **Country and launch (decision 4).** Each market adds different flow modules to the same build: Vietnam prohibits cross-border provision of online games, so entry needs a local entity or licensed publisher plus an under-18 daily playtime control [S122][S125][S127][S130] (High); Indonesia needs PSE registration and IGRS self-classification before marketing [prior: S168] (High); Thailand and Vietnam need native-script UI per vendor guidance [S73][S74]; payment rails differ in every market, with ShopeePay the only e-wallet common to PH, VN, TH and MY, and Malaysia's Play gift cards and balance expired on 1 Feb 2026 [S102][S103][S104][S105]. F7 turns the country choice into a per-market path design (F6 is folded into F5 and F7); F8 sets a small-first-download budget against the slow tail in PH and ID, with PH's data the costliest of the five though cheap in absolute terms [S90][S94][prior: S152].
- **Market shape.** *Block Blast!* was #1 by downloads in TH and PH and #2 in ID in Q1 2025, and absent from VN's top 10; Sensor Tower's "Puzzle | Block" subgenre was in the download top 10 of SEA, TH, ID and PH but in **no** revenue top 10 [S10] (Med; one Sensor Tower dataset; modelled estimate).
- **Biggest caveat.** Nearly all design evidence is global proxy, and most of it describes level-based jam or match-type games, not placement grids. Q6 rests almost entirely on one Sensor Tower dataset, Q8 on one TopOn dataset, Q9 account data on one Findex wave. Every regulatory point is a literature summary: confirm with local counsel before launch. Q12 (how SEA players respond to *our* concept) is unanswered by design.

## Research questions — coverage

| Q# | Question | Status | Where answered | Confidence |
|---|---|---|---|---|
| Q1 | Which block-puzzle formats lead downloads and revenue in the five markets; leading publishers; competition density | Partial | F1 (format choice and evidence boundary), F7 (per-market download context and block-subgenre ranks). Download leaders per country for PH, TH, ID and VN, and the global block IAP leader. Missing: any block-puzzle chart data for MY; top-grossing block positions in any of the five; block share of puzzle downloads; a count of block titles in a full top-100/200; GameRefinery/Liftoff taxonomy. Competition density is described only through single-title dominance, not measured. | Medium for download leaders in TH, PH and ID (one Sensor Tower dataset, modelled estimates); none for competition density and MY |
| Q2 | Core-loop mechanics and meta layers associated with retention, separately for endless and level-based formats | Partial. **Level-based: Partial.** **Endless-grid: Unanswered**: no source links any endless-grid mechanic to retention (`evidence.md` declared gap Q2/Q4); carried to `## Evidence gaps for primary research` (the first-party benchmark row and the endless-grid mechanics row). | F1, F2. Loop structure and the endless-to-level shift from one analyst voice (S34, S35 and S25 share an author); meta layers for level-based jam games [S35]; one descriptive (model-free) progress-to-retention association in a level-based match-type game, mid-game sample [S38]. Missing: any evidence linking an endless-grid mechanic to retention, and first-party observation of block-puzzle loops (deferred to a benchmark). | Level-based: Medium for description; Low for any effect. Endless-grid: none |
| Q3 | Ad placement, IAP catalogue, effect of ad load on retention | Partial | F5 (placement; fail-offer economics and the IAP catalogue for sliding/jam titles, one publisher for block titles; the consumable and one-off SKU rule folded from F6). *Block Blast!*'s ad-only model (AppMagic through two outlets). Missing: a block-specific ad placement study, ad vs IAP revenue split, rewarded SKUs in endless-grid, and any non-vendor test of ad load vs retention (one academic study, snippet-only, finds a weak relationship). | Medium for the fail-offer mechanism in sliding/jam (AppMagic, one dataset; single publisher for block); Low for placement rules and ad-load effects |
| Q4 | Onboarding and difficulty practice, separately for endless and level-based formats | Partial. **Level-based: Partial.** **Endless-grid: Unanswered**: no source; carried to `## Evidence gaps for primary research` (the weighted vs uniform generation row and the FTUE row). | F3, F4. Two peer-reviewed field studies of difficulty easing in level-based match-type games, both targeting players at churn risk, one in a lapsing mid-game sample [S42][S38]; jam onboarding and roller-coaster difficulty practice [S35]. Missing: any block-puzzle FTUE metric in either format (time to first line clear, first-session length, D1 association), near-miss, session-pacing and session-end evidence, and any endless-grid evidence. | Low for block puzzles in either format. Context: Medium for the easing mechanism in level-based match-type games |
| Q5 | Puzzle and block-puzzle retention and session benchmarks | Partial | F4 (soft-launch benchmark lines, now in its Validation). Global puzzle-genre medians (GameAnalytics), an Indonesia Android puzzle paid cohort (AppsFlyer), one US block D30; SEA and ID all-genre medians reused. Missing: block-specific D1/D7, any puzzle figure for PH/VN/TH/MY, SEA puzzle D30, puzzle session data by region. | Medium (vendor, not market-representative); none for block-specific or PH/VN/TH/MY puzzle figures |
| Q6 | Market comparison and soft-launch markets | Partial | F7. Downloads and IAP for all five and block-subgenre ranks for TH, ID and PH plus SEA (VN not in the top 10), from one Sensor Tower dataset; soft-launch practice from practitioner sources (PH in one 2018 case [S30]; PH or ID in one snippet [S31]). Missing: 2026 country data, per-country gamer counts, evidence on MY/VN/TH as soft-launch markets, a current PH CPI from a readable source. | Medium (single dataset); Low for soft-launch practice |
| Q7 | Device and network constraints | Partial | F8. OS share, median speed and $/GB for all five; sub-US$200 tier trend regional. Missing: per-country entry-tier share for PH/VN/TH/MY, RAM/storage distribution for any country, national 4G/5G availability for the four, country-level install-size sensitivity. | Medium for OS share, speed and $/GB; Low for install-size sensitivity (2017 global proxy); none for RAM/storage and national 4G/5G |
| Q8 | eCPM by country and format | Partial | F5 (revenue floor), F7 (per-country interstitial peaks, now in its market-economics line). SEA-regional Android eCPM by format (TopOn) and interstitial peaks for ID/MY/VN (AnyMind). Missing: per-country eCPM by format for all five; any PH figure at all. | Low for the question as asked (no per-country by-format figure for any of the five; none for PH); Medium for the SEA-regional proxy (one TopOn dataset, internally inconsistent) |
| Q9 | Payments, account ownership, spend | Partial | F7 (per-market rail inventory and Findex account ownership inside each market module) and F5 (consumable and one-off SKU rule; purchase-data validation read per market), both folded from F6. Official Google Play payment methods and Findex account data for all five. Missing: player-level spend, payer rates and ARPPU per country; share of Play transactions by method; wallet adoption levels. | Medium (official store pages, single-source cap; one Findex wave) |
| Q10 | Regulation per market and store policy | Partial | Constraints inside F2, F3, F4, F5, F7, F8 and the Cross-implication rules (never a standalone F#). VN licensing, publisher path and playtime rules; ID IGRS, PSE and PP Tunas text; MY ONSA and draft Sub-Code; PH and TH absences (not confirmed); store policies. Missing: primary VN decree text; Thai Gazette and Malaysian Acts searches; ONSA scope for games; Permen Komdigi 9/2026 body text and KM 142/2025; Google Play IGRS go-live; VN child-protection rules; any explicit VN rule on paid random items; Malaysian gambling statutes on loot boxes; IAP consumer-protection rules. | High for VN Decree 147 core rules (one law-firm summary read in full with snippet corroboration; decree text not opened), ID Permen 2/2024 and the PP Tunas text; Medium to Low elsewhere |
| Q11 | Localization per country | Partial | F7. Language expectations, script risks, store-listing mechanics and seasonal windows, mostly vendor or platform guidance. Missing: any measured localization effect on downloads or conversion; seasonal event performance; an Indonesian language-expectation source. | Medium (vendor or platform guidance) |
| Q12 | How SEA players will respond to our concept, difficulty curve and monetization placement | Unanswered | Deferred by design in `PLAN.md`: literature cannot predict how an unbuilt game will be received. Carried to `## Evidence gaps for primary research` (prototype playtest, then soft-launch A/B in named markets). | n/a |

## Theme 1 — One ad-funded title leads block-puzzle downloads in three SEA markets

Sensor Tower ranks the "Puzzle | Block" subgenre in the download top 10 of three of the five markets (TH, ID and PH), with *Block Blast!* the #1 app in each of those subgenre rankings [S10]. VN rests on single-title signals [S2][S5], and MY has no data. The format label matters: *Block Blast!* is labelled **mixed/unspecified** throughout (an endless-grid core plus a goal-based level mode per S34; Sensor Tower tags it "Hypercasual | Block" without describing modes).

- Sensor Tower SEA 2025: *Block Blast!* was #2 by SEA downloads in Q1 2025 (behind Garena Free Fire) and #5 for full-year 2024; #1 by downloads in **TH and PH** in Q1 2025; #2 by downloads and #1 by download growth in **ID**; absent from **VN's** top 10 (Roblox #1). (confidence: Med; SEA proxy + TH/PH/ID/VN · block-puzzle · mixed/unspecified · Sensor Tower dataset · modelled estimate · vendor-sourced · single-title) [S10][prior: S2]
- *Block Blast!* was the #1 most-downloaded game in Indonesia across 2025, per a press report citing Sensor Tower *State of Mobile 2026*; no figure given. (confidence: Med; ID · all-genre download ranking · mixed/unspecified · secondary press quoting a gated primary · single-title · modelled estimate) [S1][prior: S25]
- AppMagic puts *Block Blast!* at 368m global downloads in 2025, with Indonesia its largest country. **Conflict kept:** AppMagic via Mobilegamer.biz gives over 73m for Indonesia, while a separate breakdown gives 61.5m (snippet-only). State it as "61.5m to 73m, modelled estimate", never as a point. Vietnam: 24m. (confidence: Med; ID, VN + global proxy · mixed/unspecified · AppMagic dataset · modelled estimate · single-title) [S2]
- Sensor Tower "Puzzle | Block" subgenre, Q1 2025 downloads: **SEA #10 (+75.1% QoQ), TH #7 (+181%), ID #8 (+194.4%), PH #9 (-13.9%)**, each with *Block Blast!* as the #1 app; not in VN's top 10 (VN has "Puzzle | Riddle"). No Malaysia spotlight exists. (confidence: Med; SEA proxy + TH/ID/PH/VN · block-puzzle · mixed/unspecified (Sensor Tower groups placement and other block formats) · modelled estimate · vendor-sourced) [S10]
- A second block title, *ColorBlock: Combo Blast* (Flyyes), ranked in the Q1 2025 download-growth top 10 in ID and TH. With *Block Blast!*, two block titles from two publishers appear in SEA download charts, which meets the genre-level threshold for a **download-traction** claim only. (confidence: Med; ID/TH · block-puzzle · mixed/unspecified · Sensor Tower dataset · modelled estimate) [S10]
- Google Play snapshots of 16 Feb 2025: *Block Blast!* #2 in PH and #5 in ID, the only block-puzzle title in either top 10. (confidence: Med for the snapshot, Low as a sustained rank; PH, ID · single-title) [S6][S7]
- DianDian Data, Q1 2026: a *Block Blast!* listing published in Vietnam by Valar Technology Corp passed 9.35m Q1 downloads and was SEA's fastest-rising game by downloads. (confidence: Med; SEA proxy + VN · mixed/unspecified · one secondary Chinese-language article citing a named data firm · single-title) [S5]
- Woodoku (Tripledot) and Blockudoku (Easybrain) are free with IAP, and Blockudoku sells a $9.99 "No Ads" IAP; no SEA chart position was found for either in 2022 to 2026. (confidence: Med; publisher fact · block-puzzle · endless-grid · snippet-only) [S19][S20]
- Rank differences across sources (ID #1 full-year 2025, #2 Q1 2025, #5 on a Feb 2025 snapshot; VN absent from a Q1 2025 top 10 but 24m 2025 downloads) are different datasets, chart types and periods. No rank is stated here without its period and source.

**Designer's read.** In TH, PH and ID the placement format sits at or near the top of the overall download charts [S10]. The design inference drawn from that rank is a Cognitive Load one, not a market-share one: an SEA player installing a new block puzzle in those three markets may arrive with the board, tray and line-clear model already learned. No source measures player familiarity, and the inference does not hold for VN (no "Puzzle | Block" rank; *Block Blast!* outside the Q1 2025 top 10) or MY (no data) [S10]. What the evidence cannot say is how much room a second endless-grid title has. Competitive density was never measured, so "is there space" is a soft-launch question, not a literature one.

## Theme 2 — Block-puzzle IAP is small, measured IAP-only, and sits in the level-based jam format

- *Block Blast!* is ad-monetised: "pure ad monetization. No IAP" (AppMagic) and "an ad-driven game, so IAP revenue is practically non-existent" (Mobilegamer.biz). Because AppMagic and Sensor Tower revenue figures are IAP-only, the download leader is effectively absent from vendor revenue rankings. (confidence: Med; global proxy · block-puzzle · mixed/unspecified · single-title (two sources on one title)) [S2][S25]
- No "Puzzle | Block" subgenre appears in the revenue top 10 of any SEA spotlight country (ID, TH, VN, PH) or SEA-wide; "Puzzle | Match Swap" appears in all of them. (confidence: Med; SEA proxy + ID/TH/VN/PH · Sensor Tower taxonomy · modelled estimate · vendor-sourced) [S10]
- SEA, Jan to Aug 2024: Puzzle took 16% of game downloads (3rd) and 8% of IAP revenue. (confidence: Med; SEA proxy · puzzle-genre · Sensor Tower taxonomy · modelled estimate) [S12]
- Color Block Jam (Rollic) took **over 80% of global "block puzzle" revenue in Feb to Apr 2025** per Sensor Tower via Dengeki; the #2 title, *Wood Away* by iKame (Vietnam), was more than 10x behind. (confidence: Med; global proxy · block-puzzle (Sensor Tower taxonomy, undefined in the article) · sliding/jam (Wood Away's format is a researcher attribution) · secondary press · modelled estimate) [S18]
- Block subgenre size is small and taxonomy-dependent: about $183M IAP in 2025 with Color Block Jam about 75% of it (Naavik on Sensor Tower data) [S26]; Block Puzzles $213M IAP in 2025, about 2.6% of $8.2B puzzle IAP (derived), per an AppMagic summary [S22]. The two taxonomies are never compared or summed. (confidence: Med; global proxy · block-puzzle · mixed/unspecified, dominated by sliding/jam · modelled estimate · IAP only) [S26][S22]
- AppMagic calls Block "a healthy mixture of IAP-heavy and IAA-heavy games running in parallel", which "makes it genuinely difficult to assess Block's true market performance from IAP data alone". (confidence: Med; global proxy · block-puzzle · mixed/unspecified · AppMagic taxonomy) [S25]
- Color Block Jam was AppMagic's #1 hybridcasual game in Q2 2025 by IAP ($42M, 21.8M downloads), and the only "Block Puzzle" title in that top 10. (confidence: Med; global proxy · sliding/jam · modelled estimate · single-title) [S16]
- iKame (Vietnam) published Wood Away and Screwdom (a screw puzzle, AppMagic's #2 hybridcasual game in Q2 2025); Sensor Tower notes three Vietnamese publishers in the global download top 15 in 2024. (confidence: Med; global proxy / VN publisher origin · puzzle-genre (not block) · modelled estimate) [S16][S8][S18]

**Designer's read.** The revenue data measures the wrong stream for the format that wins downloads, so "block puzzles do not earn in SEA" is not a supported reading. The supported reading is narrower: block-puzzle IAP is small, it is concentrated in a level-based sliding/jam title, and the download leader, a mixed title that pairs an endless core with a level mode, runs on ads. No source separates which of that title's modes drives its downloads. The evidence base therefore forks on format and on monetization model, which is the core of F1.

## Theme 3 — Loop and meta: documented structure, unmeasured effects

- The genre descends from Tetris but replaces real-time falling pieces with turn-based placement of a **tray of 3 pieces** on a fixed board: no timing pressure, no misdrops; skill becomes choosing piece order and packing space, with explicit "perfect"/"correct" feedback. (confidence: Med; global proxy · block-puzzle · endless-grid, plus the level-grid mode of the same titles · single analyst source) [S34]
- Deconstructor of Fun's three generations: (1) limited boards, 3-piece turns and a high-score chase **alongside goal-based levels**, turning an "infinite time killer" into "beatable content" (*Block Blast!*); (2) static designed levels where "the level gives you the full problem set upfront", with borrowed obstacles and boosters creating difficulty spikes (Color Block Jam); (3) themed jam/escape variants with deeper toolkits and a stronger IAP focus. (confidence: Med; global proxy · block-puzzle · gen1 endless-grid + level-grid, gen2/gen3 sliding/jam · analyst opinion, no retention data) [S34]
- The documented direction of travel is endless → level-based → fully designed boards with a stronger IAP focus. **No retention figures are attached.** (confidence: Med; global proxy · block-puzzle · analyst narrative) [S34]
- Level-based hybridcasual puzzles (jam family) pair levels with limited lives, end-of-level rewards, continue offers, per-level currency feeding a **simplified city-builder meta**, and LiveOps: season passes, PvP events, chain offers and **win streaks**. (confidence: Med; global proxy · puzzle-genre · sliding/jam · one analyst source, several titles · no effect data) [S35]
- They inject randomness through hidden or batched upcoming items, partial information and visible previews, keeping sessions unpredictable without removing player control. (confidence: Med; global proxy · sliding/jam · several titles from three publishers, one analyst source · no effect data) [S35]
- Hungry Studio says *Block Blast!*'s piece algorithm has nearly 100 nested sub-rules responding to recent player actions and board state, and that it iterated shapes, scoring, feedback and **revive mechanisms** after observing early drop-off. (confidence: Low; mixed/unspecified · single-title · publisher self-report · vendor-sourced · snippet-only) [S36][S37]
- In one F2P level-based colour-matching puzzle (330k players), progress today is positively associated with playing tomorrow, and churners cluster at progress gates (a 5-day wait every 20 levels from level 40). (confidence: Med; global proxy · puzzle-genre · **NOT block puzzle** (level-based match-type); level-grid analogue by inference only · single-title · peer-reviewed (IJRM 2025), figures from the Dec 2023 working paper · descriptive (model-free) · mid-game sample, gates from level 40) [S38]
- Tetris expertise research finds even world-champion players remain subject to **Hick's law**: more options cost decision time. (confidence: Med; global proxy · tetromino · snippet-only · doctoral dissertation · pre-2022) [S47]

**Designer's read.** The 3-piece tray is the genre's core cognitive-load decision: it turns a reflex game into a short planning problem with a bounded option set, which is why it suits interruptible play. The shift to levels is the genre's answer to the endless format's missing goal state, a "beatable" unit with a defined end. That reading comes from one analyst voice [S34] (S34, S35 and S25 share an author), and it is still untested by any public data for block puzzles. The level layer is a hypothesis to A/B, not a proven retention lever.

## Theme 4 — Difficulty and onboarding: the only causal evidence comes from level-based match-type games

- **EA field experiment** (level-based match-three): DDA that picked the board's random seed (win rates of 100 seeds on one level ranged 0.15 to 0.75) to maximise expected rounds before churn raised rounds played by +4.4% to +7.9% and play time by +4.4% to +9.0% across three A/B phases on iOS and Android, with "neutral impact on monetization". The authors require the lever to be **invisible to players**. (confidence: Med, single-source cap; global proxy · puzzle-genre · NOT block puzzle · single-title · peer-reviewed · pre-2022, admitted as a foundational exception (an empirical field result, not a construct)) [S42]
- **Field RCT** (330k players, level-based colour-matching; peer-reviewed, IJRM 2025, figures from the Dec 2023 working paper; sample: lapsing players past level 20): easier piece allocation (same levels, same order) raised next-day retention +2.7 pp on a 29.5% control, 7-day +2.5 pp, 14-day +2.0 pp and rounds +1.25/day (all p<0.001). These are rolling-window measures from the intervention day, not install-cohort D1/D7. Long-term IAP **rose** against the firm's expectation. Per round, the propensity to spend on difficulty-relief extras fell, while the propensity to pay at a progression gate, once halted there, rose; the authors attribute the net gain to more play and to gate purchases. Effects were about 26% stronger for players the authors class as progression-seeking (fast progress to level 20, a player trait), and decayed over longer windows. Level difficulty correlated with churn at that level (r = 0.394, 100 levels). (confidence: Med; global proxy · puzzle-genre · NOT block puzzle (level-based match-type) · single-title · one dataset · peer-reviewed, figures not re-checked against the published version) [S38]
- Level-based hybridcasual puzzles use a **"roller-coaster" difficulty curve** (hard levels then easier ones); DoF observed **no DDA** in hybridcasual puzzles in early 2025 and recommends it for repeat failers. (confidence: Med; global proxy · puzzle-genre · sliding/jam · analyst observation) [S35]
- Second-gen block/jam puzzles create designed difficulty spikes through borrowed obstacles and boosters. (confidence: Med; global proxy · block-puzzle · sliding/jam / level-grid · analyst commentary) [S34]
- Level-based hybridcasual puzzles skip tutorials ("players start gameplay right after opening the game") and introduce mechanics gradually across levels. (confidence: Med; global proxy · puzzle-genre · sliding/jam · one analyst source) [S35]
- A word-puzzle case reports players "wanted easier puzzles rather than tutorials", with D1 reportedly up "by 40%" after an FTUE retool (baseline unstated). (confidence: Low; puzzle-genre (word) · single-title · vendor-sourced) [S39]
- Generic FTUE guidance: spread the core-loop introduction over about 6 levels; removing a tutorial step can materially affect retention; failing to understand a level's objective drives drop-off. (confidence: Low; all-genre / puzzle-genre · vendor-sourced · snippet-only) [S40][S41]
- Foundations: games are "boring when they are too easy and frustrating when they are too hard" (Hunicke & Chapman; no outcome data) [S43]; DDA bibliography [S44] and review (catalogue record, snippet-only) [S45]; Chen argues for player-driven, choice-based DDA between anxiety and boredom [S46] (Low); puzzle difficulty separates into dexterity and strategy components [S48]. (confidence: Med to Low as labelled; all foundational, pre-2022)

**Designer's read.** Two independent field studies, from two firms, on two level-based match-type games, point the same way: lower the difficulty a struggling player meets, do it without announcing it, and engagement rises without a revenue loss among the at-risk players treated (in S38 the gain arrived through more play and gate purchases, while difficulty-relief spending fell). That is the strongest causal result in the corpus. For a block puzzle the closest analogue is to weight which three pieces arrive, and the publisher of the category leader says it does something like it [S36], but the analogue is design inference: no study has tested it on a placement grid. The onboarding evidence is thinner and points the same way: replace instruction with an easy, winnable opening.

## Theme 5 — Monetization placement: the failure node, priced against low SEA ad yield

- The **fail offer** (paid continue at game over) is a top IAP earner in hybrid-casual puzzles. Color Block Jam's $4.99 fail offer is over 20% of IAP revenue and its top purchase, driving about 27% of first purchases (the $1.99 coin pack about 40%); timers and limited lives push players toward it. Gecko Out, Knit Out and Drop Away (all Rollic) earn over 25% each from fail offers. Non-block puzzles show the same pattern (Pixel Flow, Loom, about 33%; Screwdom, iKame, about 14.5%; Coin Sort 19.4%), with a counter-example (Happy Screw Trip 3D, about 5%). As a block-specific claim it is **single-publisher** (Rollic); as a hybrid-casual-puzzle claim it spans Rollic, Loom and iKame. (confidence: Med; global proxy · block-puzzle + puzzle-genre · sliding/jam for the block titles · AppMagic · modelled estimate) [S50]
- Color Block Jam runs forced interstitials plus rewarded video, and sells extra time, lives and power-ups, with strict time limits and harder levels driving purchases; it also sells an ad-skip subscription (Low, snippet-only). (confidence: Med; global proxy · sliding/jam · single-title) [S26][S24]
- Other SKUs: coin packs $1.99 to $19.99, a $9.99 starter bundle, battle passes and piggy banks alongside rewarded and interstitial ads; boosters and obstacle-driven purchase intent in jam titles. (confidence: Med; global proxy · sliding/jam / puzzle-genre · AppMagic) [S50][S25]
- An ad-mediation vendor: "in many cases, it's smarter to sacrifice one Interstitial than to lose a Revive conversion"; do not show an interstitial too early. (confidence: Low; global proxy · all-genre · vendor-sourced · snippet-only) [S60]
- Genre-level placement guidance: rewarded at player-initiated moments (lives, hints, continue after game over), interstitials at natural breaks; one vendor case showed interstitials only after level 12, paused for 15 minutes after a rewarded view. (confidence: Low; global proxy · all-genre · vendor-sourced · snippet-only · single-title case) [S58][S55]
- Ad load and retention: one academic study of 21 F2P games found only a "weak relationship between advertisements and retention" (Low; snippet-only) [S54]; vendor A/B anecdotes show interstitial-frequency effects vary by title (Low) [S59]; Firebase advises A/B-testing frequency caps while tracking retention from day 1 through day 15 or later (Low) [S56]; Unity says puzzle games earn more of their revenue from interstitials (Low; not market-representative) [S57]. A vendor case reports "non-intrusive ad formats" lifted *Block Blast!* retention 8% (Low; vendor-sourced, single-title, no method) [S51][S52][S53].
- **SEA ad yield** (TopOn H1 2025, SEA Android): all games RV $1.80, interstitial $1.23, banner $1.04; TopOn "casual" RV $1.64, interstitial $1.18, banner $1.03 (banner unusually close to interstitial; chart-read). EU & NA Android RV $9.17. Emerging markets run at "eCPM below one-third of Tier-1 levels and Android LTV30 under $0.08", and SEA publishers prefer rewarded video. TopOn's own summary quotes a conflicting $1.35, never cited alone. (confidence: Med; SEA proxy · all-genre · vendor-sourced · not market-representative · single TopOn dataset) [S97]
- Country interstitial peaks (AnyMind, Dec 2024): **ID US$3.02, MY US$2.33, VN US$1.51**, against US US$8.60; TH US$2.55 and VN US$0.72 in January are Low (snippet-only). No PH figure of any format exists. (confidence: Med for ID/MY/VN; Low for TH and January VN; vendor-sourced · not market-representative · interstitial only) [prior: S106][S99]
- In "growing markets (India, Indonesia, Brazil)" ads deliver roughly 55 to 70% of mobile-game revenue (Med; modelled; market group) [prior: S94]; hybrid IAP + IAA monetization in Asia rose from about 8% of gaming apps in 2023 to about 26 to 27% in Q1 2025 (Low; APAC proxy · vendor-sourced · not block-puzzle) [prior: S30][prior: S31].

**Designer's read.** The one monetization mechanism with multi-publisher evidence sits at a single node in the loop: the moment the player is about to lose progress. A plausible reason (design inference, not tested by any source) is that the player's valuation of a continue peaks exactly there; both streams can be offered at that node (a rewarded continue and a paid one). The SEA ad yield makes the trade explicit: at about $1.18 per thousand interstitials, an interstitial that costs a revive conversion is a bad trade, which is the vendor's point [S60]. The caution is the format boundary. All of the fail-offer evidence is from level-based jam games with timers and lives; an endless-grid game over is a different moment (the run ends, not a level), and whether a paid continue sells there is untested.

## Theme 6 — Retention benchmarks: puzzle retains above most genres at D7 and D28, but no block or SEA-puzzle benchmark exists

- **GameAnalytics 2025 (2024 data), puzzle genre, global medians:** D1 19.66 to 20.74% (behind Arcade and Casual), D7 4.27 to 4.79% (only Card, Board and Casino higher; all-genre median D7 3.42 to 3.94%), D28 1.09 to 1.26% (behind Card, Board and Casino); session 5.6 to 5.7 min; 29.5 to 31.1 min/day; 4.59 to 4.90 sessions/day. "Board, Card, Puzzle, and Casino games show consistently strong retention." (confidence: Med; global proxy · puzzle-genre · no block sub-genre · not market-representative · vendor-sourced · single dataset) [S63][S61]
- **GameAnalytics 2025, SEA regional medians (all genres):** D1 18.28%, D7 3.33%, D28 0.82%, 20.85 min/day, session 5.5 min, 4.09 sessions/day; 4,479 games. There is no region x genre split, so these are **never** combined with the puzzle figures above. (confidence: Med; SEA proxy · all-genre · not market-representative · vendor-sourced) [S63][prior: S92]
- **AppsFlyer Q3 2026, puzzle, paid-media cohort: Indonesia Android D1 33.59%, D7 10.37%**, the only SEA market published; Indonesia Android hypercasual D7 3.31%, so puzzle D7 is about 3x hypercasual. No PH/VN/TH/MY, no D30. (confidence: Med; ID · puzzle-genre · paid media only, not organic · not market-representative · single AppsFlyer dataset) [S49]
- Block subgenre US D30 about 4% (2025), the only block-specific retention figure. (confidence: Med; US, a global proxy, never an SEA fact · block-puzzle · mixed/unspecified, dominated by sliding/jam · modelled estimate) [S26]
- All-genre D1 is 21% for Indonesia and Thailand and 20% for APAC (Adjust 2026) [prior: S210]; GameAnalytics 2026 (2025 data, global all-genre) median D1 about 22%, D7 about 4%, D30 about 0.7%, top 10% D1 about 40%, with retention "declined again in 2025" [S62]. (confidence: Med; vendor-sourced · not market-representative · not comparable across vendors)

**Designer's read.** The session shape for puzzle (about 5.7 minutes, close to 5 sessions a day) describes a game played in short, frequent visits, which the 3-piece board suits. The benchmarks give a soft launch three separate reference lines (a global puzzle median, an Indonesian puzzle paid cohort, an SEA all-genre median) and no single target. Any "SEA puzzle D1" figure would be a splice of two datasets and is barred.

## Theme 7 — Five markets: size, devices, payments and language differ more than the genre does

- Q1 2025 game downloads: **ID 870M, PH 366M, VN 329M, TH 180M, MY 129M**; game IAP revenue (gross): **TH $162M, ID $118M, MY $103M, PH $73M, VN $71M**. The Jan to Aug 2024 wave shows the same leaders (ID on downloads, TH on IAP), with PH and VN swapping places. (confidence: Med; country codes · all-genre · modelled estimate · vendor-sourced · one Sensor Tower dataset family, not independent) [S10][S8][S9][S11][S12]
- Google Play carried **91% of SEA game downloads and 57% of IAP** in H1 2024. (confidence: Med; SEA proxy · modelled estimate) [S12][prior: S1]
- Sensor Tower attributes TH's IAP lead partly to "strong digital payment infrastructure"; that is vendor interpretation, not measured, and Findex does not bear it out as a sole cause (see Refuted / weak claims). [S10][S115]
- Mobile OS share (StatCounter, page-view traffic, not installed base): PH Android about 88.2%, ID about 77% (prior), TH about 66.6%, MY 65.53%, VN about 60.7%. (confidence: Med; PH/TH/VN snippet-only) [S83][S84][S85][S86][prior: S146]
- Over 60% of SEA smartphones shipped are priced below US$200, with memory and storage over 30% of their bill of materials; the sub-US$200 tier is shrinking through 2025 to 2026 (Omdia, IDC). (confidence: Med; SEA proxy · snippet-only, two firms for direction) [S87][S88][S89]
- Median mobile download speed, Feb 2026: **VN 188.15, MY 149.36, TH 136.15, ID 59.18, PH 56.31 Mbps**. Cost of 1 GB (2023): **PH US$0.59, TH 0.41, VN 0.29, MY 0.28, ID 0.28**. PH is both the slowest and the most expensive. (confidence: Med; one Ookla dataset; one Cable.co.uk dataset) [S90][S94]
- Global proxy: each +6 MB of APK correlated with -1% install conversion; in emerging markets removing 10 MB correlated with about +2.5%; Play Asset Delivery splits assets into install-time, fast-follow and on-demand packs. (confidence: Med; global proxy · correlation · 2017 data) [prior: S160][prior: S161]
- Google Play payment rails per country (official pages, read in full): see the table below. ShopeePay is the only e-wallet listed in PH, VN, TH and MY; GrabPay in none. Carrier billing works only in the Play Store app, SIM slot 1, and "prepaid mobile numbers may not be supported". PH cash and MY FPX and cash cannot pay for subscriptions. (confidence: Med, single-source cap) [S101][S102][S103][S104][S105]
- Account ownership (Findex 2025, adults 15+): **TH 91.8%, MY 88.7%, VN 70.6%, ID 56.3%, PH 50.2%**; digital merchant payment MY 52.2%, TH 51.3%, VN 51.1%, ID 13.6%, PH 13.4%. (confidence: Med; population-level, not gaming · single survey wave) [S115]
- Language: vendor guidance recommends English UI for PH, Vietnamese for VN, Thai for TH, Malay + English for MY (Med; vendor-sourced) [S73]; EF EPI 2025 ranks MY 24, PH 28, VN 64, TH 116 (Med; self-selected test sample) [S69][S70][S71][S72]; Thai stacked marks need extra vertical space and word segmentation, and fonts must cover the Vietnamese alphabet (Med; vendor, snippet-only) [S74][S75][S76]. Play Console offers machine translation of store listings and store listing experiments can A/B-test localized text (Med; first-party, snippet-only) [S77][S78]. Google names Tet and Ramadan as spending windows (Med) [S79].
- Soft-launch practice: one casual title soft-launched in PH as a technical test because CPI was under $0.5, testing monetization elsewhere (Med; single-title; 2018, outside window) [S30]; 2026 practitioner guidance names PH or ID for testing ad tolerance (Low; snippet-only) [S31]; a contrary report says PH Android CPI rose 88% in a year (Low; snippet-only) [S32].

### Per-country comparison (Q6 to Q10)

All figures are all-genre unless stated; "(prior)" marks a cell from the Indonesia study, at its prior confidence. Sensor Tower figures are modelled estimates, IAP only. eCPM figures are vendor-sourced and not market-representative. Regulation cells: confirm with local counsel before launch.

| Country | Downloads, Q1 2025 | IAP revenue, Q1 2025 (gross) | Android share (traffic) | Median speed, Feb 2026 | $/GB (2023) | eCPM | Payment rails on Google Play | Account ownership (Findex 2025) | Key regulatory constraint | Language |
|---|---|---|---|---|---|---|---|---|---|---|
| PH | 366M (-1% QoQ); *Block Blast!* #1 game; "Puzzle \| Block" #9 [S10] | $73M (-2%) [S10] | ~88.2% [S84] | 56.31 Mbps (8th ASEAN) [S90] | US$0.59, highest of five [S94] | **Gap:** no PH figure of any format; SEA Android proxy only (RV $1.80 / Int $1.23 / banner $1.04) [S97] | Cards; carrier Dito/Smart/Sun (Globe not for new subscriptions); GCash, PayMaya, ShopeePay; PayPal; cash at 7-Eleven/ECPay (not subscriptions); no gift cards [S102] | 50.2% [S115] | No game licensing or rating regime found (**absence not confirmed**); 12% VAT on non-resident digital services; NPC child-transparency advisory [S142][S145][S146][S150] | English UI acceptable; Taglish optional (vendor) [S73] |
| VN | 329M (+2%); *Block Blast!* not in top 10; "Puzzle \| Block" not in top-10 subgenres [S10] | $71M (+10%) [S10] | ~60.7% [S86] | 188.15 Mbps (3rd) [S90] | US$0.29 [S94] | Interstitial peak US$1.51 (Dec 2024) [prior: S106]; Jan US$0.72 (Low) [S99] | Cards incl. Napas; Play balance and gift cards; carrier MobiFone/Vinaphone (no Viettel); MoMo, ShopeePay, ZaloPay, VTC Pay [S103] | 70.6% [S115] | Decree 147: certificate or licence per class plus per-title release; **no cross-border provision, local entity or publisher required**; under-18 60 min/day per game; no cash-out of virtual items; PDP Law cross-border filing [S122][S125][S127][S136] | Vietnamese; font coverage QA [S73][S74] |
| TH | 180M (-12%); *Block Blast!* #1 game; "Puzzle \| Block" #7 (+181%) [S10] | $162M (-6%), #1 in SEA [S10] | ~66.6% [S85] | 136.15 Mbps (6th) [S90] | US$0.41 [S94] | Interstitial Jan US$2.55 (Low, snippet) [S99]; no rewarded or banner figure | Cards; carrier AIS/DTAC/TrueMoveH; PromptPay QR; LINE Pay, ShopeePay, TrueMoney; PayPal; gift cards not sold since 2021 [S104] | 91.8% [S115] | No game licensing in force found (**absence not confirmed**; draft Act); loot boxes without cash-out ruled not gambling (one committee opinion); PDPA minors under 20; 7% e-service VAT [S152][S155][S157][S159] | Thai in practice; script line-break QA; lowest English score of the four [S71][S73][S74] |
| MY | 129M (+4%); no Malaysia spotlight or block ranking [S10] | $103M (+7%), #3 in SEA [S10] | 65.53% [S83] | 149.36 Mbps (5th) [S90] | US$0.28 [S94] | Interstitial peak US$2.33 (Dec 2024) [prior: S106] | Cards; carrier CelcomDigi/Maxis/TuneTalk/U Mobile/Unifi; Boost, Touch 'n Go, ShopeePay; FPX (not subscriptions); 7-Eleven cash (not subscriptions); gift cards and Play balance expired 1 Feb 2026 [S105] | 88.7% [S115] | ONSA in force 1 Jan 2026 (game scope unaddressed); draft CMCF Gaming Sub-Code (odds disclosure, paid randomness off for children); PDPA DPO and breach notice; 8% digital service tax [S162][S168][S173][S176] | Malay + English; Chinese optional (vendor) [S73] |
| ID | 870M (+9%), SEA #1 [S10]; *Block Blast!* #2 Q1 2025, #1 full-year 2025 [S10][S1]; 3.02B in 2025 (prior) [prior: S95] | $118M (+1%) [S10]; US$436M full-year 2025 (prior) [prior: S95] | ~77% (prior) [prior: S146] | 59.18 Mbps (7th) [S90]; 30.5 Mbps Speedtest Intelligence Q2 2025 (prior) [prior: S152] | US$0.28 [S94] | Interstitial peak US$3.02 (Dec 2024) (prior) [prior: S106] | Cards; carrier Indosat/Smartfren/Telkomsel/XL-AXIS/Tri; Dana, Doku, GoPay, OVO, ShopeePay; gift cards; cash at Alfamart/Indomaret; VA transfer; QRIS [S101]; ShopeePay 45% of game top-up e-wallet use (prior) [prior: S122] | 56.3% [S115] | PSE registration and IGRS self-classification before marketing; no gambling simulation below 18+; no chat at 3+/7+ (prior) [prior: S168]; PP Tunas reaches games "likely accessed by children" [S185] | **Gap:** no language-expectation or measured localization effect in either study |

**Designer's read.** Read across rows, not down columns: no column ranks the markets the same way. ID leads downloads and is middling on IAP; TH leads IAP with the smallest-but-one download base; VN has the fastest networks and the hardest entry path; PH is nearly all-Android but slowest, dearest for data, and has the lowest account ownership. This is why a country ranking alone does not decide anything for a single build. What differs per market is a set of paths (payment, age, publisher, language, download), and F6 to F8 are written at that level.

## Theme 8 — Regulation and store policy: genre-agnostic rules that bind the loop and the release path

Every item is a literature summary, not legal advice, labelled all-genre and mixed/unspecified. **Confirm with local counsel before launch.**

- **VN, Decree 147/2024/ND-CP** (in force 25 Dec 2024, partly amended): games classed G1 to G4 (an offline single-player block puzzle is plausibly G4, a server-backed one G2; that mapping is inference); G2 to G4 need a certificate of game service provision plus a per-title release notification (High) [S122][S123][S124][S125]. **Cross-border provision of online games is prohibited; an offshore entity must set up a Vietnamese enterprise** or use a licensed local publisher (High) [S122][S125][S126]. App stores must verify licences and remove unlawful apps (High) [S122][S123].
- VN provider duties: a server in Vietnam, age classification, player registration and phone authentication (name, date of birth, phone), excessive-play warnings, six-monthly reports (Med) [S122][S127]. **Players under 18: at most 60 min/day per game and 180 min/day across a provider's games, by technical control, with a warning every 30 minutes, including offline games** (High) [S127][S130]. Virtual items may not be converted to cash or traded between players (Med; machine-translated) [S124][S127]. Casino-like content and playing-card images are barred (High) [S122][S131]. Self-assigned age classes 18+, 16+, 12+, 00+ (Med; machine-translated) [S128][S129][S130].
- VN administration: MIC was dissolved in 2025 and MCST was consulting on a Decree 147 amendment in 2026; no source states the transfer of game licensing in those words (Med) [S132][S133][S134]. A draft reportedly caps under-16s at 60 min/day (Low; snippet-only) [S135]. PDP Law 91/2025 (from 1 Jan 2026) requires a cross-border transfer impact assessment filed within 60 days (Med; snippet-only) [S136][S137][S138]; 10% VAT on foreign digital services (Med) [S139][S140]; platform withholding under Decree 252/2026 is unconfirmed for Google Play (Med) [S141].
- **PH:** no enacted game licensing or rating law found; MTRCB says it cannot regulate video games (Med; **absence not confirmed**) [S142][S143][S144][S145]. Gambling turns on consideration, chance and prize; a puzzle with no paid chance-based prizes appears outside PAGCOR's scope (Med; the scope reading is inference) [S145]. No loot-box rule found (Low; **absence not confirmed**) [S145]. 12% VAT on non-resident digital services; whether the stores collect is unconfirmed (Med) [S146][S147][S148][S149]. NPC child-oriented transparency advisory, bindingness unconfirmed (Med; snippet-only) [S150][S151].
- **TH:** no game-specific licensing or rating rule in force found; a DEPA draft Act proposes registration and ratings (Med; **absence not confirmed**) [S152]; the Film and Video Act's reach to app stores is unconfirmed (Low) [S153][S154]. A Ministry of Interior committee opinion held that loot boxes without cash-out are not gambling, on one operator's facts (Med) [S155][S156]. PDPA: a minor is under 20; parental consent always required under 10 (Med; snippet-only) [S157][S158]. 7% VAT; Apple and Google named as platforms that pay VAT for their members (Med) [S159][S160][S161].
- **MY:** ONSA in force from 1 Jan 2026 (High for the date), with duties for services "likely to be accessed by children" including limiting features that extend children's use; **whether a game without user-to-user communication is in scope is not addressed** (Med for scope) [S162][S163][S164]. The under-16 ban covers social media with 8m+ users, not games (Med) [S165][S166]. A draft CMCF Gaming Sub-Code would require odds disclosure for paid randomized rewards and default those features off on child accounts; effect expected 2027 (Med; snippet-only; draft) [S168][S169][S170][S171][S172]. No game-specific rating system found (Low; **absence not confirmed**) [S167]. PDPA amendments in force; 8% digital service tax (Med) [S173][S176][S178].
- **ID:** **PP 17/2025 (PP Tunas) reaches games "likely to be used or accessed by Children"**, with indicators including design elements appealing to children; a seven-aspect risk self-assessment (incl. "exploitation of children as consumers" and addiction); no profiling of children; a stated minimum age; account limits by age band (High; Indonesian original read) [S185][S186][S187][S188][S189]. **Conflict kept on timing:** the PP text gives two years to comply (to 27 Mar 2027); the prior study recorded "enforceable 28 Mar 2026" from press [prior: S177]; Bisnis reports a June 2026 self-assessment deadline [S192]. The primary text governs the window; counsel decides. Permen Komdigi 9/2026 is in force (High for identity and status; body not read) [S190][S193]; press reports it bars under-16s from high-risk platforms (Med; snippet-only) [S191][S194]. Permen 2/2024: PSE registration and per-game IGRS self-classification before marketing; luck or wager play pushes a game to 18+; luck/wager with legal tender **plus cash-out** makes it unclassifiable; 3+/7+ games may have no chat; monetization, payment, ads or communication changes trigger re-classification (High) [prior: S168][prior: S169][prior: S170]. IGRS integration with Google Play via IARC targeted June 2026; **no source confirms it went live** (Med) [S195][S196][S197][S198][S199][S200].
- **Store policy (all five):** Google Play requires odds disclosure for any paid randomized item (Med) [S180]; App Store 3.1.1 likewise (Med) [S184]. Google Play Families policies apply "if one of the target audiences for your app is children", and an app "may just attract their attention": ads only from self-certified SDKs, no interest-based ads, a neutral age screen for mixed audiences, no AAID from children or unknown-age users (Med) [S181]. Data safety form covers third-party SDK data (Med) [S182]. New apps and updates must target API 36 from 31 Aug 2026 (Med) [S183].

**Designer's read.** Three of these rules reach into the loop itself, not only the launch checklist: VN's under-18 playtime cap is a hard session ceiling enforced in the game itself; ID's re-classification trigger means every monetization change is a compliance event; and paid randomness is constrained in several places at once (odds disclosure on both stores, 18+ for luck-based play in ID, default-off for children in MY's draft). A design that never sells chance, never lets currency leave the game, and has no chat avoids most of the per-market variance before any legal review starts.

## Design implications

Each implication names its Structural Lever(s) per `PLAN.md`'s mapping, cites its supporting claims, carries the format boundary, and states a confidence no higher than its weakest essential supporting claim. Sentences that do not trace to a verified claim are labelled **design inference**. Regulation appears only as constraints inside an implication. Every regulatory constraint: confirm with local counsel before launch.

1. **F1 — Loop topology: decide the format first, because the evidence base forks on it; build a turn-based 3-piece placement core and treat a beatable level layer as a separately testable mode.**
   - **Lever:** Core Interaction Paradigm (turn-based tray placement rather than real-time falling pieces); Flow Topology (endless run vs goal-bounded level as the unit of play).
   - **Evidence:** the 3-piece turn-based tray removes timing pressure and makes piece order and packing the skill [S34] (Med; single analyst source; S34, S35 and S25 share an analyst author, so the loop and meta description is one analyst voice). The documented direction of travel is endless → level-based, framed as turning an "infinite time killer" into "beatable content" [S34] (Med; no retention data). The download leader is a mixed/unspecified title with an endless core plus a level mode [S34]: #1 by downloads in TH and PH and #2 in ID in Q1 2025 [S10], and #1 in ID for full-year 2025 [S1]; it is ad-only [S25]. Block-puzzle IAP sits in a level-based sliding/jam title [S18][S16]. Hick's law holds even for expert tetromino players [S47] (Med; tetromino; snippet-only; pre-2022 dissertation).
   - **Format boundary:** there is **no** public evidence linking any endless-grid mechanic (combos, streaks, game-over rule, rescue pieces, undo) to retention (declared gap). Every level-layer and IAP-catalogue claim comes from level-grid or sliding/jam titles and transfers to an endless-grid build only as inference. The endless → level narrative describes titles that succeeded; no source describes endless or level titles that failed. S42's difficulty model reads a player's position in a level x trial progression graph, which an endless run lacks, so a level-grid build can reuse it and an endless build would have to invent one (read from S42's text at peer review; **design inference** for this build, and a second reason the format decision gates F3).
   - **Recommendation:**
     - Choose between an endless-grid core with a level mode and a level-only (level-grid or sliding/jam) design as the first decision, because it determines which half of the evidence applies: the jam evidence brings a documented IAP catalogue (F5), described through modelled revenue shares from global titles and not tested; the SEA download leader is a mixed title that pairs an endless core with a level mode and runs on ads, and no source separates which of its two modes drives its downloads. (**design inference** from the claims above.)
     - Keep the genre-standard 3-piece tray (a convention, untested as a choice) and a small shape set in the opening. Tray size sets planning depth, and the rule that all three pieces are placed before the tray refills defines the game-over condition (no tray piece fits), so tray size is a load parameter and a game-over parameter at once. Hick's law [S47] suggests not adding pieces or shapes early; applying it to tray size is **design inference** from tetromino research.
     - If the endless core is chosen, build the level mode as an independent flow (its own entry point and goal state) so it can be switched on or off per cohort, rather than interleaving it with the endless run. (**design inference**; it exists to make the validation below possible.)
     - In an endless build the score is the only goal state, so scoring, combos and the no-valid-move game-over rule carry the role a level carries in a level build. No source links any of them to retention (declared gap); their design is carried to the follow-up benchmark (Evidence gaps, first row). (**design inference.**)
   - **Validation:** prototype playtest (n of 8 to 12 per cell, PH and ID players (proposed, pending the user's launch-market decision; design inference, not an evidence-ranked choice)) for comprehension of the tray and line-clear rules; then a soft-launch A/B in the same proposed markets of endless-only vs endless + level mode, decision metric D7 and sessions per day, with D1 as a floor (benchmarks in F4). A follow-up benchmark study supplies first-party observation of the loops of the titles named here.
   - **Confidence:** Low. The loop description is Med (one analyst voice); every claim that the level layer retains is inference.

2. **F2 — Meta and return structure: make progress the return unit when F1's format provides one, keep every currency inside the game, and treat timed gates as a retention-versus-revenue trade-off, not a rule.**
   - **Lever:** Flow Topology (where the meta sits between sessions, and which transitions gate play).
   - **Evidence:** progress today is associated with play tomorrow, and churners cluster at progress gates (a 5-day wait every 20 levels from level 40) [S38] (Med; level-based match-type, NOT block, single-title; peer-reviewed, figures from the working paper; descriptive (model-free), mid-game sample). The gate clustering is observational and may reflect level difficulty or milestone position as well as the wait. In the same game the gate was also where easing's extra spending showed up [S38] (see F3). Jam titles pair levels with lives, end-of-level rewards, per-level currency feeding a simplified city-builder meta, and win streaks [S35] (Med; sliding/jam; no effect data; one analyst voice); their timers and limited lives push players toward the fail offer [S50] (Med; modelled). Puzzle sessions run about 5.7 minutes at 4.6 to 4.9 sessions a day [S63] (Med; global proxy).
   - **Format boundary:** the progress and meta evidence is level-based (one match-type game [S38] and sliding/jam titles [S35]). An endless-grid run resets at game over, so progress as a return unit exists only if a meta layer or a level mode is added. This finding is conditional on F1's format decision.
   - **Recommendation:**
     - Give each short session a visible unit of progress (a level, a meta build step, a streak count) that carries into the next one. (**design inference** from [S38]; untested on block puzzles.)
     - Decide timed gates (waits, lives, timers) as a trade-off, not by rule. They are a suspected churn point in one mid-game match-type sample [S38] and a documented purchase driver in jam titles [S50]. S38's gates start at level 40, so the evidence says nothing about the early game. A build without gates loses the sink through which S38's revenue gain arrived (Cross-implication rule 7). Transfer to block puzzles is **design inference**.
     - Keep any meta currency earn-and-spend inside the game, never tradable between players or convertible to value. This is the best-evidenced part of F2, because it rests on regulation (see the constraint), not on retention data.
   - **Constraint (Q10):** VN forbids cash conversion and player-to-player trading of virtual items [S124][S127] (Med; machine-translated); ID makes luck/wager play with exchangeable assets **plus cash-out** unclassifiable [prior: S168] (High). VN's under-18 cap of 60 min/day per game is enforced by technical control, including offline games [S127][S130] (High): a meta that paces progress across days must also survive a hard daily cutoff for minors in VN. Confirm with local counsel before launch.
   - **Validation:** a randomized holdout in a soft launch in PH and ID (proposed, pending the user's launch-market decision; design inference, not an evidence-ranked choice): new installs assigned at random to meta on vs meta off, compared on D7 and D28 (the decision test). Churn by progress position (does churn cluster at any gate?) is a descriptive read. A comparison of meta-engaged vs non-engaged players is self-selected, so it stays descriptive and never decides. A gate-on vs gate-off arm, read on D7, D28 and ARPDAU together, settles the gate trade-off.
   - **Confidence:** Low. The supporting association is Med but from a different format and a single title.

3. **F3 — Difficulty as an invisible system: weighted piece generation and adaptive easing instead of difficulty set by instruction or by fixed curve alone.**
   - **Lever:** Cognitive Load & Mental Models (keeping the board's demand inside the player's current capacity); Core Interaction Paradigm (the piece generator, not the player's skill alone, sets the difficulty).
   - **Evidence:** invisible seed selection raised rounds +4.4% to +7.9% and play time +4.4% to +9.0%, with neutral monetization [S42] (Med, single-source cap; level-based match-three; NOT block; pre-2022, admitted as a foundational exception). Easier piece allocation for lapsing players past level 20 raised next-day retention +2.7 pp, 7-day +2.5 pp and 14-day +2.0 pp (rolling-window measures from the intervention day, not install-cohort D1/D7), about 26% stronger for players the authors class as progression-seeking; long-term IAP rose through more play and gate purchases, while per-round spending on difficulty-relief extras fell [S38] (Med; level-based colour-matching; NOT block; peer-reviewed, figures from the working paper). Both studies targeted easing at players at churn risk [S42][S38]. Level difficulty correlates with churn at that level (r = 0.394) [S38]. Jam puzzles use roller-coaster curves and showed no DDA in early 2025 [S35] (Med). The *Block Blast!* publisher says its piece algorithm adapts to recent actions and board state [S36] (Low; self-report, snippet-only).
   - **Format boundary:** the causal results are from level-based match-type games. The "weighted three-piece tray" is the closest analogue to seed choice and piece allocation, and its transfer is **design inference**: to a level-grid block puzzle by analogy, to endless-grid with no evidence at all. S42's model also needs a level x trial progression graph, which an endless run lacks (F1).
   - **Recommendation:**
     - Build the piece generator as a tunable system from the start (uniform random as one setting, weighted toward placeable pieces as another), so difficulty can be adjusted per player without new content. (**design inference.**)
     - Target easing at players at churn risk (lapsing or repeatedly failing), the players both studies treated [S42][S38], subject to the profiling constraint below. Keep the lever invisible, as the EA authors require [S42]. Do not aim it at early-game players on this evidence: S38's sample had all passed level 20.
     - Do not assume easing is revenue-neutral for this build. S38's IAP gain came through more play and through gate purchases, while difficulty-relief spending fell [S38]; a build that earns mainly at the failure node (F5) and has no gates (F2) has no tested equivalent, so easing may lower fail-offer revenue. Measure it (Cross-implication rules 6 and 7). External validation, not in `evidence.md`: a structural-model study of one mobile puzzle game finds the average difficulty already near revenue-optimal and the revenue gain coming from personalised difficulty [ref: R2, see references.md]; it shares an author with S38 and does not support easing as such.
   - **Constraint (Q10):** PP Tunas lists addiction among its seven risk aspects [S185] (High for the text). Whether retention-maximising easing touches that aspect is a counsel question, conditional on the audience decision (see Cross-implication rules). PP Tunas Art. 19 also bans profiling children [S185] (High for the text). Per-player easing aimed at players at churn risk models individual players, so if the target audience and age rating make children a likely audience, that easing may count as profiling. Difficulty set without a player profile (choosing the seed, or weighting piece allocation by the current board state only) may avoid this; that is **design inference**. The tension is direct: the evidence-backed form of easing is the targeted one, and the untargeted form has the weakest revenue evidence. S42's targeting reads game progress (level and attempt), not player traits, so it may sit closer to the non-profiling end than S38's churn-risk model (**design inference** for counsel). Confirm with local counsel before launch.
   - **Validation:** prototype A/B, uniform vs weighted generation, measuring runs per session, time to first game over and self-reported frustration in a PH/ID playtest; then a soft-launch A/B in PH and ID (proposed, pending the user's launch-market decision; design inference, not an evidence-ranked choice) on D1, D7, rounds per day and ARPDAU, reading fail-offer uptake, rewarded-continue uptake and ARPDAU alongside D7 (Cross-implication rule 6), with lapsing and repeatedly failing players analysed separately.
   - **Confidence:** Low for this build: the weakest essential link is the transfer to a placement grid, which is design inference. The evidence is Medium in its own format (level-based match-type games).

4. **F4 — Play-first onboarding: the board is the tutorial, the first session cannot end in an early loss, and the session end is designed as deliberately as the start.**
   - **Lever:** Time-to-Aha (time from launch to first line clear); Cognitive Load & Mental Models (introduce one mechanic at a time); Flow Topology (where a session stops).
   - **Evidence:** level-based hybridcasual puzzles start gameplay "right after opening the game" and introduce mechanics gradually across levels [S35] (Med; sliding/jam; one analyst voice). Players "wanted easier puzzles rather than tutorials" with a reported D1 gain [S39] (Low; word puzzle; vendor). Removing tutorial steps can matter, and not understanding an objective drives drop-off [S40][S41] (Low; vendor). The format's leading title ranks #1 or #2 by downloads in TH, PH and ID [S10] (Med; modelled); that new players there therefore arrive knowing the rules is **design inference**, unmeasured, and does not hold for VN or MY (Theme 1). Puzzle sessions run about 5.7 minutes at about 5 a day [S63] (Med; global proxy), and VN caps players under 18 at 60 minutes a day per game, offline games included [S127][S130] (High).
   - **Format boundary:** no block-puzzle FTUE metric exists (time to first line clear, first-session length, D1 association: declared gap). Everything here is from jam, word or match-type games. S38 is not onboarding evidence: its sample had all passed level 20.
   - **Recommendation:**
     - Put the player on a live board on first launch, with no account, permission or download gate before the first placement, except where a market rule requires one (see the constraint below). (**design inference.**)
     - Script the opening tray(s) so a line clear is reachable within the first few placements and the opening run cannot end in a game over; this is F3's generator applied to the first session. (**design inference.**)
     - Introduce further mechanics (level goals, obstacles, boosters, if any) one at a time across early levels, as jam titles do [S35].
     - Design the session end as deliberately as the start: a natural stopping point the build controls (end of a run, end of a level, a daily goal met). VN's under-18 cap imposes a hard stop for minors in any case (F7). (**design inference.**)
   - **Constraint (Q10):** two per-market exceptions can put a gate before or around the first placement. VN requires player registration with name, date of birth and phone-number authentication [S122][S127] (Med), so a VN build carries an authentication step; whether it can sit after the first board as a VN-only module is a counsel question. If the target audience includes children, Google Play Families policy expects mixed-audience apps to use age screening, such as a neutral age screen [S181] (Med); placing that screen before any age-dependent ad or data handling is **design inference**. Both are conditional on the market and on the audience decision (see Cross-implication rules). Confirm with local counsel before launch.
   - **Validation:** moderated playtest in PH and ID (proposed, pending the user's launch-market decision; design inference, not an evidence-ranked choice) measuring time to first line clear, first-session length, where players stop, and unaided rule comprehension (targets set in the test plan before fielding, since no published target exists). Then judge the soft launch on D7 as the decision metric with D1 as a floor (**design inference** on metric choice), read against three separate lines, never combined: Indonesia Android puzzle paid cohort D1 33.59% / D7 10.37% [S49] (a paid-media cohort, so an organic soft-launch cohort is not like-for-like); global puzzle median D1 about 20% / D7 4.27 to 4.79% [S63]; SEA all-genre median D1 18.28% / D7 3.33% [S63][prior: S92]. All are vendor and not market-representative.
   - **Confidence:** Low. The direction is consistent across sources, but none is a block puzzle, most are vendor-sourced, and the jam practice is one analyst voice.

5. **F5 — Monetization topology: test revenue at the failure node with two opt-in exits (a rewarded continue and a paid continue), keep interstitials out of the first session and away from that node, sell only consumable or one-off entitlements, and sell no chance.**
   - **Lever:** Flow Topology (where ads and IAP sit in the loop); Core Interaction Paradigm (opt-in rewarded vs forced interstitial).
   - **Evidence:** the fail offer is a top IAP earner across hybrid-casual puzzles from Rollic, Loom and iKame; Color Block Jam's $4.99 fail offer is over 20% of IAP and about 27% of first purchases [S50] (Med; modelled; **single-publisher for block titles**; sliding/jam; one counter-example at about 5%). "It's smarter to sacrifice one Interstitial than to lose a Revive conversion" [S60] (Low; vendor). Interstitials at natural breaks, held back early, paused after a rewarded view [S58][S55] (Low; vendor). SEA Android casual eCPM: RV $1.64, interstitial $1.18 [S97] (Med; vendor, not market-representative); emerging markets at "below one-third of Tier-1 levels" [S97]. Ads deliver an estimated 55 to 70% of revenue in growing markets including Indonesia [prior: S94] (Med; modelled; market group). *Block Blast!* runs ads only [S25] (Med; single-title). Ad load showed only a weak relationship with retention across 21 games [S54] (Low; snippet-only). Blockudoku sells a one-off "No Ads" IAP [S19][S20] (Med; snippet-only). SEA game publishers prefer rewarded video, per TopOn's explanation of weak SEA iOS interstitials [S97] (Med; vendor). Payment rails restrict SKU types: PH cash at 7-Eleven/ECPay and MY FPX and cash cannot pay for subscriptions [S102][S105] (Med, single-source cap); the only subscription in the corpus is the jam leader's ad-skip pass [S24] (Low; snippet-only). Account ownership is 50.2% in PH and 56.3% in ID against 88.7 to 91.8% in MY and TH [S115] (Med; population-level; single wave). External validation, not in `evidence.md`: in a lab study of Candy Crush players, near-misses were rated the most frustrating outcome and raised the urge to continue more than losses; purchasing was not tested [ref: R3, see references.md] (match-3; it does not raise this finding's confidence).
   - **Format boundary:** the fail-offer evidence is level-based sliding/jam with timers and lives. In an endless-grid run, a continue at game over is the analogous node by **design inference** only; whether players pay for it there is untested.
   - **Recommendation:**
     - Make the game-over moment a decision node with two opt-in exits: a rewarded continue and a paid continue. Do not place an interstitial at that node. (**design inference** combining [S50] and [S60].)
     - Make the rewarded continue a full substitute for the paid one, not a weaker version: with about half of adults in PH and ID holding no account [S115], the rewarded exit is the only one many players have. (**design inference.**)
     - Bound the paid continue as a flow rule: a cap on paid continues per run, and no countdown timer on the paid-continue choice. The node sells at the moment of peak frustration, and PP Tunas lists "exploitation of children as consumers" as a risk aspect [S185]. (**design inference**; it matters most if children are a likely audience.)
     - Hold interstitials back from the first session and from the opening stretch, and set their frequency by soft-launch test while tracking retention to day 15 or later [S56] (Low). Placement rules are vendor guidance.
     - Sell progression and convenience (continues, boosters if a level mode exists, a one-off ad removal), and make every core entitlement a consumable or one-off purchase so every rail in every market can complete it. A subscription (such as an ad-skip pass) may be an optional add-on, never the only route to an entitlement. Use Play billing as the single integration; the per-market rails live in the store, and F7 records them. Do not sell randomized items. (**design inference** from the rail restrictions; folded from F6.)
     - Treat the ad stream as the revenue floor and the failure-node IAP as the upside: SEA ad yields run below one-third of Tier-1 [S97], and the fail-offer figures come from titles whose IAP is measured globally, not in SEA. (**design inference**; UA economics are out of scope.)
   - **Constraint (Q10):** paid randomized items trigger odds disclosure on Google Play [S180] and the App Store [S184], and the draft MY Sub-Code would default them off on child accounts [S168] (Med; draft). In ID, luck or wager play pushes a game to 18+, and every change to monetization or ads triggers re-classification [prior: S168] (High): fix the failure-node architecture before ID launch and batch later monetization changes. VN bars cash-out of virtual items [S124][S127] (Med). TH's loot-box opinion is one committee view on one operator's facts [S155] (Med) and is not a basis for adding paid randomness. If children are among the audience, Families policy restricts ads to certified SDKs with no interest-based targeting [S181] (Med); PP Tunas lists "exploitation of children as consumers" as a risk aspect [S185] (High for text), and whether a paid continue at failure engages it is a counsel question. Confirm with local counsel before launch.
   - **Validation:** first, observe the category leader's game-over ad placement first-hand (Evidence gaps, first row) before fixing the interstitial rule. Then a soft-launch A/B in PH and ID (proposed, pending the user's launch-market decision; design inference, not an evidence-ranked choice): (a) interstitial at game over vs none at game over, on rewarded-continue uptake, D7 and ARPDAU; (b) paid continue present vs absent, on payer conversion and D7; (c) interstitial frequency caps tracked to D15. Randomize ad exposure in every arm; never compare players who chose to watch rewarded ads with those who did not, since that comparison is self-selected. Read the paid-continue arm per market with Findex account ownership as a stated covariate: PH and ID have the lowest account ownership of the five [S115], so a weak payer read there may reflect payment access rather than the node, and a payer-conversion read is least confounded in TH or MY (**design inference**; the market choice stays the user's). Use Play Console purchase data per market for payment-method mix, checkout abandonment and payer conversion by SKU type, and set price ladders per market from that data, since no player-level spend or payer-rate data exists for any of the five (both folded from F6; declared gap). Use own mediation data for per-country eCPM, since no free PH figure exists.
   - **Confidence:** Low for this build. The fail-offer mechanism is Medium in sliding/jam titles (AppMagic, modelled; single publisher for block) and the SEA eCPM proxy is Medium, but the headline's placement rules rest on Low vendor guidance and its transfer to an endless-grid run is inference.

6. **F6 — Market-switched purchase path: retired at peer review (2026-12-16) and folded into F5 and F7. The ID is kept and never reused.**
   - **Why retired:** the evidence stands and is among the best-sourced in the study: five official Google Play payment pages read in full [S101][S102][S103][S104][S105], and Findex [S115]. The standalone lever does not: F6 placed the per-market variance "in the store, not in the game's flow", so the build owns no per-market path this finding could change. It is not marked `Unsupported`, because it is neither ungrounded nor a surface tweak.
   - **Where its content went:** the consumable and one-off SKU rule, the subscription restrictions, the purchase-data validation and the per-market price ladder to **F5**; the per-market rails, the carrier-billing limits, the gift-card changes, account ownership, VN's lawful-payment duty and the digital-service VAT lines to **F7**'s market modules.
   - **For a citing PRD:** record F6 in §2.1 as `Retired upstream` ("peer review folded F6 into F5 and F7, 2026-12-16"), and dispose of the content through F5 and F7.

7. **F7 — Launch as a sequence of per-market flow modules: one core build, with publisher, age-control, classification, payment and language paths added market by market.**
   - **Lever:** Flow Topology (per-market release, payment, age-gating and localization paths).
   - **Evidence, as the module each market adds:**
     - **VN:** a publisher path. Cross-border provision is prohibited, so entry needs a Vietnamese enterprise or a licensed publisher [S122][S125][S126] (High: one law-firm summary read in full, corroborated by snippet-only sources; decree text not opened); a certificate plus a per-title release notification [S122][S123][S125] (High); a server in Vietnam, player registration with name, date of birth and phone authentication [S122][S127] (Med); an **under-18 playtime control** (60 min/day per game, warnings every 30 minutes, offline games included) [S127][S130] (High: one press report read in full, corroborated by a snippet-only report; decree text not opened); a PDP cross-border filing [S136] (Med; snippet-only); Vietnamese UI with font coverage QA [S73][S74] (Med; vendor); payment: cards incl. Napas, Play balance and gift cards, carrier billing on MobiFone and Vinaphone (no Viettel), MoMo, ShopeePay, ZaloPay and VTC Pay [S103] (Med, single-source cap), lawful payment methods only [S122] (Med), and 10% VAT on foreign digital services [S139] (Med). VN download context: 329M game downloads, but *Block Blast!* outside the Q1 2025 top 10 and no "Puzzle | Block" subgenre rank [S10] (Med; modelled), while a VN-published *Block Blast!* listing rose fastest in SEA in Q1 2026 [S5] (Med; single-title).
     - **ID:** a classification path. PSE registration and per-game IGRS self-classification before marketing, re-classification on monetization or ad changes [prior: S168] (High); PP Tunas scope for games "likely to be used or accessed by Children", with a stated minimum age and age-banded account limits [S185] (High for the text; compliance window in conflict, see Theme 8); IGRS-via-IARC on Google Play unconfirmed [S195][S197] (Med); payment: cards, carrier billing on five operators, Dana, Doku, GoPay, OVO and ShopeePay, gift cards, cash at Alfamart/Indomaret, VA transfer and QRIS [S101] (Med), with ShopeePay 45% of game top-up e-wallet use [prior: S122] (Med) and account ownership at 56.3% [S115] (Med).
     - **TH:** a language path. Thai UI per vendor guidance and the lowest English score of the four [S73][S71] (Med); Thai script line-height and word-segmentation QA [S74] (Med; snippet-only). No game licence in force found (**absence not confirmed**) [S152]. Payment: cards, carrier billing on AIS, DTAC and TrueMoveH, PromptPay QR, LINE Pay, ShopeePay and TrueMoney, and PayPal; Play gift cards not sold since 2021 [S104] (Med); 7% VAT, with Apple and Google named as the platforms that pay it [S159] (Med).
     - **MY:** a bilingual path. Malay + English [S73] (Med; vendor); ONSA in force with game scope unaddressed and a draft gaming Sub-Code [S162][S168] (High for in-force date; Med otherwise). Payment: cards, carrier billing on five operators, Boost, Touch 'n Go and ShopeePay; FPX and 7-Eleven cash, neither usable for subscriptions; Play gift cards and prepaid balance expired on 1 Feb 2026 [S105] (Med); 8% service tax [S176] (Med).
     - **PH:** the fewest modules found, with **absence not confirmed** (officialgazette.gov.ph, lawphil.net and RA 11930 not checked), so this does not show PH is the lightest market. English UI acceptable [S73] (Med; vendor); no game licensing or rating regime found (**absence not confirmed**) [S145] (Med); 12% VAT registration [S146] (Med); payment: cards, carrier billing on Dito, Smart and Sun (Globe not for new subscriptions), GCash, PayMaya and ShopeePay, PayPal, and cash at 7-Eleven/ECPay (not usable for subscriptions); no gift cards [S102] (Med); account ownership 50.2% [S115] (Med). Soft-launch practice names PH for technical tests (Med; single-title; 2018) [S30] and, with ID, for ad-tolerance tests (Low) [S31]; a contrary report says PH CPI rose 88% in a year (Low) [S32].
     - **Market economics, for weighing the modules:** downloads ID 870M > PH 366M > VN 329M > TH 180M > MY 129M; IAP TH $162M > ID $118M > MY $103M > PH $73M > VN $71M [S10] (Med; one Sensor Tower dataset; modelled; all-genre). The block subgenre ranked in the download top 10 in TH, ID and PH [S10]. Interstitial eCPM peaks (Dec 2024): ID US$3.02, MY US$2.33, VN US$1.51 [prior: S106] (Med; vendor-sourced; not market-representative); TH US$2.55 in January [S99] (Low; snippet-only); no PH figure of any format.
     - **Rails common to PH, VN, TH and MY:** carrier billing works only in the Play Store app on SIM slot 1, and "prepaid mobile numbers may not be supported"; ShopeePay is the only e-wallet listed in all four, GrabPay in none [S102][S103][S104][S105] (Med). No prepaid-share figure exists in the corpus.
   - **Recommendation:**
     - Build the core once, market-agnostic, and attach each market's module as a separate release track. Order the tracks by what the soft launch must measure first against the modules each market costs. (**design inference.** The ordering is the user's decision; the evidence supplies the module list and the market figures, not a ranking.)
     - Treat VN as a partner decision, not a localization task: it is the only market where the release path itself (who publishes) changes, and its playtime control and phone authentication add flow that no other market requires. The playtime control is also the forcing constraint for F4's session-end design.
     - Put the ID classification step before any ID marketing, and settle F5's monetization architecture before it, because a later change re-triggers classification [prior: S168].
     - Record each market's rails in its module and check in soft launch that every core SKU (F5) completes on them. Rails differ in every market and change (MY's gift-card expiry), so this is a per-market QA step, not a per-market build. (**design inference.**)
     - Localize store listings per market and A/B-test localized text with store listing experiments [S77][S78] (Med; first-party), since no measured localization effect exists for any of the five (declared gap). Seasonal timing (Tet, Ramadan) is platform guidance [S79], a content-calendar input, not a launch gate.
   - **Constraint (Q10):** all module items above are regulatory and carry "confirm with local counsel before launch"; the VN publisher path and ID PSE/IGRS registration should be confirmed before any market-specific build work starts.
   - **Validation:** counsel review per market (VN publisher route and G-class; ID PSE, IGRS and PP Tunas scope; MY ONSA scope); a soft launch in the first market(s) chosen by the user, measuring D1, D7, ad tolerance (rewarded opt-in rate, interstitial-driven churn) and own eCPM; store listing experiments for localized vs English listings in MY and PH, and localized listings in TH and VN, on store conversion; Play Console payment-method mix per market (read with F5).
   - **Confidence:** Medium for the module inventory (official store pages, primary or law-firm legal summaries, named data firms; VN and ID core rules High, the VN ones on one full read with snippet corroboration). Low for any sequencing, which is design inference. Q6 rests on one Sensor Tower dataset.

8. **F8 — Device floor and first-download budget: a small install that reaches the first board fast on an entry-tier Android phone on PH and ID networks.**
   - **Lever:** Time-to-Aha (install size and first-load time before the first placement).
   - **Evidence:** over 60% of SEA smartphones shipped are below US$200, with memory and storage over 30% of their bill of materials; the sub-US$200 tier is shrinking but remains the bulk of volume [S87][S88][S89] (Med; snippet-only; two firms for direction; shipments, not the installed base). In Indonesia more than half of Q3 2025 shipments were entry-level [prior: S147][prior: S148] (High for 2025). PH (56.31 Mbps) and ID (59.18 Mbps) have the slowest medians of the five [S90] (Med; self-initiated Speedtest results), and the slow tail is the binding case: Indonesia's Speedtest Intelligence median was 30.5 Mbps in Q2 2025, with the 10th-percentile user at 5.69 Mbps [prior: S152] (Med). Data is cheap everywhere in the five; PH is the highest at US$0.59/GB [S94] (Med). Android carries about 88% of PH traffic [S84] (Med; snippet-only). Each +6 MB correlated with -1% install conversion, more in emerging markets; Play Asset Delivery stages assets as install-time, fast-follow or on-demand [prior: S160][prior: S161] (Med; global proxy; correlation only; 2017 data, outside the window and admitted as the only quantitative size-to-conversion link in either study; measured on apps under 100 MB).
   - **Recommendation:**
     - Ship the first board in the base install and stage everything else (level packs, meta art, seasonal content) as fast-follow or on-demand packs [prior: S161].
     - Budget performance and memory for an entry-tier Android phone; set the RAM target from soft-launch device analytics, since no RAM or storage distribution exists for any of the five (declared gap). (**design inference.**)
     - Persist board state on every placement so a dropped connection or a killed app costs nothing. (**design inference**; supports interruptible short sessions, Theme 6.)
   - **Constraint:** new apps and updates must target API 36 from 31 Aug 2026 [S183] (Med); targeting is not the minimum supported version, so the device floor remains a separate decision. (The distinction is **design inference** from the policy text.)
   - **Validation:** Play Console pre-launch report and soft-launch device catalogue in PH and ID (proposed, pending the user's launch-market decision; design inference, not an evidence-ranked choice): install size held as a budget and checked by the pre-launch report, time from first open to first placement on a sub-US$200 reference device, crash and ANR rate by RAM tier. For install-size sensitivity, a proposed method (not drawn from any source) is an A/B of two builds of different install size in a soft-launch market, or a comparison of pre-registration or Play pre-launch funnels between size variants, on install conversion.
   - **Confidence:** Medium for the device and network envelope; Low for any specific size threshold (global proxy, 2017, outside the window).

**Cross-implication rules.** The target audience and age rating are product decisions for the user and are not yet made, so the Q10 constraints in F2, F3, F4, F5 and F7 are conditional on them. (1) If the game's art, rating or ads make children a likely audience, PP Tunas scope in ID (games "likely to be used or accessed by Children", with a minimum-age statement, no profiling and age-banded account limits) [S185], Google Play Families policy (certified ad SDKs, no interest-based ads, a neutral age screen) [S181] and the draft MY Sub-Code [S168] all apply together; contextual ads then become the default for unknown-age players, which may lower the eCPM F5 relies on (**design inference**; no source measures the effect). (2) VN's under-18 playtime cap applies to every class of game including offline ones [S127][S130], so F2's pacing, F3's easing and F4's session end must work inside a 60-minute daily ceiling for VN minors, and the date-of-birth collection and phone authentication VN already requires [S122][S127] is what such a control would read (**design inference**). (3) TH treats anyone under 20 as a minor for data consent [S157], which widens the age band any consent flow covers. (4) ID's re-classification trigger [prior: S168] couples F5 to F7: every monetization or ad change after the ID release is a compliance event, so F5 should be settled before ID launch. (5) F3 owns the piece generator; F4 applies it to the first session. F5 owns where a purchase is offered and which SKU types exist; F7 records which rails complete it per market. (6) F3's easing and F5's failure-node revenue trade against each other. Easing lowers how often players reach the node F5 sells into, and S38's revenue gain came through more play and gate purchases, not through difficulty-relief spending, which fell [S38]. The weighted vs uniform generator A/B therefore reads fail-offer uptake, rewarded-continue uptake and ARPDAU alongside D7. (7) If the build removes timed gates (F2) and eases failure (F3), its IAP depends on the failure node, and the revenue effect of easing under that model is untested. Whether to add a sink that is not failure (a progress-linked purchase such as a meta step, or ad removal) is a product decision for the user; the evidence shows only that S38's gain did not come from the failure-type purchase (**design inference**).

**Validation thresholds.** For every soft-launch A/B in F1 to F5 and F8, the primary metric, the minimum detectable effect (MDE) worth acting on and the guardrail metrics (a D1 floor, D7 as the decision metric, ad revenue per DAU, crash and ANR rates) must be set before the soft launch starts. This synthesis sets no numeric thresholds, because no source in `evidence.md` supplies them for a block puzzle in these markets.

## Refuted / weak claims

Reproduced verbatim from `evidence.md` (all 66 items). None is used as a finding, and no quarantined inference reappears in an implication.

**Q1**
- [Q1] "*Block Blast!* is the top Filipino-made game in the Philippines": refuted. The fetched 42matters page names a different title (Hapunan Horror Game), and Block Blast! is Hong Kong-based. [S6]
- [Q1] "Hungry Studio is Beijing-based": rejected. No source supports it; the App Store seller address is Hong Kong. [S13]
- [Q1] "Sensor Tower named Block Blast! Best Puzzle Game at the APAC Awards 2025, No.1 in puzzle across 40+ markets": Low, vendor-sourced press releases and an aggregator only; Sensor Tower primary not accessed. Not used as support. [S4]
- [Q1] "The Sensor Tower SEA 2025 report names no block-puzzle titles" (from the first pass, which saw only the blog text): superseded. The gap-fill pass read the PDF, which names Block Blast! and ColorBlock: Combo Blast in country charts. [S8][S10]
- [Q1] Block Blast! Indonesia 2025 installs, 73m vs 61.5m: unresolved conflict between two AppMagic-based figures (61.5m snippet-only); state a range, never a point. [S2]
- [Q1] Color Block Jam $25M lifetime (Appfigures, to Mar 2025) vs $42M in Q2 2025 (AppMagic): different vendors and periods; never compared. [S17][S16]
- [Q1] Color Block Jam revenue share: over 80% (Sensor Tower via Dengeki, Feb–Apr 2025), about 75% (Naavik/Sensor Tower, 2025) and 84% (AppMagic, snippet): different taxonomies and periods; not compared as one figure. [S18][S26][S24]
- [Q1] Block Blast! Google Play outage (late May 2026, about 24 h, DMCA/policy rumours unconfirmed): snippet-only; a caution for anyone reading charts around 28–29 May 2026, not a finding. (no S#)
- [Q1] Tencent in talks for a small stake in Hungry Studio (Feb 2026): not confirmed closed; Low, snippet-only. [S15]
- [Q1] Rank differences for Block Blast! across sources (#1 ID full-year 2025; #2 ID Q1 2025; #5 on a Feb 2025 Google Play snapshot; absent from VN's Q1 2025 top 10 while AppMagic puts VN at 24m 2025 downloads and DianDian shows a fast-rising VN listing in Q1 2026): different datasets, chart types and periods; not contradictions to resolve, but no single rank may be stated without its period and source. [S1][S10][S6][S2][S5]
- [Q1] Inference, not evidence: downloads and revenue have different leaders split by format (endless-grid Block Blast! leads downloads; sliding/jam Color Block Jam leads block IAP), partly an artefact of IAP-only revenue measurement plus ad-led monetization. [S2][S18][S25]
- [Q1] Inference, not evidence: competition is winner-take-most in both formats (Block Blast! alone in ID/PH top-10 snapshots; Color Block Jam dominant in jam revenue). Rests on few datasets. [S6][S7][S5][S18]
- [Q1] Inference, not evidence: Vietnam (iKame; Valar Technology Corp) is the only SEA-local presence found, and neither leads the block category on any SEA metric. [S18][S5]

**Q2 / Q4**
- [Q2] "Most block puzzle games are endless (Block Blast, Dropdom) and therefore lack a strong retention loop"; "puzzle games average about 30% D1, about 7% D7 (Adjust 2024)": from a personal/student GDD PDF, not a traceable primary. Excluded. [S225]
- [Q5] "Hybrid-casual retention benchmark 45% D1 / 20% D7 / 10% D30": unsourced aggregator. Excluded. [S226]
- [Q2] "Hybrid puzzles with strong D30 rely on level design: players come to play levels, not chase endless mini events": snippet-only opinion with no data; lead only. [S227]
- [Q2] Block Blast! "about 3,000 tests, about 3% success rate" (Gamigion): paywalled, gated, not cited. [S208]
- [Q2] "Block Blast! crossed 30M installs/month in early 2025" (DoF): no data source named; fails the market-figure rule; Low and out of scope. [S34]
- [Q4] "Level 1–5 completion above 90%" and "D1 above 40% = greenlight": one studio's heuristic, snippet-only, untraced. Excluded. (no S#)
- [Q2] Popular explainers of Block Blast! as a "cue-routine-reward loop": opinion pieces with no data. Excluded. (no S#)
- [Q2] Any claim linking specific endless-grid mechanics (combos, streak multipliers, game-over-on-no-space, rescue pieces, undo) to measured retention or engagement: no source found; any such claim would be fabrication. (gap)
- [Q4] SayGames' reported argument that "too easy" levels drive monetization and "too hard" ones retention: snippet-only from a blocked page; not used. [S210]

**Q3 / Q5**
- [Q3] Block Blast! ad revenue estimates (Udonis about $17.5M/month; Gamigion about $50K/day; TechRadar about $127M from ads Jan–May 2026, attribution unclear): differ by more than 10x, no method, snippet-only. None usable. [S65][S66][S67]
- [Q3] Block Blast! placement ("interstitials after levels in Adventure mode or on loss in Classic mode"; banners + interstitials + rewarded): marketing blog, no method, snippet-only. Weak; verify by first-party capture. [S68]
- [Q3] "Block Puzzles 10x YoY, $213M IAP in 2025": flagged in the Q3 pass as untraceable; **resolved** by the Q1 pass, which traced it to the Mobidictum summary read in full (kept in Verified at Med under Q1). Not comparable with Naavik/Sensor Tower's $183M. [S22][S26]
- [Q5] Older AppsFlyer puzzle figures (Q3 2022: D1 31.85%, D7 12.18%, D30 5.35%) from secondary blogs: dated, snippet-only; the APAC D30 3.26% row is not clearly puzzle-only. Not used. (no URL recorded)
- [Q5] Adjust Mobile App Trends 2026 (gaming all-genre D1 27%, D7 13%, D30 5%) via PPC Land: snippet-only, all-genre, out of scope (the prior study holds all-genre data). [S64]
- [Q3] Playio blog citing a "Deloitte and Google AdMob" ad-disruption study: original untraceable. Not used. (no URL recorded)
- [Q5] Sensor Tower Q3/Q4 2025 US puzzle download posts (Block Blast! weekly downloads about 199K; Block Away 72K): labelled AI-generated, US-only, downloads-only. Weak and not relevant. (no URL recorded)
- [Q5] Combining GameAnalytics global puzzle figures with its SEA all-genre figures (e.g. "SEA puzzle D1 about 18–20%"): fabrication; the report has no region x genre split. Never do it. [S63]

**Q6 / Q11**
- [Q6] PH had the world's highest share of internet users playing games in Q2 2025 (96%) and the most weekly play time (11h14m); VN 90.7%, TH 93.5% (Q3 2024): seen only as a snippet of a gated Statista page. Under the gated rule it cannot support a claim; the underlying DataReportal/GWI survey was not read. [S29]
- [Q6] Niko Partners/Newzoo country revenue (ID about $3.8B, TH $1.9B, VN $1.5B, MY $1.2B, PH $1.0B, SG $0.6B, 2024): sums to about $10B, contradicting Niko's own SEA-6 2024 total of $5.37B; no method. Do not use. [S33][S28]
- [Q6] Sensor Tower's attribution of Thailand's revenue lead to "strong digital payment infrastructure": vendor interpretation only. Findex shows TH and MY with similar digital-payment and merchant-payment use, and VN matching them on merchant payments yet earning the least IAP of the five; payments alone do not explain the ranking. Not a causal finding. [S10][S115]
- [Q6] "Localized seasonal campaigns generate up to 30% stronger retention in APAC" (attributed to Sensor Tower 2024): no primary found. Rejected. [S82]
- [Q11] "Thai requires 40–60% more vertical rendering space": vendor figure with no method. Rejected as a number; the qualitative risk is kept. [S74]
- [Q11] Localization uplift on downloads or conversion for PH/VN/TH/MY: none found; the only number (a rating rising from 3.2 to 4.1 after informal-dialogue localization) is ID-only, single-title, vendor-sourced and measures ratings. [S73]
- [Q6] Gamota "VN mobile game market $825M in 2025, +9.16%": snippet-only publisher self-report, method unknown, not comparable with Sensor Tower. Excluded. (no URL recorded)
- [Q6] Inference, not evidence: PH and VN are the volume markets and TH and MY the IAP markets for an ad-monetized block puzzle; PH fits a technical/retention/ad-tolerance soft launch with English UI; MY could launch in English + Malay at modest cost; VN and TH need full localization plus font QA. [S10][S30][S69][S73]

**Q7 / Q8 / Q9**
- [Q9] Beebom's Play carrier list (Globe/Smart/Sun PH; Viettel VN; AIS/DTAC TH; Celcom/Digi/Maxis MY): undated, unofficial, out of date (merged carriers); contradicted by the official pages (PH: Dito/Smart/Sun, Globe excluded for new subscriptions; VN: MobiFone/Vinaphone, no Viettel). [S111][S102][S103]
- [Q9] iWantTFC's PH list ("Globe, Smart, Sun Mobile Load, GCash"): not a Google source. The earlier pass's "GCash on Google Play billing unconfirmed" is **superseded**: the official PH page lists GCash. [S112][S102]
- [Q9] MoMo/ZaloPay (VN) and TrueMoney (TH) as Play methods based on TikTok Ads and Airwallex tables: off-topic sources, not evidence. (The official VN and TH pages do list them.) [S113][S114][S103][S104]
- [Q9] Thailand's Findex account ownership "92%" (aggregator) matches the PDF's 91.8%; a preprint's TH "digitally enabled account 70.6%" conflicts with the PDF's 69.2% (and equals VN's account-ownership value, a possible mislabel); an IMF paper's TH e-money "close to half" uses a third definition. Only the PDF values are used; definitions are never compared. [S119][S120][S121][S115]
- [Q9] Thailand's and the Philippines' declines in account ownership and digital-payment use 2021–2024 (TH 95.6% to 91.8%; 92.0% to 82.8%): as printed, but unexplained and possibly a method or sample change; not presented as a trend. [S115]
- [Q7] "The sub-US$100 tier dropped from almost a third of shipments to under 5% within a year" (IDC-based article): timing unclear, not traced to an IDC release. Excluded. [S95]
- [Q7] Cellesim's Cable.co.uk global average of US$2.59/GB: third-party restatement with conflicting dates; the primary was read instead. Excluded. [S96][S94]
- [Q8] Statista eCPM rewarded/interstitial country figures: gated; not cited. [S214][S215]
- [Q8] TopOn's "$1.35 Android rewarded eCPM in Southeast Asia": conflicts with the same report's charts ($1.80 / $1.64), definition unstated; never cited alone. [S97]
- [Q8] TopOn SEA banner eCPM ($1.04 / $1.03): unusually close to interstitial and chart-read; never reported without that caution. [S97]
- [Q8] Appodeal APAC Android figures (about 8.2 RV / 5.5 Int) presented as SEA figures: Low as proxies; APAC undefined and likely Tier-1 weighted. [S98]
- [Q8] Third-party summaries that TopOn casual rewarded eCPM in SEA "runs low single digits": consistent with the report but snippet-only; cite the report directly. [S97]

**Q10**
- [Q10] "HB 9843 classifies chance-based loot boxes as 'hybrid gambling' requiring PAGCOR endorsement": search-engine summary only; not in Chambers 2026; no bill text found. Do not use. (no URL recorded)
- [Q10] "NPC adopted a public advisory on children's data on 23 Sep 2026 aimed at platforms and games": aggregator and app snippets only; not on privacy.gov.ph; the date may be wrong. Weak. [S228]
- [Q10] Specific NPC duties for under-13s (30-day log retention, 72-hour breach notice, ban on emotion recognition): blog-style sites only. Weak, unverified. [S229]
- [Q10] RA 11930 (Anti-OSAEC/CSAEM Act) duties for app or game providers: not read. Unconfirmed. (no S#)
- [Q10] Vietnam fines from 1 Jul 2026 (up to VND 3m for trading game items; up to VND 200m for converting items to cash): headline links only; sanctioning decree not identified. Weak. [S124]
- [Q10] Any explicit Vietnamese rule on paid random items, loot boxes or drop-rate disclosure: not found in any source read; **absence not confirmed**. Art. 57 and the casino ban are the closest rules. [S122][S124][S127]
- [Q10] Exact date of MIC's dissolution and transfer of game functions to MCST: Wikipedia only (18 Feb 2025). Weak on the date. [S132]
- [Q10] Thailand has a game-specific licence or age rating in force: not confirmed; only the 2023 draft Film and Game Act and the 2025 draft Gaming Industry Promotion Act were found, and sources conflict on whether the 2023 draft was abandoned. [S153][S154][S152]
- [Q10] Malaysia's ONSA applies to all mobile games: not supported; no source addresses games without user-to-user communication. [S162]
- [Q10] Malaysia's PDPA sets a 72-hour breach deadline to the Commissioner: weak; a 2024 consultation proposal; the final law says "as soon as practicable". [S173]
- [Q10] Malaysia's digital service tax is 6%: outdated; 8% since 1 Mar 2024. [S178][S179]
- [Q10] IGRS ratings are now auto-issued through Google Play: unconfirmed; only the June 2026 target was found, and the Steam incident shows store-displayed labels were not official. [S195][S197]
- [Q10] The Thai loot-box ruling is general law: weak; a committee opinion on one operator's facts, binding force unstated, cash-out excluded. [S155]
- [Q10] Malaysia's under-16 ban covers games: not supported; reports describe social media platforms with 8m+ users. [S165][S166]
- [Q10] PP Tunas timing: the prior study's "enforceable 28 Mar 2026 after a one-year transition" (press-based) conflicts with the PP text's Art. 49 two-year window to 27 Mar 2027; Bisnis reports a June 2026 self-assessment deadline, probably from Permen 9/2026 (unverified). Keep all three, flagged; the primary text governs the compliance window. [S185][S192][prior: S177]
- [Q10] Inference, not evidence: a free-to-play casual block puzzle with bright or cartoon art, an all-ages rating and broad-reach ads is plausibly caught by PP Tunas indicators (b), (d) or (e) even if not designed for children, with "exploitation of children as consumers" and "addiction" driving its risk profile. [S185]

## Evidence gaps for primary research

| Gap | Questions | Method | Market | Metric / output |
|---|---|---|---|---|
| First-party observation of block-puzzle loops, meta and FTUE (*Block Blast!* Classic and Adventure, Woodoku, Blockudoku, Color Block Jam, ColorBlock: Combo Blast): tray rules, scoring and combos, the no-valid-move game-over rule and continue flow, ad and IAP placement (the category leader's game-over placement first, for F5), first-session and session-end steps | Q2, Q3, Q4 | Follow-up **benchmark** study (`/new-research --type benchmark`); gallery-sourced where the titles are mobile-only, Chrome where a free web build exists; no purchases | n/a (public products) | Flow write-ups per title; verifies the weak S68 placement claims |
| PocketGamer.biz sources blocked by the network's ISP filter: S15, S31, S37 (snippet-only), S207, S210, S211, S212 (`blocked`) | Q1, Q3, Q4, Q6 | Re-fetch from a network without the filter, then re-run `/gather-evidence` on those rows only | n/a | Full-text reads; S210 (difficulty balancing) and S211/S212 (interstitial experiments) bear directly on F3 and F5 |
| Form-gated free reports (S203 State of Mobile 2026, S206 AppMagic Casual Report 2025, S209 DoF Hybridcasual Playbook, S213 GameAnalytics, S100/S216 AnyMind) | Q1, Q3, Q5, Q8 | The user may download them and place them in `corpus/` (gitignored); we never register | n/a | Country tables, block share of puzzle, per-country eCPM by format |
| Endless-grid mechanics and retention (combos, streaks, game-over rule, rescue pieces, undo, tray size) | Q2, Q12 | Prototype A/B, then soft-launch A/B | PH, ID (proposed) | D1, D7, runs per session, time to first game over |
| Weighted vs uniform piece generation (including perceived fairness and a solvability guarantee per tray; no peer-reviewed source found at peer review); endless-only vs endless + level mode | Q2, Q4, Q12 | Prototype playtest with fairness ratings, then soft-launch A/B (F1, F3) | PH, ID (proposed) | D7 (decision), D1 (floor), rounds/day, ARPDAU, fail-offer and rewarded-continue uptake (Cross-implication rule 6), perceived-fairness rating |
| Block-puzzle FTUE and session-end targets (time to first line clear, first-session length, D1 association, where sessions stop) | Q4, Q12 | Moderated playtest with pre-set targets (`/new-research --type usability`) | PH, ID (proposed) | Time to first clear, first-session length, unaided rule comprehension, session-end point |
| Failure-node monetization in an endless run (rewarded vs paid continue; interstitial at game over vs not; frequency caps) | Q3, Q8, Q12 | Soft-launch A/B (F5) | PH, ID (proposed) | Continue uptake, payer conversion, ARPDAU, D7, D15 |
| Per-country eCPM by format (none at all for PH) | Q8 | Own mediation data from soft launch | All markets launched | Rewarded / interstitial / banner eCPM per country |
| Player-level spend, payer rate, payment-method mix | Q9 | Play Console purchase data from soft launch; optional player survey | All markets launched | Method mix, payer conversion, ARPPU |
| Localization effect on store conversion | Q11 | Store listing experiments [S78] | TH, VN (native vs English); MY, PH (English vs bilingual) | Store conversion rate |
| RAM/storage distribution and install-size sensitivity | Q7 | Soft-launch device analytics; proposed method: an A/B of two builds of different install size in a soft-launch market, or a pre-registration / Play pre-launch funnel comparison | PH, ID (proposed) | RAM-tier mix, crash/ANR by tier, install conversion by size |
| Competitive density and SEA block-puzzle chart composition (top-100/200 counts; MY) | Q1, Q6 | Monthly chart snapshots during soft launch (public charts only) | All five | Count of block titles by format per chart |
| Legal confirmations: VN publisher route and G-class; ID PSE, IGRS and PP Tunas scope and window; MY ONSA scope and Sub-Code final text; PH NPC advisory and VAT collection; TH Film and Video Act reach | Q10 | Local counsel, per market | VN, ID, MY, PH, TH | Written opinion per market before market-specific build work |
| Reception of our concept, difficulty curve and monetization placement | Q12 | Playtest on a prototype, then soft-launch A/B | PH, ID first (proposed, pending the user's launch-market decision; design inference, not an evidence-ranked choice) | SEQ per task, D1/D7, qualitative frustration and fairness ratings |

PH and ID in this table and in the F1 to F5 and F8 validations are proposed markets, pending the user's launch-market decision (design inference, not an evidence-ranked choice). Neither README.md nor PLAN.md records that decision, `evidence.md` quarantines launch ordering as inference (Q6), and the soft-launch evidence for PH and ID is one 2018 single-title case [S30] (Med) and one snippet [S31] (Low), with a contrary CPI signal [S32] (Low).

## Sources table (S1..Sn)

Mirrors `sources.md` (S1..S229). All rows are provenance `found` and were accessed 2026-12-15; URLs are in `sources.md`. Notes are reproduced verbatim, including the `gated — not accessed` and `blocked — not accessed` labels; rows carrying either label are never cited as support above.

| ID | Source | Notes |
|---|---|---|
| S1 | RRI (Radio Republik Indonesia), "Block Blast! jadi Game yang Paling Banyak diunduh", 3 Feb 2026 | Full. Secondary press quoting Sensor Tower *State of Mobile 2026* (primary gated, S203). = prior S25. |
| S2 | Mobilegamer.biz, "2025's top mobile game downloads: Block Blast, Roblox, Free Fire, Subway Surfers, more", early 2026 | Full. AppMagic data (modelled estimate). A 61.5m Indonesia figure for Block Blast! was seen only as a snippet, not on the fetched page. |
| S3 | Sensor Tower blog, "Top 10 Worldwide Mobile Games by Revenue and Downloads in February 2026" / "... March 2026" | Snippet-only. |
| S4 | Hungry Studio press releases via Business Wire, Feb–Apr 2026, and blockblast.com news | Snippet-only. Vendor-sourced (publisher self-report). |
| S5 | 17173.com, "Q1东南亚地区丨沐瞳《决胜巅峰》重返双榜第一…" (DianDian Data, Q1 2026 SEA charts), 12 May 2026 | Full. Chinese-language secondary article citing a named data firm (DianDian Data); App Store + Google Play. |
| S6 | 42matters, "Most Popular Mobile Games: Philippines" (last update 16 Feb 2025) | Full. Snapshot; page does not say whether it is the top-free chart. |
| S7 | 42matters, "Most Popular Mobile Games: Indonesia" (last update 16 Feb 2025) | Full. Snapshot. |
| S8 | Sensor Tower (Donny Kristianto), "Southeast Asia Mobile Gaming 2025" blog (Q1 2025 data), May 2025 | Full (text only; charts are images). Modelled estimate, IAP only. Sensor Tower SEA dataset, Q1 2025 wave. = prior S32. |
| S9 | GameDev Reports, "Sensor Tower: Southeast Asia Mobile Game Market in 2025", 13 Jun 2025 | Full. Secondary summary of the same Sensor Tower report as S8/S10 (same dataset, not independent). = prior S3. |
| S10 | Sensor Tower, "Southeast Asia: Mobile Game Market Insights 2025 Report" (Q1 2025 data; Sensor Tower Game Taxonomy as of 2025-05-21), investgame.net mirror, Jun 2025 | PDF (text extracted plus p.11 chart rendered and read visually). Mirror; vendor original may sit behind a lead form (not checked). Modelled estimate, vendor-sourced. Landing page https://investgame.net/news/pdf/southeast-asian-mobile-game-market-insights-2025/ was seen as snippet-only (ONESOFT mention). An earlier pass failed to fetch it (over 10 MB); the gap-fill pass read it. = prior S2. |
| S11 | Sensor Tower (Rui Ma), "Southeast Asian Mobile Game Market Insights 2024" blog, Oct 2024 | Full. Modelled estimate. Data Jan–Aug 2024. = prior S1. |
| S12 | Sensor Tower, "Southeast Asian Mobile Game Market Insights 2024" report (Jan–Aug 2024 / H1 2024), investgame.net mirror, Oct 2024 | PDF (text plus p.7 chart rendered). Mirror. Same Sensor Tower dataset family as S10 (one source across questions). Top-10 rank order in extracted text is scrambled; only membership used. |
| S13 | Apple App Store, Block Blast! listing (seller Aretis Limited, Hong Kong) | Snippet-only. |
| S14 | Hungry Studio / blockblast.com, "About us" | Snippet-only. Vendor-sourced. |
| S15 | Pocket Gamer.biz, "Block Blast reaches 70m daily active users and 300m monthly active users worldwide", 2026 | Snippet-only (site blocked on this network by an ISP filter). Vendor-sourced figure. |
| S16 | AppMagic blog, "Top 10 Hybridcasual Games in Q2 2025: How Voodoo & Rollic Took Over", 2025 | Full. AppMagic modelled IAP; AppMagic taxonomy. |
| S17 | Appfigures, "Color Block Jam Crosses $25M, Aims to Join the Successful Hybrid Casual Club", 21 Mar 2025 | Snippet-only. |
| S18 | Dengeki Online, Color Block Jam article quoting Sensor Tower, 10 Jun 2025 | Full. Japanese-language secondary press quoting Sensor Tower (genre taxonomy undefined in the article). |
| S19 | Apple App Store, Woodoku – Wood Block Puzzles (Tripledot Studios) | Snippet-only. |
| S20 | Apple App Store, Blockudoku (Easybrain Ltd) | Snippet-only. |
| S21 | GameDev Reports, "AppMagic: Mobile Casual Games in H1'25", 2025 | Full. Secondary summary of AppMagic (AppMagic dataset). |
| S22 | Mobidictum, "AppMagic casual games report 2025: Summary", 24 Feb 2026 | Full. Secondary summary of AppMagic Casual Report 2025 (same AppMagic dataset as S21; full report S206 not accessed). |
| S23 | Sensor Tower blog, "2025 Q4 unified top 5 puzzle games revenue US" | Snippet-only. US data. |
| S24 | AppMagic, "Top 10 Hybridcasual Games in Q1 2025: The Great Puzzle Takeover", 2025 | Snippet-only. |
| S25 | AppMagic (with Ahmetcan Demirel, Rotatelab), "New Puzzle Order: The Rise of Sort, Block, and Screw", 8 Jul 2026 | Full. AppMagic taxonomy (its "Block" includes Block Blast, Color Block Jam, Car Jam, Gecko Out; Block Jam 3D filed under "Sort"). |
| S26 | Naavik (Harshal Karvande), "How Niche Subgenres are Reshaping the Mobile Puzzle Market", 22 Feb 2026 | Full (free article). Data: Sensor Tower, modelled estimate, IAP only. Naavik/Sensor Tower "Block" taxonomy. |
| S27 | GamesBeat, "Southeast Asia to reach $6.47 billion in revenues by 2029 – Niko Partners" | Snippet-only. Modelled estimate / forecast. |
| S28 | GameDev Reports, "Niko Partners: Southeast Asia Games Market in 2025", 31 Oct 2025 | Full (secondary summary of Niko Partners). Modelled estimate / forecast. |
| S29 | Statista, "Global gaming penetration Q2 2025, by country" (citing DataReportal/GWI) | gated — not accessed (login page; only a search snippet was seen). Not cited as support; see Refuted / weak. |
| S30 | Game Developer (Matej Lancaric), "Ultimate Guide to Soft Launch your Mobile Game", 31 May 2018 | Full. Practitioner opinion; single-title case; dated 2018 (outside the 2022–2026 window, labelled). |
| S31 | Pocket Gamer.biz, "Soft launch is changing in 2026: How and where should you release your game?", 2026 | Snippet-only (fetch blocked by ISP filter). Practitioner opinion. |
| S32 | Pocket Gamer.biz, "Soft launch guide" (PH CPI claim), date unconfirmed | Snippet-only. |
| S33 | EGG Network (Daniel Nguyen), "SEA mobile gaming revenue" (cites Niko Partners and Newzoo), 28 Feb 2025 | Full (secondary; no method). Weak: figures contradict Niko's own SEA total; not used as support. |
| S34 | Deconstructor of Fun (M. Katkoff; written by A. Demirel), "The Post-Block Blast Playbook" (From Tetris to Block Blast), 20 Jan 2026 (year inferred from URL) | Full. Analyst commentary (DoF taxonomy); no retention data. |
| S35 | Deconstructor of Fun (M. Katkoff; A. Demirel), "Why Some Puzzle Games are More Addicting Than Others?" (Hybridcasual puzzles), 3 Feb 2025 | Full. Analyst commentary covering several jam/sort/screw titles. |
| S36 | Global Games Forum, Hungry Studio interviews: "How Block Blast! Shattered Records with AI, A/B Testing - and a Bold Bet on Long-Term Players" (Apr 2025) and "How Casual Games Build Global Audiences: The Block Blast! Approach" (Nov 2025) | Snippet-only (first URL returned 404 on fetch). Publisher self-report, vendor-sourced, single-title. |
| S37 | Pocket Gamer.biz, "Stay hungry: the mindset behind great game development" (Hungry Studio), date not confirmed | Snippet-only (fetch blocked by ISP filter). Publisher self-report, single-title. |
| S38 | Ascarza, E., Netzer, O., Runge, J., "Personalized Game Design for Improved User Retention and Monetization in Freemium Mobile Games", working paper, Dec 2023 | PDF (full text extracted). Peer-reviewed since: published as "Personalized game design for improved user retention and monetization in freemium games", *International Journal of Research in Marketing* 42(4), 975-995, 2025, DOI 10.1016/j.ijresmar.2025.01.006 (Crossref record checked at peer review, 2026-12-16; references.md R1). Every figure cited is from the Dec 2023 working-paper text; the published text was not read and the figures were not re-checked against it. One level-based colour-matching game (not block puzzle); single-title; one dataset. |
| S39 | Amplitude, "Creating Unique Player Experiences with Amplitude" (FunCraft / Wordgrams case study), undated | Full. Vendor case study, vendor-sourced, single-title, undated. Word puzzle, not block. |
| S40 | Unity, "10 first-time user experience tips for games", undated | Snippet-only. Vendor-sourced. |
| S41 | Supersonic (Unity), "Optimizing FTUE", undated | Snippet-only. Vendor-sourced. |
| S42 | Xue, S., Wu, M., Kolen, J., Aghdaie, N., Zaman, K. A. (Electronic Arts), "Dynamic Difficulty Adjustment for Maximized Engagement in Digital Games", WWW 2017 Companion, pp. 465-471, DOI 10.1145/3041021.3054170 | PDF (full). Peer-reviewed conference paper, CC BY 4.0. Pre-2022 foundational (labelled). Match-3, not block puzzle; single-title. |
| S43 | Hunicke, R., Chapman, V. (Northwestern University), "AI for Dynamic Difficulty Adjustment in Games", year/venue not printed | PDF (first pages extracted). Foundational, pre-2022. No outcome data. |
| S44 | Hunicke, R., "The Case for Dynamic Difficulty Adjustment in Games", Proc. ACM SIGCHI ACE 2005, pp. 430-431 (cited via arXiv 2007.07220 reference list) | Snippet-only (citation only; full text not read). Foundational, pre-2022. |
| S45 | Zohaib, M., "Dynamic Difficulty Adjustment (DDA) in Computer Games: A Review", *Advances in Human-Computer Interaction*, 2018, DOI 10.1155/2018/5681652 (catalogue record) | Catalogue record read (bibliographic data and abstract only), which is what the study cites; capped as snippet-only. Only the Wiley full text (https://onlinelibrary.wiley.com/doi/10.1155/2018/5681652) failed (HTTP 403) and was not read, so this row is not a blocked source. Foundational, pre-2022. |
| S46 | Engadget, "Flow in Games: an interactive thesis on dynamic difficulty", 12 Sep 2006 | Snippet-only. Secondary coverage of Chen's thesis. Foundational, pre-2022. Chen's 2007 CACM article not located. |
| S47 | Lindstedt, J. K., "The building blocks of expertise: examining extreme experts in the video game Tetris", PhD dissertation, Rensselaer Polytechnic Institute, 2017 | Snippet-only. Doctoral dissertation (not a journal paper). Pre-2022. Tetromino. |
| S48 | Isaksen, A. et al., "Simulating Strategy and Dexterity for Puzzle Games", IEEE CIG 2017 | Snippet-only. Peer-reviewed. Pre-2022. |
| S49 | AppsFlyer (Shani Rosenfelder / Nimfa Vivas), "Gaming app market benchmarks for Q3 2026", 5 Nov 2026 | Full. Paid-media cohort, 100,000+ apps; client base, not market-representative; single AppsFlyer dataset. |
| S50 | AppMagic (Lera Kalashnikova), "Hybridcasual Puzzles: Turning Failure into Revenue", 18 Mar 2026 | Full. AppMagic modelled IAP estimates. |
| S51 | Google AdMob, "Hungry Studio boosts user retention and revenue with AdMob" (success story), undated | Full. Vendor case study, vendor-sourced, single-title, undated, no method. |
| S52 | Digital Turbine, "Hungry Studio Hit 8% ARPDAU in One Month with DT Exchange" | Snippet-only. Vendor case study. |
| S53 | InMobi, "Hungry Studio's Block Blast Enjoys 5% ARPDAU Lift with the InMobi SDK" | Snippet-only. Vendor case study. |
| S54 | Ross, N. (University of San Francisco), AIIDE paper on advertisements and retention in 21 F2P mobile games, year not confirmed | Snippet-only (full text blocked by bot protection). Academic. |
| S55 | Unity, "Will the grass be greener with interstitial ads?" (Greener Grass case study), undated | Snippet-only. Vendor case study; genre not confirmed. |
| S56 | Google Firebase, "Optimize ad frequency" tutorial, undated | Snippet-only. Vendor method document. |
| S57 | Unity, "Monetization insights mobile report 2022" | Snippet-only. Vendor-sourced, not market-representative. |
| S58 | Meta for Developers, "Monetization Best Practices" (Instant Games), undated | Snippet-only. Vendor guidance. |
| S59 | Airflux, "Rethinking Interstitial Ads in Casual Games" and "Are Interstitial Ads Really Bad for Monetization?" | Snippet-only. Vendor-sourced; unnamed titles. |
| S60 | AdHybrid, ad-hybrid monetization whitepaper (via InvestGame), 26 Mar 2026 | Snippet-only. Vendor-sourced. |
| S61 | GameDev Reports (Dmitriy Byshonkov), "GameAnalytics: Mobile gaming benchmarks in 2025", 17 Feb 2025 | Full (text; charts not readable). Secondary summary of S63 (same GameAnalytics dataset). = prior S74. |
| S62 | InvestGame.net (Julia Iljuk), "Mobile retention benchmarks 2026" (summarising GameAnalytics 2026 edition, 2025 data), Jan 2026 | Full (summary page). Secondary summary; GameAnalytics client base, not market-representative. |
| S63 | GameAnalytics, "2025 Mobile Gaming Benchmarks" (data calendar 2024; 11,600 games, 9 regions, 16 genres), investgame.net mirror, Feb 2025 | PDF (text plus genre heat-map images pp.17–20 read visually) in the gap-fill pass; an earlier pass could not fetch it (over 10 MB). Vendor-sourced, client base, not market-representative. Original behind a GameAnalytics email form (S213). = prior S92 (post-peer-review row: read at the primary PDF). |
| S64 | Adjust, Mobile App Trends 2026 (via PPC Land) | Snippet-only. All-genre. Not used for claims. |
| S65 | Udonis, "Block Blast statistics" | Snippet-only. Weak: no method; conflicting estimate. |
| S66 | Gamigion, Block Blast ad revenue article | Snippet-only. Weak: no method; conflicting estimate. |
| S67 | TechRadar, "The dark side of free mobile games: how developers reverse-engineer your patience to milk ad revenue" | Snippet-only. Weak: unclear attribution of figure. |
| S68 | get-ryze.ai, "How Block Blast makes money" | Snippet-only. Weak: marketing blog, no method. |
| S69 | EF Education First, "EF EPI 2025 fact sheet: Philippines", Nov 2025 | Snippet-only. Self-selected online test sample, not population-representative. Wikipedia lists different values (MY 574 / PH 565); unresolved. |
| S70 | SEAsia.co, "Malaysia secures top spot in Asia's English proficiency 2025", 22 Nov 2025 | Snippet-only. Reports EF EPI 2025. |
| S71 | Thaiger, "Thailand's English proficiency ranks second lowest in Asia", 2025 | Snippet-only. Reports EF EPI 2025. |
| S72 | VnExpress, "Vietnam rises to 'moderate' level in English proficiency ranking", 2025 | Snippet-only. Reports EF EPI 2025. |
| S73 | Loxily (localization vendor), "Southeast Asia Game Localization: 6 Countries, 6 Languages, 6 Different Playbooks", 11 Feb 2026 | Full. Vendor-sourced. |
| S74 | LocalizeDirect (vendor), "Emerging Asian markets for game localization: Indonesia, Vietnam, Thailand" | Snippet-only. Vendor-sourced. |
| S75 | MultiLingual, "Video game industry meets booming demand for localization in Southeast Asia" | Snippet-only. |
| S76 | AppTweak, "How to localize your app in Vietnamese" | Snippet-only. Vendor-sourced. |
| S77 | Google Play Console Help, "Custom store listings" | Snippet-only. First-party platform documentation. |
| S78 | Google Play Console, "Translation services" and "Custom store listings" (about pages, incl. store listing experiments) | Snippet-only. First-party. |
| S79 | Google Play, "Go Global case study: seasonal calendar" (PDF) | Snippet-only. First-party platform guidance. |
| S80 | Pangle (ByteDance ad network), "Seasonal Differences in the Asia-Pacific Market and the Best Times to Monetize Your App & Acquire New Users" | Snippet-only. Vendor-sourced. |
| S81 | Sensor Tower, "LiveOps for the Holiday Season", 16 Dec 2025 (investgame mirror) | Snippet-only. Mirror. |
| S82 | FoxData on DEV Community, "Localized operations as the new growth frontier in mobile gaming" | Snippet-only. Vendor-sourced. Weak: cited Sensor Tower primary not found. |
| S83 | StatCounter Global Stats, "Mobile Operating System Market Share Malaysia" (Nov 2026) | Full. Page-view traffic share, not installed base. |
| S84 | StatCounter Global Stats, "Mobile Operating System Market Share Philippines" (Jun 2026) | Snippet-only. Traffic share. |
| S85 | StatCounter Global Stats, "Mobile Operating System Market Share Thailand" (Jun 2026) | Snippet-only. Traffic share. |
| S86 | StatCounter Global Stats, "Mobile Operating System Market Share Viet Nam" (Jun/Jul 2026) | Snippet-only. Traffic share. |
| S87 | Omdia (via Business Wire), "Southeast Asia smartphone shipments slip 1% in 3Q25 as vendors face mounting cost pressures", 17 Nov 2025 | Snippet-only. Analyst firm press release. |
| S88 | Omdia, "Southeast Asia smartphone market shipments decline 9% in 1Q26 as vendors prioritize profitability over share", May 2026 | Snippet-only. Analyst firm press release. |
| S89 | Gizguide, citing IDC Quarterly Mobile Phone Tracker, "Smartphone market share 2025 IDC Southeast Asia", Mar 2026 | Snippet-only. Secondary press quoting IDC. |
| S90 | SEAsia.co, citing Ookla Speedtest Global Index, "ASEAN internet speeds index February 2026", 20 Apr 2026 | Full. Secondary press quoting Ookla (one Ookla dataset with S91, S92). |
| S91 | Bisnis.com, citing Ookla, "Kecepatan Internet Seluler RI November 2025", 22 Dec 2025 | Snippet-only. Indonesian-language press. = prior S155. |
| S92 | VietNamNet, citing Ookla/VNA, "Vietnam's internet speeds surge, now among Southeast Asia's best", 2025 | Snippet-only. |
| S93 | CRN Asia, citing Ookla, "5G now covers every ASEAN digital nomad hub, but Ookla finds quality margins narrowing", 2026 | Snippet-only. City-level, not national coverage. |
| S94 | Cable.co.uk (now redirects to bestbroadbanddeals.co.uk), "Worldwide mobile data pricing", 2023 edition | Full, read at source. Stated method (5,600+ plans, 237 countries). Historical table ends 2023. Same primary as prior S163 (which the prior study saw only via a republication). |
| S95 | Unbox.ph, "IDC confirms: Budget phones are dead", 2026 | Snippet-only. Weak: not traced to an IDC release; timing unclear. |
| S96 | Cellesim, "Mobile data prices worldwide 2026" | Snippet-only. Excluded: third-party reseller restating Cable.co.uk with conflicting dates. = prior S164. |
| S97 | TopOn, "TopOn Global Mobile Games Monetization Report – 2025 H1" (40 pp; data 1 Jan–30 Jun 2025) | PDF (text via pypdf; pp.7, 11, 29 rendered and read visually) in the gap-fill pass; an earlier pass saw it as snippet-only. Vendor-sourced, client base, not market-representative. Single vendor dataset. |
| S98 | Appodeal, "Quarterly Mobile eCPM Report – Q4 2024" (13 pp; Oct–Dec 2024), ~Mar 2025 | PDF (text plus pp.8, 11 rendered). Vendor-sourced, not market-representative; chart has no value labels; APAC undefined. = prior S105. |
| S99 | MonetizeMore, "eCPM insights", 2026 (reporting AnyMind data) | Snippet-only. Vendor-sourced; app vs web inventory unclear. |
| S100 | AnyMind Group, "Download: eCPM Trends for Interstitial & Rewarded Ads 2024 & Q1 2025 (Web)", 2025 | gated — not accessed (report behind a "Download the Free Report" button; only the landing page was read, which says the 2025 report covers web publishers). = prior S107. |
| S101 | Google Play Help, "Accepted payment methods on Google Play" (en / en-GB rendition; only the Indonesia section expanded) | Full. First-party. Undated live page. |
| S102 | Google Play Help, "Accepted payment methods on Google Play – Philippines" | Full (curl HTML, text extracted). First-party. Undated live page, content observed 2026-12-15. |
| S103 | Google Play Help, "Accepted payment methods on Google Play – Vietnam" | Full. First-party. Undated live page. |
| S104 | Google Play Help, "Accepted payment methods on Google Play – Thailand" | Full. First-party. Undated live page. |
| S105 | Google Play Help, "Accepted payment methods on Google Play – Malaysia" | Full. First-party. Undated live page (cites the 1 Feb 2026 change). |
| S106 | Google Play Console Help, "Supported locations for developer and merchant registration" | Full. Registration and buyer currency only, not payment methods. |
| S107 | Touch 'n Go eWallet Help Centre, "How do I make payments using Google Play auto-debit with TNG eWallet", undated | Snippet-only. Issuer self-report. |
| S108 | Google Play Community, "Why my Touch and Go payment method unavailable at Play Store", undated | Snippet-only. User forum. |
| S109 | The Star, "Google Pay adds support for TNG eWallet and ShopeePay for online transactions", 23 Apr 2025 | Snippet-only. About Google Pay, not Play billing. |
| S110 | LinkedIn repost of a press release, "GCash Now Supports Google Pay", 2025 | Snippet-only. Secondary repost; about Google Pay/Wallet, not Play billing. |
| S111 | Beebom, "Accepted payment methods Google Play Store: ultimate list", undated | Snippet-only. Weak: unofficial, out of date; contradicted by S102–S105. |
| S112 | iWantTFC Help, "What payment methods are accepted on Android/Google Playstore?", Oct 2023 | Snippet-only. Weak: not a Google source. |
| S113 | TikTok Ads Help, "Asia Pacific (APAC) Supported Payment Methods" | Snippet-only. Off-topic for Google Play; not used. |
| S114 | Airwallex docs (APAC payment methods) | Snippet-only. Off-topic for Google Play; not used. |
| S115 | World Bank (Klapper, Singer, Starita, Norris), "The Little Data Book on Financial Inclusion 2025" (Global Findex Database 2025; survey data year 2024) | PDF (country pages ID p.76, MY p.99, PH p.124, TH p.144, VN p.156 rendered and cross-checked) in the gap-fill pass; an earlier pass could not read its text layer. One survey wave; nationally representative; population-level, not gaming-specific. Landing: https://www.worldbank.org/en/publication/globalfindex/report |
| S116 | CGAP, "Beyond headlines: EAP's hidden inclusion gaps" (citing Global Findex 2025), 24 Feb 2026 | Full. Secondary; same Findex wave as S115. |
| S117 | Manila Bulletin, "Philippine financial inclusion lags behind regional income peers: World Bank", 16 Jul 2025 | Snippet-only. Same Findex wave. |
| S118 | Malaya, "Half of Filipinos in 15+ age group now own bank accounts: WB", 21 Sep 2025 | Snippet-only. Same Findex wave. |
| S119 | FinDev Gateway, "Financial Inclusion in East Asia and Pacific", undated | Snippet-only. Aggregator. |
| S120 | Research Square (preprint), article rs-11676981 v1 using Global Findex 2025, 2026 | Snippet-only. Preprint (labelled). |
| S121 | IMF, Selected Issues Paper SIPEA2026013, "Payment Digitalization and Financial Inclusion", 2026 | Snippet-only. |
| S122 | Tilleke & Gibbins, "A Closer Look at Vietnam's Decree 147 on Internet Services and Online Information", 20 Feb 2025 | Full. Law-firm summary. |
| S123 | VietNamNet, "Vietnam cracks down on unlicensed games with new regulation", 28 Nov 2024 | Full. |
| S124 | LuatVietnam, "Quy định về vật phẩm ảo, điểm thưởng trong game từ 25/12/2024", 2024 | Full. Machine-translated (Vietnamese legal portal summary). |
| S125 | Allen & Gledhill, "Vietnam introduces additional requirements relating to provision of information and internet services", 29 Nov 2024 | Snippet-only. Law-firm summary. |
| S126 | LawNet, "Conditions for enterprises to be granted a license to provide G1 online gaming services in Vietnam from December 25, 2024" | Snippet-only. |
| S127 | VnExpress International, "Players under 18 cannot exceed 60-minute playtime per game", 12 Nov 2024 | Full. |
| S128 | LuatVietnam, "Trò chơi điện tử trên mạng được phân loại theo 4 độ tuổi từ 25/12/2024" | Snippet-only. Machine-translated. |
| S129 | Lawyers of Vietnam (lsvn.vn), "Phân loại game theo độ tuổi từ 25/12/2024" | Snippet-only. Machine-translated. |
| S130 | VietNamNet, "Vietnam introduces stricter gaming limits for minors to combat addiction", 2024 | Snippet-only. |
| S131 | VietNamNet, "Vietnam tightens online gaming rules, bans casino-style and card-based games", 2024 | Snippet-only (title). |
| S132 | Wikipedia, "Ministry of Information and Communications (Vietnam)" | Snippet-only. Tertiary source. |
| S133 | Tilleke & Gibbins, "Vietnam's Government Restructuring: Key Changes and Implications for Businesses", 2025 | Snippet-only. Law-firm summary. |
| S134 | Nhân Dân, "Bộ Văn hóa, Thể thao và Du lịch lấy ý kiến góp ý dự thảo sửa đổi Nghị định về quản lý Internet và thông tin trên mạng", 23 Jul 2026 | Full. Machine-translated. |
| S135 | Báo Pháp luật (Doanh nhân), "Đề xuất rút ngắn thời gian chơi game của người dưới 16 tuổi", 2026 | Snippet-only. Machine-translated. |
| S136 | Baker McKenzie, "Vietnam: Decoding the PDP Law – GDPR-inspired rules with local twist", Oct 2025 | Snippet-only. Law-firm summary. |
| S137 | EY Vietnam, "Legal Alert, July 2025, Personal Data Protection Law" | Snippet-only. |
| S138 | Future of Privacy Forum, "Making Sense of Vietnam's Latest Data Protection and Governance Regime" (issue brief), Jan 2026 | Snippet-only. |
| S139 | Vietnam Briefing (Dezan Shira), "Vietnam digital tax compliance for overseas suppliers" | Snippet-only. |
| S140 | PwC, "Vietnam – Corporate – Significant developments" (Worldwide Tax Summaries) | Snippet-only. |
| S141 | EY Vietnam, "Tax Alert, July 2026, Digital tax regulatory update in Vietnam" (Decree 252/2026/ND-CP), 30 Jul 2026 | Full. |
| S142 | GMA News, "MTRCB rejects proposed expansion of mandate to regulate video, online games", 2023 | Snippet-only. |
| S143 | Senate of the Philippines press release (Gatchalian, SB 1063), 31 Oct 2022 | Snippet-only. Bill (draft/lapsed), not law. |
| S144 | House of Representatives, HB 3996 (19th Congress) | Snippet-only. Bill, not law. |
| S145 | Chambers and Partners (authors: Arden Consult), "Gaming Law 2026 – Philippines: Law and Practice", 2026 | Full. Practitioner guide. |
| S146 | PwC Philippines, "Soon taking effect: The 12% VAT on digital services", 2025 | Snippet-only. |
| S147 | EY, "Philippines issues implementing rules for VAT on Digital Services Law", 27 Jan 2025 | Snippet-only. |
| S148 | US International Trade Administration, "Philippines Digital Services Tax" (Market Intelligence) | Snippet-only. |
| S149 | Baker McKenzie, "Philippines: VAT on nonresident digital service providers now signed into law" | Snippet-only. |
| S150 | National Privacy Commission, "Advisory 2024.12.17 – Guidelines on Child-Oriented Transparency", Dec 2024 | Snippet-only (PDF returned 403 to the fetcher). Regulator primary. |
| S151 | Baker McKenzie, "Philippines: NPC releases new guidelines on artificial intelligence and child-oriented transparency" | Snippet-only (title). |
| S152 | Tilleke & Gibbins, "Thailand Advances Draft Act to Promote Online Gaming Industry", 23 Jan 2025 | Full. Describes a draft, not law. |
| S153 | Law.asia, "Thailand's regulatory landscape for esports and gaming" | Snippet-only. |
| S154 | Formichella & Sritawat via Legal500, "The draft Film and Game Act Thailand reportedly will go through substantive revisions", undated | Snippet-only. |
| S155 | Tilleke & Gibbins, "Thailand Confirms In-Game Loot Boxes Do Not Constitute Gambling", 6 Mar 2026 | Full. Law-firm report of an administrative committee opinion. |
| S156 | Tilleke & Gibbins, "Questionable Monetization: Video Game Loot Boxes and Gambling Law in Thailand", Feb 2018 | Snippet-only. Regulatory history (pre-2022, labelled). |
| S157 | Chambers and Partners, "Data Protection & Privacy 2026 – Thailand: Law and Practice", 2026 | Snippet-only. |
| S158 | PwC Legal, "Thailand global data protection law overview", undated | Snippet-only. |
| S159 | EY Global Tax News, "Thailand's application of VAT on digital services (e-services) provided by foreign operators will apply as of 1 September 2021" (6 Aug 2021), plus EY 7 Sep 2021 | Snippet-only. |
| S160 | International Tax Review (HLB Thailand), "Thailand: Foreign e-service businesses liable for VAT", 2021 | Snippet-only. |
| S161 | Tilleke & Gibbins, "Thailand to Impose VAT on Offshore e-Services", 12 Jun 2020 | Full. Describes the 2020 draft (regulatory history). |
| S162 | Mayer Brown, "Short Deadlines, Significant Penalties: Malaysia's Online Safety Act in Focus", 3 Jul 2026 | Full. Law-firm summary. |
| S163 | The Star, "Online Safety Act comes into force to protect users", 2 Jan 2026 | Snippet-only. |
| S164 | Malay Mail, "Enforcement of Online Safety Act takes effect… says MCMC", 1 Jan 2026 | Snippet-only. |
| S165 | AP via NY1, "Malaysia enforces ban on social media accounts for children younger than 16", 1 Jun 2026 | Snippet-only. |
| S166 | The Jakarta Post, "Malaysia requires social media age checks barring under-16 accounts", 1 Jun 2026 | Snippet-only. |
| S167 | Chambers and Partners, gaming guide PDF (Malaysia chapter) and "Data Protection & Privacy 2026 – Malaysia" | Snippet-only. |
| S168 | BusinessToday Malaysia, "CMCF Seeks Public Feedback On New Gaming Safeguards For Children, Loot Boxes And In-Game Spending", 9 Sep 2026 | Snippet-only (fetch returned HTTP 403). |
| S169 | New Straits Times, "CMCF opens public consultation on proposed gaming sub-code", Sep 2026 | Snippet-only. |
| S170 | The Star, "Move to safeguard young gamers", 4 Oct 2026 | Snippet-only. |
| S171 | The Sun, "Move to shield children from harmful video game content", 2026 | Snippet-only. |
| S172 | SiGMA, "Malaysia gaming sub-code public consultation 2026" | Snippet-only. |
| S173 | Data Protection Report (Norton Rose Fulbright, citing Skrine), "New horizons in data protection: Malaysia's Personal Data Protection (Amendment) Act 2024", Jan 2025 | Snippet-only. |
| S174 | Tay & Partners via Legal500, "Countdown to compliance: Personal Data Protection (Amendment) Act 2024 in force starting 1 January 2025" | Snippet-only. |
| S175 | Baker McKenzie InsightPlus, "Malaysia: Personal Data Protection (Amendment) Act 2024 to come into force" | Snippet-only. |
| S176 | PwC Malaysia, "2026/2027 Malaysian Tax Booklet – Service Tax" | Snippet-only (fetch returned HTTP 403). |
| S177 | EY, "What foreign digital service providers need to comply with in Malaysia", 23 Jul 2021 | Snippet-only. |
| S178 | KPMG, "Malaysia: Final guide on transitional rules for service tax rate change on foreign digital services", Feb 2024 | Snippet-only. |
| S179 | BDO Indirect Tax News, "Malaysia: service tax rate increased and scope of tax expanded", 2024 | Snippet-only. |
| S180 | Google, "Payments – Play Console Help" (Developer Program Policy) | Full. Primary store policy. |
| S181 | Google, "Google Play Families Policies – Play Console Help" | Full. Primary store policy. |
| S182 | Google, "Provide information for Google Play's Data safety section – Play Console Help" | Full. Primary store policy. |
| S183 | Android Developers, "Meet Google Play's target API level requirement" | Full. Primary store policy. |
| S184 | Apple, "App Review Guidelines" (1.3, 3.1.1, 5.1.4) | Full (first 100k characters; relevant sections read). Primary store policy; last-updated date not captured. |
| S185 | Government of Indonesia, PP No. 17 Tahun 2025 tentang Tata Kelola Penyelenggaraan Sistem Elektronik dalam Pelindungan Anak (PP Tunas), 27 Mar 2025 (LN 2025/36), bilingual copy hosted by 5Rights Foundation | PDF. The Indonesian original column was read; the English column is marked a draft translation under review. Primary legal text. |
| S186 | BPK JDIH, "PP No. 17 Tahun 2025" | Snippet-only (listing). Official legal database. |
| S187 | Komdigi JDIH, "Peraturan Pemerintah Nomor 17 Tahun 2025" | Snippet-only (listing). Official legal database. |
| S188 | Baker McKenzie Connect On Tech, "Indonesia: Regulation on online child safety issued…", 2025 | Snippet-only. Law-firm summary. |
| S189 | Chambers article, "Enhancing child online safety: Indonesia's new regulation clarifies electronic service providers' obligations" | Snippet-only. |
| S190 | BPK JDIH, "Permenkomdigi No. 9 Tahun 2026" | Full (metadata and abstract only; body text not read). Official legal database. |
| S191 | Bisnis.com, "Permenkomdigi 9/2026 Rilis, Ini Sanksi bagi Platform yang Melanggar PP Tunas", 9 Mar 2026 | Snippet-only. Machine-translated. |
| S192 | Bisnis.com, "Tenggat PP Tunas 6 Juni, Komdigi imbau platform digital patuhi aturan", 14 May 2026 | Snippet-only. Machine-translated. |
| S193 | Komdigi JDIH, product list 2026 | Snippet-only. Official legal database. |
| S194 | InfoPublik (Komdigi press release), "Pemerintah Terbitkan Permen Komdigi No 9/2026 untuk Perkuat Pelindungan Anak di Ruang Digital", Mar 2026 | Snippet-only. Machine-translated. Government press release. |
| S195 | Bisnis.com, "5 Poin Penting Jawaban Komdigi soal Sengkarut IGRS di Platform Steam", 6 Apr 2026 | Snippet-only. Machine-translated. = prior S172. |
| S196 | Bernama, IGRS / storefront integration report, 2026 | Snippet-only. |
| S197 | RRI, "Indonesian Government: Game Ratings on Steam are Not Official Ratings", Apr 2026 | Snippet-only. |
| S198 | InfoPublik (Komdigi press release), "Kemkomdigi dalami ketidaksesuaian rating game di Steam", Apr 2026 | Snippet-only. Machine-translated. |
| S199 | Niko Partners, "Indonesia Game Rating System Heavily Criticized on its Rollout", 2026 | Snippet-only. = prior S176. |
| S200 | Industry.co.id, "Arti rating usia game 3 sampai 18 di Play Store dan cara membatasi" | Snippet-only. Machine-translated. |
| S201 | Komdigi JDIH, "Peraturan Menteri Komunikasi dan Informatika Nomor 2 Tahun 2024 tentang Klasifikasi Gim", 16 Jan 2024 (PDF also at peraturan.go.id) | Snippet-only in this study, machine-translated. Same legal text as prior S168, which the prior study read in full. |
| S202 | Hukumonline, "Aturan Kriteria Klasifikasi Game Berdasarkan Kelompok Usia", 2026 | Snippet-only. Machine-translated. |
| S203 | Sensor Tower, *State of Mobile 2026* report (country tables) | gated — not accessed (form-gated download; not attempted). Seen only through press quotes (S1). |
| S204 | gameindustrylibrary.com copy of Sensor Tower "Southeast Asia Mobile Game Market Insights 2025" | blocked — not accessed (HTTP 403). Same report read via S10. |
| S205 | Sensor Tower app intelligence, Google Play top-chart rankings (Indonesia, puzzle) | gated — not accessed (login). |
| S206 | AppMagic, "Casual Report 2025" (full report) | gated — not accessed (not attempted; only the S22 summary was read). |
| S207 | Pocket Gamer.biz, "The most downloaded mobile games of 2025" | blocked — not accessed (ISP filter intercepted TLS; network block, not a paywall). A 356.2m Block Blast! global figure was seen as a snippet only. |
| S208 | Gamigion, Block Blast deconstruction | gated — not accessed (paywall). |
| S209 | Deconstructor of Fun, "Hybridcasual Playbook" download | gated — not accessed (email form linked from S35). |
| S210 | Pocket Gamer.biz, "How SayGames uses game analytics to balance difficulty in hybrid puzzle games" | blocked — not accessed (ISP filter). Retry from another network. |
| S211 | Pocket Gamer.biz, "What five in-game ad experiments taught us about player behaviour and revenue" | blocked — not accessed (ISP filter). |
| S212 | Pocket Gamer.biz, "The key to success: how top 100 downloaded games implement interstitial ads and related in-app purchases" | blocked — not accessed (ISP filter). |
| S213 | GameAnalytics, "2025 Mobile Gaming Benchmarks" (vendor download page) | gated — not accessed (email form). The free mirror S63 was read instead. |
| S214 | Statista, "eCPM of rewarded ads in selected countries" | gated — not accessed (subscription). |
| S215 | Statista, "Markets with top eCPM, Android interstitial ads" | gated — not accessed (subscription). |
| S216 | AnyMind Group, "eCPM banner native ads 2025" report | gated — not accessed (download form). |
| S217 | Appodeal Benchmarks interactive tool / Appodeal Academy country eCPM data | gated — not accessed (sign-up suspected, snippet-only; the blog URL returned 404). |
| S218 | GameAnalytics GameIntel (region x genre benchmarks) | gated — not accessed (requires paid GameAnalytics Pro). |
| S219 | GameAnalytics, "2026 Mobile & PC Benchmarks" (calendar-2025 data), investgame.net mirror | Not accessed (not attempted; outside the gap-fill assignment). Free mirror; could refresh Q5. Not cited. |
| S220 | Niko Partners, SEA country market models | gated — not accessed (paid). |
| S221 | National Privacy Commission, "FAQs – Advisory on Guidelines on Child-Oriented Transparency" | blocked — not accessed (HTTP 403 to the fetcher; not a paywall). |
| S222 | Bisnis.com, "Komdigi Tegaskan PP Tunas Berlaku Lintas Platform, Bukan Hanya Media Sosial", 16 Apr 2026 | blocked — not accessed (HTTP 403). |
| S223 | HSF Kramer, "New regulation strengthens online safety for children", Jun 2025 | blocked — not accessed (HTTP 403). |
| S224 | Komdigi JDIH, draft RPM "Versi Bersih – NU dan NAK RPM Pelaksanaan PP Tunas" | blocked — not accessed (PDF text could not be read). |
| S225 | "Blockfest" game design document (personal/student PDF) | Snippet-only. Weak: not a traceable primary; excluded. |
| S226 | writingmate.github.io, hybrid-casual retention benchmark page | Snippet-only. Weak: unsourced aggregator; excluded. |
| S227 | Gamigion Substack, hybrid puzzle D30 opinion piece | Snippet-only. Weak: opinion with no data; lead only. |
| S228 | digitalpolicyalert / Newswav, reports of a 23 Sep 2026 NPC children's-data advisory | Snippet-only. Weak: not confirmed on privacy.gov.ph. |
| S229 | respicio.ph and lawyer-philippines.com, blog-style posts on NPC duties for under-13s | Snippet-only. Weak: unverified. |

## Gaps & caveats

- **Free sources only.** Sensor Tower *State of Mobile 2026*, the AppMagic Casual Report, GameAnalytics GameIntel, Niko Partners models, Statista eCPM pages, AnyMind and Appodeal country data were gated and were not accessed. Market evidence is ranks and press-quoted figures, mostly modelled estimates capped at Medium.
- **Single-dataset register.** Each dataset counts as one source across questions. **Q6** (per-country downloads, IAP and block-subgenre ranks) rests on one Sensor Tower SEA dataset family (S8 to S12); **Q8** on TopOn H1 2025 for formats (S97) and AnyMind for countries (prior S106, S99); **Q9 account ownership** on one Findex wave (S115); **Q5 Indonesia puzzle retention** on one AppsFlyer dataset (S49) and **puzzle medians** on one GameAnalytics dataset (S63, S61); **Q7** speed, OS share and $/GB each on one dataset (Ookla, StatCounter, Cable.co.uk); Q1's global rankings, Q3's fail-offer economics and *Block Blast!*'s ad-only status on AppMagic (S2 and S25 are two outlets for one dataset); most of Q2's loop description, Q4's jam practice and Q3's reading of Block as a mixed IAP/IAA subgenre on one analyst voice (S34 and S35 from Deconstructor of Fun and S25 from AppMagic share the author A. Demirel); Q2's progress association and Q4's difficulty RCT on one game (S38).
- **Vendor bias.** Ad-network, mediation and SDK vendors (TopOn, AnyMind, Appodeal, AppsFlyer, GameAnalytics, Firebase, Unity, Google AdMob case studies) supply most of the monetization and retention evidence. Their benchmarks come from their own client bases and are not market-representative; their claims about ad tolerance are flagged vendor-sourced.
- **Global-proxy design evidence.** No source gives SEA-specific design evidence for any of Q2 to Q4. Every loop, meta, onboarding and difficulty claim is a global proxy, and most describe level-based sliding/jam or match-type games.
- **No causal evidence for endless-grid.** No public source links any endless-grid mechanic to retention or engagement. The two causal studies (S42, S38) are level-based match-type games; their transfer to block puzzles is labelled inference throughout, and to endless-grid it is untested.
- **Fail-offer evidence is single-publisher for block titles.** Every block-format fail-offer figure is a Rollic title (Color Block Jam, Gecko Out, Knit Out, Drop Away); the multi-publisher pattern (Loom, iKame) is from non-block puzzles. F5's mechanism is genre-level for hybrid-casual puzzle and single-publisher for block.
- **Snippet-only regulation.** Much of the MY, TH and PH regulatory evidence was read only as search snippets or law-firm summaries (MY Sub-Code, MY PDPA and tax, TH PDPA and VAT, PH VAT and NPC advisory). VN rules were read through law-firm and press sources, not the decree text; age classes and Art. 57 are machine-translated. The PP Tunas text was read in the Indonesian original; Permen Komdigi 9/2026's body was not. Absences in PH, TH and MY are "absence not confirmed". Nothing here is legal advice.
- **The deep-research report is a scratchpad framing aid only.** It was not committed and is not a source; every claim above traces to `evidence.md`. Where the report draws conclusions that `evidence.md` quarantines (for example the volume vs IAP market split, "winner-take-most" competition, and its launch ordering), this synthesis does not repeat them.
- **Store platform.** Google Play is primary and iOS secondary (user decision). Payment rails (Q9) and store policy (Q10) were researched for Google Play first; App Store rules appear only for odds disclosure and the Kids Category. StatCounter traffic shares (VN, TH, MY give iOS a third or more of mobile web traffic) may over-weight iOS relative to devices.
- **Taxonomies differ.** Sensor Tower, AppMagic and Naavik/Sensor Tower define "block" differently; figures from different taxonomies are never summed or compared. *Block Blast!* is labelled mixed/unspecified throughout.
- **Dates.** The market data is Q1 2025 and earlier; no 2026 country data was found for PH, VN, TH or MY. Regulatory statuses were checked on 2026-12-15 and several are drafts (VN Decree 147 amendment, MY Gaming Sub-Code, TH Gaming Industry Promotion Act).
- **Unanswered:** Q12, by design.
- **F6 retired by fold, not by retraction.** Peer review (2026-12-16) folded F6 into F5 and F7 and kept its ID as a stub in `## Design implications`. The coverage contract defines `Unsupported` as its only retirement marker and has no value for a grounded finding that lost its standalone lever, so the stub is this study's convention, following the predecessor study's F6. A contract amendment adding a fold marker is recommended; until then, a Mode S check reads the F6 stub as a defined `F#`, not as silence.
- **External references.** `references.md` (R1 to R3) holds sources found at peer review. They validate labelled rationales only, are not `evidence.md` claims, and never raise a confidence label. Sources the panel saw only as search summaries or listings were not admitted.
- **Pre-2022 empirical exceptions.** S42 (2017 field experiment), S47 (2017 dissertation) and prior S160/S161 (2017 Google Play data) are admitted under PLAN's foundational exception although S42 and S160/S161 are empirical results, not constructs. Each is labelled where it is used.

## Principal Researcher QA (2026-12-16)

**Readiness: Ready with flags.** The verdict of Go stands, and No-Go (Low Research Leverage) was considered and rejected. All eight F# name a Structural Lever from the PLAN's mapping. None is a surface UI, button or copy finding. No F# is a country ranking alone, and regulation appears only as constraints. F6 is the one implication whose standalone lever is in question (flag 12). The evidence handling is careful: confidence labels never exceed `evidence.md`, the single-dataset register is reproduced, and the format boundary is stated in F1 and F3 to F5. The flags below are narrowing and labelling problems, not fabrication. Resolve flags 7, 9, 10 and 15 before `/review-research`; the rest can go to the panel.

**Checks run.**
- Coverage (B0): set check passes. Q1 to Q12 each have exactly one row, every Partial row names an F# and what is missing, Q12 is Unanswered with a reason and a destination, and no Status is more generous than the plan's `Answerable?`.
- Traceability: 45 citations spot-checked against `evidence.md` `## Verified claims`, weighted to the TL;DR numbers and F1 to F8. 39 trace cleanly. The six defects are flags 1, 3, 6 and 11 and the S31 note in flag 2. No gated or blocked source (S29, S100, S203 to S224) is cited as support. `## Refuted / weak claims` matches `evidence.md` item for item (66 of 66).
- Prior-study reuse: 13 `[prior: S#]` IDs checked against the predecessor's post-peer-review `evidence.md` (S1, S2, S25, S30, S31, S92, S94, S95, S106, S122, S146, S147/S148, S160/S161, S168, S177, S210). All match in figures and confidence. The S92 row is the corrected post-review state. The prior "enforceable 28 Mar 2026" PP Tunas date is kept as a conflict against the primary text, which is correct.
- Labels: scope, format, vendor-sourced, modelled estimate, single-title, single-publisher, snippet-only, machine-translated, absence not confirmed and "confirm with local counsel before launch" are carried through. One label is dropped (flag 11).
- Required sections: TL;DR, coverage table, Themes 1 to 8, per-country table (Q6 to Q10, Indonesia cells marked prior), Design implications, Refuted / weak claims, Evidence gaps for primary research, Sources table and Gaps & caveats are all present.
- External validation (persona step B4): not run in this pass. This is a litreview whose findings are themselves drawn from cited literature, and the dispatch scoped the pass to the checks above. No `references.md` was created.

**Flagged for resolution (15, see inline callouts).**
1. TL;DR, decision 2: "the top earner" overstates S50 ("a top IAP earner"); the $9.17 EU and NA figure is all-games, compared against SEA casual $1.64.
2. Coverage table: fidelity notes only. The Q6 row says "PH only" for soft-launch practice (S31 names PH or ID); the Q10 row omits F3 and F8 and three missing items; the Q9 row drops "wallet adoption levels".
3. Theme 1 opening: "four of the five markets" over-counts (S10 ranks block in TH, ID, PH only); "almost all of the measured traction" is unquantified and close to the quarantined "winner-take-most" inference.
4. Theme 3, Designer's read: "widely repeated" has no support; the reading rests on one analyst outlet (S34).
5. Theme 6 heading: "retains above the median" holds for D7 and D28, not D1.
6. F1, Evidence: the ID #1 rank is cited to [S10], which has ID #2 for Q1 2025; the full-year #1 is [S1].
7. F1, Recommendation (and Theme 2's Designer's read): credits SEA download traction to "the endless core" of a mixed/unspecified title, which is a format over-generalization. It restates the quarantined Q1 inference inside an implication. "Tested IAP catalogue" overstates modelled data.
8. F2: no Format boundary line (endless-grid progress resets, so the finding is conditional on F1). The meta-engaged vs non-engaged validation is self-selected and confounded.
9. F3, Constraint: PP Tunas Art. 19 (no profiling of children) is missing, although per-player easing requires player modelling.
10. F4, Recommendation: "no account gate before first placement" conflicts with VN registration and phone authentication (F7) and with the Families neutral age screen. F4 has no Q10 constraint line.
11. F6, Evidence: the "players who rely on cash or FPX" sentence drops its `evidence.md` label "inference from documented restrictions".
12. F6, Structural Lever: the predecessor's peer review folded the equivalent finding into monetization. F6 itself says per-market variance "lives in the store". Decide at `/review-research` whether it stands or folds into F5 (retire the ID, do not renumber).
13. F8, Validation (and the RAM/install-size row of the gaps table): store listing experiments cannot vary APK size, so "install conversion by APK size variant" is untestable as written.
14. After the Cross-implication rules: no F# validation states a decision threshold, a minimum detectable effect or a guardrail metric.
15. Evidence gaps table, last row: PH and ID are built into the validation paths of F1 to F5 and F8 as the soft-launch markets, and called "user's choice", but no file records that choice. This re-imports the quarantined Q6 inference and the launch ordering that `## Gaps & caveats` disclaims.

**Prose pass.** 2 AI-slop rewrites (Theme 4's "the analogue is obvious"; Theme 8's "not a launch checklist bolted on at the end" scaffolding), 1 em-dash removed (the document title). Em-dashes left in place on purpose: the `## Research questions — coverage` heading (the coverage contract's canonical name), the `## Theme N — ` and `F# — ` prefixes, source titles, and the `gated — not accessed` and `blocked — not accessed` labels. No finding, number, confidence or citation was changed. "Widely repeated" (flag 4) was flagged rather than deleted, because removing it changes a claim.

### Author resolution (2026-12-16)

1. TL;DR decision 2: "the top earner" narrowed to "a top IAP earner", with the coin-pack first-purchase share added; the EU and NA $9.17 figure is now stated as all-games and not like-for-like with SEA casual, with SEA all-games $1.80 given alongside.
2. Coverage table: Q6 soft-launch note now reads PH [S30] and PH or ID [S31]; Q10 F# list adds F3, F4 and F8, and its missing list adds KM 142/2025, Malaysian gambling statutes on loot boxes and IAP consumer-protection rules; Q9 missing list adds wallet adoption levels. No Status changed.
3. Theme 1: heading and opening narrowed to three markets (TH, ID, PH) where "Puzzle | Block" ranks in the download top 10, with *Block Blast!* #1 in each [S10]; VN and MY gaps stated; "almost all of the measured traction" removed.
4. Theme 3: "widely repeated" removed; the reading is attributed to one analyst outlet [S34].
5. Theme 6: heading limited to D7 and D28; the first bullet now states D1 sits behind Arcade and Casual and gives the all-genre D7 median.
6. F1 Evidence: ranks now carry periods and sources: #1 in TH and PH and #2 in ID in Q1 2025 [S10], #1 in ID for full-year 2025 [S1].
7. F1 Recommendation and Theme 2 read: SEA traction no longer attributed to the endless core; both now say the leader pairs an endless core with a level mode and no source separates which mode drives downloads. "Tested IAP catalogue" changed to a documented catalogue described through modelled revenue shares, not tested.
8. F2: Format boundary line added (endless runs reset at game over, the meta evidence is level-based, the finding is conditional on F1). Validation now uses a randomized meta-on vs meta-off holdout as the decision test; the engaged vs non-engaged split is descriptive only.
9. F3: Constraint adds PP Tunas Art. 19 (no profiling of children) against per-player easing, conditional on the audience and age rating; non-personal difficulty (seed, or weighting by board state only) labelled design inference, with "confirm with local counsel before launch". The easing recommendation now points to that constraint.
10. F4: "no gate before first placement" now carries per-market exceptions; a Constraint (Q10) line adds VN phone authentication [S122][S127] and the Google Play Families neutral age screen for mixed audiences [S181], conditional on market and audience, with counsel confirmation.
11. F6: the "players who rely on cash or FPX" sentence carries its label again: "inference from documented restrictions".
12. Open: deferred to /review-research. The inline flag is kept as an open note under F6.
13. F8 Validation and the RAM/install-size gaps row: the store-listing-experiment test is replaced by a proposed method (an A/B of two builds of different install size in a soft-launch market, or a pre-registration / Play pre-launch funnel comparison); install size is otherwise held as a budget checked by the pre-launch report.
14. A "Validation thresholds" note after the Cross-implication rules says the primary metric, MDE and guardrails (D1 floor, D7 decision metric, ad revenue per DAU, crash and ANR rates) must be set before the soft launch. No numeric thresholds were added.
15. PH and ID in the F1 to F5 and F8 validations and the gaps table are now marked "proposed, pending the user's launch-market decision (design inference, not an evidence-ranked choice)", with a note below the gaps table on why.

## Peer Review

### Debate of 2026-12-16 (litreview; moderated by the Principal Researcher, Mode C)

- **Panel:** Skeptic / Methodologist, Domain Expert / Contextualist, Evidence Auditor / Steelman, run chained so each later seat read the earlier ones.
- **Judged against:** the README `## Goal`. The user will make four build decisions for an original block-puzzle game in five SEA markets (loop and meta, monetization placement, onboarding and difficulty, country and launch), Google Play first. The bar is whether a designer could act on each F# without being misled about what the evidence shows for this format in these markets.
- **Calibration rule (litreview):** a confidence label may only move to match `evidence.md` and PLAN's rules. An implication carries the confidence of its weakest essential link (PLAN, Inference labelling), not the confidence of its evidence in another format. External sources (`references.md`, R1 to R3) validate a labelled rationale; none raises a label or stands in for an `evidence.md` claim.
- **Readiness:** Go stands. 0 Robust, 8 Strengthen (F6 among them, folded into F5 and F7 and kept as a retired stub), 0 Unsupported. Every F# maps to a Structural Lever, and none is a surface UI, colour, button or copy tweak. Apply on approval; actions 5, 6 and 28 (the S38 corrections) must land before any PRD cites F2, F3 or F4.

### Skeptic / Methodologist

- Evidence handling is disciplined: no quarantined claim leaks into an F#, and claim-level labels match `evidence.md`. The problems sit in the step from evidence to implication.
- **Transfer.** Every causal and monetization result is from level-based match-type or sliding/jam games, yet F3 and F5 headline actions for a game whose format is undecided. Their "Medium" and "Low to Medium" labels describe the evidence in its own format; under PLAN's weakest-link rule both implications are Low.
- **Hidden dependence.** S34 and S35 (Deconstructor of Fun) and S25 (AppMagic) share an analyst author, A. Demirel, so the loop, meta and jam-onboarding description is one voice. The single-dataset register missed it.
- **Contradictions left open.** F3 lowers failure while F5 monetises failure; F2 bans timed waits while S50 shows timers and lives driving fail-offer purchases.
- **Per finding.** F1: the 3-piece tray is a genre convention, and Hick's law [S47] does not justify the number 3; the endless-to-level narrative is survivorship. F2: the gate-churn link [S38] is observational and confounded with level difficulty. F4: Theme 1 states the "players already know the rules" premise as fact, and it fails for VN and MY. F5: the placement rules rest on Low snippet vendor claims, and PH and ID payment access will confound a paid-continue test. F7: the VN High labels rest on one full read plus snippets; "PH: fewest modules" reads as "lightest market". F8: the 2017 size figure is out of window, and "dearest data" overstates a cost that is low in absolute terms.
- **F6 is fatal as a standalone F#** on its own text ("lives in the store, not in the game's flow"). Fold it: SKU rule to F5, rail inventory to F7.
- **Coverage.** Q2 and Q4 are not split by format as PLAN requires; Q1, Q4, Q7 and Q8 grade the best sub-part, not the question asked.

### Domain Expert / Contextualist

- **S38 is now peer-reviewed** (IJRM 42(4), 2025; R1, Crossref record). Its figures in the synthesis are the Dec 2023 working-paper figures.
- **S38 is misread on who benefited.** `Early_Progress` is a player trait (days taken to reach level 20, read by the authors as progression-seeking), and the whole sample was lapsing players past level 20. F3's "concentrate easing on early-progress players" and F4's onboarding citation of S38 do not follow. This is the most consequential correction in the review.
- **The F3/F5 tension is real and sharper than stated.** In S38's game, per-round spending on difficulty-relief extras fell under easing, and spending at the 5-day progression gate rose. A build that drops gates (F2), eases failure (F3) and sells at the failure node (F5) removes the sink through which S38's revenue gain arrived. Proposed Cross-implication rules 6 and 7.
- **R2** (Pape et al. 2025, IJIO) finds the revenue gain comes from personalising difficulty, which is the form PP Tunas Art. 19 may restrict for child audiences.
- **F1:** tray size sets planning depth and the game-over rule; S42's DDA needs a level x trial progression model an endless run lacks. **F5:** near-miss research (R3) puts peak frustration and urge to continue at the failure node, which supports the node and raises the ethics question; proposed a continue cap and no countdown as structural guardrails.
- **Missing topics:** generator fairness and solvability, the no-valid-move game-over rule, scoring and combos, near-miss design, session-end design (forced by VN's cap), and loss framing at the fail offer.
- Agreed F6 should fold, and the Go verdict stands.

### Evidence Auditor / Steelman

- 35 citations spot-checked; 31 trace cleanly. The four defects are reading or calibration errors, not fabrication: S38's "per-round purchases fell" (inherited from `evidence.md` line 71), the Early_Progress misreading, Q8 naming F7 although F7 held no eCPM figure, and the TL;DR's 2.7 points reading like install-cohort D1.
- **Verified at source** all three Domain Expert corrections, with precision fixes: Table 8 reports per-round spending propensities, not amounts; the paper names two routes for the revenue gain (more play, and gate purchases), not one; S38's 7- and 14-day retention are rolling windows from the intervention day; R2 is about personalising, not easing, so it cannot support "easing raises revenue".
- **Rulings on the earlier seats:** naming S68 inside F5 would re-import a quarantined claim (rejected; the benchmark row checks it instead). R3 may enter F5 as labelled external validation only; R4 and R5 were seen only as summaries or listings and cannot support a sentence. The VN High labels meet PLAN's two-source rule only because one of the two is a full read; keep them and annotate.
- **Steelmen:** F2's defensible core is the conditional progress unit and the currency rule, with gates as a trade-off; F3's strongest form is "targeted easing raised engagement in two peer-reviewed level-based field studies; the targeting variable decides the PP Tunas exposure"; F5's failure node is the one monetization pattern in the corpus with multi-publisher evidence.
- **Coverage:** keep one row per Q# and put the format split inside the Status cell; sub-rows would mint IDs PLAN never assigned.
- **F6:** fold, and retire the ID in place as a stub, because `Unsupported` would misstate the best-sourced content in the study. Flagged that the coverage contract has no fold value.
- Labelling fix: the S45 row carries the blocked label although the cited catalogue record was read.

### Moderator rulings on the contested points

1. **F6 representation (QA flag 12).** All three seats agree F6 fails as a standalone lever and its content survives. The question is the form. **Ruling: a retired stub, kept as numbered item 6 in `## Design implications`, not the inline-bold `**F6 — <name> — Unsupported:**` form in `## Gaps & caveats`.** Reasons: (a) `Unsupported` means "not grounded enough to stand, or a surface-level tweak"; F6 is neither, since its rails rest on five official pages read in full, and writing `Unsupported` would state a weakness the evidence does not have, which is a fabrication of its own kind. (b) A numbered list item in `## Design implications` is the litreview `F#` form the coverage contract defines, so any set comparison over F# IDs still finds F6, F7 stays item 7, and nothing is renumbered. (c) It follows the predecessor study's F6 stub. (d) The stub records where each part went, so a citing PRD can give F6 the disposition `Retired upstream` and name the stub. The ID F6 is retired permanently and never reused. The contract gap (no fold value) is recorded in `## Gaps & caveats` (action 79) with a recommended contract amendment; this review does not edit the contract.
2. **S38 status.** The Crossref record confirms publication in IJRM 42(4), 2025 (R1), so "working paper, not confirmed peer-reviewed" is out of date. Nobody read the published text, and every figure the study cites comes from the Dec 2023 working paper. **Ruling:** label S38 "peer-reviewed (IJRM 2025), figures from the Dec 2023 working-paper text, not re-checked against the published version" everywhere it appears (actions 1, 2, 5, 6, 7, 9, 25, 28 and the F2/F3 Evidence lines). The confidence label stays **Med**: the single-title and single-dataset caps bind, not the venue. Re-checking the figures against the published version is a follow-up, not a blocker.
3. **The Early_Progress misreading.** Verified by the Auditor in the extract: a trait measured once at level 20, inside a sample of lapsing players past level 20. **Ruling:** the phrase "early-progress players" is removed everywhere; S38 is described as "players the authors class as progression-seeking" within "lapsing players past level 20". F3's targeting becomes "players at churn risk (lapsing or repeatedly failing)", the population both causal studies treated. F4's S38 support line is deleted, which leaves F4 honestly Low. The 7- and 14-day figures are labelled rolling-window, so no one compares them with install-cohort D7.
4. **The F3/F5/F2 tension and rules 6 and 7.** The tension is real on the Auditor's precise reading: per round, the difficulty-relief purchase that most resembles a fail offer fell, and the only purchase that rose sits behind a gate F2 had recommended removing. **Rule 6 adopted** as worded by the Skeptic and Domain Expert: easing and failure-node revenue trade against each other, and the generator A/B reads fail-offer uptake, rewarded-continue uptake and ARPDAU alongside D7. **Rule 7 adopted in the Auditor's narrower form:** it states that a no-gate, eased build makes its IAP depend on the failure node and that easing's revenue effect under that model is untested; it does not claim that S38 shows a non-failure sink "must exist". Whether to add one is a product decision for the user (design inference). F2's gate rule becomes a trade-off, and its early-game framing is dropped because S38's gates start at level 40.
5. **Confidence recalibration for F3 and F5.** Both seats that ruled on it (Skeptic, Auditor) say the stated label describes the evidence in its own format. PLAN: an implication "never carries a confidence above its weakest supporting claim". **F3: Medium/Low becomes Low** for this build (weakest essential link: transfer to a placement grid); "Medium in its own format" stays in the Evidence line. **F5: Low to Medium becomes Low** (the headline's placement rules rest on Low vendor guidance, and the endless-grid transfer is inference); "fail-offer mechanism Medium in sliding/jam" stays in the Evidence line. No other label moves. The VN High labels in F7 stay High with an annotation, because the synthesis may not raise a label and has no rule-based reason to drop one.
6. **Coverage table.** **Q2 and Q4:** one row per Q# (the contract forbids minting Q2a/Q2b), Status `Partial`, with two format notes in the Status cell; the endless-grid half carries what Vocabulary 2 requires of `Unanswered` (a reason and a destination in `## Evidence gaps for primary research`). `/close-research` can then write "Q2 partial (endless-grid unanswered)". **Q8 over-claim:** resolved by adding the per-country interstitial peaks to F7's market-economics line (action 67), so F7 actually addresses Q8; the row's confidence becomes "Low for the question as asked". Q1, Q4 and Q7 confidences now grade the question, not its best sub-part; Q3 and Q9 are re-pointed from F6 to F5 and F7; Q10 drops F6. No Status is more generous than PLAN's `Answerable?`, and every Q still names a live F#.
7. **References R1..Rn.** **Admission rule:** a source enters `references.md` only if its full text or its catalogue record was actually opened, and it supports only what that opened text shows. R1 (Crossref record opened) supports the S38 status correction only. R2 (Crossref record and RePEc abstract opened) is external validation for F3's targeted-difficulty caution only, never for "easing raises revenue". R3 (full text read at PMC) is external validation for F5's failure node, labelled other-format and lab. R4 (the categories used came from search summaries) and R5 (listing only) are excluded and recorded as not admitted; R6 is S42, already in the corpus. The F5 paid-continue guardrail survives as design inference on PP Tunas [S185], which is in `evidence.md`, so it needs no R-source.
8. **S45 label and `evidence.md` line 71.** S45's row keeps its snippet-only cap but loses the blocked label, which applied to the Wiley full text, not to the catalogue record the study cites (actions 3 and 4). `evidence.md` line 71 is corrected at source (action 6) and mirrored in Theme 4 (action 28): extras propensity fell, gate propensity rose once halted, net gain attributed to more play and gate purchases, trait not stage, lapsing mid-game sample, rolling-window retention.
9. **S68 and the analyst voice.** S68 is not named inside F5; F5's Validation instead requires first-hand observation of the category leader's game-over placement through the benchmark row, which already names S68 as the claim to verify. The shared Demirel authorship is added to the `evidence.md` register and to `## Gaps & caveats`, and each F# that leans on S34, S35 or S25 says "one analyst voice".

### Impact & Leverage Gate

| F# | Structural Lever | Gate result |
|---|---|---|
| F1 | Core Interaction Paradigm; Flow Topology | Pass. The highest-leverage decision in the study: the format choice decides which half of the evidence applies to every other F#. |
| F2 | Flow Topology | Pass, conditional on F1's format. |
| F3 | Cognitive Load & Mental Models; Core Interaction Paradigm | Pass. The piece generator is the genre's core system. |
| F4 | Time-to-Aha; Cognitive Load & Mental Models; Flow Topology (session end) | Pass, as a flow rule (gate order before the first placement, scripted opening, designed session end), not "skip the tutorial". |
| F5 | Flow Topology; Core Interaction Paradigm | Pass. Where money is asked for in the loop is the monetization architecture. |
| F6 | Flow Topology, claimed | Fails as a standalone lever on its own text (the variance lives in the store). Folded into F5 and F7 as a retired stub; not a surface tweak, so not `Unsupported`. |
| F7 | Flow Topology | Pass. Publisher, age-control, classification, payment and language paths per market. |
| F8 | Time-to-Aha | Pass. Asset staging and per-placement state persistence are architectural. |

No finding is a surface-level UI, colour, button or micro-copy change. **No-Go (Low Research Leverage) was considered and rejected:** F1, F3, F5, F7 and F8 each change a system the build owns, and the panel found no finding whose only content is a surface tweak. The weak point is confidence, not leverage: decisions 1 and 2 rest on Low evidence for this format, which the labels now state.

### Strengthened findings

| Finding | Verdict | Confidence Δ | Action |
|---|---|---|---|
| F1 (Loop topology) | Strengthen | unchanged (Low) | Add a caveat: one analyst voice (S25/S34/S35), survivorship in the endless-to-level narrative, the 3-piece tray as a convention that also sets the game-over rule, S42's progression-model limit, and scoring/combos/game-over carried to the benchmark (actions 30 to 34). |
| F2 (Meta and return structure) | Strengthen | unchanged (Low) | Narrow the claim: progress unit conditional on F1; currency rule leads; timed gates become a retention-versus-revenue trade-off on a mid-game, model-free association, with a gate-on/gate-off arm (actions 35 to 39). |
| F3 (Difficulty as an invisible system) | Strengthen | ↓ (Medium/Low split becomes Low for the implication; Medium kept for the evidence in its own format) | Recalibrate confidence and fix the reading: Early_Progress becomes churn-risk targeting; revenue line rewritten (gain via play and gates, relief spending fell); targeting vs PP Tunas Art. 19; R2 as external validation; rules 6 and 7 (actions 40 to 46, 74). |
| F4 (Play-first onboarding) | Strengthen | unchanged (Low) | Narrow the claim: delete the S38 support; scope the familiarity premise to TH, PH and ID as inference; move the D7 rule to Validation with the paid-media caveat; add a designed session end (actions 24, 47 to 53). |
| F5 (Monetization topology) | Strengthen | ↓ (Low to Medium becomes Low; Medium kept for the fail-offer mechanism in sliding/jam) | Recalibrate confidence: headline as a test; absorb F6's SKU rule; rewarded continue as a full substitute; continue cap and no countdown (design inference on [S185]); R3 as external validation; observe the leader first; randomised arms and a per-market payer read (actions 54 to 59). |
| F6 (Market-switched purchase path) | Strengthen (fold) | n/a (content keeps its Med labels in F5 and F7) | Fold into F5 (SKU rule, purchase validation) and F7 (rails per market); keep the ID as a retired stub; re-point Q3, Q9 and Q10 (actions 16, 22, 23, 60). |
| F7 (Launch as per-market flow modules) | Strengthen | unchanged (Medium inventory; Low sequencing; VN High annotated, not lowered) | Add a caveat: VN High labels annotated; PH "absence not confirmed"; payment line per market and common rail limits folded from F6; interstitial peaks added (fixes Q8); VN cap tied to F4's session end (actions 61 to 71). |
| F8 (Device floor and first-download budget) | Strengthen | unchanged (Medium envelope; Low thresholds) | Add a caveat: re-anchor on the ID slow tail and shipments-not-installed-base; $/GB in absolute context; label the 2017 figure an admitted out-of-window exception (actions 72, 73). |

### Actions to apply

Each action names its target file, quotes the original wording verbatim, and gives the replacement. Every Original block is one or more whole lines that occur exactly once in its file (checked by script against the files as of 2026-12-16), and the actions do not overlap, so they can be applied in order with an exact-match check. "Insert after" actions add new lines directly after the quoted anchor line, which is itself left unchanged.

**Sources, status labels and inherited defects**

1. **Target:** `sources.md`. Row S38 (Domain Expert headline 1, verified by the Evidence Auditor 1a). Status correction only; the confidence label does not move, because the single-title and single-dataset caps bind, not the venue.

Original (`sources.md`):
```text
| S38 | Ascarza, E., Netzer, O., Runge, J., "Personalized Game Design for Improved User Retention and Monetization in Freemium Mobile Games", working paper, Dec 2023 | https://business.columbia.edu/sites/default/files-efs/citation_file_upload/ascarza_netzer_runge_2023-12-04.pdf | found | 2026-12-15 | PDF (full text extracted). Working paper, not confirmed peer-reviewed. One level-based colour-matching game (not block puzzle); single-title; one dataset. |
```
Replace with:
```text
| S38 | Ascarza, E., Netzer, O., Runge, J., "Personalized Game Design for Improved User Retention and Monetization in Freemium Mobile Games", working paper, Dec 2023 | https://business.columbia.edu/sites/default/files-efs/citation_file_upload/ascarza_netzer_runge_2023-12-04.pdf | found | 2026-12-15 | PDF (full text extracted). Peer-reviewed since: published as "Personalized game design for improved user retention and monetization in freemium games", *International Journal of Research in Marketing* 42(4), 975-995, 2025, DOI 10.1016/j.ijresmar.2025.01.006 (Crossref record checked at peer review, 2026-12-16; references.md R1). Every figure cited is from the Dec 2023 working-paper text; the published text was not read and the figures were not re-checked against it. One level-based colour-matching game (not block puzzle); single-title; one dataset. |
```

2. **Target:** `SYNTHESIS.md`. `## Sources table (S1..Sn)`, row S38 (mirror of the previous action).

Original (`SYNTHESIS.md`):
```text
| S38 | Ascarza, E., Netzer, O., Runge, J., "Personalized Game Design for Improved User Retention and Monetization in Freemium Mobile Games", working paper, Dec 2023 | PDF (full text extracted). Working paper, not confirmed peer-reviewed. One level-based colour-matching game (not block puzzle); single-title; one dataset. |
```
Replace with:
```text
| S38 | Ascarza, E., Netzer, O., Runge, J., "Personalized Game Design for Improved User Retention and Monetization in Freemium Mobile Games", working paper, Dec 2023 | PDF (full text extracted). Peer-reviewed since: published as "Personalized game design for improved user retention and monetization in freemium games", *International Journal of Research in Marketing* 42(4), 975-995, 2025, DOI 10.1016/j.ijresmar.2025.01.006 (Crossref record checked at peer review, 2026-12-16; references.md R1). Every figure cited is from the Dec 2023 working-paper text; the published text was not read and the figures were not re-checked against it. One level-based colour-matching game (not block puzzle); single-title; one dataset. |
```

3. **Target:** `sources.md`. Row S45 (Evidence Auditor headline 2). The row carried the blocked label for the Wiley full text although the cited catalogue record was read. Fix the label, not the claim.

Original (`sources.md`):
```text
| S45 | Zohaib, M., "Dynamic Difficulty Adjustment (DDA) in Computer Games: A Review", *Advances in Human-Computer Interaction*, 2018, DOI 10.1155/2018/5681652 (catalogue record) | https://library.kab.ac.ug/Record/doaj-art-eebc686c384946248264b382a606b95d | found | 2026-12-15 | Snippet-only (bibliographic/abstract). Full text at https://onlinelibrary.wiley.com/doi/10.1155/2018/5681652 returned HTTP 403 (blocked — not accessed). Foundational, pre-2022. |
```
Replace with:
```text
| S45 | Zohaib, M., "Dynamic Difficulty Adjustment (DDA) in Computer Games: A Review", *Advances in Human-Computer Interaction*, 2018, DOI 10.1155/2018/5681652 (catalogue record) | https://library.kab.ac.ug/Record/doaj-art-eebc686c384946248264b382a606b95d | found | 2026-12-15 | Catalogue record read (bibliographic data and abstract only), which is what the study cites; capped as snippet-only. Only the Wiley full text (https://onlinelibrary.wiley.com/doi/10.1155/2018/5681652) failed (HTTP 403) and was not read, so this row is not a blocked source. Foundational, pre-2022. |
```

4. **Target:** `SYNTHESIS.md`. `## Sources table (S1..Sn)`, row S45 (mirror of the previous action).

Original (`SYNTHESIS.md`):
```text
| S45 | Zohaib, M., "Dynamic Difficulty Adjustment (DDA) in Computer Games: A Review", *Advances in Human-Computer Interaction*, 2018, DOI 10.1155/2018/5681652 (catalogue record) | Snippet-only (bibliographic/abstract). Full text at https://onlinelibrary.wiley.com/doi/10.1155/2018/5681652 returned HTTP 403 (blocked — not accessed). Foundational, pre-2022. |
```
Replace with:
```text
| S45 | Zohaib, M., "Dynamic Difficulty Adjustment (DDA) in Computer Games: A Review", *Advances in Human-Computer Interaction*, 2018, DOI 10.1155/2018/5681652 (catalogue record) | Catalogue record read (bibliographic data and abstract only), which is what the study cites; capped as snippet-only. Only the Wiley full text (https://onlinelibrary.wiley.com/doi/10.1155/2018/5681652) failed (HTTP 403) and was not read, so this row is not a blocked source. Foundational, pre-2022. |
```

5. **Target:** `evidence.md`. Line 44, the Q2 S38 claim (status correction; Auditor 1d on the model-free, mid-game reading).

Original (`evidence.md`):
```text
- [Q2] In field data from one F2P level-based colour-matching puzzle (330k players), progress today is positively associated with the probability of playing tomorrow, and churners cluster at progress gates (a 5-day wait every 20 levels from level 40). (confidence: Med; labels: global proxy · puzzle-genre · NOT block puzzle (level-based match-type); level-grid analogue by inference only · single-title · working paper, not confirmed peer-reviewed) [S38]
```
Replace with:
```text
- [Q2] In field data from one F2P level-based colour-matching puzzle (330k players), progress today is positively associated with the probability of playing tomorrow, and churners cluster at progress gates (a 5-day wait every 20 levels from level 40). The association is descriptive (model-free) and comes from a mid-game sample. (confidence: Med; labels: global proxy · puzzle-genre · NOT block puzzle (level-based match-type); level-grid analogue by inference only · single-title · peer-reviewed (IJRM 42(4), 2025; Crossref-verified), figures from the Dec 2023 working-paper text) [S38]
```

6. **Target:** `evidence.md`. Line 71, the Q4 S38 RCT claim. Three corrections, all verified at source by the Evidence Auditor (1a to 1d): the status; "per-round purchases fell" was imprecise (extras propensity fell, gate propensity rose, and Table 8 reports propensities, not amounts); "early-progress" is a player trait inside a lapsing mid-game sample, not an early-game stage. The sample definition and the rolling-window retention definition are added.

Original (`evidence.md`):
```text
- [Q4] Field RCT (330k players, level-based F2P colour-matching puzzle; working paper): easier piece allocation (+20% colour co-occurrence, +10% special chips, scaled up for low recent activity; same levels, same order) raised next-day retention +2.7 pp (control 29.5%), 7-day +2.5 pp, 14-day +2.0 pp and rounds +1.25/day (all p<0.001). Long-term IAP **rose**, against the firm's expectation: per-round purchases fell but retention and progress rose. Effects were about 26% stronger for early-progress players and decayed over longer windows (3/28/45-day replications). The paper also reports large swings between consecutive levels (2–3 tries vs 20+) and a positive correlation between level difficulty and churn at that level (r = 0.394, 100 levels). (confidence: Med; labels: global proxy · puzzle-genre · NOT block puzzle (level-based match-type) · single-title · one dataset · working paper, not confirmed peer-reviewed) [S38]
```
Replace with:
```text
- [Q4] Field RCT (330k players, level-based F2P colour-matching puzzle; peer-reviewed, IJRM 42(4), 2025, figures from the Dec 2023 working-paper text). The sample was lapsing mid-game players: past level 20, with fewer than 20 rounds in the preceding week. Easier piece allocation (+20% colour co-occurrence, +10% special chips, scaled up for low recent activity; same levels, same order) raised next-day retention +2.7 pp (control 29.5%), 7-day +2.5 pp, 14-day +2.0 pp and rounds +1.25/day (all p<0.001). These are rolling-window measures from the intervention day, not install-cohort D1/D7. Long-term IAP **rose**, against the firm's expectation. Per round, the propensity to spend on difficulty-relief extras fell (coins p<0.001; money not significant, p=0.13), while the propensity to pay at a progression gate, once halted there, rose (coins p<0.001; money p=0.025). The authors attribute the net gain to more play and to gate purchases; the extract does not split it between the two. Effects were about 26% stronger for players the authors class as progression-seeking (fast progress to level 20, a player trait measured once; one SD above the mean), not for early-game players, and decayed over longer windows (3/28/45-day replications). The paper also reports large swings between consecutive levels (2–3 tries vs 20+) and a positive correlation between level difficulty and churn at that level (r = 0.394, 100 levels). (confidence: Med; labels: global proxy · puzzle-genre · NOT block puzzle (level-based match-type) · single-title · one dataset · peer-reviewed (Crossref-verified); figures not re-checked against the published version) [S38]
```

7. **Target:** `evidence.md`. `## Coverage summary`, Q4 line (status correction).

Original (`evidence.md`):
```text
- **Q4 (onboarding and difficulty):** Partial. Two field experiments (one peer-reviewed) show difficulty easing raises engagement in level-based match-type games; jam onboarding practice is documented. Missing: any block-puzzle FTUE metric (time to first clear, first-session length, D1 link), near-miss design and session pacing evidence.
```
Replace with:
```text
- **Q4 (onboarding and difficulty):** Partial. Two field experiments (both peer-reviewed; S38's figures are from its working paper) show that difficulty easing targeted at players at churn risk raises engagement in level-based match-type games; jam onboarding practice is documented. Missing: any block-puzzle FTUE metric (time to first clear, first-session length, D1 link), near-miss design and session pacing evidence.
```

8. **Target:** `evidence.md`. `## Single-wave / single-dataset register`, AppMagic line (Domain Expert check b).

Original (`evidence.md`):
```text
- **AppMagic** (S2, S16, S21, S22, S24, S25, S50): modelled IAP and download estimates. Q1's global rankings and block growth, Q3's fail-offer economics and IAP/IAA mix. Q3's IAP-catalogue evidence for block titles rests on AppMagic plus one publisher (Rollic).
```
Replace with:
```text
- **AppMagic** (S2, S16, S21, S22, S24, S25, S50): modelled IAP and download estimates. Q1's global rankings and block growth, Q3's fail-offer economics and IAP/IAA mix. Q3's IAP-catalogue evidence for block titles rests on AppMagic plus one publisher (Rollic). *Block Blast!*'s ad-only status rests on AppMagic through two outlets (S2, S25), not on two independent sources.
```

9. **Target:** `evidence.md`. Register, S38 line.

Original (`evidence.md`):
```text
- **Ascarza, Netzer & Runge** (S38): one game, one dataset; Q2's progression-gate association and Q4's difficulty RCT.
```
Replace with:
```text
- **Ascarza, Netzer & Runge** (S38): one game, one dataset; peer-reviewed (IJRM 42(4), 2025), figures from the Dec 2023 working paper. Q2's progression-gate association (descriptive, mid-game) and Q4's difficulty RCT (lapsing players past level 20).
```

10. **Target:** `evidence.md`. Register, Deconstructor of Fun line (Skeptic overall read 2; Domain Expert check b: interpretive claims are one voice, data claims are one AppMagic dataset).

Original (`evidence.md`):
```text
- **Deconstructor of Fun** (S34, S35): one analyst outlet; most of Q2's loop and meta description and Q4's jam onboarding and difficulty practice.
```
Replace with:
```text
- **Deconstructor of Fun and A. Demirel** (S34, S35, and the interpretive claims of S25): one analyst voice. S34 is written by A. Demirel, S35 co-written by him, and S25 (AppMagic) co-authored with him. Most of Q2's loop and meta description, Q4's jam onboarding and difficulty practice, and Q3's reading of Block as a mixed IAP/IAA subgenre rest on this voice; no claim built only on these sources may be called corroborated by two sources.
```

**Header, TL;DR and coverage table**

11. **Target:** `SYNTHESIS.md`. Header, Evidence base line (records the new `references.md`).

Original (`SYNTHESIS.md`):
```text
- **Evidence base:** `evidence.md` `## Verified claims` only (167 verified claims across Q1 to Q11; 66 refuted or weak claims reproduced at the end and never used as findings; 9 declared gaps) and `sources.md` (S1..S229, all `found`, accessed 2026-12-15; gated and blocked rows are never cited as support). Claims reused from the closed Indonesia study are cited `[prior: S#]` and keep that study's post-peer-review labels. Google Play is the primary store, iOS secondary (user decision, 2026-12-15).
```
Replace with:
```text
- **Evidence base:** `evidence.md` `## Verified claims` only (167 verified claims across Q1 to Q11; 66 refuted or weak claims reproduced at the end and never used as findings; 9 declared gaps) and `sources.md` (S1..S229, all `found`, accessed 2026-12-15; gated and blocked rows are never cited as support). Claims reused from the closed Indonesia study are cited `[prior: S#]` and keep that study's post-peer-review labels. Google Play is the primary store, iOS secondary (user decision, 2026-12-15). External sources found at peer review are in `references.md` (R1 to R3); they validate labelled rationales only and never raise a confidence label.
```

12. **Target:** `SYNTHESIS.md`. TL;DR, decision 3 (Auditor headline 1d: the 2.7 points reads like install-cohort D1 without the sample; Domain Expert headline 3 on the revenue route; F3 recalibration).

Original (`SYNTHESIS.md`):
```text
- **Onboarding and difficulty (decision 3).** The strongest causal evidence in the study: invisible easing (choosing the board seed, or weighting piece allocation) raised rounds played by 4.4 to 7.9% in one field experiment [S42] and next-day retention by 2.7 points with long-term IAP *rising* in a 330k-player RCT [S38] (Med; both level-based match-type, not block puzzles). Transfer to a level-grid block puzzle is inference; to endless-grid there is no evidence. F3 and F4 make difficulty an invisible system and the first session play-first.
```
Replace with:
```text
- **Onboarding and difficulty (decision 3).** The strongest causal evidence in the study: invisible easing (choosing the board seed, or weighting piece allocation) raised rounds played by 4.4 to 7.9% in one field experiment [S42] and next-day retention by 2.7 points in a 330k-player RCT on lapsing mid-game players, with long-term IAP *rising* through more play and gate purchases while spending on difficulty-relief items fell [S38] (Med; both level-based match-type, not block puzzles; both peer-reviewed; both targeted easing at players at churn risk). Transfer to a level-grid block puzzle is inference; to endless-grid there is no evidence. F3 makes difficulty an invisible system (Low for this build) and F4 makes the first session play-first; the easing trades against F5's failure-node revenue (Cross-implication rule 6).
```

13. **Target:** `SYNTHESIS.md`. TL;DR, decision 4 (F6 fold; Skeptic F8 reframing of "dearest").

Original (`SYNTHESIS.md`):
```text
- **Country and launch (decision 4).** Each market adds different flow modules to the same build: Vietnam prohibits cross-border provision of online games, so entry needs a local entity or licensed publisher plus an under-18 daily playtime control [S122][S125][S127][S130] (High); Indonesia needs PSE registration and IGRS self-classification before marketing [prior: S168] (High); Thailand and Vietnam need native-script UI per vendor guidance [S73][S74]; payment rails differ in every market, with ShopeePay the only e-wallet common to PH, VN, TH and MY, and Malaysia's Play gift cards and balance expired on 1 Feb 2026 [S102][S103][S104][S105]. F6 and F7 turn the country choice into a per-market path design; F8 sets a small-first-download budget against PH's slowest speeds and dearest data [S90][S94].
```
Replace with:
```text
- **Country and launch (decision 4).** Each market adds different flow modules to the same build: Vietnam prohibits cross-border provision of online games, so entry needs a local entity or licensed publisher plus an under-18 daily playtime control [S122][S125][S127][S130] (High); Indonesia needs PSE registration and IGRS self-classification before marketing [prior: S168] (High); Thailand and Vietnam need native-script UI per vendor guidance [S73][S74]; payment rails differ in every market, with ShopeePay the only e-wallet common to PH, VN, TH and MY, and Malaysia's Play gift cards and balance expired on 1 Feb 2026 [S102][S103][S104][S105]. F7 turns the country choice into a per-market path design (F6 is folded into F5 and F7); F8 sets a small-first-download budget against the slow tail in PH and ID, with PH's data the costliest of the five though cheap in absolute terms [S90][S94][prior: S152].
```

14. **Target:** `SYNTHESIS.md`. Coverage row Q1 (Skeptic coverage 5): the confidence graded the download-leader half only.

Original (`SYNTHESIS.md`):
```text
| Q1 | Which block-puzzle formats lead downloads and revenue in the five markets; leading publishers; competition density | Partial | F1 (format choice and evidence boundary), F7 (per-market download context). Download leaders per country for PH, TH, ID and VN, and the global block IAP leader. Missing: any block-puzzle chart data for MY; top-grossing block positions in any of the five; block share of puzzle downloads; a count of block titles in a full top-100/200; GameRefinery/Liftoff taxonomy. Competition density is described only through single-title dominance, not measured. | Medium (modelled estimates) |
```
Replace with:
```text
| Q1 | Which block-puzzle formats lead downloads and revenue in the five markets; leading publishers; competition density | Partial | F1 (format choice and evidence boundary), F7 (per-market download context and block-subgenre ranks). Download leaders per country for PH, TH, ID and VN, and the global block IAP leader. Missing: any block-puzzle chart data for MY; top-grossing block positions in any of the five; block share of puzzle downloads; a count of block titles in a full top-100/200; GameRefinery/Liftoff taxonomy. Competition density is described only through single-title dominance, not measured. | Medium for download leaders in TH, PH and ID (one Sensor Tower dataset, modelled estimates); none for competition density and MY |
```

15. **Target:** `SYNTHESIS.md`. Coverage row Q2 (PLAN requires Q2 answered separately per format; ruling below keeps one row per Q# and gives the Status cell two format notes).

Original (`SYNTHESIS.md`):
```text
| Q2 | Core-loop mechanics and meta layers associated with retention, separately for endless and level-based formats | Partial | F1, F2. Loop structure and the endless-to-level shift from one analyst outlet; meta layers for level-based jam games; one progress-to-retention association in a level-based match-type game. Missing: any evidence linking an endless-grid mechanic to retention, and first-party observation of block-puzzle loops (deferred to a benchmark). | Medium for description; Low for any effect |
```
Replace with:
```text
| Q2 | Core-loop mechanics and meta layers associated with retention, separately for endless and level-based formats | Partial. **Level-based: Partial.** **Endless-grid: Unanswered**: no source links any endless-grid mechanic to retention (`evidence.md` declared gap Q2/Q4); carried to `## Evidence gaps for primary research` (the first-party benchmark row and the endless-grid mechanics row). | F1, F2. Loop structure and the endless-to-level shift from one analyst voice (S34, S35 and S25 share an author); meta layers for level-based jam games [S35]; one descriptive (model-free) progress-to-retention association in a level-based match-type game, mid-game sample [S38]. Missing: any evidence linking an endless-grid mechanic to retention, and first-party observation of block-puzzle loops (deferred to a benchmark). | Level-based: Medium for description; Low for any effect. Endless-grid: none |
```

16. **Target:** `SYNTHESIS.md`. Coverage row Q3 (F6 fold; confidence split).

Original (`SYNTHESIS.md`):
```text
| Q3 | Ad placement, IAP catalogue, effect of ad load on retention | Partial | F5, F6. Block Blast!'s ad-only model; fail-offer economics and the IAP catalogue for sliding/jam titles (one publisher for block titles). Missing: a block-specific ad placement study, ad vs IAP revenue split, rewarded SKUs in endless-grid, and any non-vendor test of ad load vs retention (one academic study, snippet-only, finds a weak relationship). | Low to Medium |
```
Replace with:
```text
| Q3 | Ad placement, IAP catalogue, effect of ad load on retention | Partial | F5 (placement; fail-offer economics and the IAP catalogue for sliding/jam titles, one publisher for block titles; the consumable and one-off SKU rule folded from F6). *Block Blast!*'s ad-only model (AppMagic through two outlets). Missing: a block-specific ad placement study, ad vs IAP revenue split, rewarded SKUs in endless-grid, and any non-vendor test of ad load vs retention (one academic study, snippet-only, finds a weak relationship). | Medium for the fail-offer mechanism in sliding/jam (AppMagic, one dataset; single publisher for block); Low for placement rules and ad-load effects |
```

17. **Target:** `SYNTHESIS.md`. Coverage row Q4 (format split; Skeptic coverage 2: the confidence graded another format).

Original (`SYNTHESIS.md`):
```text
| Q4 | Onboarding and difficulty practice, separately for endless and level-based formats | Partial | F3, F4. Two field experiments on difficulty easing (level-based match-type); jam onboarding and roller-coaster difficulty practice. Missing: any block-puzzle FTUE metric (time to first line clear, first-session length, D1 association), near-miss and session-pacing evidence, and any endless-grid evidence. | Medium for the mechanism in match-type games; Low for transfer |
```
Replace with:
```text
| Q4 | Onboarding and difficulty practice, separately for endless and level-based formats | Partial. **Level-based: Partial.** **Endless-grid: Unanswered**: no source; carried to `## Evidence gaps for primary research` (the weighted vs uniform generation row and the FTUE row). | F3, F4. Two peer-reviewed field studies of difficulty easing in level-based match-type games, both targeting players at churn risk, one in a lapsing mid-game sample [S42][S38]; jam onboarding and roller-coaster difficulty practice [S35]. Missing: any block-puzzle FTUE metric in either format (time to first line clear, first-session length, D1 association), near-miss, session-pacing and session-end evidence, and any endless-grid evidence. | Low for block puzzles in either format. Context: Medium for the easing mechanism in level-based match-type games |
```

18. **Target:** `SYNTHESIS.md`. Coverage row Q5 (the D7 rule moves into F4's Validation).

Original (`SYNTHESIS.md`):
```text
| Q5 | Puzzle and block-puzzle retention and session benchmarks | Partial | F4 (soft-launch gate). Global puzzle-genre medians (GameAnalytics), an Indonesia Android puzzle paid cohort (AppsFlyer), one US block D30; SEA and ID all-genre medians reused. Missing: block-specific D1/D7, any puzzle figure for PH/VN/TH/MY, SEA puzzle D30, puzzle session data by region. | Medium (vendor, not market-representative) |
```
Replace with:
```text
| Q5 | Puzzle and block-puzzle retention and session benchmarks | Partial | F4 (soft-launch benchmark lines, now in its Validation). Global puzzle-genre medians (GameAnalytics), an Indonesia Android puzzle paid cohort (AppsFlyer), one US block D30; SEA and ID all-genre medians reused. Missing: block-specific D1/D7, any puzzle figure for PH/VN/TH/MY, SEA puzzle D30, puzzle session data by region. | Medium (vendor, not market-representative); none for block-specific or PH/VN/TH/MY puzzle figures |
```

19. **Target:** `SYNTHESIS.md`. Coverage row Q6 (Auditor section 5: "for four" over-counts).

Original (`SYNTHESIS.md`):
```text
| Q6 | Market comparison and soft-launch markets | Partial | F7. Downloads and IAP for all five and block-subgenre ranks for four, from one Sensor Tower dataset; soft-launch practice from practitioner sources (PH in one 2018 case [S30]; PH or ID in one snippet [S31]). Missing: 2026 country data, per-country gamer counts, evidence on MY/VN/TH as soft-launch markets, a current PH CPI from a readable source. | Medium (single dataset); Low for soft-launch practice |
```
Replace with:
```text
| Q6 | Market comparison and soft-launch markets | Partial | F7. Downloads and IAP for all five and block-subgenre ranks for TH, ID and PH plus SEA (VN not in the top 10), from one Sensor Tower dataset; soft-launch practice from practitioner sources (PH in one 2018 case [S30]; PH or ID in one snippet [S31]). Missing: 2026 country data, per-country gamer counts, evidence on MY/VN/TH as soft-launch markets, a current PH CPI from a readable source. | Medium (single dataset); Low for soft-launch practice |
```

20. **Target:** `SYNTHESIS.md`. Coverage row Q7 (Skeptic coverage 3).

Original (`SYNTHESIS.md`):
```text
| Q7 | Device and network constraints | Partial | F8. OS share, median speed and $/GB for all five; sub-US$200 tier trend regional. Missing: per-country entry-tier share for PH/VN/TH/MY, RAM/storage distribution for any country, national 4G/5G availability for the four, country-level install-size sensitivity. | Medium |
```
Replace with:
```text
| Q7 | Device and network constraints | Partial | F8. OS share, median speed and $/GB for all five; sub-US$200 tier trend regional. Missing: per-country entry-tier share for PH/VN/TH/MY, RAM/storage distribution for any country, national 4G/5G availability for the four, country-level install-size sensitivity. | Medium for OS share, speed and $/GB; Low for install-size sensitivity (2017 global proxy); none for RAM/storage and national 4G/5G |
```

21. **Target:** `SYNTHESIS.md`. Coverage row Q8 (the Q8 over-claim: F7 held no eCPM figure; resolved by adding the peaks to F7, see the F7 actions).

Original (`SYNTHESIS.md`):
```text
| Q8 | eCPM by country and format | Partial | F5 (revenue floor), F7 (market economics). SEA-regional Android eCPM by format (TopOn) and interstitial peaks for ID/MY/VN (AnyMind). Missing: per-country eCPM by format for all five; any PH figure at all. | Medium for the SEA proxy; Low for TH |
```
Replace with:
```text
| Q8 | eCPM by country and format | Partial | F5 (revenue floor), F7 (per-country interstitial peaks, now in its market-economics line). SEA-regional Android eCPM by format (TopOn) and interstitial peaks for ID/MY/VN (AnyMind). Missing: per-country eCPM by format for all five; any PH figure at all. | Low for the question as asked (no per-country by-format figure for any of the five; none for PH); Medium for the SEA-regional proxy (one TopOn dataset, internally inconsistent) |
```

22. **Target:** `SYNTHESIS.md`. Coverage row Q9 (F6 fold; Q9 still names live F#s, so no Status change).

Original (`SYNTHESIS.md`):
```text
| Q9 | Payments, account ownership, spend | Partial | F6. Official Google Play payment methods and Findex account data for all five. Missing: player-level spend, payer rates and ARPPU per country; share of Play transactions by method; wallet adoption levels. | Medium |
```
Replace with:
```text
| Q9 | Payments, account ownership, spend | Partial | F7 (per-market rail inventory and Findex account ownership inside each market module) and F5 (consumable and one-off SKU rule; purchase-data validation read per market), both folded from F6. Official Google Play payment methods and Findex account data for all five. Missing: player-level spend, payer rates and ARPPU per country; share of Play transactions by method; wallet adoption levels. | Medium (official store pages, single-source cap; one Findex wave) |
```

23. **Target:** `SYNTHESIS.md`. Coverage row Q10 (F6 removed; VN High qualified).

Original (`SYNTHESIS.md`):
```text
| Q10 | Regulation per market and store policy | Partial | Constraints inside F2, F3, F4, F5, F6, F7, F8 and the Cross-implication rules (never a standalone F#). VN licensing, publisher path and playtime rules; ID IGRS, PSE and PP Tunas text; MY ONSA and draft Sub-Code; PH and TH absences (not confirmed); store policies. Missing: primary VN decree text; Thai Gazette and Malaysian Acts searches; ONSA scope for games; Permen Komdigi 9/2026 body text and KM 142/2025; Google Play IGRS go-live; VN child-protection rules; any explicit VN rule on paid random items; Malaysian gambling statutes on loot boxes; IAP consumer-protection rules. | High for VN Decree 147 core rules, ID Permen 2/2024 and the PP Tunas text; Medium to Low elsewhere |
```
Replace with:
```text
| Q10 | Regulation per market and store policy | Partial | Constraints inside F2, F3, F4, F5, F7, F8 and the Cross-implication rules (never a standalone F#). VN licensing, publisher path and playtime rules; ID IGRS, PSE and PP Tunas text; MY ONSA and draft Sub-Code; PH and TH absences (not confirmed); store policies. Missing: primary VN decree text; Thai Gazette and Malaysian Acts searches; ONSA scope for games; Permen Komdigi 9/2026 body text and KM 142/2025; Google Play IGRS go-live; VN child-protection rules; any explicit VN rule on paid random items; Malaysian gambling statutes on loot boxes; IAP consumer-protection rules. | High for VN Decree 147 core rules (one law-firm summary read in full with snippet corroboration; decree text not opened), ID Permen 2/2024 and the PP Tunas text; Medium to Low elsewhere |
```

**Themes**

24. **Target:** `SYNTHESIS.md`. Theme 1, Designer's read (Skeptic F4: an unlabelled mental-model inference stated as fact, and false for VN and MY on the evidence).

Original (`SYNTHESIS.md`):
```text
**Designer's read.** The market does not need to be taught what a placement grid is: in TH, PH and ID the format sits at or near the top of the overall download charts. That is a Cognitive Load argument, not a market-share argument: an SEA player installing a new block puzzle arrives with the board, tray and line-clear model already learned. What the evidence cannot say is how much room a second endless-grid title has. Competitive density was never measured, so "is there space" is a soft-launch question, not a literature one.
```
Replace with:
```text
**Designer's read.** In TH, PH and ID the placement format sits at or near the top of the overall download charts [S10]. The design inference drawn from that rank is a Cognitive Load one, not a market-share one: an SEA player installing a new block puzzle in those three markets may arrive with the board, tray and line-clear model already learned. No source measures player familiarity, and the inference does not hold for VN (no "Puzzle | Block" rank; *Block Blast!* outside the Q1 2025 top 10) or MY (no data) [S10]. What the evidence cannot say is how much room a second endless-grid title has. Competitive density was never measured, so "is there space" is a soft-launch question, not a literature one.
```

25. **Target:** `SYNTHESIS.md`. Theme 3, S38 bullet.

Original (`SYNTHESIS.md`):
```text
- In one F2P level-based colour-matching puzzle (330k players), progress today is positively associated with playing tomorrow, and churners cluster at progress gates (a 5-day wait every 20 levels from level 40). (confidence: Med; global proxy · puzzle-genre · **NOT block puzzle** (level-based match-type); level-grid analogue by inference only · single-title · working paper) [S38]
```
Replace with:
```text
- In one F2P level-based colour-matching puzzle (330k players), progress today is positively associated with playing tomorrow, and churners cluster at progress gates (a 5-day wait every 20 levels from level 40). (confidence: Med; global proxy · puzzle-genre · **NOT block puzzle** (level-based match-type); level-grid analogue by inference only · single-title · peer-reviewed (IJRM 2025), figures from the Dec 2023 working paper · descriptive (model-free) · mid-game sample, gates from level 40) [S38]
```

26. **Target:** `SYNTHESIS.md`. Theme 3, Designer's read (one analyst voice).

Original (`SYNTHESIS.md`):
```text
**Designer's read.** The 3-piece tray is the genre's core cognitive-load decision: it turns a reflex game into a short planning problem with a bounded option set, which is why it suits interruptible play. The shift to levels is the genre's answer to the endless format's missing goal state, a "beatable" unit with a defined end. That reading comes from one analyst outlet [S34], and it is still untested by any public data for block puzzles. The level layer is a hypothesis to A/B, not a proven retention lever.
```
Replace with:
```text
**Designer's read.** The 3-piece tray is the genre's core cognitive-load decision: it turns a reflex game into a short planning problem with a bounded option set, which is why it suits interruptible play. The shift to levels is the genre's answer to the endless format's missing goal state, a "beatable" unit with a defined end. That reading comes from one analyst voice [S34] (S34, S35 and S25 share an author), and it is still untested by any public data for block puzzles. The level layer is a hypothesis to A/B, not a proven retention lever.
```

27. **Target:** `SYNTHESIS.md`. Theme 4, S42 bullet (Skeptic F3; Auditor ruling: an admitted exception, not a construct).

Original (`SYNTHESIS.md`):
```text
- **EA field experiment** (level-based match-three): DDA that picked the board's random seed (win rates of 100 seeds on one level ranged 0.15 to 0.75) to maximise expected rounds before churn raised rounds played by +4.4% to +7.9% and play time by +4.4% to +9.0% across three A/B phases on iOS and Android, with "neutral impact on monetization". The authors require the lever to be **invisible to players**. (confidence: Med, single-source cap; global proxy · puzzle-genre · NOT block puzzle · single-title · peer-reviewed · pre-2022 foundational) [S42]
```
Replace with:
```text
- **EA field experiment** (level-based match-three): DDA that picked the board's random seed (win rates of 100 seeds on one level ranged 0.15 to 0.75) to maximise expected rounds before churn raised rounds played by +4.4% to +7.9% and play time by +4.4% to +9.0% across three A/B phases on iOS and Android, with "neutral impact on monetization". The authors require the lever to be **invisible to players**. (confidence: Med, single-source cap; global proxy · puzzle-genre · NOT block puzzle · single-title · peer-reviewed · pre-2022, admitted as a foundational exception (an empirical field result, not a construct)) [S42]
```

28. **Target:** `SYNTHESIS.md`. Theme 4, S38 RCT bullet (mirror of the `evidence.md` line 71 correction).

Original (`SYNTHESIS.md`):
```text
- **Field RCT** (330k players, level-based colour-matching; working paper): easier piece allocation (same levels, same order) raised next-day retention +2.7 pp on a 29.5% control, 7-day +2.5 pp, 14-day +2.0 pp and rounds +1.25/day (all p<0.001). Long-term IAP **rose** against the firm's expectation: per-round purchases fell, but retention and progress rose. Effects were about 26% stronger for early-progress players and decayed over longer windows. Level difficulty correlated with churn at that level (r = 0.394, 100 levels). (confidence: Med; global proxy · puzzle-genre · NOT block puzzle (level-based match-type) · single-title · one dataset · working paper) [S38]
```
Replace with:
```text
- **Field RCT** (330k players, level-based colour-matching; peer-reviewed, IJRM 2025, figures from the Dec 2023 working paper; sample: lapsing players past level 20): easier piece allocation (same levels, same order) raised next-day retention +2.7 pp on a 29.5% control, 7-day +2.5 pp, 14-day +2.0 pp and rounds +1.25/day (all p<0.001). These are rolling-window measures from the intervention day, not install-cohort D1/D7. Long-term IAP **rose** against the firm's expectation. Per round, the propensity to spend on difficulty-relief extras fell, while the propensity to pay at a progression gate, once halted there, rose; the authors attribute the net gain to more play and to gate purchases. Effects were about 26% stronger for players the authors class as progression-seeking (fast progress to level 20, a player trait), and decayed over longer windows. Level difficulty correlated with churn at that level (r = 0.394, 100 levels). (confidence: Med; global proxy · puzzle-genre · NOT block puzzle (level-based match-type) · single-title · one dataset · peer-reviewed, figures not re-checked against the published version) [S38]
```

29. **Target:** `SYNTHESIS.md`. Theme 4, Designer's read (the revenue clause).

Original (`SYNTHESIS.md`):
```text
**Designer's read.** Two independent field studies, from two firms, on two level-based match-type games, point the same way: lower the difficulty a struggling player meets, do it without announcing it, and engagement rises without the feared revenue loss. That is the strongest causal result in the corpus. For a block puzzle the closest analogue is to weight which three pieces arrive, and the publisher of the category leader says it does something like it [S36], but the analogue is design inference: no study has tested it on a placement grid. The onboarding evidence is thinner and points the same way: replace instruction with an easy, winnable opening.
```
Replace with:
```text
**Designer's read.** Two independent field studies, from two firms, on two level-based match-type games, point the same way: lower the difficulty a struggling player meets, do it without announcing it, and engagement rises without a revenue loss among the at-risk players treated (in S38 the gain arrived through more play and gate purchases, while difficulty-relief spending fell). That is the strongest causal result in the corpus. For a block puzzle the closest analogue is to weight which three pieces arrive, and the publisher of the category leader says it does something like it [S36], but the analogue is design inference: no study has tested it on a placement grid. The onboarding evidence is thinner and points the same way: replace instruction with an easy, winnable opening.
```

**Design implications (F1 to F8) and cross-implication rules**

30. **Target:** `SYNTHESIS.md`. F1, Evidence (one analyst voice; S47 read status).

Original (`SYNTHESIS.md`):
```text
   - **Evidence:** the 3-piece turn-based tray removes timing pressure and makes piece order and packing the skill [S34] (Med; single analyst source). The documented direction of travel is endless → level-based, framed as turning an "infinite time killer" into "beatable content" [S34] (Med; no retention data). The download leader is a mixed/unspecified title with an endless core plus a level mode [S34]: #1 by downloads in TH and PH and #2 in ID in Q1 2025 [S10], and #1 in ID for full-year 2025 [S1]; it is ad-only [S25]. Block-puzzle IAP sits in a level-based sliding/jam title [S18][S16]. Hick's law holds even for expert tetromino players [S47] (Med; tetromino).
```
Replace with:
```text
   - **Evidence:** the 3-piece turn-based tray removes timing pressure and makes piece order and packing the skill [S34] (Med; single analyst source; S34, S35 and S25 share an analyst author, so the loop and meta description is one analyst voice). The documented direction of travel is endless → level-based, framed as turning an "infinite time killer" into "beatable content" [S34] (Med; no retention data). The download leader is a mixed/unspecified title with an endless core plus a level mode [S34]: #1 by downloads in TH and PH and #2 in ID in Q1 2025 [S10], and #1 in ID for full-year 2025 [S1]; it is ad-only [S25]. Block-puzzle IAP sits in a level-based sliding/jam title [S18][S16]. Hick's law holds even for expert tetromino players [S47] (Med; tetromino; snippet-only; pre-2022 dissertation).
```

31. **Target:** `SYNTHESIS.md`. F1, Format boundary (Skeptic survivorship; Domain Expert progression-model point, labelled because it is read from S42's text, not an `evidence.md` claim).

Original (`SYNTHESIS.md`):
```text
   - **Format boundary:** there is **no** public evidence linking any endless-grid mechanic (combos, streaks, game-over rule, rescue pieces, undo) to retention (declared gap). Every level-layer and IAP-catalogue claim comes from level-grid or sliding/jam titles and transfers to an endless-grid build only as inference.
```
Replace with:
```text
   - **Format boundary:** there is **no** public evidence linking any endless-grid mechanic (combos, streaks, game-over rule, rescue pieces, undo) to retention (declared gap). Every level-layer and IAP-catalogue claim comes from level-grid or sliding/jam titles and transfers to an endless-grid build only as inference. The endless → level narrative describes titles that succeeded; no source describes endless or level titles that failed. S42's difficulty model reads a player's position in a level x trial progression graph, which an endless run lacks, so a level-grid build can reuse it and an endless build would have to invent one (read from S42's text at peer review; **design inference** for this build, and a second reason the format decision gates F3).
```

32. **Target:** `SYNTHESIS.md`. F1, tray recommendation (Skeptic and Domain Expert: Hick's law does not justify the number 3).

Original (`SYNTHESIS.md`):
```text
     - Keep the tray at 3 pieces and a small shape set in the opening; each added option costs decision time [S47]. Applying Hick's law to tray size is **design inference** from tetromino research.
```
Replace with:
```text
     - Keep the genre-standard 3-piece tray (a convention, untested as a choice) and a small shape set in the opening. Tray size sets planning depth, and the rule that all three pieces are placed before the tray refills defines the game-over condition (no tray piece fits), so tray size is a load parameter and a game-over parameter at once. Hick's law [S47] suggests not adding pieces or shapes early; applying it to tray size is **design inference** from tetromino research.
```

33. **Target:** `SYNTHESIS.md`. F1, new recommendation on scoring, combos and the game-over rule (Domain Expert, missing topics).

Insert after (`SYNTHESIS.md`):
```text
     - If the endless core is chosen, build the level mode as an independent flow (its own entry point and goal state) so it can be switched on or off per cohort, rather than interleaving it with the endless run. (**design inference**; it exists to make the validation below possible.)
```
Insert:
```text
     - In an endless build the score is the only goal state, so scoring, combos and the no-valid-move game-over rule carry the role a level carries in a level build. No source links any of them to retention (declared gap); their design is carried to the follow-up benchmark (Evidence gaps, first row). (**design inference.**)
```

34. **Target:** `SYNTHESIS.md`. F1, Confidence.

Original (`SYNTHESIS.md`):
```text
   - **Confidence:** Low. The loop description is Med (one analyst outlet); every claim that the level layer retains is inference.
```
Replace with:
```text
   - **Confidence:** Low. The loop description is Med (one analyst voice); every claim that the level layer retains is inference.
```

35. **Target:** `SYNTHESIS.md`. F2, headline (Auditor steelman: the defensible core is the conditional progress unit and the currency rule; gates become a trade-off).

Original (`SYNTHESIS.md`):
```text
2. **F2 — Meta and return structure: make progress the return unit, without wait-gates and without a currency that can leave the game.**
```
Replace with:
```text
2. **F2 — Meta and return structure: make progress the return unit when F1's format provides one, keep every currency inside the game, and treat timed gates as a retention-versus-revenue trade-off, not a rule.**
```

36. **Target:** `SYNTHESIS.md`. F2, Evidence (confound, mid-game sample, the lives and timers purchase driver).

Original (`SYNTHESIS.md`):
```text
   - **Evidence:** progress today is associated with play tomorrow, and churners cluster at progress gates (a 5-day wait every 20 levels) [S38] (Med; level-based match-type, NOT block, single-title, working paper). Jam titles pair levels with lives, end-of-level rewards, per-level currency feeding a simplified city-builder meta, and win streaks [S35] (Med; sliding/jam; no effect data). Puzzle sessions run about 5.7 minutes at 4.6 to 4.9 sessions a day [S63] (Med; global proxy).
```
Replace with:
```text
   - **Evidence:** progress today is associated with play tomorrow, and churners cluster at progress gates (a 5-day wait every 20 levels from level 40) [S38] (Med; level-based match-type, NOT block, single-title; peer-reviewed, figures from the working paper; descriptive (model-free), mid-game sample). The gate clustering is observational and may reflect level difficulty or milestone position as well as the wait. In the same game the gate was also where easing's extra spending showed up [S38] (see F3). Jam titles pair levels with lives, end-of-level rewards, per-level currency feeding a simplified city-builder meta, and win streaks [S35] (Med; sliding/jam; no effect data; one analyst voice); their timers and limited lives push players toward the fail offer [S50] (Med; modelled). Puzzle sessions run about 5.7 minutes at 4.6 to 4.9 sessions a day [S63] (Med; global proxy).
```

37. **Target:** `SYNTHESIS.md`. F2, wait-gate recommendation.

Original (`SYNTHESIS.md`):
```text
     - Do not gate continued play behind a timed wait in the early game: the one measured case shows churn clustering at exactly that kind of gate [S38]. Transfer to block puzzles is **design inference**.
```
Replace with:
```text
     - Decide timed gates (waits, lives, timers) as a trade-off, not by rule. They are a suspected churn point in one mid-game match-type sample [S38] and a documented purchase driver in jam titles [S50]. S38's gates start at level 40, so the evidence says nothing about the early game. A build without gates loses the sink through which S38's revenue gain arrived (Cross-implication rule 7). Transfer to block puzzles is **design inference**.
```

38. **Target:** `SYNTHESIS.md`. F2, currency recommendation.

Original (`SYNTHESIS.md`):
```text
     - Keep any meta currency earn-and-spend inside the game, never tradable between players or convertible to value.
```
Replace with:
```text
     - Keep any meta currency earn-and-spend inside the game, never tradable between players or convertible to value. This is the best-evidenced part of F2, because it rests on regulation (see the constraint), not on retention data.
```

39. **Target:** `SYNTHESIS.md`. F2, Validation.

Original (`SYNTHESIS.md`):
```text
   - **Validation:** a randomized holdout in a soft launch in PH and ID (proposed, pending the user's launch-market decision; design inference, not an evidence-ranked choice): new installs assigned at random to meta on vs meta off, compared on D7 and D28 (the decision test). Churn by progress position (does churn cluster at any gate?) is a descriptive read. A comparison of meta-engaged vs non-engaged players is self-selected, so it stays descriptive and never decides.
```
Replace with:
```text
   - **Validation:** a randomized holdout in a soft launch in PH and ID (proposed, pending the user's launch-market decision; design inference, not an evidence-ranked choice): new installs assigned at random to meta on vs meta off, compared on D7 and D28 (the decision test). Churn by progress position (does churn cluster at any gate?) is a descriptive read. A comparison of meta-engaged vs non-engaged players is self-selected, so it stays descriptive and never decides. A gate-on vs gate-off arm, read on D7, D28 and ARPDAU together, settles the gate trade-off.
```

40. **Target:** `SYNTHESIS.md`. F3, Evidence (Early_Progress misreading; revenue route; S42 exception; targeting).

Original (`SYNTHESIS.md`):
```text
   - **Evidence:** invisible seed selection raised rounds +4.4% to +7.9% and play time +4.4% to +9.0%, with neutral monetization [S42] (Med, single-source cap; level-based match-three; NOT block). Easier piece allocation raised next-day retention +2.7 pp, 7-day +2.5 pp and 14-day +2.0 pp, about 26% stronger for early-progress players, and long-term IAP rose [S38] (Med; level-based colour-matching; NOT block; working paper). Level difficulty correlates with churn at that level (r = 0.394) [S38]. Jam puzzles use roller-coaster curves and showed no DDA in early 2025 [S35] (Med). The *Block Blast!* publisher says its piece algorithm adapts to recent actions and board state [S36] (Low; self-report, snippet-only).
```
Replace with:
```text
   - **Evidence:** invisible seed selection raised rounds +4.4% to +7.9% and play time +4.4% to +9.0%, with neutral monetization [S42] (Med, single-source cap; level-based match-three; NOT block; pre-2022, admitted as a foundational exception). Easier piece allocation for lapsing players past level 20 raised next-day retention +2.7 pp, 7-day +2.5 pp and 14-day +2.0 pp (rolling-window measures from the intervention day, not install-cohort D1/D7), about 26% stronger for players the authors class as progression-seeking; long-term IAP rose through more play and gate purchases, while per-round spending on difficulty-relief extras fell [S38] (Med; level-based colour-matching; NOT block; peer-reviewed, figures from the working paper). Both studies targeted easing at players at churn risk [S42][S38]. Level difficulty correlates with churn at that level (r = 0.394) [S38]. Jam puzzles use roller-coaster curves and showed no DDA in early 2025 [S35] (Med). The *Block Blast!* publisher says its piece algorithm adapts to recent actions and board state [S36] (Low; self-report, snippet-only).
```

41. **Target:** `SYNTHESIS.md`. F3, Format boundary.

Original (`SYNTHESIS.md`):
```text
   - **Format boundary:** the causal results are from level-based match-type games. The "weighted three-piece tray" is the closest analogue to seed choice and piece allocation, and its transfer is **design inference**: to a level-grid block puzzle by analogy, to endless-grid with no evidence at all.
```
Replace with:
```text
   - **Format boundary:** the causal results are from level-based match-type games. The "weighted three-piece tray" is the closest analogue to seed choice and piece allocation, and its transfer is **design inference**: to a level-grid block puzzle by analogy, to endless-grid with no evidence at all. S42's model also needs a level x trial progression graph, which an endless run lacks (F1).
```

42. **Target:** `SYNTHESIS.md`. F3, targeting recommendation (the Early_Progress misreading changes who the system targets).

Original (`SYNTHESIS.md`):
```text
     - Concentrate easing on early-progress and repeatedly failing players, where the measured effect was largest [S38], subject to the profiling constraint below. Keep the lever invisible, as the EA authors require [S42].
```
Replace with:
```text
     - Target easing at players at churn risk (lapsing or repeatedly failing), the players both studies treated [S42][S38], subject to the profiling constraint below. Keep the lever invisible, as the EA authors require [S42]. Do not aim it at early-game players on this evidence: S38's sample had all passed level 20.
```

43. **Target:** `SYNTHESIS.md`. F3, revenue recommendation (F3/F5 tension; R2 as external validation only, reworded per the Auditor).

Original (`SYNTHESIS.md`):
```text
     - Do not assume easing costs revenue: the one RCT measuring it found long-term IAP rose [S38]. This is one dataset, so the revenue effect must be re-measured.
```
Replace with:
```text
     - Do not assume easing is revenue-neutral for this build. S38's IAP gain came through more play and through gate purchases, while difficulty-relief spending fell [S38]; a build that earns mainly at the failure node (F5) and has no gates (F2) has no tested equivalent, so easing may lower fail-offer revenue. Measure it (Cross-implication rules 6 and 7). External validation, not in `evidence.md`: a structural-model study of one mobile puzzle game finds the average difficulty already near revenue-optimal and the revenue gain coming from personalised difficulty [ref: R2, see references.md]; it shares an author with S38 and does not support easing as such.
```

44. **Target:** `SYNTHESIS.md`. F3, Constraint (targeting vs PP Tunas Art. 19).

Original (`SYNTHESIS.md`):
```text
   - **Constraint (Q10):** PP Tunas lists addiction among its seven risk aspects [S185] (High for the text). Whether retention-maximising easing touches that aspect is a counsel question, conditional on the audience decision (see Cross-implication rules). PP Tunas Art. 19 also bans profiling children [S185] (High for the text). Per-player easing aimed at early-progress or repeatedly failing players models individual players, so if the target audience and age rating make children a likely audience, that easing may count as profiling. Difficulty set without a player profile (choosing the seed, or weighting piece allocation by the current board state only) may avoid this; that is **design inference**. Confirm with local counsel before launch.
```
Replace with:
```text
   - **Constraint (Q10):** PP Tunas lists addiction among its seven risk aspects [S185] (High for the text). Whether retention-maximising easing touches that aspect is a counsel question, conditional on the audience decision (see Cross-implication rules). PP Tunas Art. 19 also bans profiling children [S185] (High for the text). Per-player easing aimed at players at churn risk models individual players, so if the target audience and age rating make children a likely audience, that easing may count as profiling. Difficulty set without a player profile (choosing the seed, or weighting piece allocation by the current board state only) may avoid this; that is **design inference**. The tension is direct: the evidence-backed form of easing is the targeted one, and the untargeted form has the weakest revenue evidence. S42's targeting reads game progress (level and attempt), not player traits, so it may sit closer to the non-profiling end than S38's churn-risk model (**design inference** for counsel). Confirm with local counsel before launch.
```

45. **Target:** `SYNTHESIS.md`. F3, Validation.

Original (`SYNTHESIS.md`):
```text
   - **Validation:** prototype A/B, uniform vs weighted generation, measuring runs per session, time to first game over and self-reported frustration in a PH/ID playtest; then a soft-launch A/B in PH and ID (proposed, pending the user's launch-market decision; design inference, not an evidence-ranked choice) on D1, D7, rounds per day and ARPDAU, with early-progress players analysed separately.
```
Replace with:
```text
   - **Validation:** prototype A/B, uniform vs weighted generation, measuring runs per session, time to first game over and self-reported frustration in a PH/ID playtest; then a soft-launch A/B in PH and ID (proposed, pending the user's launch-market decision; design inference, not an evidence-ranked choice) on D1, D7, rounds per day and ARPDAU, reading fail-offer uptake, rewarded-continue uptake and ARPDAU alongside D7 (Cross-implication rule 6), with lapsing and repeatedly failing players analysed separately.
```

46. **Target:** `SYNTHESIS.md`. F3, Confidence (recalibrated to the weakest essential link, per PLAN).

Original (`SYNTHESIS.md`):
```text
   - **Confidence:** Medium for the mechanism in level-based match-type games; Low for a block-puzzle implementation (inference).
```
Replace with:
```text
   - **Confidence:** Low for this build: the weakest essential link is the transfer to a placement grid, which is design inference. The evidence is Medium in its own format (level-based match-type games).
```

47. **Target:** `SYNTHESIS.md`. F4, headline (the D7 rule moves to Validation; session end added).

Original (`SYNTHESIS.md`):
```text
4. **F4 — Play-first onboarding: the board is the tutorial, the first session cannot end in an early loss, and the soft launch is judged on D7 against separate, unspliced benchmarks.**
```
Replace with:
```text
4. **F4 — Play-first onboarding: the board is the tutorial, the first session cannot end in an early loss, and the session end is designed as deliberately as the start.**
```

48. **Target:** `SYNTHESIS.md`. F4, Lever.

Original (`SYNTHESIS.md`):
```text
   - **Lever:** Time-to-Aha (time from launch to first line clear); Cognitive Load & Mental Models (introduce one mechanic at a time).
```
Replace with:
```text
   - **Lever:** Time-to-Aha (time from launch to first line clear); Cognitive Load & Mental Models (introduce one mechanic at a time); Flow Topology (where a session stops).
```

49. **Target:** `SYNTHESIS.md`. F4, Evidence (the S38 line is deleted; the familiarity premise is scoped; session-shape and VN cap evidence added).

Original (`SYNTHESIS.md`):
```text
   - **Evidence:** level-based hybridcasual puzzles start gameplay "right after opening the game" and introduce mechanics gradually across levels [S35] (Med; sliding/jam). Players "wanted easier puzzles rather than tutorials" with a reported D1 gain [S39] (Low; word puzzle; vendor). Removing tutorial steps can matter, and not understanding an objective drives drop-off [S40][S41] (Low; vendor). Easing effects were strongest for early-progress players [S38] (Med; NOT block). The format's leading title ranks #1 or #2 by downloads in TH, PH and ID [S10] (Med; modelled); that new players there therefore arrive knowing the rules is **design inference**.
```
Replace with:
```text
   - **Evidence:** level-based hybridcasual puzzles start gameplay "right after opening the game" and introduce mechanics gradually across levels [S35] (Med; sliding/jam; one analyst voice). Players "wanted easier puzzles rather than tutorials" with a reported D1 gain [S39] (Low; word puzzle; vendor). Removing tutorial steps can matter, and not understanding an objective drives drop-off [S40][S41] (Low; vendor). The format's leading title ranks #1 or #2 by downloads in TH, PH and ID [S10] (Med; modelled); that new players there therefore arrive knowing the rules is **design inference**, unmeasured, and does not hold for VN or MY (Theme 1). Puzzle sessions run about 5.7 minutes at about 5 a day [S63] (Med; global proxy), and VN caps players under 18 at 60 minutes a day per game, offline games included [S127][S130] (High).
```

50. **Target:** `SYNTHESIS.md`. F4, Format boundary.

Original (`SYNTHESIS.md`):
```text
   - **Format boundary:** no block-puzzle FTUE metric exists (time to first line clear, first-session length, D1 association: declared gap). Everything here is from jam, word or match-type games.
```
Replace with:
```text
   - **Format boundary:** no block-puzzle FTUE metric exists (time to first line clear, first-session length, D1 association: declared gap). Everything here is from jam, word or match-type games. S38 is not onboarding evidence: its sample had all passed level 20.
```

51. **Target:** `SYNTHESIS.md`. F4, the D7 recommendation becomes the session-end recommendation (the D7 rule is kept, in Validation).

Original (`SYNTHESIS.md`):
```text
     - Judge the soft launch on D7 as the decision metric with D1 as a floor (**design inference** on metric choice), read against three separate lines, never combined: Indonesia Android puzzle paid cohort D1 33.59% / D7 10.37% [S49]; global puzzle median D1 about 20% / D7 4.27 to 4.79% [S63]; SEA all-genre median D1 18.28% / D7 3.33% [S63][prior: S92]. All are vendor and not market-representative.
```
Replace with:
```text
     - Design the session end as deliberately as the start: a natural stopping point the build controls (end of a run, end of a level, a daily goal met). VN's under-18 cap imposes a hard stop for minors in any case (F7). (**design inference.**)
```

52. **Target:** `SYNTHESIS.md`. F4, Validation (absorbs the three-line D7 rule; AppsFlyer paid-media note).

Original (`SYNTHESIS.md`):
```text
   - **Validation:** moderated playtest in PH and ID (proposed, pending the user's launch-market decision; design inference, not an evidence-ranked choice) measuring time to first line clear, first-session length and unaided rule comprehension (targets set in the test plan before fielding, since no published target exists); then soft-launch D1 and D7 against the three lines above.
```
Replace with:
```text
   - **Validation:** moderated playtest in PH and ID (proposed, pending the user's launch-market decision; design inference, not an evidence-ranked choice) measuring time to first line clear, first-session length, where players stop, and unaided rule comprehension (targets set in the test plan before fielding, since no published target exists). Then judge the soft launch on D7 as the decision metric with D1 as a floor (**design inference** on metric choice), read against three separate lines, never combined: Indonesia Android puzzle paid cohort D1 33.59% / D7 10.37% [S49] (a paid-media cohort, so an organic soft-launch cohort is not like-for-like); global puzzle median D1 about 20% / D7 4.27 to 4.79% [S63]; SEA all-genre median D1 18.28% / D7 3.33% [S63][prior: S92]. All are vendor and not market-representative.
```

53. **Target:** `SYNTHESIS.md`. F4, Confidence.

Original (`SYNTHESIS.md`):
```text
   - **Confidence:** Low. The direction is consistent across sources, but none is a block puzzle and most are vendor-sourced.
```
Replace with:
```text
   - **Confidence:** Low. The direction is consistent across sources, but none is a block puzzle, most are vendor-sourced, and the jam practice is one analyst voice.
```

54. **Target:** `SYNTHESIS.md`. F5, headline (hypothesis wording; absorbs F6's SKU rule).

Original (`SYNTHESIS.md`):
```text
5. **F5 — Monetization topology: concentrate revenue at the failure node (rewarded continue and a paid continue side by side), keep interstitials out of the first session and away from that node, and sell no chance.**
```
Replace with:
```text
5. **F5 — Monetization topology: test revenue at the failure node with two opt-in exits (a rewarded continue and a paid continue), keep interstitials out of the first session and away from that node, sell only consumable or one-off entitlements, and sell no chance.**
```

55. **Target:** `SYNTHESIS.md`. F5, Evidence (rewarded preference; rail restrictions and account ownership folded from F6; R3 as external validation only).

Original (`SYNTHESIS.md`):
```text
   - **Evidence:** the fail offer is a top IAP earner across hybrid-casual puzzles from Rollic, Loom and iKame; Color Block Jam's $4.99 fail offer is over 20% of IAP and about 27% of first purchases [S50] (Med; modelled; **single-publisher for block titles**; sliding/jam; one counter-example at about 5%). "It's smarter to sacrifice one Interstitial than to lose a Revive conversion" [S60] (Low; vendor). Interstitials at natural breaks, held back early, paused after a rewarded view [S58][S55] (Low; vendor). SEA Android casual eCPM: RV $1.64, interstitial $1.18 [S97] (Med; vendor, not market-representative); emerging markets at "below one-third of Tier-1 levels" [S97]. Ads deliver an estimated 55 to 70% of revenue in growing markets including Indonesia [prior: S94] (Med; modelled; market group). *Block Blast!* runs ads only [S25] (Med; single-title). Ad load showed only a weak relationship with retention across 21 games [S54] (Low; snippet-only). Blockudoku sells a one-off "No Ads" IAP [S19][S20] (Med; snippet-only).
```
Replace with:
```text
   - **Evidence:** the fail offer is a top IAP earner across hybrid-casual puzzles from Rollic, Loom and iKame; Color Block Jam's $4.99 fail offer is over 20% of IAP and about 27% of first purchases [S50] (Med; modelled; **single-publisher for block titles**; sliding/jam; one counter-example at about 5%). "It's smarter to sacrifice one Interstitial than to lose a Revive conversion" [S60] (Low; vendor). Interstitials at natural breaks, held back early, paused after a rewarded view [S58][S55] (Low; vendor). SEA Android casual eCPM: RV $1.64, interstitial $1.18 [S97] (Med; vendor, not market-representative); emerging markets at "below one-third of Tier-1 levels" [S97]. Ads deliver an estimated 55 to 70% of revenue in growing markets including Indonesia [prior: S94] (Med; modelled; market group). *Block Blast!* runs ads only [S25] (Med; single-title). Ad load showed only a weak relationship with retention across 21 games [S54] (Low; snippet-only). Blockudoku sells a one-off "No Ads" IAP [S19][S20] (Med; snippet-only). SEA game publishers prefer rewarded video, per TopOn's explanation of weak SEA iOS interstitials [S97] (Med; vendor). Payment rails restrict SKU types: PH cash at 7-Eleven/ECPay and MY FPX and cash cannot pay for subscriptions [S102][S105] (Med, single-source cap); the only subscription in the corpus is the jam leader's ad-skip pass [S24] (Low; snippet-only). Account ownership is 50.2% in PH and 56.3% in ID against 88.7 to 91.8% in MY and TH [S115] (Med; population-level; single wave). External validation, not in `evidence.md`: in a lab study of Candy Crush players, near-misses were rated the most frustrating outcome and raised the urge to continue more than losses; purchasing was not tested [ref: R3, see references.md] (match-3; it does not raise this finding's confidence).
```

56. **Target:** `SYNTHESIS.md`. F5, two new recommendations after the decision-node bullet (Auditor: unbanked players; Domain Expert: structural guardrail, admitted as design inference on [S185], not on R4 or R5).

Insert after (`SYNTHESIS.md`):
```text
     - Make the game-over moment a decision node with two opt-in exits: a rewarded continue and a paid continue. Do not place an interstitial at that node. (**design inference** combining [S50] and [S60].)
```
Insert:
```text
     - Make the rewarded continue a full substitute for the paid one, not a weaker version: with about half of adults in PH and ID holding no account [S115], the rewarded exit is the only one many players have. (**design inference.**)
     - Bound the paid continue as a flow rule: a cap on paid continues per run, and no countdown timer on the paid-continue choice. The node sells at the moment of peak frustration, and PP Tunas lists "exploitation of children as consumers" as a risk aspect [S185]. (**design inference**; it matters most if children are a likely audience.)
```

57. **Target:** `SYNTHESIS.md`. F5, SKU recommendation (absorbs F6's SKU and integration rules).

Original (`SYNTHESIS.md`):
```text
     - Sell progression and convenience (continues, boosters if a level mode exists, a one-off ad removal); do not sell randomized items.
```
Replace with:
```text
     - Sell progression and convenience (continues, boosters if a level mode exists, a one-off ad removal), and make every core entitlement a consumable or one-off purchase so every rail in every market can complete it. A subscription (such as an ad-skip pass) may be an optional add-on, never the only route to an entitlement. Use Play billing as the single integration; the per-market rails live in the store, and F7 records them. Do not sell randomized items. (**design inference** from the rail restrictions; folded from F6.)
```

58. **Target:** `SYNTHESIS.md`. F5, Validation (S68 is not named, per PLAN's quarantine rule; randomisation; per-market payer read; F6's purchase-data validation).

Original (`SYNTHESIS.md`):
```text
   - **Validation:** soft-launch A/B in PH and ID (proposed, pending the user's launch-market decision; design inference, not an evidence-ranked choice): (a) interstitial at game over vs none at game over, on rewarded-continue uptake, D7 and ARPDAU; (b) paid continue present vs absent, on payer conversion and D7; (c) interstitial frequency caps tracked to D15. Use own mediation data for per-country eCPM, since no free PH figure exists.
```
Replace with:
```text
   - **Validation:** first, observe the category leader's game-over ad placement first-hand (Evidence gaps, first row) before fixing the interstitial rule. Then a soft-launch A/B in PH and ID (proposed, pending the user's launch-market decision; design inference, not an evidence-ranked choice): (a) interstitial at game over vs none at game over, on rewarded-continue uptake, D7 and ARPDAU; (b) paid continue present vs absent, on payer conversion and D7; (c) interstitial frequency caps tracked to D15. Randomize ad exposure in every arm; never compare players who chose to watch rewarded ads with those who did not, since that comparison is self-selected. Read the paid-continue arm per market with Findex account ownership as a stated covariate: PH and ID have the lowest account ownership of the five [S115], so a weak payer read there may reflect payment access rather than the node, and a payer-conversion read is least confounded in TH or MY (**design inference**; the market choice stays the user's). Use Play Console purchase data per market for payment-method mix, checkout abandonment and payer conversion by SKU type, and set price ladders per market from that data, since no player-level spend or payer-rate data exists for any of the five (both folded from F6; declared gap). Use own mediation data for per-country eCPM, since no free PH figure exists.
```

59. **Target:** `SYNTHESIS.md`. F5, Confidence (recalibrated to the weakest essential link, per PLAN).

Original (`SYNTHESIS.md`):
```text
   - **Confidence:** Low to Medium. Medium for the fail-offer mechanism in jam titles and for the SEA eCPM proxy; Low for its transfer to an endless-grid run and for every placement rule (vendor, snippet-only).
```
Replace with:
```text
   - **Confidence:** Low for this build. The fail-offer mechanism is Medium in sliding/jam titles (AppMagic, modelled; single publisher for block) and the SEA eCPM proxy is Medium, but the headline's placement rules rest on Low vendor guidance and its transfer to an endless-grid run is inference.
```

60. **Target:** `SYNTHESIS.md`. F6, the whole item including the open-question note (QA flag 12). Replaced by a retired stub; see ruling 1.

Original (`SYNTHESIS.md`):
```text
6. **F6 — Market-switched purchase path: sell through Google Play billing with consumable and one-off SKUs, and design no core purchase that depends on a subscription or on a single rail.**
   - **Lever:** Flow Topology (the purchase path from intent to entitlement, per market).
   - **Evidence:** official Google Play pages list different rails in every market [S101][S102][S103][S104][S105] (Med, single-source cap): PH cash at 7-Eleven/ECPay and MY FPX and cash **cannot pay for subscriptions**; carrier billing works only in the Play Store app, SIM slot 1, and "prepaid mobile numbers may not be supported" [S102][S103][S104][S105]; Malaysian Play gift cards and prepaid balance **expired on 1 Feb 2026** [S105]; Thai gift cards have not been sold since 2021 [S104]; ShopeePay is the only e-wallet listed in all four non-ID markets and GrabPay in none [S102][S103][S104][S105]. Players who rely on cash or FPX can buy consumables or a one-off ad removal but may not be able to subscribe; the share affected is unknown [S102][S105] (Med; inference from documented restrictions). Account ownership is 50.2% in PH and 56.3% in ID against 88.7 to 91.8% in MY and TH [S115] (Med; population-level; single wave). Indonesian game top-up runs mainly through e-wallets (ShopeePay 45%) [prior: S122] (Med).
   - **Recommendation:**
     - Make every core SKU a consumable or one-off purchase (continues, boosters, ad removal), so every rail in every market can complete it. Treat any subscription (for example an ad-skip pass, which the jam leader sells [S24], Low) as an optional add-on, never the only route to an entitlement. (**design inference** from the rail restrictions.)
     - Use Play billing as the single integration; it already exposes each market's local rails, so per-market variance lives in the store, not in the game's flow.
     - Price ladders per market from soft-launch purchase data; no player-level spend or payer-rate data exists for any of the five (declared gap).
   - **Constraint (Q10):** VN requires providers to accept only lawful payment methods [S122] (Med). Digital-service VAT applies in VN (10%), PH (12%), TH (7%) and MY (8% service tax); who collects for in-app sales is confirmed only for TH, where Apple and Google are named platforms [S139][S146][S159][S176] (Med). Confirm with local counsel before launch.
   - **Validation:** soft-launch Play Console purchase data by market: payment-method mix, checkout abandonment, and payer conversion for consumable vs subscription SKUs, with PH and MY watched for cash and FPX attempts on non-consumable SKUs.
   - **Confidence:** Medium for the rail inventory and subscription restrictions; Low for the SKU-mix recommendation (inference; share of affected players unknown).
   > Open question (QA flag 12), deferred to /review-research panel: whether F6 stands as its own Flow Topology finding or folds into F5. If it folds, retire the ID rather than renumber it (coverage contract).
```
Replace with:
```text
6. **F6 — Market-switched purchase path: retired at peer review (2026-12-16) and folded into F5 and F7. The ID is kept and never reused.**
   - **Why retired:** the evidence stands and is among the best-sourced in the study: five official Google Play payment pages read in full [S101][S102][S103][S104][S105], and Findex [S115]. The standalone lever does not: F6 placed the per-market variance "in the store, not in the game's flow", so the build owns no per-market path this finding could change. It is not marked `Unsupported`, because it is neither ungrounded nor a surface tweak.
   - **Where its content went:** the consumable and one-off SKU rule, the subscription restrictions, the purchase-data validation and the per-market price ladder to **F5**; the per-market rails, the carrier-billing limits, the gift-card changes, account ownership, VN's lawful-payment duty and the digital-service VAT lines to **F7**'s market modules.
   - **For a citing PRD:** record F6 in §2.1 as `Retired upstream` ("peer review folded F6 into F5 and F7, 2026-12-16"), and dispose of the content through F5 and F7.
```

61. **Target:** `SYNTHESIS.md`. F7, headline.

Original (`SYNTHESIS.md`):
```text
7. **F7 — Launch as a sequence of per-market flow modules: one core build, with publisher, age-control, classification and language paths added market by market.**
```
Replace with:
```text
7. **F7 — Launch as a sequence of per-market flow modules: one core build, with publisher, age-control, classification, payment and language paths added market by market.**
```

62. **Target:** `SYNTHESIS.md`. F7, VN module (VN High labels annotated, not lowered; rails, lawful-payment duty and VAT folded from F6).

Original (`SYNTHESIS.md`):
```text
     - **VN:** a publisher path. Cross-border provision is prohibited, so entry needs a Vietnamese enterprise or a licensed publisher [S122][S125][S126] (High); a certificate plus a per-title release notification [S122][S123][S125] (High); a server in Vietnam, player registration with name, date of birth and phone authentication [S122][S127] (Med); an **under-18 playtime control** (60 min/day per game, warnings every 30 minutes, offline games included) [S127][S130] (High); a PDP cross-border filing [S136] (Med; snippet-only); Vietnamese UI with font coverage QA [S73][S74] (Med; vendor). VN download context: 329M game downloads, but *Block Blast!* outside the Q1 2025 top 10 and no "Puzzle | Block" subgenre rank [S10] (Med; modelled), while a VN-published *Block Blast!* listing rose fastest in SEA in Q1 2026 [S5] (Med; single-title).
```
Replace with:
```text
     - **VN:** a publisher path. Cross-border provision is prohibited, so entry needs a Vietnamese enterprise or a licensed publisher [S122][S125][S126] (High: one law-firm summary read in full, corroborated by snippet-only sources; decree text not opened); a certificate plus a per-title release notification [S122][S123][S125] (High); a server in Vietnam, player registration with name, date of birth and phone authentication [S122][S127] (Med); an **under-18 playtime control** (60 min/day per game, warnings every 30 minutes, offline games included) [S127][S130] (High: one press report read in full, corroborated by a snippet-only report; decree text not opened); a PDP cross-border filing [S136] (Med; snippet-only); Vietnamese UI with font coverage QA [S73][S74] (Med; vendor); payment: cards incl. Napas, Play balance and gift cards, carrier billing on MobiFone and Vinaphone (no Viettel), MoMo, ShopeePay, ZaloPay and VTC Pay [S103] (Med, single-source cap), lawful payment methods only [S122] (Med), and 10% VAT on foreign digital services [S139] (Med). VN download context: 329M game downloads, but *Block Blast!* outside the Q1 2025 top 10 and no "Puzzle | Block" subgenre rank [S10] (Med; modelled), while a VN-published *Block Blast!* listing rose fastest in SEA in Q1 2026 [S5] (Med; single-title).
```

63. **Target:** `SYNTHESIS.md`. F7, ID module (rails folded from F6).

Original (`SYNTHESIS.md`):
```text
     - **ID:** a classification path. PSE registration and per-game IGRS self-classification before marketing, re-classification on monetization or ad changes [prior: S168] (High); PP Tunas scope for games "likely to be used or accessed by Children", with a stated minimum age and age-banded account limits [S185] (High for the text; compliance window in conflict, see Theme 8); IGRS-via-IARC on Google Play unconfirmed [S195][S197] (Med).
```
Replace with:
```text
     - **ID:** a classification path. PSE registration and per-game IGRS self-classification before marketing, re-classification on monetization or ad changes [prior: S168] (High); PP Tunas scope for games "likely to be used or accessed by Children", with a stated minimum age and age-banded account limits [S185] (High for the text; compliance window in conflict, see Theme 8); IGRS-via-IARC on Google Play unconfirmed [S195][S197] (Med); payment: cards, carrier billing on five operators, Dana, Doku, GoPay, OVO and ShopeePay, gift cards, cash at Alfamart/Indomaret, VA transfer and QRIS [S101] (Med), with ShopeePay 45% of game top-up e-wallet use [prior: S122] (Med) and account ownership at 56.3% [S115] (Med).
```

64. **Target:** `SYNTHESIS.md`. F7, TH module (rails and VAT folded from F6).

Original (`SYNTHESIS.md`):
```text
     - **TH:** a language path. Thai UI per vendor guidance and the lowest English score of the four [S73][S71] (Med); Thai script line-height and word-segmentation QA [S74] (Med; snippet-only). No game licence in force found (**absence not confirmed**) [S152].
```
Replace with:
```text
     - **TH:** a language path. Thai UI per vendor guidance and the lowest English score of the four [S73][S71] (Med); Thai script line-height and word-segmentation QA [S74] (Med; snippet-only). No game licence in force found (**absence not confirmed**) [S152]. Payment: cards, carrier billing on AIS, DTAC and TrueMoveH, PromptPay QR, LINE Pay, ShopeePay and TrueMoney, and PayPal; Play gift cards not sold since 2021 [S104] (Med); 7% VAT, with Apple and Google named as the platforms that pay it [S159] (Med).
```

65. **Target:** `SYNTHESIS.md`. F7, MY module (rails and tax folded from F6).

Original (`SYNTHESIS.md`):
```text
     - **MY:** a bilingual path. Malay + English [S73] (Med; vendor); ONSA in force with game scope unaddressed and a draft gaming Sub-Code [S162][S168] (High for in-force date; Med otherwise).
```
Replace with:
```text
     - **MY:** a bilingual path. Malay + English [S73] (Med; vendor); ONSA in force with game scope unaddressed and a draft gaming Sub-Code [S162][S168] (High for in-force date; Med otherwise). Payment: cards, carrier billing on five operators, Boost, Touch 'n Go and ShopeePay; FPX and 7-Eleven cash, neither usable for subscriptions; Play gift cards and prepaid balance expired on 1 Feb 2026 [S105] (Med); 8% service tax [S176] (Med).
```

66. **Target:** `SYNTHESIS.md`. F7, PH module (Skeptic: "fewest modules" reads as "lightest market"; rails folded from F6).

Original (`SYNTHESIS.md`):
```text
     - **PH:** the fewest modules found. English UI acceptable [S73] (Med; vendor); no game licensing or rating regime found (**absence not confirmed**) [S145] (Med); 12% VAT registration [S146] (Med). Soft-launch practice names PH for technical tests (Med; single-title; 2018) [S30] and, with ID, for ad-tolerance tests (Low) [S31]; a contrary report says PH CPI rose 88% in a year (Low) [S32].
```
Replace with:
```text
     - **PH:** the fewest modules found, with **absence not confirmed** (officialgazette.gov.ph, lawphil.net and RA 11930 not checked), so this does not show PH is the lightest market. English UI acceptable [S73] (Med; vendor); no game licensing or rating regime found (**absence not confirmed**) [S145] (Med); 12% VAT registration [S146] (Med); payment: cards, carrier billing on Dito, Smart and Sun (Globe not for new subscriptions), GCash, PayMaya and ShopeePay, PayPal, and cash at 7-Eleven/ECPay (not usable for subscriptions); no gift cards [S102] (Med); account ownership 50.2% [S115] (Med). Soft-launch practice names PH for technical tests (Med; single-title; 2018) [S30] and, with ID, for ad-tolerance tests (Low) [S31]; a contrary report says PH CPI rose 88% in a year (Low) [S32].
```

67. **Target:** `SYNTHESIS.md`. F7, market economics (resolves the Q8 over-claim) plus a new line for the rail limits common to four markets.

Original (`SYNTHESIS.md`):
```text
     - **Market economics, for weighing the modules:** downloads ID 870M > PH 366M > VN 329M > TH 180M > MY 129M; IAP TH $162M > ID $118M > MY $103M > PH $73M > VN $71M [S10] (Med; one Sensor Tower dataset; modelled; all-genre). The block subgenre ranked in the download top 10 in TH, ID and PH [S10].
```
Replace with:
```text
     - **Market economics, for weighing the modules:** downloads ID 870M > PH 366M > VN 329M > TH 180M > MY 129M; IAP TH $162M > ID $118M > MY $103M > PH $73M > VN $71M [S10] (Med; one Sensor Tower dataset; modelled; all-genre). The block subgenre ranked in the download top 10 in TH, ID and PH [S10]. Interstitial eCPM peaks (Dec 2024): ID US$3.02, MY US$2.33, VN US$1.51 [prior: S106] (Med; vendor-sourced; not market-representative); TH US$2.55 in January [S99] (Low; snippet-only); no PH figure of any format.
     - **Rails common to PH, VN, TH and MY:** carrier billing works only in the Play Store app on SIM slot 1, and "prepaid mobile numbers may not be supported"; ShopeePay is the only e-wallet listed in all four, GrabPay in none [S102][S103][S104][S105] (Med). No prepaid-share figure exists in the corpus.
```

68. **Target:** `SYNTHESIS.md`. F7, VN recommendation (cross-reference to F4's session end).

Original (`SYNTHESIS.md`):
```text
     - Treat VN as a partner decision, not a localization task: it is the only market where the release path itself (who publishes) changes, and its playtime control and phone authentication add flow that no other market requires.
```
Replace with:
```text
     - Treat VN as a partner decision, not a localization task: it is the only market where the release path itself (who publishes) changes, and its playtime control and phone authentication add flow that no other market requires. The playtime control is also the forcing constraint for F4's session-end design.
```

69. **Target:** `SYNTHESIS.md`. F7, new recommendation on rails as a per-market QA step (folded from F6).

Insert after (`SYNTHESIS.md`):
```text
     - Put the ID classification step before any ID marketing, and settle F5's monetization architecture before it, because a later change re-triggers classification [prior: S168].
```
Insert:
```text
     - Record each market's rails in its module and check in soft launch that every core SKU (F5) completes on them. Rails differ in every market and change (MY's gift-card expiry), so this is a per-market QA step, not a per-market build. (**design inference.**)
```

70. **Target:** `SYNTHESIS.md`. F7, Validation.

Original (`SYNTHESIS.md`):
```text
   - **Validation:** counsel review per market (VN publisher route and G-class; ID PSE, IGRS and PP Tunas scope; MY ONSA scope); a soft launch in the first market(s) chosen by the user, measuring D1, D7, ad tolerance (rewarded opt-in rate, interstitial-driven churn) and own eCPM; store listing experiments for localized vs English listings in MY and PH, and localized listings in TH and VN, on store conversion.
```
Replace with:
```text
   - **Validation:** counsel review per market (VN publisher route and G-class; ID PSE, IGRS and PP Tunas scope; MY ONSA scope); a soft launch in the first market(s) chosen by the user, measuring D1, D7, ad tolerance (rewarded opt-in rate, interstitial-driven churn) and own eCPM; store listing experiments for localized vs English listings in MY and PH, and localized listings in TH and VN, on store conversion; Play Console payment-method mix per market (read with F5).
```

71. **Target:** `SYNTHESIS.md`. F7, Confidence.

Original (`SYNTHESIS.md`):
```text
   - **Confidence:** Medium for the module inventory (official store pages, primary or law-firm legal summaries, named data firms; VN and ID core rules High). Low for any sequencing, which is design inference. Q6 rests on one Sensor Tower dataset.
```
Replace with:
```text
   - **Confidence:** Medium for the module inventory (official store pages, primary or law-firm legal summaries, named data firms; VN and ID core rules High, the VN ones on one full read with snippet corroboration). Low for any sequencing, which is design inference. Q6 rests on one Sensor Tower dataset.
```

72. **Target:** `SYNTHESIS.md`. F8, Evidence (Skeptic: re-anchor on the slow tail; $/GB in absolute context; 2017 figure labelled as an admitted exception).

Original (`SYNTHESIS.md`):
```text
   - **Evidence:** over 60% of SEA smartphones shipped are below US$200, with memory and storage over 30% of their bill of materials; the sub-US$200 tier is shrinking but remains the bulk of volume [S87][S88][S89] (Med; snippet-only; two firms for direction). In Indonesia more than half of Q3 2025 shipments were entry-level [prior: S147][prior: S148] (High for 2025). PH (56.31 Mbps) and ID (59.18 Mbps) are the slowest of the five, and PH data is the dearest (US$0.59/GB) [S90][S94] (Med). Android carries about 88% of PH traffic [S84] (Med; snippet-only). Each +6 MB correlated with -1% install conversion, more in emerging markets; Play Asset Delivery stages assets as install-time, fast-follow or on-demand [prior: S160][prior: S161] (Med; global proxy; 2017; correlation only).
```
Replace with:
```text
   - **Evidence:** over 60% of SEA smartphones shipped are below US$200, with memory and storage over 30% of their bill of materials; the sub-US$200 tier is shrinking but remains the bulk of volume [S87][S88][S89] (Med; snippet-only; two firms for direction; shipments, not the installed base). In Indonesia more than half of Q3 2025 shipments were entry-level [prior: S147][prior: S148] (High for 2025). PH (56.31 Mbps) and ID (59.18 Mbps) have the slowest medians of the five [S90] (Med; self-initiated Speedtest results), and the slow tail is the binding case: Indonesia's Speedtest Intelligence median was 30.5 Mbps in Q2 2025, with the 10th-percentile user at 5.69 Mbps [prior: S152] (Med). Data is cheap everywhere in the five; PH is the highest at US$0.59/GB [S94] (Med). Android carries about 88% of PH traffic [S84] (Med; snippet-only). Each +6 MB correlated with -1% install conversion, more in emerging markets; Play Asset Delivery stages assets as install-time, fast-follow or on-demand [prior: S160][prior: S161] (Med; global proxy; correlation only; 2017 data, outside the window and admitted as the only quantitative size-to-conversion link in either study; measured on apps under 100 MB).
```

73. **Target:** `SYNTHESIS.md`. F8, Confidence.

Original (`SYNTHESIS.md`):
```text
   - **Confidence:** Medium for the device and network envelope; Low for any specific size threshold (global proxy, 2017).
```
Replace with:
```text
   - **Confidence:** Medium for the device and network envelope; Low for any specific size threshold (global proxy, 2017, outside the window).
```

74. **Target:** `SYNTHESIS.md`. Cross-implication rules: F6 removed from the opening and from rule 5; F4 added to rule 2; rules 6 and 7 added (ruling 4).

Original (`SYNTHESIS.md`):
```text
**Cross-implication rules.** The target audience and age rating are product decisions for the user and are not yet made, so the Q10 constraints in F2, F3, F5, F6 and F7 are conditional on them. (1) If the game's art, rating or ads make children a likely audience, PP Tunas scope in ID (games "likely to be used or accessed by Children", with a minimum-age statement, no profiling and age-banded account limits) [S185], Google Play Families policy (certified ad SDKs, no interest-based ads, a neutral age screen) [S181] and the draft MY Sub-Code [S168] all apply together; contextual ads then become the default for unknown-age players, which may lower the eCPM F5 relies on (**design inference**; no source measures the effect). (2) VN's under-18 playtime cap applies to every class of game including offline ones [S127][S130], so F2's pacing and F3's easing must work inside a 60-minute daily ceiling for VN minors, and the date-of-birth collection and phone authentication VN already requires [S122][S127] is what such a control would read (**design inference**). (3) TH treats anyone under 20 as a minor for data consent [S157], which widens the age band any consent flow covers. (4) ID's re-classification trigger [prior: S168] couples F5 to F7: every monetization or ad change after the ID release is a compliance event, so F5 should be settled before ID launch. (5) F3 owns the piece generator; F4 applies it to the first session. F6 owns how a purchase completes; F5 owns where the purchase is offered.
```
Replace with:
```text
**Cross-implication rules.** The target audience and age rating are product decisions for the user and are not yet made, so the Q10 constraints in F2, F3, F4, F5 and F7 are conditional on them. (1) If the game's art, rating or ads make children a likely audience, PP Tunas scope in ID (games "likely to be used or accessed by Children", with a minimum-age statement, no profiling and age-banded account limits) [S185], Google Play Families policy (certified ad SDKs, no interest-based ads, a neutral age screen) [S181] and the draft MY Sub-Code [S168] all apply together; contextual ads then become the default for unknown-age players, which may lower the eCPM F5 relies on (**design inference**; no source measures the effect). (2) VN's under-18 playtime cap applies to every class of game including offline ones [S127][S130], so F2's pacing, F3's easing and F4's session end must work inside a 60-minute daily ceiling for VN minors, and the date-of-birth collection and phone authentication VN already requires [S122][S127] is what such a control would read (**design inference**). (3) TH treats anyone under 20 as a minor for data consent [S157], which widens the age band any consent flow covers. (4) ID's re-classification trigger [prior: S168] couples F5 to F7: every monetization or ad change after the ID release is a compliance event, so F5 should be settled before ID launch. (5) F3 owns the piece generator; F4 applies it to the first session. F5 owns where a purchase is offered and which SKU types exist; F7 records which rails complete it per market. (6) F3's easing and F5's failure-node revenue trade against each other. Easing lowers how often players reach the node F5 sells into, and S38's revenue gain came through more play and gate purchases, not through difficulty-relief spending, which fell [S38]. The weighted vs uniform generator A/B therefore reads fail-offer uptake, rewarded-continue uptake and ARPDAU alongside D7. (7) If the build removes timed gates (F2) and eases failure (F3), its IAP depends on the failure node, and the revenue effect of easing under that model is untested. Whether to add a sink that is not failure (a progress-linked purchase such as a meta step, or ad removal) is a product decision for the user; the evidence shows only that S38's gain did not come from the failure-type purchase (**design inference**).
```

**Evidence gaps and Gaps & caveats**

75. **Target:** `SYNTHESIS.md`. Evidence gaps, first row (Domain Expert missing topics; the S68 check comes first, without restating the quarantined claim).

Original (`SYNTHESIS.md`):
```text
| First-party observation of block-puzzle loops, meta and FTUE (*Block Blast!* Classic and Adventure, Woodoku, Blockudoku, Color Block Jam, ColorBlock: Combo Blast): tray rules, scoring and combos, game-over and continue flow, ad and IAP placement, first-session steps | Q2, Q3, Q4 | Follow-up **benchmark** study (`/new-research --type benchmark`); gallery-sourced where the titles are mobile-only, Chrome where a free web build exists; no purchases | n/a (public products) | Flow write-ups per title; verifies the weak S68 placement claims |
```
Replace with:
```text
| First-party observation of block-puzzle loops, meta and FTUE (*Block Blast!* Classic and Adventure, Woodoku, Blockudoku, Color Block Jam, ColorBlock: Combo Blast): tray rules, scoring and combos, the no-valid-move game-over rule and continue flow, ad and IAP placement (the category leader's game-over placement first, for F5), first-session and session-end steps | Q2, Q3, Q4 | Follow-up **benchmark** study (`/new-research --type benchmark`); gallery-sourced where the titles are mobile-only, Chrome where a free web build exists; no purchases | n/a (public products) | Flow write-ups per title; verifies the weak S68 placement claims |
```

76. **Target:** `SYNTHESIS.md`. Evidence gaps, generator row (fairness and solvability; rule 6 metrics).

Original (`SYNTHESIS.md`):
```text
| Weighted vs uniform piece generation; endless-only vs endless + level mode | Q2, Q4, Q12 | Prototype playtest, then soft-launch A/B (F1, F3) | PH, ID (proposed) | D7 (decision), D1 (floor), rounds/day, ARPDAU |
```
Replace with:
```text
| Weighted vs uniform piece generation (including perceived fairness and a solvability guarantee per tray; no peer-reviewed source found at peer review); endless-only vs endless + level mode | Q2, Q4, Q12 | Prototype playtest with fairness ratings, then soft-launch A/B (F1, F3) | PH, ID (proposed) | D7 (decision), D1 (floor), rounds/day, ARPDAU, fail-offer and rewarded-continue uptake (Cross-implication rule 6), perceived-fairness rating |
```

77. **Target:** `SYNTHESIS.md`. Evidence gaps, FTUE row (session end).

Original (`SYNTHESIS.md`):
```text
| Block-puzzle FTUE targets (time to first line clear, first-session length, D1 association) | Q4, Q12 | Moderated playtest with pre-set targets (`/new-research --type usability`) | PH, ID (proposed) | Time to first clear, first-session length, unaided rule comprehension |
```
Replace with:
```text
| Block-puzzle FTUE and session-end targets (time to first line clear, first-session length, D1 association, where sessions stop) | Q4, Q12 | Moderated playtest with pre-set targets (`/new-research --type usability`) | PH, ID (proposed) | Time to first clear, first-session length, unaided rule comprehension, session-end point |
```

78. **Target:** `SYNTHESIS.md`. `## Gaps & caveats`, single-dataset bullet (one analyst voice; AppMagic through two outlets).

Original (`SYNTHESIS.md`):
```text
- **Single-dataset register.** Each dataset counts as one source across questions. **Q6** (per-country downloads, IAP and block-subgenre ranks) rests on one Sensor Tower SEA dataset family (S8 to S12); **Q8** on TopOn H1 2025 for formats (S97) and AnyMind for countries (prior S106, S99); **Q9 account ownership** on one Findex wave (S115); **Q5 Indonesia puzzle retention** on one AppsFlyer dataset (S49) and **puzzle medians** on one GameAnalytics dataset (S63, S61); **Q7** speed, OS share and $/GB each on one dataset (Ookla, StatCounter, Cable.co.uk); Q1's global rankings and Q3's fail-offer economics on AppMagic; most of Q2's loop description and Q4's jam practice on one analyst outlet (Deconstructor of Fun, S34, S35); Q2's progress association and Q4's difficulty RCT on one game (S38).
```
Replace with:
```text
- **Single-dataset register.** Each dataset counts as one source across questions. **Q6** (per-country downloads, IAP and block-subgenre ranks) rests on one Sensor Tower SEA dataset family (S8 to S12); **Q8** on TopOn H1 2025 for formats (S97) and AnyMind for countries (prior S106, S99); **Q9 account ownership** on one Findex wave (S115); **Q5 Indonesia puzzle retention** on one AppsFlyer dataset (S49) and **puzzle medians** on one GameAnalytics dataset (S63, S61); **Q7** speed, OS share and $/GB each on one dataset (Ookla, StatCounter, Cable.co.uk); Q1's global rankings, Q3's fail-offer economics and *Block Blast!*'s ad-only status on AppMagic (S2 and S25 are two outlets for one dataset); most of Q2's loop description, Q4's jam practice and Q3's reading of Block as a mixed IAP/IAA subgenre on one analyst voice (S34 and S35 from Deconstructor of Fun and S25 from AppMagic share the author A. Demirel); Q2's progress association and Q4's difficulty RCT on one game (S38).
```

79. **Target:** `SYNTHESIS.md`. `## Gaps & caveats`, three new bullets after the last one (F6 convention and the contract gap; external references; pre-2022 empirical exceptions).

Insert after (`SYNTHESIS.md`):
```text
- **Unanswered:** Q12, by design.
```
Insert:
```text
- **F6 retired by fold, not by retraction.** Peer review (2026-12-16) folded F6 into F5 and F7 and kept its ID as a stub in `## Design implications`. The coverage contract defines `Unsupported` as its only retirement marker and has no value for a grounded finding that lost its standalone lever, so the stub is this study's convention, following the predecessor study's F6. A contract amendment adding a fold marker is recommended; until then, a Mode S check reads the F6 stub as a defined `F#`, not as silence.
- **External references.** `references.md` (R1 to R3) holds sources found at peer review. They validate labelled rationales only, are not `evidence.md` claims, and never raise a confidence label. Sources the panel saw only as search summaries or listings were not admitted.
- **Pre-2022 empirical exceptions.** S42 (2017 field experiment), S47 (2017 dissertation) and prior S160/S161 (2017 Google Play data) are admitted under PLAN's foundational exception although S42 and S160/S161 are empirical results, not constructs. Each is labelled where it is used.
```

**New file**

80. **Target:** `references.md` (new file; Domain Expert R1 to R3 as admitted under ruling 7).

Original: none (new file).
Create with:
```text
# External references: SEA casual block-puzzle games (market and design)

External sources used to validate labelled rationales in `SYNTHESIS.md`. They were found by the Domain Expert during `/review-research` (2026-12-16) and checked by the Evidence Auditor, not gathered by `/gather-evidence`, so they never went through this study's verification. None raises a confidence label, and none is cited as an `evidence.md` claim. Inline tags in the synthesis read `[ref: R#, see references.md]`.

**Admission rule (moderator ruling).** Only a source whose full text or catalogue record was actually opened is listed, and it supports only what that opened text shows. Sources seen only in search summaries or listings are not admitted (see the end of this file).

| ID | Source | Venue / type | One-line finding | URL | Read status | Supports / challenges |
|---|---|---|---|---|---|---|
| R1 | Ascarza, E., Netzer, O., & Runge, J. (2025). Personalized game design for improved user retention and monetization in freemium games. | *International Journal of Research in Marketing*, 42(4), 975-995 (peer-reviewed journal) | Published version of the working paper cited as S38. | https://doi.org/10.1016/j.ijresmar.2025.01.006 | Crossref metadata record opened (https://api.crossref.org/works/10.1016/j.ijresmar.2025.01.006) by the Domain Expert and re-checked by the Evidence Auditor: type, title, authors, journal, volume, issue, pages, date. Publisher full text not opened. | Status correction for S38 only; supports no finding. Every S38 figure in the synthesis is from the Dec 2023 working-paper text. |
| R2 | Pape, L.-D., Helmers, C., Iaria, A., Wagner, S., & Runge, J. (2025). Personalized content, engagement, and monetization in a mobile puzzle game. | *International Journal of Industrial Organization*, 98, 103128 (peer-reviewed journal) | Structural model on player-level data from one mobile puzzle game: the developer's average difficulty already roughly maximised revenue; personalising difficulty raised modelled revenue by about 71%, mostly through further spending by the largest spenders. | https://doi.org/10.1016/j.ijindorg.2024.103128 | Crossref record and RePEc abstract page (https://ideas.repec.org/a/eee/indorg/v98y2025ics0167718724000833.html) opened; full text paywalled, not read. | External validation only, for F3's caution that the revenue-positive evidence is for targeted difficulty (the form PP Tunas Art. 19 may restrict). Not support for "easing raises revenue": personalising may mean harder as well as easier. Shares an author with S38; independence not assumed. |
| R3 | Larche, C. J., Musielak, N., & Dixon, M. J. (2017). The Candy Crush Sweet Tooth: How 'near-misses' in Candy Crush increase frustration, and the urge to continue gameplay. | *Journal of Gambling Studies*, 33(2), 599-615 (peer-reviewed; online 20 Jul 2016) | Lab study of about 57 avid players: near-misses were rated the most frustrating outcome and produced a greater urge to continue than losses; purchasing was not tested. | https://doi.org/10.1007/s10899-016-9633-7 | Full text read at https://pmc.ncbi.nlm.nih.gov/articles/PMC5445157/ | External validation for F5: the failure node is a high-urge moment, which is also the ground for the paid-continue guardrail. Other format (match-3); lab, not field; does not raise F5's confidence. |

**Not admitted (seen only in search summaries, listings or blocked pages).** Zagal, Björk & Lewis (2013), "Dark patterns in the design of games" (the panel's R4: the Chalmers record was opened, but the categories and the "pay to skip" example the panel used came from search summaries); Deterding, Stenros & Montola (2020), "Against 'dark game design patterns'" (the panel's R5: search result and repository listing only); King & Delfabbro (2018), "Predatory monetization schemes in video games" (HTTP 403); ICO Age Appropriate Design Code standard 13 and the ICO 2023 games guidance (HTTP 403; UK-only); Google Play "Shrinking APKs, growing installs" (HTTP 403; already prior S160); a 2026 preprint comparing Tetris randomisers (not peer-reviewed); vendor rewarded-ad retention claims (Tapjoy, Unity, AdMob case studies; opt-in comparisons). The panel's R6 is S42, already in the corpus, and is not a new reference. The IDs R4 to R6 are not reused.
```

### Legend

- **Robust:** survives the debate as written. It maps to a Structural UX Lever and is grounded in `evidence.md`.
- **Strengthen:** valuable but flawed. One concrete action applies: narrow the claim, recalibrate confidence, add a caveat, or get corroboration. The finding keeps its `F#`.
- **Strengthen (fold):** the evidence is grounded but the finding has no standalone Structural Lever, so its content moves into other `F#`s and its ID stays as a retired stub in `## Design implications`. The ID is never reused; a citing PRD records it as `Retired upstream`.
- **Unsupported:** not grounded enough to stand, or a surface-level UI, colour, button or micro-copy tweak. It moves to `## Gaps & caveats` in the inline-bold form `**F# — <name> — Unsupported:**`, and its ID is retired, never reused.
- **Confidence Δ:** ↑ raised, ↓ lowered, unchanged. For litreview it refers to the explicit confidence label of the implication, which follows its weakest essential link. External sources (R#) never raise a label.
- **[ref: R#]:** an external source logged in `references.md`, admitted only if its full text or record was opened, and used only to validate a labelled rationale.
- **One analyst voice:** S34, S35 and the interpretive claims of S25 share an author and count as one source.

**Readiness note:** Go stands; 0 Robust, 8 Strengthen (F6 folded into F5 and F7 as a retired stub), 0 Unsupported, 80 actions; apply on approval, with the S38 corrections (actions 5, 6 and 28) landing before any PRD cites F2, F3 or F4.
