# Synthesis: Indonesian Casual Mobile Gamer Usage Behavior

- **Type:** litreview
- **Date:** 2026-12-15
- **Goal:** evidence on how Indonesian casual mobile gamers play, pay, and what they play on, as input to four build decisions for the user's own casual game: genre/concept, session and core-loop design, monetization model, and device/tech targets.
- **Evidence base:** `evidence.md` (verified claims only; refuted and weak claims are reproduced at the end and never used as findings) and `sources.md` (S1..S210, all `found`, accessed 2026-12-15). External sources used only to validate labelled rationales are in `references.md` (R1..R14).
- **Verdict:** Go. The evidence supports structural decisions on loop topology, monetization architecture, device envelope and compliance constraints. It supports genre choice only partially, and it cannot predict how a specific concept will be received (Q11, deferred).

## TL;DR

1. **Indonesia is a download market, not a revenue market.** Indonesia leads Southeast Asia on game downloads (about 41 to 45% of SEA downloads) but not on revenue. Casual sub-genres take 8 of the top 10 download slots and none of the top 4 revenue slots. Match-3 is the highest-earning casual sub-genre (#5 by IAP revenue, Q1 2025). This is a modelled estimate, Medium confidence. [S1][S2][S9][S32]
2. **Play fills idle time; reported play peaks in the evening and at weekends.** 82% of gamers play to fill free time (all-genre). In one casual-specific sample (n=170, Semarang, mostly aged 18 to 20), 52% play while waiting. 78% play mostly between 18:00 and 00:00, and Sunday play (91%) far exceeds weekday play (52 to 54%) (all-genre, one online-panel wave in which Mobile Legends dominates, so midcore play may drive the peak). Session length is known only from an APAC vendor proxy (median about 5 minutes). [S53][S57][S76][S74]

3. **Women are over-represented among players who prefer casual, puzzle and simulation games.** Two independent survey firms agree on the direction, though they measure different constructs (stated preference for casual games vs for puzzle). It is the only strong demographic signal, and it is strong for direction only. [S50][S55][S53][S54]
4. **Ads carry an estimated 55 to 70% of game revenue in markets like Indonesia, and about half of spenders spend under Rp100k.** Indonesia's best-month interstitial eCPM was about one-third of the US best month (Low confidence: one vendor network, peak to peak, different months). 52% of gamers report in-app purchases or top-up (all-genre, self-report). Read together, these figures argue against either pure model (researcher inference, not a sourced claim): ad yield per impression is lower here, and about half of spenders stay under Rp100k in total game spend. [S94][S106][S97][S98]

5. **The device floor is low.** About 77% of mobile web traffic is Android. More than half of Q3 2025 shipments were entry-level phones. Q3 2026 shipments fell 43% YoY, and in Q1 2026 buyers deferred purchases or bought used phones (that the installed base will age is an inference from this). The slowest 10% of users download at 5.69 Mbps. [S146][S147][S148][S149][S152]

6. **Regulation shapes the loop, not just the launch checklist.** Any luck-based wager mechanic pushes a game to 18+. Cash-out makes it unclassifiable. 3+/7+ games must have no chat. Monetization changes trigger re-classification. Child-protection rules (PP Tunas) have been enforceable since 28 Mar 2026. Confirm all of this with Indonesian counsel before launch. [S168][S169][S177]

## Research questions — coverage

| Q# | Question | Status | Where answered | Confidence |
|---|---|---|---|---|
| Q1 | Which casual sub-genres lead downloads and revenue; mix shift; competitive density | Partial | F1. Sub-genre ranks, not shares, for Q1 2025 only, from one dataset. Missing: Indonesian revenue shares by sub-genre, active-user splits by sub-genre, competitive density (local vs foreign publisher share per sub-genre), a comparable 2021 to 2026 series, and word/merge/idle download data. | Medium |
| Q2 | Who the casual player is | Partial | F1. Gender direction is consistent across two firms (High for direction only; Med for every figure; their "casual" constructs differ). Missing: any age, region, urban/rural or income split of casual players. | Medium |
| Q3 | Themes and localization associated with adoption | Partial | F2. Case examples and editorial awards only. Missing: measured effects of localization, religious content, or Ramadan/Lebaran spending. | Low |
| Q4 | Why they play | Partial | F3. One quantified all-genre survey (one Jakpat 2025 online-panel wave) and one small casual-specific academic sample. Missing: a peer-reviewed motivation study of Indonesian casual players. | Medium |
| Q5 | When, where, how long they play | Partial | F3. Daily play time, time-of-day and day-of-week are Indonesian self-report (all-genre, one online-panel wave). Session length is an APAC/global vendor proxy. Missing: Indonesian casual session telemetry. | Medium (when and why); Low (how long) |
| Q6 | Retention benchmarks and uninstall reasons | Partial | F4. Indonesia D1 (21%, Adjust) and SEA D1/D7/D28 (GameAnalytics, read at the primary PDF; `sources.md` S92 corrected at peer review) exist only as all-genre vendor medians from two vendors; genre splits are global only. Missing: any casual-specific Indonesia/SEA benchmark and any Indonesian uninstall-reason survey. | Low to Medium |
| Q7 | Ads vs IAP, eCPM, payer conversion, spend | Partial | F5 (headline labelled a design inference). Revenue mix (modelled), one interstitial eCPM data point, and spend brackets. Missing: rewarded/banner eCPM for Indonesia, payer conversion, ARPPU, transaction size, and ad-vs-pay attitude data after 2021 (only a 2021 vendor survey, Low). | Low to Medium |
| Q8 | Payment rails and banking access | Partial | F5 (absorbs F6, which is kept as a pointer). Rails are documented and the e-wallet brand split exists; the unbanked share is population-level only (Theme 5). Missing: a player-level split by rail, and the size of the reseller market. | Medium |
| Q9 | Device, network, install-size, offline | Partial | F7. OS, price tier, coverage and speed are well covered. Missing: RAM/storage distribution, offline-play preference, data-quota behaviour, and a per-GB data cost verified at source. | Medium |
| Q10 | Regulatory constraints | Partial | F1, F3, F5 (as constraints, per the plan's success criteria; F6's payment-feature constraint now sits in F5). Open: no published IGRS examiner standard for paid random rewards; PP Tunas and Permen Komdigi 9/2026 texts not read; IARC-to-IGRS conversion on Google Play unconfirmed; whether PP Tunas applies to a game not built for children. | High for Permen 2/2024 text; Medium for PP Tunas |
| Q11 | Reception of our specific concept | Unanswered | Deferred by design in `PLAN.md`: literature cannot predict how an unbuilt game will be received. Carried to `## Evidence gaps for primary research` (concept test, then soft-launch A/B). | n/a |

## Theme 1 — A download market with a revenue ceiling

Indonesia leads Southeast Asia on game downloads and ranked third worldwide on Google Play game downloads in 2022, yet earns far less than its volume suggests. Casual games win the download charts. Midcore games win the money.

- Indonesia held about 41% of SEA game downloads in H1 2024, and about 870M downloads (around 45% of SEA) in Q1 2025. Thailand, not Indonesia, leads SEA revenue. (confidence: Med; modelled estimate, all-genre) [S1][S32]
- In 2022, data.ai reported 3.45B game downloads in Indonesia against US$370M consumer spend. Two modelled sources describe the same high-volume, low-revenue-per-download shape; they were independent for the 2022 figure, though data.ai is now part of Sensor Tower. (confidence: Med; modelled estimate, all-genre) [S1][S9][S32]
- Store IAP revenue reached US$436M in 2025 (+4.3%) while downloads fell 7.9% to 3.02B. This excludes ads and web top-up, so it understates total spend. (confidence: Med; modelled estimate, store IAP only) [S95][S32]
- Q1 2025, Indonesia: 8 of the top 10 download sub-genres are casual, by the researcher's classification of Sensor Tower's sub-genres (Driving/Flight, Sandbox and Customization counted as casual; Sensor Tower itself reads the list as "strong appetite for fresh casual titles"). They are led by Simulator (#1), Platformer/Runner and Other Arcade. Puzzle|Block grew 194% QoQ, driven by *Block Blast!*. (confidence: Med; modelled estimate, one dataset) [S2][S3]
- Q1 2025, Indonesia: the top 4 revenue sub-genres are MOBA, 4X, realistic sports and battle royale. The casual sub-genres in the revenue top 10 are match-3 (#5), sandbox sim (#7), virtual casino (#8) and tycoon/crafting (#9). (confidence: Med; modelled estimate, gross IAP) [S2][S3]
- *Block Blast!* was #1 by downloads in Indonesia for full-year 2025 (single press source citing Sensor Tower). Higgs Games Island (domino/gaple) and Candy Crush Saga are the only casual or casino titles in the Q1 2025 revenue top 10. (confidence: Med) [S25][S2]
- Hyper- and hybrid-casual titles lead SEA download charts in Q1 2025 (chart composition, SEA proxy). (confidence: Med) [S2][S3]
- Indonesian developers hold a single-digit share of the domestic market (about 0.5 to 5% in 2025 to 2026 statements; the figures conflict). No method is stated and the figures conflict, but the direction is consistent across independent speakers. (confidence: Low; all-genre, all-platform) [S10][S11][S12][S16][S17]

**Designer's read.** Casual games already win installs here; the open question is whether a casual game can earn. Match-3 is the only casual sub-genre in the IAP top five, and Simulation|Sandbox is the only casual sub-genre in both the download and the revenue top 10. These are ranks, not shares, from one quarter of one dataset, and a rank may reflect a single incumbent title: Candy Crush Saga is the only match-3 title in the Q1 2025 game revenue top 10. Roblox is #4 by downloads and #6 by revenue, and the study did not record its Sensor Tower sub-genre. If it is Simulation|Sandbox, the Sandbox overlap describes Roblox rather than an open casual opportunity. That is an open check. Tycoon/crafting earns (#9 by revenue) but has no Indonesian download signal, and block puzzle shows download growth with no revenue signal. No source here explains why match-3 earns; the common industry reading (its long level progression gives IAP something to sell into) is an inference this study did not verify.

## Theme 2 — Who plays, and the local-life theme pattern

- A minority of Indonesian internet users play online games: 24.27% in 2025 and 28.3% in 2026 (APJII, n=8,700, random sampling). (confidence: High for direction; Med for each figure) [S47][S48][S45]
- 93 to 96% of gamers play on a phone (multi-answer item: 28% also play on PC/laptop, 16% on console); a second firm found 69% prefer a smartphone (Jan 2022). (confidence: High; Jakpat online panels, plus Vero × Decision Lab, pandemic-period, thin method) [S49][S50][S51]

- Women are over-represented in casual, puzzle and simulation play, and men in MOBA. Supporting figures:
  - Rakuten Insight 2022: 32% of women vs 8% of men prefer casual games.
  - Jakpat 2025: 69% of women prefer puzzle; Mobile Legends is played by 65% of men vs 34% of women.

  (confidence: High for direction only; Med for every figure; two independent firms whose constructs differ, stated preference for casual games vs for puzzle; online panels) [S50][S55][S53][S54]
- No free Indonesian source splits casual players by age, region or income. (confidence: Med, absence finding) [S47][S48][S50][S53][S56]
- Local, everyday-life settings recur among Indonesian download drivers and award winners:
  - *Ojol The Game*, an ojek-online driver simulation, went viral in 2024.
  - *Bus Simulator Indonesia* was on Indonesia's download-growth chart in Q1 2025.
  - The 2025 Best Made in Indonesia winner on Google Play is a match-3 built on tenun motifs.
  - The 2026 winner is a satay-selling time-management game.

  (confidence: Med; association, not causation; editorial awards are not adoption metrics) [S18][S19][S2][S26][S28]
- Against the pattern: none of the Q1 2025 top 10 games by downloads is local-themed [S2]; local developers hold about 0.5 to 5% of the market (Theme 1); Best Made in Indonesia is limited to Indonesian developers and so selects on local themes; and no source counts local-themed games that failed. (confidence: Med for the chart composition; the selection effect is a researcher reading)
- Higgs Domino's adoption is linked in trade press to familiar local card rules that need no learning. (confidence: Low; one article, no data) [S20]

**Designer's read.** The "local life" pattern is a mental-model play. A satay queue, an ojol route and a tenun pattern are schemas the player already holds, so the game spends less of its first session teaching what things are. The evidence shows these games exist and get noticed. It does not show that the theme caused adoption. Treat it as a hypothesis worth a concept test, not a law.

## Theme 3 — Interruptible play: short sessions, evening and weekend peaks

- People play to fill free time (82%) and for entertainment (82%), then stress relief (60%). Socialising (21%) and earning money (20%) are minority motives. (confidence: Med; all-genre, single survey) [S53]
- Among casual players in Semarang (n=170, mostly aged 18 to 20, convenience sample), 52% play while waiting, 27% in free time and 7% before bed. They prefer lightweight, uncomplicated, quick games. This agrees with Jakpat's all-genre "fill free time" only on the broad construct that play fills idle time; the two survey items differ. (confidence: High for the broad direction; Med for "while waiting" specifically, which is single-source, and for the exact figures) [S57][S53]
- 78% play mostly between 18:00 and 00:00. Play on Sunday (91%) and Saturday (83%) far exceeds Monday to Thursday (52 to 54%). The panel is the Jakpat 2025 wave in which Mobile Legends is played by 52% of gamers, so evening squad play in midcore games may drive the peak. On context it is in tension with the casual sample's waiting-time play above. (confidence: Med; all-genre, self-report, online panel) [S76]

- Daily online-game time among players in 2025: 1 to 2 h 34.91%, 2 to 3 h 30.30%. From 2024 the >4 h band fell from 13.52% to 8.05%. (confidence: Med; all-genre, any device, APJII random sample) [S47]
- APAC/global proxy: the median game session is about 5 min in Asia, at about 4 sessions a day and 21 to 22 min per game per day. (confidence: Med; vendor-sourced, not market-representative) [S74]
- Adjust gives an APAC *average* session of 33.14 min in 2025. Its base (top 5,000 apps, average not median) is likely midcore-skewed, so it is set aside as a casual benchmark. (confidence: Low; vendor-sourced, APAC proxy, all-genre) [S75]

**Designer's read.** The measured pattern is play that fills free and waiting time, with an evening and weekend peak in *when* people play. Session length is known only from an APAC vendor proxy (about 5 minutes). Whether evening and weekend sessions are also longer is a hypothesis, not a finding.

## Theme 4 — Retention is low everywhere, and lowest in Asia

- Southeast Asia, all genres: the median game has D1 18.28%, D7 3.33% and D28 0.82% (GameAnalytics 2025, 2024 data). Under 1 in 100 players of the median SEA game is still playing at four weeks. (confidence: Med; SEA proxy, all-genre, vendor-sourced, not market-representative) [S92]
- Indonesia, all genres: D1 is 21% in Adjust's 2026 report (data Jan 2024 to Jan 2026). This is a different vendor and client base from the GameAnalytics figures, not the same cohort. (confidence: Med; all-genre, vendor-sourced, not market-representative) [S210]
- By genre (global only): hyper-casual and hybrid-casual have the highest D1 in Adjust's data (27%, the same as Adjust's rounded all-genre average, so only the ordering is usable); action has the longest sessions but a D1 of 19%; multiplayer games have the lowest retention overall despite the longest sessions. No source gives MOBA retention for Indonesia or SEA; MOBA's lead in the region is reach and revenue, not measured retention. (confidence: Med; global proxy, vendor-sourced) [S92][S210]
- In GameAnalytics 2024, median D7 is 3.4 to 3.9% and top-quartile D1 is 26 to 28%. 75% of games keep under 3% at D28. Asia has the weakest retention of any region, and Android trails iOS. (confidence: Med; vendor-sourced, global and APAC proxy) [S74]
- Adjust (2025 data): all-genre D1 averages 27%, and hypercasual and hybrid-casual have the highest D1, also reported as 27%. Both figures appear in the primary report, so the genre lead over the average is within rounding. (confidence: Med; vendor-sourced, global proxy) [S75][S210]
- Two vendor datasets agree that D1 declined into 2024/2025 and that median D7 is single-digit. Both are SDK client bases whose mix changes year to year, which may account for part of the decline. (confidence: Med) [S74][S75]
- More than half of gaming apps are uninstalled within 30 days (Android, global). AppsFlyer attributes this partly to ads that promise more than the game delivers and to storage limits, but this is vendor interpretation, not a user survey. (confidence: Med for the rate; Low for the reasons) [S82]
- Board, card, puzzle and casino genres retain best over the medium and long term. (confidence: Med; vendor-sourced, global proxy) [S74]

## Theme 5 — Monetization: low-value ads, small spends, e-wallet rails

- In "growing markets (India, Indonesia, Brazil)" ads deliver about 55 to 70% of mobile-game revenue, vs IAP at 77 to 90% in mature markets. (confidence: Med; modelled estimate, all-genre, market group) [S94]
- Indonesia's best-month interstitial eCPM in 2024 was US$3.02, about one-third of the US best month (US$8.60). The ratio is peak to peak across different months, from one vendor network. (confidence: Med for the figure; Low for the ratio; vendor-sourced, not market-representative) [S106]
- Rewarded video has the highest eCPM, interstitial sits in the middle and banner is lowest, in every region. APAC Android rewarded is about US$8.20 vs a US average of US$15.15. (confidence: Med for ordering; Low for APAC figures; vendor-sourced) [S104][S103][S105]
- Globally, IAP-led hybrid-casual titles earn several times more than ad-dominated ones. Major studios are testing ads in markets with fewer payers. (confidence: Med; modelled estimate, global proxy) [S94]
- Jakpat 2025 (590 regular gamers):
  - 52% report in-app purchases or top-up.
  - About half of spenders are under Rp100k: 27% under Rp50k and 24% at Rp50 to 100k.

  (confidence: Med; all-genre, self-report, includes non-IAP spend) [S97][S98]
- InMobi 2021: "over two-thirds" of Indonesian players prefer watching ads to progress rather than paying. (confidence: Low; vendor-sourced, pandemic-period, no exact percentage) [S96]
- Google Play in Indonesia accepts cards, carrier billing, the e-wallets OVO, GoPay, DANA, Doku and ShopeePay, minimarket gift cards and balance, cash, and bank transfer. Telkomsel carrier billing is presented as live on Telkomsel's own pages. Its worked example adds about 31% to the item price through PMSE, VAT and a 7% service fee. (confidence: Med) [S134][S126][S127][S128][S129]
- For game top-up, Ipsos 2026 reports e-wallet brand use of ShopeePay 45%, GoPay 30%, DANA 17% and OVO 7%. (confidence: Med; only independent survey found; no n stated) [S122]
- Population-level: 56.3% of adults had a financial or mobile-money account in 2024 (Findex), so about 44% had none. (confidence: Med) [S137][S138]

## Theme 6 — The device and network envelope

- Android carries about 77% of Indonesian mobile web traffic (traffic share, not installed base). (confidence: Med) [S146]
- More than half of Q3 2025 shipments were entry-level: Omdia puts it at over half below US$200, and Counterpoint at 55% below US$150. (confidence: High; two firms) [S147][S148]
- Q3 2026 shipments fell 43% YoY, and the sub-US$150 band collapsed from 55% to 23 to 24% share. Memory costs and weaker purchasing power are cited, and consumers deferred purchases or bought used phones. (confidence: Med; single firm) [S148][S149]
- 4G availability exceeds 90% on every major island group. 5G stays urban and low (Java 6.5%). (confidence: Med; Ookla plus BPS) [S152][S153][S154]
- The median mobile download speed was 30.5 Mbps in Q2 2025, and the slowest 10% of users got 5.69 Mbps. (confidence: Med) [S152]
- Global proxy: each +6 MB of APK size correlated with −1% install conversion. In emerging markets, removing 10 MB correlated with about +2.5% conversion, and about 70% of users consider app size before downloading. Google's current documentation still cites the 6 MB figure. One developer case study found a far smaller effect. (confidence: Med for the Google data; 2017, correlation only) [S160][S161][S162]
- Play Asset Delivery and App Bundles are the documented mechanisms for staging download size: App Bundles cut size by about 20% on average, and the base download limit is 200 MB. (confidence: Med) [S161]

## Theme 7 — Regulation constrains mechanics and features

All items below are a literature summary, not legal advice. Confirm each with Indonesian counsel before launch.

- Permenkominfo 2/2024 is in force. Any individual who markets a game in Indonesia is a "Publisher". Publishers must register as a PSE via OSS and must self-classify each game before marketing it. (confidence: High; checked 2026-12-15) [S168][S169][S170]
- 3+, 7+, 13+ and 15+ ratings require no simulated or actual gambling. Play "based purely on luck or any wager", even with virtual currency only, places a game in 18+. (confidence: High for text; Med for how examiners treat gacha) [S168][S169]
- A game with luck or wager mechanics that uses money or tradable assets **and** offers cash-out cannot be classified, and so may not be marketed. The sanction is access termination. (confidence: High) [S168][S169]
- 3+ and 7+ games must have no online chat. 13+ and 15+ games may have chat only with a profanity filter. (confidence: High) [S168][S169]
- Re-classification is mandatory whenever monetization, payment features, ads or communication features change, and at least once a year. (confidence: High for text) [S168]
- Precedent: Higgs Domino Island was removed from the stores in August 2023 over slot-type turnover fed by chip reselling. The developer later disabled chip transfer. (confidence: Med) [S189][S190][S191][S192]
- No Indonesian regulation explicitly governs gacha or loot boxes. A Supreme Court portal article calls gacha disguised gambling. (confidence: Med) [S194][S168]
- PP 17/2025 (PP Tunas) has been enforceable since 28 Mar 2026 and defines a child as under 18. Reported obligations include:
  - age verification;
  - verifiable parental consent;
  - no profiling of children;
  - no nudge techniques.

  The minister said games must close chat for users under 16. (confidence: Med; PP text not read) [S169][S177][S178][S199]
- Parental consent for transactions by users under 17, and a ban on personalised ads to children, are reported but weakly sourced. (confidence: Low) [S178][S179]

## Design implications

Each implication names the Structural Lever(s) it moves, per `PLAN.md`'s success criteria. Regulatory findings (Q10) appear as constraints inside implications, never as standalone items.

1. **F1 — Genre architecture: a hybrid-casual game, meaning an instant puzzle or light-simulation core with a progression or meta layer; not a pure ad-funded hyper-casual business, and not a casino game.**
   - **Lever:** Core Interaction Paradigm; Cognitive Load.
   - **Evidence:**
     - Casual sub-genres take 8 of the top 10 download slots in Q1 2025 (researcher's classification of Sensor Tower's sub-genres). Only match-3, sandbox sim, virtual casino and tycoon reach the revenue top 10, ranked by gross IAP [S2][S3]. These are ranks, not shares, from one dataset for one quarter, and a rank may reflect one incumbent title (Candy Crush Saga for match-3; *Block Blast!* for block-puzzle download growth). Roblox's sub-genre is an open check (Theme 1).
     - Puzzle, board and card retain best over the medium term (global proxy) [S74].
     - Hyper- and hybrid-casual titles lead SEA download charts (Q1 2025, SEA proxy) [S2][S3]. Adjust ranks them highest on D1 globally, at 27%, which equals its rounded all-genre average, so only the ordering is usable [S210].
     - Hybrid monetization (IAP plus ads) in Asia rose from about 8% of gaming apps in 2023 to about 26 to 27% in Q1 2025 (Low; APAC proxy, vendor-sourced, snippet-only) [S30][S31].
     - Women are over-represented among players who prefer puzzle and simulation (direction only; constructs differ) [S50][S55][S53].
   - **Recommendation:**
     - Choose a core mechanic from block or match puzzle or sandbox-style light simulation, the casual sub-genres with a download or revenue rank in Q1 2025.
     - Wrap it in a progression or meta layer (levels, a meta-layer to build or decorate) that IAP can be sold into. This is a hypothesis inferred from match-3's revenue rank, not a finding; test it in soft launch.
     - Do not build a pure ad-funded hyper-casual business. This is a design inference, not an `evidence.md` claim. The gross-IAP ranks above cannot judge an ad-funded genre in a market where ads carry an estimated 55 to 70% of revenue [S94], so they are not the argument. The argument is that the pure hyper-casual model depends on a paid-UA testing pipeline a solo developer does not have, and that ad yield here is lower than in the markets where that model was built (interstitial eCPM about one-third of the US, Low) [S106]. External global-proxy industry sources report hyper-casual's commercial decline and the shift to hybrid-casual [ref: R6, R7, R8, see references.md]. UA and CPI are outside this study's scope, so the clause stays Low.
     - Puzzle is the most contested hybrid-casual segment globally [ref: R6, R9, see references.md], and competitive density in Indonesia is unmeasured (Q1). Differentiation (F2) is what makes the segment enterable.
   - **Constraint (Q10):** rule out domino/gaple/casino formats despite their revenue rank. Any chance-wager mechanic forces 18+ [S168]. Transferable chips are the exact mechanic that got Higgs Domino removed from the stores [S189][S190]. Confirm with Indonesian counsel before launch.
   - **Confidence:** split. Medium for the puzzle or light-sim core (one modelled dataset, one quarter). High for the casino and wager exclusion as a constraint (Permen 2/2024 text). Low for the pure hyper-casual exclusion and for the progression layer, both inferences.

2. **F2 — Mental-model transfer: set the proven mechanic inside an everyday Indonesian schema (a hypothesis to concept-test).**
   - **Lever:** Cognitive Load & Mental Models, for simulation and time-management cores. F4 owns the onboarding sequence (order, gates, first reward); F2 owns the content of the world the player onboards into.
   - **Evidence:** *Ojol The Game* went viral in 2024 [S18][S19]; *Bus Simulator Indonesia* was on Indonesia's download-growth chart in Q1 2025 [S2]; the tenun match-3 and the satay time-manager won Google Play's Best Made in Indonesia in 2025 and 2026 [S26][S28]. Higgs Domino's appeal is linked to rules players already know [S20] (Low). Against this: none of the Q1 2025 top 10 games by downloads is local-themed [S2]; local developers hold about 0.5 to 5% of the domestic market [S10][S11][S12][S16][S17]; the award is limited to Indonesian developers and so selects on local themes; and no source counts local-themed games that failed. External media research on cultural and genre proximity describes the same "shared genre structure, local content" preference, measured as appeal and selection, not comprehension [ref: R5, see references.md].
   - **Recommendation:**
     - Keep the mechanic global-proven and the skin local.
     - For a simulation or time-management core, a familiar setting (street food stall, ojol route, warung, market) may let players predict what objects do before the tutorial says so. This is an untested hypothesis. For abstract cores (match-3, block puzzle) the theme is unlikely to change rule comprehension, so there it works as appeal, not onboarding.
     - Concept-test the local skin against a neutral skin, with a pass/fail threshold fixed in the test plan before fielding, and sample outside Java, since proximity effects differ by region and class within a nation [ref: R5].
     - Possible side benefit (researcher inference): a local theme may make editorial featuring such as Best Made in Indonesia more reachable, an acquisition channel that costs no UA money.
   - **Confidence:** Low. The evidence is cases and editorial picks, not measured effects. It is the first thing to concept-test (see Evidence gaps).

3. **F3 — Interruptible micro-session loop, with an optional, systemic depth layer defaulted to the evening and weekend windows.**
   - **Lever:** Flow Topology; Time-to-Aha.
   - **Evidence:**
     - 82% of gamers play to fill free time (all-genre, one Jakpat 2025 online-panel wave) [S53]. In one casual sample (n=170, one city, mostly aged 18 to 20, convenience), 52% play while waiting and 7% before bed [S57].
     - Players prefer quick, lightweight games [S57].
     - Median sessions in Asia are about 5 min (GameAnalytics proxy) [S74]. Adjust's APAC average of 33.14 min is set aside: it averages the top 5,000 apps and is likely midcore-skewed (Low) [S75].
     - 78% play mostly from 18:00 to 00:00, and weekend play is far above weekday play [S76]. This is all-genre data from the same Jakpat wave, in which Mobile Legends is played by 52%, so midcore squad play may drive it. On context it is in tension with the casual sample's waiting-time play.
   - **Recommendation:**
     - Make the atomic unit (one level or one order cycle) completable inside a few minutes.
     - Persist state on every action so an interruption costs nothing.
     - Add a longer, optional depth layer (a meta build, a weekly challenge). Make it systemic, generated from existing content, rather than authored live-ops that a solo developer would have to staff at peak hours (researcher inference). Keep it optional and never a gate.
     - Default any timed content to the evening and weekend windows in which Indonesian phone gamers of all genres report playing. This is a reach default, not a finding about casual players; replace it with soft-launch telemetry. Whether evening and weekend sessions are longer is not measured.
     - Prefer low-punishment failure states. Stress relief is a reported motive (60%, all-genre) [S53], and fail-walls placed to sell continues work against it (researcher inference; see F5). External research on casual play and stress points the same way [ref: R2, R13, see references.md; supportive only].
   - **Constraint (Q10):** if social features are added, a 3+/7+ rating forbids chat, and 13+/15+ requires filtered chat [S168]. PP Tunas reportedly requires chat closed for under-16s [S177]. Prefer non-chat social mechanics such as asynchronous gifting or leaderboards. Re-confirm leaderboards with counsel. If children are likely users, the reported PP Tunas ban on nudge techniques (Med; PP text not read) [S169][S178][S199] applies to how the depth layer and timed content are prompted.
   - **Confidence:** Medium for the micro-session core and the idle-time context. Low for session length (proxy only). Low for the evening and weekend depth layer and the timing of timed content.

4. **F4 — Front-loaded first-session value, judged at soft launch against a regional retention benchmark.**
   - **Lever:** Time-to-Aha; Flow Topology.
   - **Evidence:**
     - Median D7 is single-digit and declined into 2024/2025 in two vendor datasets [S74][S75]. Vendor client-base mix changes year to year and may drive part of that decline.
     - Asia retains worst [S74].
     - GameAnalytics puts the median SEA game at D1 18.28%, D7 3.33% and D28 0.82% (all-genre) [S92]. Separately, Adjust puts Indonesia's all-genre D1 at 21% [S210]. These come from different vendors and are not one cohort.
     - More than half of gaming apps are uninstalled within 30 days [S82].
     - Vendor reading links day-1 uninstalls to a gap between the ad's promise and the game [S82] (Low: vendor interpretation, not a user survey).
   - **Recommendation:**
     - Put the core mechanic in the player's hands in the first session, before any account, permission or download gate.
     - Make the first reward land inside the first session.
     - Make the store and ad creative show the actual core loop.
     - Defer asset downloads that are not needed for the first session (see F7).
     - These four are standard practice in any market, and none was tested by these sources. What the Indonesian and SEA evidence adds is the gate: at soft launch, judge the loop on D7 as the decision metric, with D1 as a floor, against the SEA median D7 of 3.33% and the Indonesia all-genre D1 of 21%. External retention-prediction research finds that first-session data predicts later retention poorly and first-week data far better [ref: R10, see references.md; single-title study].
   - **Confidence:** Low to Medium. Benchmarks are all-genre vendor data and global or APAC proxies, not Indonesian casual data.

5. **F5 — Monetization architecture fixed before classification: no paid randomness, rewarded ads as opt-in nodes that add value, and an IAP price ladder set from soft-launch data (design inference).**
   - **Lever:** Flow Topology (where ads and IAP sit in the loop, and the purchase path from intent to entitlement); Core Interaction Paradigm (opt-in rewarded vs forced interstitial).
   - **Status of the headline:** a design inference from S94, S97 and S106. `evidence.md` quarantines "A hybrid model ... is the default for a casual game in Indonesia" as inference, not evidence, and that ruling stands for the market claim. The hybrid direction is consistent with in-corpus APAC data (Low) [S30][S31] and with external global industry data [ref: R6, R7, R8, see references.md]. Neither raises the confidence.
   - **Evidence:**
     - Ads deliver an estimated 55 to 70% of revenue in markets like Indonesia (modelled, market group) [S94].
     - Indonesia's best-month interstitial eCPM was about one-third of the US best month (Low: one vendor network, peak to peak, different months) [S106].
     - Rewarded is the highest-paying format in global and APAC vendor data (no Indonesian format-level data) [S104][S103].
     - 52% of gamers report in-app purchases or top-up, and about half of spenders are under Rp100k in total game spend, which includes non-IAP items (all-genre, self-report, one Jakpat 2025 wave in which Mobile Legends is played by 52%) [S97][S98]. No transaction-size data exists.
     - The same source that puts ads at 55 to 70% also reports that IAP-led hybrid-casual titles out-earn ad-dominated ones globally, and that major studios are testing ads in markets with fewer payers [S94]. The evidence cuts both ways.
     - A 2021 vendor survey says most Indonesian players prefer watching ads to paying [S96] (Low; pandemic-period; no ad-vs-pay attitude data after 2021).
     - Absorbed from F6: Google Play in Indonesia already carries e-wallets, carrier billing and minimarket gift cards [S134][S135]. Telkomsel carrier billing adds about 31% to the item price in its worked example [S126]; part of that is PMSE and VAT, which may apply on any rail (inference from [S204][S205][S206]).
   - **Recommendation:**
     - Sell progression and convenience, not chance: no paid random rewards and no transferable currency.
     - Design rewarded-ad placements as player-chosen loop nodes that add value (double reward, bonus content, an extra move). Avoid rescue-type nodes that sell an exit from engineered failure: they work against the stress-relief motive (F3), and they may count as a nudge under PP Tunas if children are likely users.
     - Keep forced interstitials rare and away from the first session (F4).
     - Offer IAP on a price ladder: low entry tiers for conversion and at least one high-value tier (a bundle or pass) for a concentrated payer tail. Set the tier prices from soft-launch purchase data, net of rail fees and tax. The high tier rests on one external vendor figure for SEA payer concentration [ref: R7, see references.md], so it is a labelled rationale, not a finding.
     - Absorbed from F6: sell through Google Play billing, which exposes the local rails, and never make a card the only route to purchase.
   - **Constraint (Q10):** paid random rewards are a grey zone with no published examiner standard. Luck or wager play that uses money or tradable assets *and* offers cash-out makes the game unclassifiable [S168]; transferable currency with a real-money resale market is the mechanic behind the Higgs Domino removal [S189][S190]. Every change to monetization, ads or payment features triggers re-classification [S168], so settle the model before wide launch and batch later monetization changes into planned re-classifications. The cost of a re-classification is not measured, and whether a soft launch in Indonesia itself needs classification should be confirmed with counsel. Reported PP Tunas rules on parental consent for under-17 transactions and on personalised ads [S178][S179] point the same way: if the target rating includes children, use contextual ads and gate purchases. External loot-box research and the global regulatory direction support avoiding paid randomness [ref: R11, R12, see references.md]. Confirm with Indonesian counsel before launch.
   - **Confidence:** Low to Medium for the revenue mix and pricing: eCPM and spend figures are vendor or all-genre, and there is no Indonesian payer-conversion or transaction-size data. The Q10 constraint keeps its Theme 7 labels: High for the cash-out test and the re-classification trigger (Permen 2/2024 text); Med for how examiners treat paid randomness and for the Higgs precedent.

6. **F6 — Purchase-path topology on local rails (folded into F5).** Peer review (2026-12-15) found the content grounded (rails Med) but of low standalone leverage for a Google-Play-only build, where Play billing exposing the local rails is the platform default. Its decision-bearing content (rail fees and tax compress net revenue per tier; never card-only) now sits in F5's evidence and recommendation. Lever: Flow Topology, through F5. The ID is kept, not retired: a PRD disposes of F6 as `Adopted` through F5's slice, or as `Rejected`. The unbanked share (about 44% of adults, population-level) stays in Theme 5. Selling currency off-store is recorded as a deferred decision in `## Gaps & caveats`, not as a finding.

7. **F7 — Low-end, small-first-download, interruption-tolerant technical architecture.**
   - **Lever:** Time-to-Aha (download size and first-load time before first value); Flow Topology (interruption and reconnect state transitions).
   - **Evidence:**
     - More than half of Q3 2025 shipments were entry-level [S147][S148].
     - Q3 2026 shipments fell 43% YoY, the sub-US$150 share fell from 55% to 23 to 24%, and in Q1 2026 buyers deferred purchases or bought used phones [S148][S149]. New shipments are moving up in price, so the low floor rests on the existing entry-level base staying in use. That the installed base will age is an inference from this, not a measured fact.
     - The 10th-percentile download speed is 5.69 Mbps, while 4G availability exceeds 90% on every major island group [S152][S153][S154]. This supports a small first download; it does not show that players are offline.
     - Each +6 MB correlated with −1% install conversion, and size matters more in emerging markets (global proxy, 2017, correlation only; one developer case study found a far smaller effect) [S160][S161][S162].
   - **Recommendation:**
     - Budget performance and memory for an entry-tier Android phone, with the RAM and memory target set from soft-launch device analytics, since no RAM or storage distribution exists. External platform guidance treats memory as a first-class constraint at that tier [ref: R14, see references.md].
     - Keep the base install small, and stage non-essential assets via Play Asset Delivery (fast-follow or on-demand) after first value [S161].
     - Make the loop tolerate interruption and reconnection; F3's persist-on-every-action rule covers most of this. Treat a dropped connection as a state the loop handles, not an error screen.
     - Full offline play is a hypothesis, not a requirement, and it trades against F5's ad revenue because offline sessions cannot serve ads. Whether prepaid data cost drives size sensitivity is also a hypothesis (per-GB price unverified at source; no quota-behaviour source).
   - **Confidence:** Medium for the device and network envelope and the small-download recommendation. Low for any offline requirement: the only offline-preference source is a quarantined 2017 survey.

**Cross-implication rules (peer review, 2026-12-15).** The target age rating is a product decision for the user and is not yet made, so each Q10 constraint is conditional on it. If 3+/7+ is targeted: no chat, contextual ads only, no rescue-type rewarded nodes. If 13+/15+: chat only with a profanity filter, and PP Tunas reportedly requires chat closed for users under 16 [S168][S177]. Any chance-wager mechanic forces 18+ [S168]. If children are likely users, the reported PP Tunas bans on profiling and nudge techniques (Med; PP text not read) [S169][S178][S199] apply to F3's depth layer and timed content and to F5's rewarded prompts. F4 owns the onboarding sequence (order, gates, first reward); F2 owns the content of the world the player onboards into. F4 and F7 (deferred downloads) and F5 and its absorbed F6 content (price tiers net of rail costs) cross-reference each other.

## Refuted / weak claims

**Q1**
- [Q1] "Hypercasual is still #1 by downloads in Indonesia" (beyond 2023) — weak: the 2023 data.ai figure cannot be extended to 2024–2026, and Sensor Tower's 2025 taxonomy has no hypercasual bucket, which breaks the series. [S6][S2]
- [Q1] "Simulation led SEA downloads in H1 2024 (1.2B)" — wrong window: Sensor Tower ties 1.2B to January–August 2024; kept in Verified with the corrected window. [S1]
- [Q1] "Simulation still leads SEA downloads in 2025" — partly refuted: in SEA Q1 2025 Platformer/Runner overtook Simulator; Simulator stayed #1 in Indonesia only. [S2]
- [Q1] "Sensor Tower: Indonesia CY2024 IAP revenue ~US$450M; Q1 2025 IAP US$118M (+1% QoQ), behind Thailand and Malaysia" — weak: search summary of secondary pages only; primary not read. [S4][S2]
- [Q1] "Ojol The Game drove SEA simulation download growth alongside Pizza Ready!" — contradicted between passes: one pass's extraction of S1 did not mention Ojol, the gap-fill pass reports S1 naming it; treat Ojol's role in the SEA surge as unconfirmed at the figure level (case example kept under Q3 at Med). [S1]
- [Q1] "Local games hold 0.4% of the market" — outdated (2020–2021, Newzoo via AGI, snippet-only); superseded by 2.5–5% figures. [S14]
- [Q1] "Local games' contribution is 7% (Kemenekraf and Tencent, Oct 2026)" — contradicts AGI 2.5% and Bekraf 5%; headline only (403), base unknown. [S13]
- [Q1] "Local game industry grew 18.22%" — headline only, no method. [S15]
- [Q1] "Higgs Domino Island is #1 top-grossing on Google Play Indonesia" — rank unconfirmed: no chart date or data, contradicted by #7 (42matters, undated) and #2 (2023) and #5 (Q1 2025). [S20][S21][S7][S2]
- [Q1] "Roblox led IAP revenue in Indonesia, 2025" — weak: unclear whether Indonesia or global; Roblox was #6 by Indonesian revenue in Q1 2025. [S25][S2]
- [Q1] "Casual genres such as puzzle are gaining significant traction in SEA revenue" — weak: no figure; Match Swap was #5 by SEA revenue in Q1 2025 but fell 5.1% QoQ. [S32][S2]
- [Q1] "Pizza Ready! is the most popular idle simulation game on Google Play in Indonesia" — unverified search snippet, no primary chart. (Selular.ID snippet; URL not recorded)
- [Q1] Kompas.id (Jan 2024) supports no quantitative claim; it names Agate only. [S23]
- [Q1] Successes of Agate, Touchten, Mojiken and Gambir Studio in casual mobile — no sourced metric; the note's remark on Mojiken's catalogue is background knowledge, unsourced. (no source)
- [Q1] Best Ongoing award 2025 (Free Fire per press vs EA SPORTS FC Football Mobile "retained" per the 2026 Google page) — minor unresolved conflict. [S27][S28]
- [Q1] "Indonesia is the third-largest mobile game download market" — relevant only to market size; not verified against the primary in the gap-fill pass (kept in Verified at Med as a press-quoted modelled estimate). [S9]
- [Q1] "Hybridcasual Lifestyle & Puzzle 2025 split: 59% IAP / 41% IAA" — unconfirmed search summary; region unstated, source page not opened. (no URL recorded)

**Q2**
- [Q2] "APJII: 10.64% (2024) / 6.75% (2025) of internet users play online games" (Tempo) — refuted as a penetration figure: 6.75% is the share naming online games as the *most-accessed entertainment content*, a different question; Tempo returned 403. [S59][S46]
- [Q2] "49% of Indonesian mobile gamers are women" (Niko Partners 2020) — weak and out of window; secondhand only. [S58][S60]
- [Q2] "~20% of MLBB players are women" — secondary citation inside the JATI paper, not verified. [S58]
- [Q2] Niko Partners: 37% of gamers in Asia and ~43% in SEA are women — Asia/SEA proxy only, paid report, snippet-only; Low. [S61]
- [Q2] "52 million Indonesians play consistently; 26–37-year-olds dominate; 68% earn ~Rp10m/month" (Vero × Decision Lab) — weak: n=470, ages 16–41, implausible income skew, pandemic-period; not a population estimate. [S51]
- [Q2] "42% of respondents played games in the past 3 months" (Populix 2025) — Low: no n, method or dates; cannot be reconciled with APJII's 24–28% without Populix's base. [S56]
- [Q2] "96.5% of 221.5 million internet users play video games" (JATI intro) — refuted by APJII and KIC probability samples; original untraced. [S58][S47][S45]
- [Q2] Snapcart "49% favour casual/puzzle; women 57% vs men 14%" — unverified: undated, method unseen, not fetched. [S62]

**Q3**
- [Q3] "Indonesian mobile game installs rose 20% during Ramadan 2023 (vs +2% globally); sessions +17%" (data.ai via Adjust) — weak: 429, snippet-only, single source, engagement not spending. [S22]
- [Q3] "Local games that sell well are typically heavy with Indonesian elements" (Tirto) — snippet-only, undated. [S24]
- [Q3] Academic localization studies (UGM thesis on *A Space for the Unbound*, UNMUL back-translation, Gunadarma local horror) — not evidence for casual mobile adoption; PC/console narrative games. (no URLs recorded)

**Q4**
- [Q4] Flow / SDT / U&G studies with Indonesian samples (UMN flow study, UMN SDT thesis, PUBG Mobile U&G, Pokémon GO U&G, Mobile Legends U&G) — leads only: midcore/AR/MMORPG, indexing and samples unconfirmed. [S63][S64][S65][S66]
- [Q4] Unisba MMORPG study naming seven motives — not fetched, MMORPG, indexing unknown; lead only. [S67]
- [Q4] Addiction-framed studies — excluded by plan rule (not used as motivation evidence). (no URLs recorded)

**Q5**
- [Q5] "Indonesian session length 44 min, the longest in the world (Adjust)" — weak, likely misread per-session vs per-day; snippet-only, not fetched. [S75]
- [Q5] Snapcart: 43% play <1 h/day and 36% 1–2 h/day — weak: method unattributed, not fetched, contradicts APJII (10.94% <1 h). [S62]
- [Q5] Jakpat 2022: ~53% play mobile games 18:00–21:00 on weekdays — weak: Statista title/snippet only; same firm as Jakpat 2025, not independent. [S85]
- [Q5] InMobi 2021: 83% "committed gamers", 11–30 min "snack-sized" sessions, noon–7 pm peak — weak: pandemic-period, snippet-only. [S96]
- [Q5] Rakuten Insight Apr 2022: 44% of 16–24s play 1–2 h per session; 49% of 25–34s play daily — weak: Statista snippets only, borderline pandemic-period. [S55]
- [Q5] GoodStats: Indonesians spent 53B hours on mobile games in 2025 (51.5B in 2024) — weak in that pass (firm unidentified, not fetched); a 53.52B-hour figure is separately reported by Databoks and kept in Verified at Med. [S95]
- [Q5] Business of Apps: 5.7 h/day on mobile apps — contradicts data.ai 6.05 h; year and method unclear. (no URL recorded)
- [Q5] Gaming peaks "pre-sahur and post-iftar" during Ramadan — unattributed in M+C Saatchi; Investgame 2026 report seen only as snippet. [S78]
- [Q5] AdColony 2020/2021 Ramadan: 46% gamed more, prime times 2–5 pm and 7–9 pm — excluded: out of window / pandemic-period, not fetched. (no URL recorded)
- [Q5] Commuting, school/work breaks and before sleep as Indonesian play contexts — unconfirmed: GoodStats mentions "sebelum tidur" and "sepulang kerja" only as illustrations, no figures. [S46]
- [Q5] Total daily play is spread across several titles in short sessions (APJII 1–3 h/day vs ~22 min/day per game) — inference, not evidence: it compares self-reported all-gaming time with single-app telemetry. [S47][S74]
- [Q5] Evening/weekend concentration plus "fill spare time" points to leisure play at home rather than in transit — inference, not evidence: no source quantifies play location. [S76][S53]
- [Q5] Games compete for attention mainly with short-video and social apps — inference, not evidence: no free figure for the games share of app time. [S77]
- [Q5] Source-integrity flag: the Jakpat 2025 wave is reported with n=590, n=1,203 and an unlabelled "811"; treat all Jakpat 2025 figures as one source. [S53][S76][S69]

**Q6**
- [Q6] GameAnalytics Q1 2024 median D1 22.91%, D7 4.2%, D28 0.85%; puzzle highest D7 within casual — Low: unverified extract from search results, page not fetched; verify before quoting. [S80][S81]
- [Q6] Adjust 2025 average D7 13%, D14 8%, D30 5% — weak: search summary only; conflicts with GameAnalytics median D7 3.4–3.9% (average vs median, top-5,000 skew). [S75]
- [Q6] AppsFlyer Q3 2026 APAC puzzle D7 (e.g. Australia iOS 16.47%, Android 14.23%) — weak: snippet-only, Australia not SEA, paid-media cohorts. (no URL recorded)
- [Q6] "Top casual games' D7 declined steadily from early 2022 to late 2025" — unattributed snippet. (no URL recorded)
- [Q6] GameAnalytics hyper-casual thresholds (40%+ D1, 15%+ D7; under 35% D1 not worth investing) — excluded: ~2018–2019, out of window. (no URL recorded)
- [Q6] AppsFlyer: 59% of apps downloaded in Indonesia uninstalled within 30 days — weak: 403, pandemic-period, all-apps, vendor-sourced. [S93]
- [Q6] US gamers uninstall when an app is "no longer relevant" (68%) — weak: US proxy, paywalled, not fetched. [S89]
- [Q6] Indonesian gamers' frustrations when downloading games (Limelight 2021) — not accessed: paywall, pandemic-period. [S88]

**Q7**
- [Q7] "Indonesia recorded its highest eCPM of the year at US$3.02 in December" — weak in the first pass (snippet of a gated report, format unstated); resolved by the gap-fill pass, which fetched AnyMind's press release confirming it as the interstitial peak (kept in Verified at Med). [S107][S106]
- [Q7] Indonesia interstitial floors US$1–3 and banner floors US$0.10–0.40 ("Tier 2", Revenueflex) — weak: recommended floors from a vendor blog, not measured eCPM. [S108]
- [Q7] "Indonesia is a tier 6 country" with near-zero eCPM — single old forum anecdote; not a benchmark. [S115]
- [Q7] "Only 22% of SEA gamers are paying players" (InMobi 2021 via KrASIA) — weak: not in the fetched press release; SEA proxy, pandemic-period, vendor-sourced. [S109][S96]
- [Q7] Jakpat "25% of gamers willing to pay for games" (2022 data) — weak: snippet-only, gated, stated willingness not payment; conflicts in magnitude with Jakpat 2025's 52% IAP (different metric and base). [S110]
- [Q7] "Average IAP spend is IDR 30,000 per month" (Xsolla) — weak: undated, no method, payments vendor. [S111]
- [Q7] "Advertising is the most dominant revenue source under freemium" in Indonesia (Redseer) — directional only, no figures; consistent with the 55–70% ads figure. [S112]
- [Q7] ARPPU ranges of US$3–12 / US$0.5–2 (SlideShare deck) — rejected: undated, likely pre-2021, no method. (no URL recorded)
- [Q7] Ken Research "improving payer conversion" — weak: no figure, paid report. [S121]
- [Q7] APAC interstitial eCPM US$8.20 (Android) in the Mistplay table — likely copy error duplicating rewarded; not used. [S103]
- [Q7] Antom market revenue and gamer counts (US$4.28B, 155M) — no method or date; context only. [S99]
- [Q7] A hybrid model (rewarded ads as base, low-price IAP as upside) is the default for a casual game in Indonesia — inference, not evidence (researcher's synthesis of S94/S95/S32). [S94][S95][S32]
- [Q7] Casual players likely sit at the low end of Jakpat's spend brackets — inference, not evidence. [S97]
- [Q7] Format ordering (rewarded > interstitial > banner) holds for Indonesia — inference, not evidence; no Indonesian format-level data. [S103]
- [Q7] Academic purchase-intention studies (Undiksha BISMA 2021, Prasetiya Mulya 2021) — MOBA-focused, give no payer rates; not opened. [S113][S114]

**Q8**
- [Q8] "72% of Codashop purchases use e-wallets, up 38% since 2021" — vendor self-claim from a search summary, not fetched. (no URL recorded)
- [Q8] "Direct carrier billing (pulsa) is the most preferred method for digital content, especially games" — 2018, out of window, no percentage; likely superseded. [S132]
- [Q8] "~81% of Indonesian online shoppers use e-wallets and ~9% credit cards for online payments" — single gated source, not gaming-specific; directional only (cards a minority rail). [S143]
- [Q8] "About 92.2 million Indonesian adults are unbanked" — a secondary author's own calculation, not a World Bank figure. [S137]
- [Q8] 42.7% of Indonesian adults made or received a digital payment in 2024; Indonesia among eight economies holding over half the world's unbanked — weak: secondary comparison table and search summary only. [S137][S138]
- [Q8] Top-up reseller traffic: codashop.com ~3.6M, unipin.com ~4.7M (Ahrefs) vs unipin.com ~2.3M (Semrush, Oct 2025) — Low: traffic proxies disagree ~2×, measure visits not GMV. [S130][S131]
- [Q8] UniPin's CEO says transaction value "keeps rising yearly"; claims that resellers are "cheaper" — unsubstantiated, vendor-sourced. (no URL recorded)
- [Q8] Free Fire top-up buyers now value security over low price — single unverified headline. [S144]
- [Q8] QRIS as a game payment rail — no gaming-specific share data; only third-party store checkout listings. (no URL recorded)
- [Q8] Telkomsel carrier billing absent from Google Play — contradicted: Google's 2022 list omits Telkomsel, but Telkomsel's own 2025–2026 pages and Google's help centre present it as live (kept in Verified at Med). [S134][S126][S129]
- [Q8] Indonesia's game market ~US$2bn (Rp36T) in 2025 and local share 0.5% vs 5% — Low: single trade-press source per figure, contradictory local share; total market, not reseller volume. [S16][S17]
- [Q8] Jakpat 2025 "811" figure on the landing page as a sample size — unconfirmed. [S69]

**Q9**
- [Q9] "Indonesia mobile data costs US$0.28/GB (Cable.co.uk)" — Low: seen only on a third-party republication; not verified at source. [S164][S163]
- [Q9] "Indonesia is a mobile-only market with 1.3 devices per capita and 356M connections" — vendor-sourced, no method; connections count SIMs. [S99]
- [Q9] Offline play preference — thin: only a 2017 survey (n=295, out of window) saying both offline and online games are "popular"; percentages unmappable. [S165]
- [Q9] Prepaid share of subscriptions "above 90%" — widely asserted, no 2021–2026 source with method obtained. (no URL recorded)
- [Q9] The installed base will age, so a low-spec target device is more likely in 2026–2027 — inference, not evidence (from the Q3 2026 shipment collapse). [S148]
- [Q9] GamesMAX bundles cost roughly Rp1,300–2,700 per GB, and carriers act as a game-monetisation channel as well as a billing rail — inference, not evidence (researcher arithmetic on dated 2021–2022 prices). [S159]
- [Q9] Speed conflict: Ookla Speedtest Intelligence 30.5 Mbps median (Q2 2025) vs Speedtest Global Index ~45–51 Mbps (late 2025) — unresolved methodology difference. [S152][S155][S156]
- [Q9] Opensignal report figures — no Mbps figures obtained; report page 403. [S157]

**Q10**
- [Q10] "KUHP Article 303 governs gambling in games" — outdated: revoked 2 Jan 2026 (Art. 622); ABNR (May 2026) still cites Law 7/1974 and "the Criminal Code" without noting revocation; resolve with counsel. [S170][S186]
- [Q10] "PDP Law effective October 2024" — imprecise: enacted Oct 2022; Oct 2024 ended the transition. [S200][S201]
- [Q10] "PP Tunas effective 27 Mar 2025 / 1 Mar 2026" — conflicting secondary dates; better supported: signed Mar 2025, enforceable 28 Mar 2026. [S177][S180][S196]
- [Q10] PP Tunas article numbers for privacy (Arts. 7(2), 17, 18, 19) and IAP consent — from PopMama/trade press only, not verified against the PP text. (PopMama URL not recorded)
- [Q10] "Under-16s cannot have online game accounts under PP Tunas" — not confirmed; the confirmed statement is narrower (close chat/communication features for under-16s). [S177]
- [Q10] "IARC ratings automatically convert to IGRS on Google Play" — stated as intent (target June 2026), not confirmed implemented. [S172][S175]
- [Q10] "PDP Law amended by Law No. 1 of 2026" — single Conventus summary, unverified. [S203]
- [Q10] How gacha/paid random rewards without cash-out are rated under IGRS — unresolved; no examiner standard published. [S168]
- [Q10] SSEK/Conventus label swap ("supervision" vs "guidance" for 3+/7+ vs 13+/15+) — primary text Art. 8(3)–(4) governs. [S169][S168]
- [Q10] Permen Komdigi 9/2026 number — reported by Gizmologi and DPR-library snippets only; text not read. [S180]
- [Q10] Exact 2022 PSE-blocking deadline (20, 27 or 29 Jul 2022) — sources disagree. [S182][S184]
- [Q10] A psychologist's Dec 2026 link between random-reward mechanics and child impulsivity/gambling risk — opinion, not policy. [S195]

## Evidence gaps for primary research

| Gap | Blocks | Method that would close it |
|---|---|---|
| Reception of our specific concept, theme and price points (Q11) | F1, F2, F5 | Concept test with 2 to 3 themed variants (local vs neutral skin), with a pass/fail threshold fixed in the test plan before fielding and a sample that includes players outside Java; then a soft-launch A/B |
| Indonesian casual session length, sessions per day, D1/D7/D30 | F3, F4 | Soft-launch telemetry in Indonesia; this is the only source that answers it. F4's go/no-go reads D7 against the SEA median of 3.33%, with D1 as a floor |
| Whether a local-life theme lifts install conversion | F2 | Store-listing A/B (Google Play custom store listings) |
| Willingness to watch ads vs pay, interstitial tolerance, 2023 onward; data-quota cost of ads and downloads | F5, F7 | Survey (n ≥ 300 casual players) with an item on prepaid data cost, plus in-game rewarded-ad opt-in rates |
| Indonesian rewarded/banner eCPM, payer conversion, ARPPU | F5 | Soft-launch ad-mediation and store data |
| Player-level split of payment rails | F5 (absorbs F6) | Survey, or the store's payment-method mix after soft launch |
| RAM/storage distribution of devices in use; offline-play preference | F7 | Soft-launch device analytics; short survey item |
| Ramadan/Lebaran spending effect on casual games | F3 (event calendar) | Year-on-year read of own soft-launch data across Ramadan |
| Age, region and income profile of casual players | F1, F2 | Survey with a casual-genre screener |
| How IGRS examiners treat paid random rewards; whether Google Play IARC emits IGRS ratings; whether PP Tunas applies to a game not built for children but "likely to be accessed by children" | F3, F5 | Indonesian counsel; IGRS portal inquiry |

## Sources table (S1..Sn)

Mirrors `sources.md`.

| ID | Source | URL | Provenance | Accessed | Notes |
|---|---|---|---|---|---|
| S1 | Sensor Tower (Rui Ma), "Southeast Asian Mobile Game Market Insights 2024", Oct 2024 | https://sensortower.com/blog/southeast-asian-mobile-game-market-insights-2024 | found | 2026-12-15 | Market-intelligence firm blog; fetched in full. Modelled estimate (App Store + Google Play only; excludes pre-installs, re-downloads, third-party Android stores). Data window Jan–Aug 2024. |
| S2 | Sensor Tower, "2025 Southeast Asia Mobile Game Insights" (Q1 2025 data), ~Jun 2025, PDF mirror | https://investgame.net/wp-content/uploads/2025/06/2025_Southeast_Asia_Mobile_Game_Insights.pdf | found | 2026-12-15 | Market-intelligence firm report, non-gated mirror; text extracted locally (chart values in images not extractable). Modelled estimate. Landing page https://sensortower.com/state-of-mobile-games-in-sea-2025-report is form-gated. |
| S3 | GameDev Reports (D. Byshonkov), "Sensor Tower: Southeast Asia Mobile Game Market in 2025", 13 Jun 2025 | https://gamedevreports.substack.com/p/sensor-tower-southeast-asia-mobile | found | 2026-12-15 | Industry newsletter reproducing S2; same dataset, not independent of S2. Read in one pass, snippet-only in another. |
| S4 | GameDev Reports, "Sensor Tower: Mobile gaming market in Southeast Asia in 2024" | https://gamedevreports.substack.com/p/sensor-tower-mobile-gaming-market-b92 | found | 2026-12-15 | Industry newsletter summarising Sensor Tower; search summary only. |
| S5 | Game Industry Library, "State of Mobile Games in SEA 2024 Report" (Sensor Tower listing) | https://gameindustrylibrary.com/documents/state-of-mobile-games-in-sea-2024-report-2024 | found | 2026-12-15 | Report listing page (read). The full Sensor Tower SEA 2024 report behind it requires a lead form and was not read. |
| S6 | Statista (citing data.ai), "Leading mobile game genres in Indonesia in 2023, by downloads", released 10 Jan 2024 | https://statista.com/statistics/1369182/indonesia-leading-mobile-game-genres-by-downloads | found | 2026-12-15 | Statistics aggregator; HTTP 403 / paywall. Snippet-only (free description seen via search). Modelled estimate. |
| S7 | Statista, "Highest grossing mobile gaming apps in Indonesia 2023" | https://www.statista.com/statistics/1398420/indonesia-highest-grossing-mobile-gaming-apps/ | found | 2026-12-15 | Statistics aggregator; gated; snippet-only. One note attributes the data to data.ai, another to AppMagic (unresolved). Also logged as https://statista.com/statistics/1398420/indonesia-highest-grossing-mobile-gaming-apps |
| S8 | Statista, "Leading mobile game genre SEA 2024, by number of downloads" | https://www.statista.com/statistics/1560492/sea-top-mobile-game-genres-by-number-of-downloads | found | 2026-12-15 | Statistics aggregator; title/snippet only. SEA proxy. |
| S9 | VIVA.co.id (Arianti Widya), "Indonesia Becomes the Third Largest Mobile Game Market in the World", 19 Apr 2023 | https://www.viva.co.id/english/1594057-indonesia-becomes-the-third-largest-mobile-game-market-in-the-world?page=all | found | 2026-12-15 | Press, quoting data.ai *State of Mobile 2023 Gaming* (primary not reached). Modelled estimate. |
| S10 | detikInet, "Pangsa pasar game di RI hingga Rp 33 T, 95% diambil developer luar", 21 Apr 2025 | https://inet.detik.com/games-news/d-7878832/pangsa-pasar-game-di-ri-hingga-rp-33-t-95-diambil-developer-luar | found | 2026-12-15 | Press quoting Badan Ekonomi Kreatif; fetched. No method stated. |
| S11 | Warta Ekonomi, "Pengembang gim lokal hanya kuasai 2,5 persen pasar nasional, AGI ungkap alasannya", 17 May 2025 | https://wartaekonomi.co.id/read567441/pengembang-gim-lokal-hanya-kuasai-25-persen-pasar-nasional-agi-ungkap-alasannya | found | 2026-12-15 | Press quoting the Indonesian Game Association (AGI); fetched. No method stated. |
| S12 | Investortrust, "Pangsa Gim Lokal Baru 2,5%, Pemerintah Janji Genjot Akselerasi hingga Pasar Global", 8 Aug 2026 | https://investortrust.id/business/112228/pangsa-gim-lokal-baru-2-5-pemerintah-janji-genjot-akselerasi-hingga-pasar-global | found | 2026-12-15 | Press; fetched. No method stated. |
| S13 | Bisnis.com, "Kemenekraf dan Tencent Bidik Peningkatan Kontribusi Gim Lokal yang Baru 7%", 22 Oct 2026 | https://teknologi.bisnis.com/read/20261022/564/2014820/kemenekraf-dan-tencent-bidik-peningkatan-kontribusi-gim-lokal-yang-baru-7 | found | 2026-12-15 | Press; HTTP 403, headline only. |
| S14 | Bisnis.com, "Industri Game Lokal Hanya Kuasai 0,4 Persen Pasar", 3 Aug 2021 | https://ekonomi.bisnis.com/read/20210803/257/1425334/industri-game-lokal-hanya-kuasai-04-persen-pasar | found | 2026-12-15 | Press; snippet-only. Pandemic-period. |
| S15 | Bisnis.com, "Industri Gim Lokal Tumbuh 18,22%, Pemerintah Bidik Pasar Global", 10 Aug 2026 | https://teknologi.bisnis.com/read/20260810/564/1994798/industri-gim-lokal-tumbuh-1822-pemerintah-bidik-pasar-global | found | 2026-12-15 | Press; headline only. |
| S16 | Bisnis.com, "Pasar Gim RI Terbesar di ASEAN, Pengembang Lokal Baru Kuasai 5 persen", 29 Jul 2026 | https://teknologi.bisnis.com/read/20260729/564/1991952/pasar-gim-ri-terbesar-di-asean-pengembang-lokal-baru-kuasai-5-persen | found | 2026-12-15 | Press quoting an INDEF report; single trade-press source. |
| S17 | Bisnis.com, "99,5% Pangsa Pasar Gim Indonesia Dikuasai Pengembang Asing", 25 Sep 2025 | https://teknologi.bisnis.com/read/20250925/84/1914731/995-pangsa-pasar-gim-indonesia-dikuasai-pengembang-asing-pemain-lokal-gigit-jari | found | 2026-12-15 | Press citing an Agate white paper; single trade-press source. |
| S18 | IDN Times, "Viral game simulator Ojol The Game", 9 Mar 2024 | https://www.idntimes.com/tech/games/viral-game-simulator-ojol-the-game-c1c2-01-w78xc-0678t9 | found | 2026-12-15 | Press; fetched. Download count given with no data source. |
| S19 | Bisnis.com, "Ojol The Game jadi Gim Terfavorit RI Maret 2024, 2 Juta Pengunduh Dalam Sebulan", 2 May 2024 | https://teknologi.bisnis.com/read/20240502/564/1762246/ojol-the-game-jadi-gim-terfavorit-ri-maret-2024-2-juta-pengunduh-dalam-sebulan | found | 2026-12-15 | Press citing AppMagic; snippet-only. |
| S20 | Industry.co.id (Nikita Mokodompit), "Mengapa Higgs Games Island jadi game mobile paling populer di Indonesia? Ini rahasianya", 13 Oct 2026 | https://www.industry.co.id/read/157325/mengapa-higgs-games-island-jadi-game-mobile-paling-populer-di-indonesia-ini-rahasianya | found | 2026-12-15 | Trade press; fetched. Cites no data or chart date. |
| S21 | 42matters, "Top Grossing Mobile Games: Indonesia", undated live page | https://42matters.com/top-grossing-mobile-games-indonesia | found | 2026-12-15 | App-intelligence vendor chart page; snippet-only; undated. |
| S22 | Adjust (citing data.ai), "App marketing Ramadan 2024" (Indonesian) | https://www.adjust.com/id/blog/app-marketing-ramadan-2024/ | found | 2026-12-15 | Measurement vendor blog; HTTP 429, snippet-only. Vendor-sourced. |
| S23 | Kompas.id (Agustinus Yoga Primantoro), "Indonesian Games: Expanding in the Domestic Market, Starting to Play in the Global Arena", 23/24 Jan 2024 | https://www.kompas.id/baca/english/2024/01/23/en-dari-gedebage-sampai-ke-panggung-dunia | found | 2026-12-15 | Press; fetched; contains no quantitative data. |
| S24 | Tirto.id, "Potensi game lokal dan tantangannya" | https://tirto.id/potensi-game-lokal-dan-tantangannya-hfvk | found | 2026-12-15 | Press; snippet-only; undated. |
| S25 | RRI (Radio Republik Indonesia), "Block Blast! jadi Game yang Paling Banyak diunduh", 3 Feb 2026 | https://rri.co.id/wamena/hiburan/2156915/block-blast-jadi-game-yang-paling-banyak-diunduh | found | 2026-12-15 | State broadcaster, citing Sensor Tower *State of Mobile 2026* (primary gated). Modelled estimate. |
| S26 | Google Indonesia blog, "Merayakan budaya lokal hingga kekuatan AI..." (Google Play Best of 2025), 18 Nov 2025 | https://blog.google/intl/id-id/products/platforms/merayakan-budaya-lokal-hingga-kekuatan-ai-sederetan-aplikasi-dan-game-terbaik-di-indonesia-sepanjang-tahun/ | found | 2026-12-15 | First-party platform blog (primary). Editorial awards, not rankings. |
| S27 | detikInet, "Aplikasi dan Game Android Terbaik 2025, Firefly & Magic Chess Juara", Nov 2025 | https://inet.detik.com/games-news/d-8217134/aplikasi-dan-game-android-terbaik-2025-firefly-magic-chess-juara | found | 2026-12-15 | Press; search snippet only. |
| S28 | Google Indonesia blog, "Google Play Best of 2026: Aplikasi dan game terbaik tahun ini", 18 Nov 2026 | https://blog.google/intl/id-id/products/platforms/google-play-best-of-2026-aplikasi-dan-game-terbaik-tahun-ini/ | found | 2026-12-15 | First-party platform blog (primary). Editorial awards, not rankings. |
| S29 | AppMagic, "Mobile Games Monetization Report 2025" (PDF) | https://appmagic.rocks/files/img-blog/EN_Monetization_Report_2025.pdf | found | 2026-12-15 | App-intelligence vendor report; not opened. Summarised only via S30. |
| S30 | GameDev Reports, "AppMagic: Mobile Games Monetization Report – 2025" | https://gamedevreports.substack.com/p/appmagic-mobile-games-monetization | found | 2026-12-15 | Industry newsletter; search snippet only. Global proxy. |
| S31 | AppsFlyer, "State of App Marketing in Asia – 2025 Edition" | https://www.appsflyer.com/resources/reports/app-marketing-asia/ | found | 2026-12-15 | Attribution vendor report; search snippet only. Vendor-sourced; Asia proxy. |
| S32 | Sensor Tower (Donny Kristianto), "Southeast Asia Mobile Gaming 2025" blog (Q1 2025 data), May 2025 | https://sensortower.com/blog/southeast-asia-mobile-gaming-2025 | found | 2026-12-15 | Market-intelligence firm blog; fetched. Modelled estimate. Linked full report not captured. |
| S33 | Sensor Tower (Eve Chen), "State of Mobile Southeast Asia 2026" blog, May 2026 | https://sensortower.com/blog/state-of-mobile-southeast-asia-2026 | found | 2026-12-15 | Market-intelligence firm blog; all-app SEA totals only. Full *State of Mobile 2026* PDF is behind a lead form (gated — not accessed). |
| S34 | Statista, "Leading mobile games from Google Play in Indonesia" | https://statista.com/statistics/1368508/indonesia-leading-mobile-games-from-google-play | found | 2026-12-15 | Statistics aggregator; gated — not accessed. |
| S35 | Statista study, "Mobile gaming in Indonesia" | https://statista.com/study/172477/mobile-gaming-in-indonesia | found | 2026-12-15 | Statistics aggregator; gated — not accessed. |
| S36 | Statista Market Insights, Mobile Games – Indonesia | https://www.statista.com/outlook/amo/media/games/mobile-games/indonesia | found | 2026-12-15 | Statistics aggregator (modelled outlook); gated — not accessed. |
| S37 | Statista, Indonesia mobile gaming behaviour during Ramadan (2020 survey) | https://www.Statista.com/statistics/1114194/indonesia-mobile-gaming-behavior-ramadan/ | found | 2026-12-15 | Statistics aggregator; gated — not accessed. Outside 2021–2026 window. |
| S38 | Eilers & Krejcik, "Social Gaming Regional Spotlight 1Q24 – Indonesia" | https://ekgamingllc.com/downloads/social-gaming-regional-spotlight-1q24-indonesia | found | 2026-12-15 | Paid analyst report; gated — not accessed. |
| S39 | AppsFlyer, Ramadan SE Asia & Pakistan 2024 report | https://www.appsflyer.com/resources/reports/ramadan-se-asia-pakistan-2024-report/ | found | 2026-12-15 | Attribution vendor report; not reached (time budget); gated — not accessed. |
| S40 | Statista, "Leading mobile game genres in Indonesia ... by consumer spend" (chart ID 1369188) | URL not recorded in notes (Statista chart ID 1369188) | found | 2026-12-15 | Statistics aggregator; gated — not accessed. |
| S41 | Statista, "Leading Google Play casual mobile games Indonesia 2023" (chart ID 1448102) | URL not recorded in notes (Statista chart ID 1448102) | found | 2026-12-15 | Statistics aggregator; gated — not accessed. |
| S42 | Statista, "Leading simulation mobile games Indonesia" (chart ID 1448166) | URL not recorded in notes (Statista chart ID 1448166) | found | 2026-12-15 | Statistics aggregator; gated — not accessed. |
| S43 | AppMagic top-chart tool (Indonesia, per genre) | URL not recorded in notes | found | 2026-12-15 | App-intelligence vendor tool; account required; gated — not accessed. |
| S44 | Sensor Tower, *State of Mobile 2026* full report (global and SEA editions) | URL not recorded in notes (blog summary is S33) | found | 2026-12-15 | Market-intelligence firm report behind lead form; gated — not accessed. |
| S45 | Databoks (Katadata), "Survei: Mayoritas Warga RI Tidak Pernah Main Game Online", 9 Aug 2022 | http://databoks.katadata.co.id/teknologi-telekomunikasi/statistik/62ac7def3e587c3/survei-mayoritas-warga-ri-tidak-pernah-main-game-online | found | 2026-12-15 | Data journalism reporting Kominfo × Katadata Insight Center survey (n=10,000, probability sample, Oct 2021). Pandemic-period. |
| S46 | GoodStats (Salamah Harahap), "7 Motivasi Publik RI Main Game, dari Isi Waktu Luang hingga Hiburan", 27 Oct 2025 | https://goodstats.id/article/simak-7-motivasi-publik-ri-bermain-game-dari-isi-waktu-luang-hingga-hiburan-IUhc2 | found | 2026-12-15 | Data journalism reporting APJII 2025 and Jakpat 2025; APJII figures counted with S47 as one source. |
| S47 | Kontan Pusat Data (data: APJII Survei Penetrasi & Perilaku Penggunaan Internet 2025), "Rata-rata Orang Indonesia Main Game Online 1 Jam hingga 2 Jam per Hari", 14 Aug 2025 | https://pusatdata.kontan.co.id/news/rata-rata-orang-indonesia-main-game-online-1-jam-hingga-2-jam-per-hari | found | 2026-12-15 | Press data desk reporting the national internet association's probability survey (n=8,700, 38 provinces, face-to-face). Self-report; all-genre. |
| S48 | Kompas.com (data: APJII 2026), "Mobile Legends dan Free Fire Jadi Gim Online Paling Sering Diakses", 19 Jun 2026 | https://www.kompas.com/tren/read/2026/06/19/140000065/mobile-legends-dan-free-fire-jadi-gim-online-paling-sering-diakses | found | 2026-12-15 | Press reporting APJII 2026 (n=8,700). |
| S49 | GoodStats Data (Trifosa Viana Christi), "96% Publik Indonesia Gunakan HP untuk Bermain Game", 1 Nov 2025 | https://data.goodstats.id/statistic/96-publik-indonesia-gunakan-hp-untuk-bermain-game-5H7Oi | found | 2026-12-15 | Data journalism reporting Jakpat 2025 (online app panel, n=1,203); same Jakpat wave as S53/S54/S76/S97. |
| S50 | Jakpat Insight, "Gaming & Esports Trends 2023: Mobile Casual Gamers Dominate", 21 Sep 2023 | https://insight.jakpat.net/gaming-esports-trends-2023-mobile-casual-gamers-dominate/ | found | 2026-12-15 | Survey-panel firm (online panel, n=1,191; not a probability sample). "Casual" defined by session length. |
| S51 | Katadata (data: Vero × Decision Lab), "Survei: 52 Juta Orang Indonesia Konsisten Bermain Gim", 5 Jan 2022 | https://katadata.co.id/yuliawati/digital/61d5607e7dcfc/survei-52-juta-orang-indonesia-konsisten-bermain-gim | found | 2026-12-15 | Press reporting agency survey (n=470, age 16–41); thin method. Pandemic-period. |
| S52 | Selular.ID (data: Jakpat 2025), "Survei ungkap 82% publik RI main game untuk isi waktu luang", Nov 2025 | https://selular.id/2025/11/survei-ungkap-82-publik-ri-main-game-untuk-isi-waktu-luang-2025/ | found | 2026-12-15 | Trade press; snippet-only (fetch timed out). Same Jakpat source as S53. |
| S53 | GoodStats Data (data: Jakpat "Indonesian Gaming Behavior 2025"), "7 Alasan Publik RI Gemar Main Game 2025", 6 Nov 2025 | https://data.goodstats.id/statistic/7-alasan-publik-ri-gemar-main-game-2025-Whfbm | found | 2026-12-15 | Data journalism reporting Jakpat online panel survey (fieldwork 3–4 Sep 2025; reported n=590 gamers vs n=1,203 elsewhere). All-genre. |
| S54 | IndoTelko, "Ini perbedaan gaya bermain game pria dan wanita versi Jakpat", 3 Nov 2025 | https://www.indotelko.com/read/1761981436/ini-perbedaan-gaya-bermain-game-pria-dan-wanita-versi-jakpat | found | 2026-12-15 | Trade press reporting the same Jakpat 2025 wave as S53 (not independent of it). |
| S55 | Statista (data: Rakuten Insight, survey 14–30 Apr 2022, n=3,817, age 16+), "Leading online gaming genres in Indonesia, by gender" | https://statista.com/statistics/1118145/indonesia-leading-online-gaming-genres-by-gender | found | 2026-12-15 | Statistics aggregator; free summary text only (chart paywalled). Borderline pandemic-period. |
| S56 | Populix, "Gaming Behavior 2025: Inside Indonesia's Play Habits", ~Nov 2025 | https://populix.co/articles/gaming-behavior-2025-inside-indonesias-play-habits | found | 2026-12-15 | Survey-panel firm article; no n, method or dates in free text. Free article read; the downloadable full report (also linked as https://populix.co/articles/?p=48100) is behind a gate and was not read. |
| S57 | Setyabudi, D., Dewi, R. S., & Pradhanawati, A., "Soccer: Most Favorite Casual Game", *Interaksi: Jurnal Ilmu Komunikasi* (Undip) 13(1), Jun 2024, pp. 205–221 | https://ejournal.undip.ac.id/index.php/interaksi/article/download/64848/26363 | found | 2026-12-15 | Academic journal (university); n=170 Semarang adults, convenience sample; casual-specific. SINTA level not verified. |
| S58 | Az Zahrah, A. S., Pratama, A., & Safitri, E. M., "Evaluasi Niat Pemain Perempuan dalam Bermain Game Mobile Legends...", *JATI* 9(1), Feb 2025 | https://ejournal.itn.ac.id/jati/article/download/12449/6912 | found | 2026-12-15 | Student-run academic journal; n=400 female MLBB players; MOBA, not casual. SINTA level not verified. |
| S59 | Tempo English, "These Are the Most-Played Online Games in Indonesia" | https://en.tempo.co/read/2038684/these-are-the-most-played-online-games-in-indonesiaindeks | found | 2026-12-15 | Press; HTTP 403, snippet-only. |
| S60 | Google / Think with Google, "Play Like A Girl: Key Ways to Engage One of Asia's Fastest Growing Gaming Audiences", undated | https://www.thinkwithgoogle.com/_qs/documents/9663/Play_Like_A_Girl_Key_Ways_to_Engage_One_Of_Asias_Fastest_Growing_Gaming_Audiences.pdf | found | 2026-12-15 | Platform marketing deck; search snippet only; cites Niko Partners 2020 (out of window). |
| S61 | PocketGamer.biz (data: Niko Partners "Female Gamers in Asia"), "37% of gamers in Asia are female...", 2024 | https://www.pocketgamer.biz/news/81925/37-of-gamers-in-asia-are-female-with-mobile-as-their-preferred-platforms/ | found | 2026-12-15 | Trade press; search snippet only. SEA proxy / Asia proxy. |
| S62 | Snapcart survey page (casual/puzzle preference by gender) | https://snapcart.global/?p=21142 | found | 2026-12-15 | Consumer-panel firm; search result only, not fetched; undated; method unseen. |
| S63 | UMN journal, flow study of competitive mobile gaming (n=284) | https://ejournals.umn.ac.id/index.php/SI/article/download/4446/1818/20789 | found | 2026-12-15 | Academic (university journal); search lead only, not verified. Midcore. |
| S64 | UMN repository, SDT study of mobile MMORPG play and pay intention | https://kc.umn.ac.id/id/eprint/24744/7/BAB_V.pdf | found | 2026-12-15 | University repository; appears to be a student thesis; search lead only. |
| S65 | JUPEL (UNISI), Pokémon GO uses-and-gratifications study | https://ejournal.unisi.ac.id/index.php/jupel/article/view/4167 | found | 2026-12-15 | Academic journal; search lead only, not verified. AR, not casual. |
| S66 | JKNM (Undira), Mobile Legends uses-and-gratifications community study | https://jurnal.undira.ac.id/jknm/article/download/70/85/617 | found | 2026-12-15 | Academic journal; search lead only, not verified. MOBA. |
| S67 | Unisba, MMORPG motivation study (Bandung) | https://karyailmiah.unisba.ac.id/index.php/psikologi/article/download/28401/pdf | found | 2026-12-15 | University repository; not fetched; indexing unknown. |
| S68 | Jakpat, "Mobile Gaming Trends 2023" (premium report) | https://insight.jakpat.net/mobile-gaming-trends-2023/ | found | 2026-12-15 | Survey-panel firm; gated — not accessed. |
| S69 | Jakpat Insight, "Indonesian Gaming Behavior" landing page / full report, 23 Oct 2025 | https://insight.jakpat.net/indonesian-gaming-behavior/ | found | 2026-12-15 | Survey-panel firm. Landing page read (headlines only; unlabelled figure "811"); full report behind "Download Report" is gated — not accessed. |
| S70 | GoodStats publication, "Indonesian Gaming Behavior 2025" 27-page PDF preview | https://goodstats.id/publication/indonesian-gaming-behavior-2025-mgMC3 | found | 2026-12-15 | Data publisher; not opened. |
| S71 | Statista, Indonesia reasons for online gaming (Jakpat 2019) | https://statista.com/statistics/1084638/indonesia-reasons-for-online-gaming | found | 2026-12-15 | Statistics aggregator; gated — not accessed. Outside window. |
| S72 | Statista study, "Target audience: casual gamers in Indonesia" | https://www.statista.com/study/215271/target-audience-casual-gamers-in-indonesia/ | found | 2026-12-15 | Statistics aggregator; gated — not accessed. |
| S73 | Niko Partners SEA and Indonesia market reports | https://nikopartners.com/ | found | 2026-12-15 | Paid analyst firm; gated — not accessed. |
| S74 | GameDev Reports (D. Byshonkov; data: GameAnalytics 2025 Mobile Gaming Benchmarks), "GameAnalytics: Mobile gaming benchmarks in 2025", 17 Feb 2025 | https://gamedevreports.substack.com/p/gameanalytics-mobile-gaming-benchmarks | found | 2026-12-15 | Industry newsletter summarising SDK vendor data (11,600 apps). Vendor-sourced; not market-representative; global/APAC proxy. |
| S75 | GameDev Reports (D. Byshonkov; data: Adjust Gaming App Insights Report 2026), "Adjust: Gaming App Insights Report 2026", 15 Apr 2026 | https://gamedevreports.substack.com/p/adjust-gaming-app-insights-report | found | 2026-12-15 | Industry newsletter summarising measurement-vendor data. Vendor-sourced; not market-representative; global/APAC proxy. |
| S76 | GoodStats Data (data: Jakpat), "Akhir Pekan Jadi Waktu Favorit Publik RI Buat Main Game", 1 Nov 2025 | https://data.goodstats.id/statistic/akhir-pekan-jadi-waktu-favorit-publik-ri-buat-main-game-n24wV | found | 2026-12-15 | Data journalism reporting Jakpat 2025 (online panel, n=1,203, ages 15–44). Self-report. |
| S77 | Jakarta Globe (F. M. Baskoro), reposted by APSN (data: data.ai State of Mobile 2024), "Indonesian consumers spend most screen time on mobile apps in the world", 13 Jan 2024 | https://www.asia-pacific-solidarity.net/news/2024-01-13/indonesian-consumers-spend-most-screen-time-mobile-apps-world.html | found | 2026-12-15 | Press repost of market-intelligence data. Modelled estimate; all-apps. |
| S78 | M+C Saatchi Performance (data attributed to Mcanvas "Ramadan 2025 Insights"), "Ramadan in Indonesia 2025...", 7 Mar 2025 | https://www.mcsaatchiperformance.com/news/ramadan-in-indonesia-2025-digital-trends-insights-growth-hacks/ | found | 2026-12-15 | Marketing agency blog; method not stated. |
| S79 | Digital Turbine, "Mobile behaviors during Ramadan", 13 Mar 2023 | https://www.digitalturbine.com/blog/mobile-behaviors-during-ramadan | found | 2026-12-15 | Ad-network blog. Vendor-sourced; APAC proxy; method not stated. |
| S80 | GameAnalytics, "Mobile Games Benchmarks Q1 2024" report page | https://gameanalytics.com/reports/mobile-games-benchmarks-q1-2024 | found | 2026-12-15 | SDK vendor report; not fetched — figures from search-result extract only (unverified extract). Vendor-sourced. |
| S81 | GameDev Reports, GameAnalytics benchmarks summary | https://gamedevreports.substack.com/p/gameanalytics-benchmarks-in-mobile | found | 2026-12-15 | Industry newsletter; search-result extract only. Vendor-sourced. |
| S82 | AppsFlyer, "App uninstall report – 2025 edition", 9 Nov 2025 (modified 27 Aug 2026) | https://www.appsflyer.com/resources/reports/app-uninstall-benchmarks-report/ | found | 2026-12-15 | Attribution vendor report; fetched. Vendor-sourced; not market-representative; Android-only; global proxy. |
| S83 | Liftoff × Singular, 2025 Casual Gaming Apps Report | https://info.liftoff.ai/2025-casual-gaming-apps-report | found | 2026-12-15 | Ad-tech vendor report behind lead form; gated — not accessed. |
| S84 | Mcanvas, "Ramadan 2025 Insights" | mcanvas.com/reports/ramadan-2025-insights | found | 2026-12-15 | Ad-tech vendor report; possibly form-gated; gated — not accessed. |
| S85 | Statista, Indonesia when to play mobile games on weekdays 2022 (Jakpat) | https://statista.com/statistics/1365290/indonesia-when-to-play-mobile-games-on-weekdays | found | 2026-12-15 | Statistics aggregator; gated — not accessed (title/snippet seen). |
| S86 | Statista, Indonesia when to play mobile games on weekends 2022 (Jakpat) | https://statista.com/statistics/1365291/indonesia-when-to-play-mobile-games-on-weekends | found | 2026-12-15 | Statistics aggregator; gated — not accessed. |
| S87 | Statista, Indonesia average smartphone gaming session length | https://statista.com/statistics/1334669/indonesia-average-length-of-smartphone-gaming-session | found | 2026-12-15 | Statistics aggregator; gated — not accessed. |
| S88 | Statista, Indonesia frustration with game downloads (Limelight 2021) | https://statista.com/statistics/1233346/indonesia-frustration-with-game-downloads | found | 2026-12-15 | Statistics aggregator; gated — not accessed. Pandemic-period. |
| S89 | Statista, US mobile gamers' reasons for uninstalling (Digital Turbine, Q2 2022) | https://www.statista.com/statistics/1351023/us-mobile-gamers-uninstalling-apps-reasons | found | 2026-12-15 | Statistics aggregator; gated — not accessed. Global (US) proxy. |
| S90 | Statista, uninstall rate of casual games by country | https://statista.com/statistics/1278896/uninstall-rate-casual-games-selected-countries-by-install | found | 2026-12-15 | Statistics aggregator; gated — not accessed. |
| S91 | Statista, Indonesia time spent on apps by category | https://statista.com/statistics/1310560/indonesia-time-spent-on-apps-by-category | found | 2026-12-15 | Statistics aggregator; gated — not accessed. |
| S92 | GameAnalytics, "2025 Mobile Gaming Benchmarks" (PDF mirror; primary of S74) | https://investgame.net/wp-content/uploads/2025/02/2025-GameAnalytics-Mobile-Gaming-Benchmarks.pdf | found | 2026-12-15 | SDK vendor report mirror. Read in the 2026-12-15 retention follow-up: the PDF was opened directly at this URL and its regional figures (SEA D1 18.28%, D7 3.33%, D28 0.82%; playtime; sessions per day) and genre prose were extracted as text. Not gated. The genre tables are images and were not machine-read, so no figure is taken from them. Vendor-sourced; not market-representative. |
| S93 | Bisnis.com, "Indonesia uninstall 59 persen aplikasi yang diunduh, kenapa?", 6 Feb 2021 | https://teknologi.bisnis.com/read/20210206/84/1353131/indonesia-uninstall-59-persen-aplikasi-yang-diunduh-kenapa | found | 2026-12-15 | Press reporting AppsFlyer; HTTP 403, not read. Pandemic-period; vendor-sourced. |
| S94 | GameDev Reports (summarising Sensor Tower; sponsored by PWN Games), "Sensor Tower: Mobile Game Ad Monetization in 2026", 23 Jul 2026 | https://gamedevreports.substack.com/p/sensor-tower-mobile-game-ad-monetization | found | 2026-12-15 | Industry newsletter summarising market-intelligence data. Modelled estimate (ad revenue from CPM benchmarks). |
| S95 | Katadata Databoks (Akbar Ridwan), "Indonesia's Mobile Game IAP Revenue Growth Over the 3 Last Years", 3 Feb 2026 | https://databoks.katadata.co.id/en/technology-telecommunications/statistics/69814e674687e/indonesias-mobile-game-iap-revenue-growth-over-the-3-last-years | found | 2026-12-15 | Data journalism; article text read, chart paywalled (Rp10,000). Modelled estimate; attributed to Sensor Tower but not named explicitly for the Indonesia chart. |
| S96 | InMobi, "InMobi's 2021 Mobile Gaming Report Charts Indonesia's Rise...", 28 Jun 2021 | https://advertising.inmobi.com/company/press/inmobis-2021-mobile-gaming-report-charts-indonesias-rise-as-a-mobile-gaming-and-advertising-powerhouse-in-southeast-asia | found | 2026-12-15 | Ad-network press release (survey n=1,000+). Vendor-sourced; pandemic-period. |
| S97 | GoodStats (izzul wafa; data: Jakpat 2025), "Simak Pengeluaran Publik RI untuk Bermain Game 2025", 5 Nov 2025 | https://data.goodstats.id/statistic/simak-pengeluaran-publik-ri-untuk-bermain-game-2025-6GGwG | found | 2026-12-15 | Data journalism reporting Jakpat online panel. All-genre; self-report. |
| S98 | Databoks (Katadata; data: Jakpat), "Gamer spending categories in Indonesia: from apps to merchandise", 27 Oct 2025 | https://databoks.katadata.co.id/en/media/statistics/68ff21259b57e/gamer-spending-categories-in-indonesia-from-apps-to-merchandise | found | 2026-12-15 | Data journalism reporting the same Jakpat wave as S97 (not independent of it). |
| S99 | Antom (Ant International), "Indonesia Gaming Payment Trends Report: Mobile-only nation, community-driven play and a new generation of paying gamers", undated (~Nov 2025) | https://knowledge.antom.com/indonesia-gaming-payment-trends-report-mobile-only-nation-community-driven-play-and-a-new-generation-of-paying-gamers | found | 2026-12-15 | Payments vendor report. Vendor-sourced; modelled estimate / forecast; no method or date. |
| S100 | Statista, "Mobile games ARPU Indonesia 2017–2029" | https://www.statista.com/statistics/1478519/indonesia-mobile-games-arpu | found | 2026-12-15 | Statistics aggregator; gated; snippet-only. Modelled estimate. |
| S101 | Google Asia blog, "Minimum purchase price for apps reduced on Google Play in Southeast Asia", Nov 2015 | https://blog.google/around-the-globe/google-asia/minimum-purchase-price-for-apps-reduced | found | 2026-12-15 | First-party platform blog; search snippet. Outside window (regulatory/platform history). |
| S102 | Google Play Console Help, "Supported locations for distribution to Google Play users" | https://support.google.com/googleplay/android-developer/answer/10532353 | found | 2026-12-15 | First-party help page; price table did not render. |
| S103 | Mistplay (formerly Maf.ad), "Mobile Ads eCPM: Basics and Latest Data", 13 Mar 2026 | https://business.mistplay.com/resources/mobile-ads-ecpm/ | found | 2026-12-15 | Ad-tech vendor blog relaying Appodeal data (redirected from https://maf.ad/en/blog/mobile-ads-ecpm/). Vendor-sourced; not market-representative; table has a likely copy error. |
| S104 | Appodeal, "Mobile eCPM report: app ad monetization worldwide performance", 5 Jul 2024 (updated 21 Jan 2025) | https://appodeal.com/blog/mobile-ecpm-report-app-ad-monetization-worldwide-performance | found | 2026-12-15 | Ad-mediation vendor blog. Vendor-sourced; not market-representative. |
| S105 | Appodeal, "Quarterly Mobile eCPM Report – Q4 2024" (PDF), ~Mar 2025 | https://appodeal.com/wp-content/uploads/2025/03/Quarterly_Mobile_eCPM_Report_-_Q4_2024.pdf | found | 2026-12-15 | Ad-mediation vendor report; publicly downloadable but image-only tables, not machine-readable; cited only via S103. |
| S106 | AnyMind Group, "AnyMind Group Releases 2024 eCPM Trends for Full-Screen Mobile Ads", 27 Mar 2025 | https://anymindgroup.com/?p=47565 | found | 2026-12-15 | Ad-tech vendor press release (AnyManager data, 565 Asian publishers). Vendor-sourced; not market-representative. |
| S107 | AnyMind Group, "eCPM Trends for Interstitial & Rewarded Ads 2024 & Q1 2025" | https://anymindgroup.com/?p=49164 | found | 2026-12-15 | Ad-tech vendor report behind download form; gated — not accessed (landing snippet only). |
| S108 | Revenueflex, "The Emerging Market Opportunity Is Massive and Misunderstood", undated | https://revenueflex.com/blog/app-monetization-emerging-markets-strategy/ | found | 2026-12-15 | Ad-tech vendor blog; snippet-only; recommended floors, not measured eCPM. |
| S109 | KrASIA, "6 takeaways from InMobi's Southeast Asia 2021 mobile gaming report", 2021 | https://kr-asia.com/6-takeaways-from-inmobis-southeast-asia-2021-mobile-gaming-report | found | 2026-12-15 | Tech press; snippet-only. Pandemic-period; SEA proxy. |
| S110 | Statista / Jakpat, "Indonesia: willingness to pay for games", Jan 2023 | https://www.statista.com/statistics/1365279/indonesia-willingness-to-pay-for-games/ | found | 2026-12-15 | Statistics aggregator; gated; snippet-only. |
| S111 | Xsolla, "Indonesia has a winning video game market", undated | https://xsolla.com/blog/indonesia-has-a-winning-video-game-market | found | 2026-12-15 | Payments vendor blog; snippet-only; may predate 2021. Vendor-sourced. |
| S112 | Redseer (Roshan Behera), "Indonesia's mobile gaming: levelling up in-app purchase", 9 Oct 2023 | https://redseer.com/articles/indonesias-mobile-gaming-levelling-up-in-app-purchase/ | found | 2026-12-15 | Independent consulting/analyst article; qualitative, no figures. |
| S113 | BISMA Jurnal Manajemen (Undiksha), Mobile Legends virtual product purchase study, 2021 | https://ejournal.undiksha.ac.id/index.php/BISMA-JM/article/view/32500/19854 | found | 2026-12-15 | Academic journal; snippet-only; MOBA, not casual. |
| S114 | Journal of Business and Entrepreneurship / KBI (Prasetiya Mulya), Mobile Legends virtual goods purchase intention, 2021 | https://journal.prasetiyamulya.ac.id/journal/index.php/kbi/article/download/720/468 | found | 2026-12-15 | Academic journal; snippet-only; MOBA, not casual. |
| S115 | Unity Discussions, "$0 eCPM question", undated (older thread) | https://discussions.unity.com/t/0-ecpm-question/641816 | found | 2026-12-15 | Developer forum anecdote; snippet-only. Not a benchmark. |
| S116 | Appodeal Benchmarks interactive tool | https://appodeal.com/benchmarks | found | 2026-12-15 | Ad-mediation vendor tool; showed no data without sign-up; gated — not accessed. |
| S117 | AnyMind, eCPM banner/native ads 2025 | https://anymindgroup.com/report/download-ecpm-banner-native-ads-2025 | found | 2026-12-15 | Ad-tech vendor report behind lead form; gated — not accessed. |
| S118 | Statista, top eCPM markets, Android interstitial | https://statista.com/statistics/1330126/markets-top-ecpm-android-interstitial-ads | found | 2026-12-15 | Statistics aggregator; gated — not accessed. |
| S119 | Statista, rewarded-ad eCPM by country | https://www.statista.com/statistics/1330135/ecpm-rewarded-ads-selected-countries/ | found | 2026-12-15 | Statistics aggregator; gated — not accessed. |
| S120 | Tenjin / Clever Ads Solutions, 2026 eCPM benchmark | https://tenjin.com/?p=11489 | found | 2026-12-15 | Ad-tech vendor report; per-country table not seen; gated — not accessed. |
| S121 | Ken Research, Indonesia games market reports | URL not recorded in notes | found | 2026-12-15 | Paid market-research reports; gated — not accessed. |
| S122 | Ipsos Indonesia, "Mapping the Digital Wallet Landscape 2026: Which Platform Leads Users' Preferred Choice", 23 Feb / 5 Mar 2026 | https://www.ipsos.com/en-id/mapping-digital-wallet-landscape-2026-which-platform-leads-users-preferred-choice-according-ipsos | found | 2026-12-15 | Independent research agency; no n, fieldwork dates or question wording on page; Gen Z table and prose conflict. |
| S123 | Coda, "Gaming payment options in Indonesia", 20 Jan 2026 | https://www.coda.co/blog/gaming-payment-options-id/ | found | 2026-12-15 | Top-up/payments vendor blog (Codapay transaction data, qualitative ratings). Vendor-sourced; not market-representative. |
| S124 | Xsolla, "Gaming and payments in Asia: a tale of two markets, Japan and Indonesia", undated | https://xsolla.com/blog/gaming-and-payments-in-asia-a-tale-of-two-markets-japan-and-indonesia | found | 2026-12-15 | Payments vendor blog; snippet-only. Vendor-sourced. |
| S125 | Xsolla, "Monetize Indonesia's growing gamer base with localized payment options", undated | https://xsolla.com/blog/monetize-indonesia-growing-gamer-base-with-localized-payment-options | found | 2026-12-15 | Payments vendor blog. Vendor-sourced. |
| S126 | Telkomsel, "Google Play DCB" (prepaid carrier billing), undated | https://www.telkomsel.com/en/games/googleplay-dcb | found | 2026-12-15 | Mobile operator first-party page; fetched. Vendor-sourced (operator). |
| S127 | Telkomsel, "Halo Google Play" promo pages, 2025 | https://www.telkomsel.com/en/promo/halogoogleplay ; https://www.telkomsel.com/en/games/googleplay-halo | found | 2026-12-15 | Mobile operator first-party pages; search snippet. Vendor-sourced (operator). |
| S128 | Selular.id, "Telkomsel Halo permudah pembayaran digital di Google Play", Sep 2025 | https://selular.id/2025/09/telkomsel-halo-permudah-pembayaran-digital-di-google-play/ | found | 2026-12-15 | Trade press; search snippet only. |
| S129 | Google Play Help, "What if I am unable to activate my Telkomsel offer on my Google account?", undated | https://support.google.com/googleplay/answer/14089086 | found | 2026-12-15 | First-party help page; search snippet only. |
| S130 | Ahrefs, "codashop.com competitors" | https://ahrefs.com/websites/codashop.com/competitors | found | 2026-12-15 | SEO-tool traffic estimate; search snippet only. Third-party estimate, not sales data. |
| S131 | Semrush, "codashop.com competitors", updated 15 Oct 2025 | https://cw.semrush.com/website/codashop.com/competitors | found | 2026-12-15 | SEO-tool traffic estimate; search snippet only. Third-party estimate, not sales data. |
| S132 | Bisnis.com, "Gamers Mobile Lebih Suka Potong Pulsa", 28 Feb 2018 | https://teknologi.bisnis.com/read/20180228/101/737510/gamers-mobile-lebih-suka-potong-pulsa | found | 2026-12-15 | Press; search snippet; outside 2021–2026 window. |
| S133 | Kontan Insight, "Makin Jago Main Game saat Proses Top Up Praktis", 6 Oct 2025 | https://insight.kontan.co.id/news/makin-jago-main-game-saat-proses-top-up-praktis | found | 2026-12-15 | Press; paywalled preview only (no figures). Reseller-placed content per notes. |
| S134 | Google Indonesia blog, "6 hal yang perlu diketahui tentang Google Play dan sistem penagihannya", 10 Nov 2022 | https://blog.google/intl/id-id/products/platforms/2022_11_6-hal-yang-perlu-diketahui-tentang/ | found | 2026-12-15 | First-party platform blog (primary). |
| S135 | Google Play Help, "Learn about Google Play & alternative billing systems", undated live page | https://support.google.com/googleplay/answer/11174377?hl=en | found | 2026-12-15 | First-party help page; read from search summary, not fetched. |
| S136 | The Jakarta Post, "GoPay now a payment option on Google Play", 31 Jul 2019 | https://www.thejakartapost.com/life/2019/07/31/gopay-now-a-payment-option-on-google-play | found | 2026-12-15 | Press; 2019, outside window (platform history). |
| S137 | Tamanni (Dr. Luqyan Tamanni), "Findex Report: Slow growth of bank account ownership in Indonesia", 11 Oct 2026 | https://tamanni.com/2026/10/daily-2026-10-09-id-accounts/ | found | 2026-12-15 | Economics blog citing World Bank WDI FX.OWN.TOTL.ZS. Population-level. |
| S138 | World Bank, "The Global Findex Database 2025" | https://www.worldbank.org/en/publication/globalfindex/report ; https://microdata.worldbank.org/catalog/7917 | found | 2026-12-15 | Multilateral institution (primary); not fetched directly. Population-level. |
| S139 | OJK, "OJK dan BPS Umumkan Hasil Survei Nasional Literasi dan Inklusi Keuangan (SNLIK) Tahun 2025", 2 May 2025 | https://ojk.go.id/id/berita-dan-kegiatan/siaran-pers/Pages/OJK-dan-BPS-Umumkan-Hasil-Survei-Nasional-Literasi-Dan-Inklusi-Keuangan-SNLIK-Tahun-2025.aspx | found | 2026-12-15 | Government regulator press release (primary). Population-level. |
| S140 | Kontan, "Hasil SNLIK 2025: Indeks Literasi Keuangan 66,46% dan Inklusi Keuangan 80,51%", May 2025 | https://keuangan.kontan.co.id/news/hasil-snlik-2025-indeks-literasi-keuangan-6646-dan-inklusi-keuangan-8051 | found | 2026-12-15 | Press reporting S139. Population-level. |
| S141 | Bisnis.com, "Hasil SNLIK 2025: Literasi dan Inklusi Keuangan Nonbank Masih Tertinggal dari Perbankan", 2 May 2025 | https://finansial.bisnis.com/read/20250502/90/1873897/hasil-snlik-2025-literasi-dan-inklusi-keuangan-nonbank-masih-tertinggal-dari-perbankan | found | 2026-12-15 | Press reporting S139. Population-level. |
| S142 | JawaPos, "Pasar mobile gaming Indonesia melonjak pesat, peran platform top up game kian strategis", 1 Aug 2026 | https://www.jawapos.com/teknologi/2608010056/pasar-mobile-gaming-indonesia-melonjak-pesat-peran-platform-top-up-game-kian-strategis | found | 2026-12-15 | Press; reseller-placed (TopupKuy CEO). Vendor-sourced. |
| S143 | Statista (Katadata 2022 survey), "Indonesia most used payment methods in online transactions" | https://statista.com/statistics/1379016/indonesia-most-used-payment-methods-in-online-transactions | found | 2026-12-15 | Statistics aggregator; gated; abstract only. Not gaming-specific. |
| S144 | RCTI+ / iNews, "Transaksi Top Up Free Fire Meningkat, Gamer Kini Lebih Utamakan Keamanan daripada Harga Murah", undated | https://www.rctiplus.com/news/detail/inews/5437897/transaksi-top-up-free-fire-meningkat--gamer-kini-lebih-utamakan-keamanan-daripada-harga-murah | found | 2026-12-15 | Press; headline only, unverified. |
| S145 | Coda Payments, Indonesia market guide | https://cn.codapayments.com/market-guide/indonesia | found | 2026-12-15 | Payments vendor guide; DNS failure; gated — not accessed. |
| S146 | StatCounter Global Stats, "Mobile Operating System Market Share Indonesia", live (Aug 2026 data) | https://gs.statcounter.com/os-market-share/mobile/indonesia | found | 2026-12-15 | Web-analytics firm; page-view traffic share, not installed base. |
| S147 | TelecomLead (Omdia data), "Indonesia Smartphone Market Sees Strong Competition in Q3 2025 as TRANSSION Leads Shipments", 18 Nov 2025 | https://telecomlead.com/smart-phone/indonesia-smartphone-market-sees-strong-competition-in-q3-2025-as-transsion-leads-shipments-123517 | found | 2026-12-15 | Trade press reporting analyst firm shipment data. |
| S148 | Counterpoint Research (Shilpi Jain), "Indonesia smartphone shipments decline 43 percent in Q3 2026", 30 Nov 2026 | https://counterpointresearch.com/insights/indonesia-smartphone-shipments-decline-43-percent-in-q3-2026 | found | 2026-12-15 | Analyst firm (SEA Smartphone Tracker); shipments. |
| S149 | Counterpoint Research, "Indonesia smartphone market Q1 2026", 2026 | https://counterpointresearch.com/default.htm/insights/indonesia-smartphone-market-q1-2026 | found | 2026-12-15 | Analyst firm; shipments. |
| S150 | Counterpoint Research, "Indonesia smartphone market Q2 2025", 2 Sep 2025 | https://counterpointresearch.com/en/insights/indonesia-smartphone-market-q2-2025 | found | 2026-12-15 | Analyst firm; shipments. |
| S151 | IDC, Indonesia smartphone market 2024 press release, 10 Feb 2025 | https://www.idc.com/?p=103955 | found | 2026-12-15 | Analyst firm; search snippet only. |
| S152 | TelecomLead (Ookla "Indonesia connectivity divide 1H 2025"), "Indonesia sees major mobile network gains as 4G surpasses 90% coverage...", 13 Aug 2025 | https://telecomlead.com/4g-lte/indonesia-sees-major-mobile-network-gains-as-4g-surpasses-90-coverage-5g-expansion-remains-urban-focused-122145 | found | 2026-12-15 | Trade press reporting network-measurement firm (Speedtest Intelligence); Ookla report itself not fetched. |
| S153 | BPS, "Statistik Telekomunikasi Indonesia 2024", 29 Aug 2025 | https://www.bps.go.id/id/publication/2025/08/29/beaa2be400eda6ce6c636ef8/statistik-telekomunikasi-indonesia-2024.html | found | 2026-12-15 | National statistics office (primary); village-level coverage read via S154. Population-level. |
| S154 | GoodStats, "Simak Fasilitas Komunikasi Warga Desa 2024", 2025 | https://data.goodstats.id/statistic/simak-fasilitas-komunikasi-warga-desa-2024-qaueh | found | 2026-12-15 | Data journalism reproducing S153. |
| S155 | Bisnis.com, "Kecepatan Internet Seluler RI November 2025: Lebih Cepat dari Kamboja dan Laos", 22 Dec 2025 | https://teknologi.bisnis.com/read/20251222/101/1938772/kecepatan-internet-seluler-ri-november-2025-lebih-cepat-dari-kamboja-dan-laos | found | 2026-12-15 | Press reporting Ookla Speedtest Global Index. |
| S156 | Detik Inet, "Peringkat kecepatan internet Indonesia Oktober 2025", 2025 | https://inet.detik.com/telecommunication/d-8253879/peringkat-kecepatan-internet-indonesia-oktober-2025-ngebut-tapi-masih-memble | found | 2026-12-15 | Press reporting Ookla Speedtest Global Index. |
| S157 | Opensignal, "Indonesia Mobile Network Experience Report", Dec 2025 | https://insights.opensignal.com/reports/2025/12/indonesia/mobile-network-experience | found | 2026-12-15 | Network-measurement firm; HTTP 403, report page unreachable (claims only via search summaries and S158); gated — not accessed. |
| S158 | Telkomsel, "Faster, more consistent every day: Opensignal analysis names Telkomsel leader across 11...", Dec 2025 | https://www.telkomsel.com/en/about-us/news/faster-more-consistent-every-day-opensignal-analysis-names-telkomsel-leader-across-11 | found | 2026-12-15 | Operator press release. Vendor-sourced (operator). |
| S159 | Telkomsel, "GamesMAX Power", promo period 22 Dec 2021 – 31 Dec 2022 | https://www.telkomsel.com/en/games/gamesmax-power | found | 2026-12-15 | Operator first-party page; prices dated. |
| S160 | Google Play Apps & Games (Medium), "Shrinking APKs, growing installs", 2017 | https://medium.com/googleplaydev/shrinking-apks-growing-installs-5d3fcba23ce2 | found | 2026-12-15 | First-party platform analysis; HTTP 403, content via search summary. Global proxy; outside window. |
| S161 | Android Developers, "Reduce game size", live page | https://developer.android.com/games/optimize/game-size | found | 2026-12-15 | First-party platform documentation; fetched. Global proxy. |
| S162 | Martin Mazanec (Medium), "Reduced App size by 42MB — Was it worth it?", undated | https://medium.com/@martinmazanec/shrinked-app-size-by-42mb-was-it-worth-it-ac34f76b14c7 | found | 2026-12-15 | Developer blog; single case study. |
| S163 | Cable.co.uk, "Worldwide mobile data pricing", live | https://www.cable.co.uk/mobiles/worldwide-data-pricing/ | found | 2026-12-15 | Comparison site; Indonesia figure not verified at source. |
| S164 | Cellesim, "Mobile data prices worldwide 2026" | https://cellesim.com/en/mobile-data-prices-worldwide-2026 | found | 2026-12-15 | Third-party republication of S163. |
| S165 | DI-Marketing via SlideShare, "Mobile game market in Indonesia" (2017 survey, n=295) | https://pt.slideshare.net/dimvn/mobile-game-market-in-indonesia | found | 2026-12-15 | Marketing agency deck; outside window. |
| S166 | Statista, "Primary device used for online gaming Indonesia 2025" | https://statista.com/statistics/1116286/indonesia-primary-device-used-for-online-gaming | found | 2026-12-15 | Statistics aggregator; gated — not accessed. |
| S167 | Databoks (Katadata), Ookla H1 2025 province download speeds chart | https://databoks.katadata.co.id/en/technology-telecommunications/statistics/68c8bf710d35f/indonesias-download-speeds-increase-in-the-first-half-of-2025 | found | 2026-12-15 | Data journalism; chart paywalled — gated, not accessed. |
| S168 | Kominfo, *Peraturan Menteri Kominfo No. 2 Tahun 2024 tentang Klasifikasi Gim* (enacted 16 Jan 2024; promulgated 24 Jan 2024, BN 2024 No. 50), full text | https://peraturan.go.id/files/permenkominfo-no-2-tahun-2024.pdf | found | 2026-12-15 | Primary legal text (government). Mirrors: https://jdih.komdigi.go.id/produk_hukum/view/id/890 ; https://peraturan.bpk.go.id/Details/282034/permenkominfo-no-2-tahun-2024 ; https://jdih.komdigi.go.id/produk_hukum/view/id/890/t/peraturan%20menteri%20komunikasi%20dan%20informatika%20nomor%202%20tahun%202024 (search listing only). |
| S169 | SSEK Law Firm (W. Y. Rolindrawan), via Conventus Law, "Indonesia – Pathways Toward Enhanced Child Safety in the Digital Gaming Ecosystem: The IGRS Framework", 6 Dec 2025 | https://conventuslaw.com/report/indonesia-pathways-toward-enhanced-child-safety-in-the-digital-gaming-ecosystem-the-indonesian-game-rating-system-framework/ | found | 2026-12-15 | Law-firm summary. Original https://ssek.com/blog/pathways-toward-enhanced-child-safety-in-the-digital-gaming-ecosystem-the-indonesian-game-rating-system-framework/ not accessed (TLS error). Label-band inconsistency vs primary text. |
| S170 | ABNR Counsellors at Law, "Start a New Game: Entering the Indonesian Video Game Market", 28 May 2026 | https://www.abnrlaw.com/news/start-a-new-game-entering-the-indonesian-video-game-market | found | 2026-12-15 | Law-firm summary; fetched. |
| S171 | Rajah & Tann Asia / AHP, "From Law to Action: Introducing the Indonesia Game Rating System (IGRS)", late 2025 | https://www.rajahtannasia.com/viewpoints/from-law-to-action-introducing-the-indonesia-game-rating-system-igrs/ | found | 2026-12-15 | Law-firm summary; HTTP 403, search snippet only. |
| S172 | Bisnis.com, "5 poin penting jawaban Komdigi soal sengkarut IGRS di platform Steam", Apr 2026 | https://teknologi.bisnis.com/read/20260406/101/1964501/5-poin-penting-jawaban-komdigi-soal-sengkarut-igrs-di-platform-steam | found | 2026-12-15 | Press; search summary only. |
| S173 | Katadata, "Komdigi klaim ada miskomunikasi, Steam belum terhubung IGRS", Apr 2026 | https://katadata.co.id/digital/teknologi/69d3caf536f74/komdigi-klaim-ada-miskomunikasi-steam-belum-terhubung-igrs | found | 2026-12-15 | Press; search summary only. |
| S174 | RRI, "Indonesian government: game ratings on Steam are not official ratings", Apr 2026 | https://rri.co.id/en/national/2312312/indonesian-government-game-ratings-on-steam-are-not-official-ratings | found | 2026-12-15 | State broadcaster; search summary only. |
| S175 | Antara News, "Indonesia's Komdigi clarifies Steam game ratings amid public backlash", Apr 2026 | https://en.antaranews.com/news/411293/indonesias-komdigi-clarifies-steam-game-ratings-amid-public-backlash | found | 2026-12-15 | State news agency; search summary only. |
| S176 | Niko Partners, "Indonesia Game Rating System Heavily Criticized on its Rollout" | https://substack.nikopartners.com/p/indonesia-game-rating-system-heavily | found | 2026-12-15 | Analyst firm newsletter; search summary only. |
| S177 | Antara, "Penuhi PP Tunas, chat di gim wajib ditutup untuk pengguna anak", 30 Apr 2026 | https://www.antaranews.com/berita/5549151/penuhi-pp-tunas-chat-di-gim-wajib-ditutup-untuk-pengguna-anak | found | 2026-12-15 | State news agency reporting ministerial statement. |
| S178 | Bisnis.com, "10 Kewajiban Platform dalam PP Tunas yang Perlu Diketahui PSE", May 2026 | https://teknologi.bisnis.com/read/20260505/101/1971394/10-kewajiban-platform-dalam-pp-tunas-yang-perlu-diketahui-pse | found | 2026-12-15 | Press; search summary only. |
| S179 | Bisnis.com, "PP Tunas Wajibkan Shopee-TikTok Cs Kantongi Izin Orang Tua untuk Transaksi Anak", May 2026 | https://teknologi.bisnis.com/read/20260509/266/1972594/pp-tunas-wajibkan-shopee-tiktok-cs-kantongi-izin-orang-tua-untuk-transaksi-anak | found | 2026-12-15 | Press; search summary only; e-commerce context. |
| S180 | Gizmologi, "PP Tunas resmi berlaku, Komdigi apresiasi...", Mar 2026 | https://gizmologi.id/news/pp-tunas-resmi-berlaku-komdigi-apresiasi/ | found | 2026-12-15 | Tech press; search summary only. |
| S181 | Antara, "Menkomdigi: PP Tunas jaga data anak di ruang digital" | https://www.antaranews.com/berita/5497186/menkomdigi-pp-tunas-jaga-data-anak-di-ruang-digital | found | 2026-12-15 | State news agency; search summary only. |
| S182 | Tempo English, "Kominfo Accused of Being Authoritarian for Blocking Paypal, Steam", Jul 2022 | https://en.tempo.co/amp/1617851/kominfo-accused-of-being-authoritarian-for-blocking-paypal-steam | found | 2026-12-15 | Press; search summary only. |
| S183 | PC Gamer, "Indonesia has blocked Steam, Epic Games, PayPal, and more", Jul 2022 | https://pcgamer.com/indonesia-has-blocked-steam-epic-games-paypal-and-more | found | 2026-12-15 | Games press; search summary only. |
| S184 | Liputan6, "Menkominfo: Akses ke Steam dan PayPal sudah dibuka", Aug 2022 | https://www.liputan6.com/tekno/read/5032641/menkominfo-akses-ke-steam-dan-paypal-sudah-dibuka | found | 2026-12-15 | Press; search summary only. |
| S185 | Digital Policy Alert, event 6268, "Kominfo issues order blocking access to 7 electronic systems..." | https://digitalpolicyalert.org/event/6268-kominfo-issues-order-blocking-access-to-7-electronic-systems-due-to-non-compliance-with-registration-requirement | found | 2026-12-15 | Policy tracker; search summary only. |
| S186 | Mahkamah Agung (MARINews), "Pergeseran paradigma penanganan perjudian..." | https://marinews.mahkamahagung.go.id/artikel/pergeseran-paradigma-penanganan-perjudian-diberantas-atau-d-0Lg | found | 2026-12-15 | Supreme Court news portal; search summary only. |
| S187 | Hukumonline, "KUHP baru berlaku, ini asas hukum yang perlu diketahui", Jan 2026 | https://www.hukumonline.com/berita/a/kuhp-baru-berlaku--ini-asas-hukum-yang-perlu-diketahui-lt695f81a6329b5/ | found | 2026-12-15 | Legal news; search summary only. |
| S188 | Kementerian Sekretariat Negara, "KUHP dan KUHAP Baru Resmi Berlaku...", Jan 2026 | https://www.setneg.go.id/baca/index/kuhp_dan_kuhap_baru_resmi_berlaku_penegakan_hukum_di_indonesia_masuki_era_baru | found | 2026-12-15 | Government (state secretariat); search summary only. |
| S189 | detikINET, "Bikin resah, Menkominfo Budi blokir game Higgs Domino Island", Aug 2023 | https://inet.detik.com/law-and-policy/d-6865293/bikin-resah-menkominfo-budi-blokir-game-higgs-domino-island | found | 2026-12-15 | Press; search summary only. |
| S190 | CNBC Indonesia, "Kuras uang RI triliunan, Kominfo blokir aplikasi Higgs Domino", 12 Aug 2023 | https://www.cnbcindonesia.com/tech/20230812204434-37-462459/kuras-uang-ri-triliunan-kominfo-blokir-aplikasi-higgs-domino | found | 2026-12-15 | Press; search summary only. |
| S191 | Selular.id, "Kominfo beri teguran, penjual chip di game Higgs Domino gigit jari", Feb 2024 | https://selular.id/2024/02/kominfo-beri-teguran-penjual-chip-di-game-high-domino-gigit-jari/ | found | 2026-12-15 | Trade press; search summary only. |
| S192 | detikINET, "Awas, 15 game ini ternyata judi online" | https://inet.detik.com/law-and-policy/d-7462501/awas-15-game-ini-ternyata-judi-online | found | 2026-12-15 | Press; search summary only. |
| S193 | Chambers and Partners, Gaming Law Global Practice Guide, Indonesia chapter | https://gpg-pdf.chambers.com/view/731628805/162/ | found | 2026-12-15 | Legal directory guide; search snippet only. |
| S194 | Mahkamah Agung (MARINews), "Membedah Gacha: Perspektif Hukum Pidana terhadap Perjudian Terselubung dalam Game" | https://marinews.mahkamahagung.go.id/artikel/perspektif-hukum-pidana-terhadap-perjudian-terselubung-0tP | found | 2026-12-15 | Supreme Court news portal (commentary); search summary only. |
| S195 | Bisnis.com, "Cegah dampak hadiah acak gim daring, psikolog dorong penundaan akses digital untuk anak", 11 Dec 2026 | https://teknologi.bisnis.com/read/20261211/564/2028883/cegah-dampak-hadiah-acak-gim-daring-psikolog-dorong-penundaan-akses-digital-untuk-anak | found | 2026-12-15 | Press; search summary only. |
| S196 | Antara English, "Indonesia sets age limits on digital platforms to protect children" | https://en.antaranews.com/news/407207/indonesia-sets-age-limits-on-digital-platforms-to-protect-children | found | 2026-12-15 | State news agency; search summary only. |
| S197 | VOI, "PP Tunas considered at risk of wrong target..." | https://voi.id/en/amp/578293 | found | 2026-12-15 | Press; search summary only. |
| S198 | Investortrust, "Meutya Hafid beberkan aturan lengkap PP Tunas yang resmi berlaku hari ini" | https://investortrust.id/national/98247/meutya-hafid-beberkan-aturan-lengkap-pp-tunas-yang-resmi-berlaku-hari-ini | found | 2026-12-15 | Press; search summary only. |
| S199 | Kontan, "PP Tunas berlaku, platform digital wajib verifikasi usia dan batasi profiling anak", 6 May 2026 | https://industri.kontan.co.id/news/pp-tunas-berlaku-platform-digital-wajib-verifikasi-usia-dan-batasi-profiling-anak | found | 2026-12-15 | Press. |
| S200 | Rödl & Partner, "Major data privacy development: Indonesia enacts implementing regulation for the PDP Law (GR 33/2026)", 3 Nov 2026 | https://www.roedl.com/en/insights/major-data-privacy-development-indonesia-enacts-implementing-regulation-for-the-pdp-law-gr33-2026/ | found | 2026-12-15 | Law/advisory firm summary. |
| S201 | PwC Indonesia, "Government Regulation 33/2026 on Personal Data Protection: key changes and action points" | https://www.pwc.com/id/en/pwc-publications/services-publications/digital-publications/government-regulation-33-2026-personal-data-protection.html | found | 2026-12-15 | Advisory firm; search summary only. |
| S202 | RSM Indonesia, client alert, 18 Sep 2026 | https://www.rsm.global/indonesia/en/node/439 | found | 2026-12-15 | Advisory firm; search summary only. |
| S203 | Conventus Law, "Indonesia: personal data protection under 2026 implementing regulation" | https://conventuslaw.com/report/indonesia-personal-data-protection-under-2026-implementing-regulation/ | found | 2026-12-15 | Law-firm summary aggregator; search summary only. |
| S204 | Direktorat Jenderal Pajak, "Informasi terkait pemungutan PPN (PMSE)" | https://pajak.go.id/id/tentang-pajak/digital | found | 2026-12-15 | Tax authority (primary); search summary only. |
| S205 | Direktorat Jenderal Pajak, SPP-TDLN page | https://pajak.go.id/id/tentang-pajak/spp-tdln | found | 2026-12-15 | Tax authority (primary); search summary only. |
| S206 | DDTCNews, "PPN digital dipungut platform asing, begini skema dan syaratnya" | https://news.ddtc.co.id/berita/nasional/1811010/ppn-digital-dipungut-platform-asing-begini-skema-dan-syaratnya | found | 2026-12-15 | Tax news; search summary only. |
| S207 | Makarim & Taira S., "Safe Zone: Indonesia Launches 2026 Game Rating System" | https://www.makarim.com/news/safe-zone-indonesia-launches-2026-game-rating-system | found | 2026-12-15 | Law-firm summary; TLS certificate error; gated — not accessed. |
| S208 | AHP Client Update, 26 Nov 2025 (PDF) | https://www.ahp.id/clientalert/AHPClientUpdate-26November2025.pdf | found | 2026-12-15 | Law-firm client alert; compressed text not parsed; gated — not accessed. |
| S209 | Bisnis.com, "Ada IGRS, apa urgensi PP Tunas bagi ekosistem gim dan kepastian investasi", May 2026 | https://teknologi.bisnis.com/read/20260515/101/1973879/ada-igrs-apa-urgensi-pp-tunas-bagi-ekosistem-gim-dan-kepastian-investasi | found | 2026-12-15 | Press; HTTP 403; gated — not accessed. |
| S210 | Adjust, "Gaming App Insights Report 2026" (data Jan 2024–Jan 2026), 2026, PDF | https://a.storyblok.com/f/47007/x/20551740ee/gaming-app-insights-report-2026.pdf | found | 2026-12-15 | Measurement-vendor report (primary of S75). Vendor-sourced, client-base benchmark, not market-representative. Added in the 2026-12-15 retention follow-up. |

## Gaps & caveats

- **Free sources only.** Sensor Tower, data.ai, Statista, Niko Partners, Appodeal tools and several vendor reports were paywalled or form-gated and were not accessed. The sub-genre ranks rest on one free Q1 2025 Sensor Tower mirror whose values are images, so the synthesis has ranks without shares.
- **Proxy-heavy on the loop decisions.** Every session-length and retention benchmark is vendor SDK data. The Indonesia and SEA figures (D1 21%; SEA D1/D7/D28) cover all genres, and the genre splits are global; none is Indonesian casual data. These datasets are not market-representative. F3 and F4 borrow their direction, not their numbers.
- **All-genre spend data.** Every Indonesian spend and payer figure covers all genres and is dominated by Mobile Legends players. Casual spend is likely lower; this is unmeasured.
- **Modelled estimates.** The market-size, revenue and revenue-mix figures are modelled, so they are capped at Medium confidence.
- **Online panels.** Jakpat, Rakuten and Ipsos are online panels, not probability samples. APJII is the only random-sample source, and it covers all genres.
- **Taxonomy breaks.** The data.ai 2023 "hypercasual #1" and the Sensor Tower 2025 sub-genres are not comparable, so no 2021 to 2026 genre trend is claimed.
- **Regulation.** Permen 2/2024 was read in full. The texts of PP Tunas, PP 33/2026 and Permen Komdigi 9/2026 were not read, so claims resting on them are Medium or Low. Nothing here is legal advice.
- **"Casual" is four constructs.** Sensor Tower's store sub-genre taxonomy, Jakpat 2023's session-length "casual", Rakuten's stated preference for casual games and the Undip self-identified casual sample are not one population. Where two are combined, their agreement is directional only. `evidence.md`'s confidence rule does not say whether a summary-capped source can count as an independence leg; this review treated it as one for direction only.
- **One Jakpat wave carries much of the behavioural data.** Motive, time of day, day of week, IAP incidence, spend brackets and device come from one 2025 online-panel wave with an unreconciled n (590, 1,203 or "811") in which Mobile Legends is played by 52%. Treat its figures as one source.
- **Solo-developer feasibility is outside the evidence.** Live-ops capacity, UA budget and the content cost of a progression layer bear on F1, F3 and F5. No source here measures them, and UA and CPI were out of scope.
- **Payer concentration is unmeasured for Indonesia.** One external vendor report puts the whale share of revenue higher in SEA [ref: R7, see references.md]; F5's high price tier rests on it as a labelled rationale.
- **Language localization and data cost.** No source measures the effect of a Bahasa Indonesia UI or store listing on downloads, or how prepaid data cost shapes tolerance for downloads and video ads. Both go to the store-listing A/B and the ads-vs-pay survey.
- **Deferred decision: off-store sales.** Store IAP estimates miss direct-to-consumer and web top-up spend, which is common in SEA [S32][S3]. Selling currency off-store is a scale-stage decision with re-classification consequences [S168], not a launch finding.
- **Unanswered:** Q11, by design.

## Principal Researcher QA (2026-12-15)

- **Readiness verdict:** ready-with-flags. Every Q1 to Q11 has one row, Q11 is honestly `Unanswered` with a destination, each F1 to F7 names a Structural Lever, all four build decisions are covered, and no finding is a surface-level UI change. The flags are labelling, citation and inference problems to resolve before `/review-research`. None of them removes a finding.
- **Flagged for resolution:** 17 content issues in 18 inline callouts (the shipment-collapse inference is flagged at both TL;DR 5 and F7).
  - Three uses of quarantined inferences as evidence: the shipment collapse (TL;DR 5, F7), rewarded eCPM ordering applied to Indonesia (F5), and Ojol as a download driver (F2).
  - One factual error: tycoon does not appear in the download top 10 (Theme 1 read).
  - One wrong citation: S122 for e-wallet rail dominance (F6).
  - One legal paraphrase that turns Art. 14(b)'s "and" into "or" (F5).
  - Missing or dropped labels: all-genre, Semarang sample, proxy and Low confidence (TL;DR 2, TL;DR 4, Themes 2 and 3), plus a 2022 rank stated in the present tense (Theme 1 intro).
  - Researcher inferences presented without a label: progression rationale (Theme 1, F1), two-mode loop (F3), "D1 decides the game" (F4).
  - Q10 `Answered` with unresolved items unnamed; the Status was not changed.
  - Cross-implication gaps: no target-age-rating decision, PP Tunas nudge and profiling rules not carried into F3 and F5, and an F2/F4 overlap.
  - Section order differs from the litreview template.
- **Prose pass:** 5 rewrites and 1 em-dash removed. Em-dashes in the coverage heading, the theme headings, the F# ID forms, the reproduced refuted/weak lines and the sources table were left intact for the coverage parsers.
- **External validation:** not run this pass. The on-disk checks took priority, and no `references.md` entries were added.
- **Checks passed:** the refuted/weak section matches `evidence.md` line for line. The sources table matches all 209 rows of `sources.md`. No confidence label is higher than `evidence.md` gives. The validation methods in the Evidence gaps table are testable, though none states a pass/fail threshold yet.

### Author resolution (2026-12-15)

The author resolved 16 of the 17 flagged items against `evidence.md` and removed their 17 inline callouts. The fixes were:

- added labels where they were missing (all-genre, Low, online panel);
- narrowed overreaching claims to what the cited source supports:
  - the Semarang sample is no longer stated as national;
  - phone use is reported as multi-answer;
  - the format-level eCPM ordering is presented as vendor data, not Indonesian data;
  - e-wallet dominance is now cited to payment vendors;
- corrected the tycoon factual error;
- restated Art. 14(b) as a conjunctive ("and") test;
- dated the 2022 download rank;
- removed the quarantined Ojol attribution and the installed-base inference, or labelled them as inference;
- relabelled the progression structure and the longer evening/weekend session as hypotheses;
- replaced the causal "D1 decides" title;
- reconciled the F5 fixed-model clause with soft-launch testing;
- downgraded the Q10 coverage row to `Partial`, with its open items named;
- restored the template's section order.

No finding was added, and no confidence label was raised.

**Still open, for `/review-research`:** the gaps-and-overlaps flag (no implication decides the target age rating, the PP Tunas bans on nudges and profiling are not carried into F3/F5, and F2 and F4 overlap). The target age rating is a product decision for the user. Resolved at peer review (2026-12-15): the constraints are written as conditionals on the rating, the PP Tunas nudge reading is carried into F3 and F5, and F4 owns the onboarding sequence while F2 owns its content. The rating itself remains the user's decision.

## Peer Review

### Debate of 2026-12-15 (litreview; moderated by the Principal Researcher, Mode C)

- **Panel:** Skeptic / Methodologist, Domain Expert / Contextualist, Evidence Auditor / Steelman, run chained so each later seat read the earlier ones.
- **Judged against:** the README `## Goal`. A solo developer will choose genre, core loop, monetization model and device targets for an Indonesian casual game from F1 to F7, so the bar is whether a decision changes, not whether a decimal moves.
- **Calibration rule (litreview):** a confidence label may only move to match `evidence.md` and its confidence rules. The Domain Expert's external sources (R1 to R14) validate a labelled rationale. None of them raises a label or stands in for an `evidence.md` claim.
- **Readiness:** Go stands. 0 Robust, 7 Strengthen, 0 Unsupported. All seven F# map to a Structural Lever, and none is a surface-level tweak. Apply on approval. Action 1 (the S92 source row) must land before any PRD quotes the SEA retention benchmarks.

### Skeptic / Methodologist

- Claim-level labels are honest and match `evidence.md`. The validity problems sit one level up, in the step from evidence to implication.
- **F1 has one fatal clause.** It excludes hyper-casual using gross-IAP revenue ranks, in a market where the study's own S94 puts ads at 55 to 70% of revenue. The corpus also shows hyper- and hybrid-casual leading SEA downloads and D1.
- **F5's headline repeats a claim `evidence.md` quarantined** ("A hybrid model ... is the default"), and its pricing maps period-total, all-genre spend brackets onto per-item prices (a unit error).
- **"Casual" is four constructs** (Sensor Tower taxonomy, Jakpat 2023 session-length class, Rakuten stated preference, Undip self-identified sample), aggregated as one population.
- **One Jakpat 2025 wave** (n unreconciled at 590, 1,203 or "811"; Mobile Legends played by 52%) carries motive, timing, IAP incidence, spend and gender. The evening and weekend peak may be midcore squad play, and the only casual sample points to daytime waiting-time play.
- Contrary evidence left unweighed: non-local chart leaders against F2, above-90% 4G against F7's offline clause, Adjust's 33-minute APAC session against the 5-minute proxy.
- Smaller items: the cross-vendor splice in Theme 4, "binding constraint" and "because" as untested causal claims, TL;DR 4's unsourced pure-ads clause, TL;DR 5's quarantined "getting older", F6's low leverage, and the undecided target age rating on which F1, F3 and F5 constraints branch.

### Domain Expert / Contextualist

- **F1's conclusion is corroborated externally while its argument is invalid.** Global industry sources document hyper-casual's commercial decline, the move to hybrid-casual and puzzle's lead in hybrid-casual revenue (R6 to R9, global proxy, vendor or newsletter). Proposed keeping the clause and re-evidencing it.
- **F2's mechanism is mislabelled.** Cultural and genre proximity research (R5) supports "shared genre structure, local content" as an appeal and selection pattern, not a comprehension effect. Proposed moving F2's lever to acquisition and store conversion, and noted that proximity varies by region and class inside a nation, so a concept test should sample outside Java.
- **F3's micro-session core is well grounded** in the casual-games literature (R1 to R4, R13). Live-event scheduling commits a solo developer to live-ops. Rescue-type rewarded continues conflict with the stress-relief motive.
- **F4 should be judged on D7, not D1.** Retention-prediction research (R10) finds first-session data predicts poorly and first-week data far better.
- **F5 is the documented industry direction (R6 to R8),** but SEA payer concentration (R7) argues for a price ladder with a high tier, not sachet tiers only. Loot-box research and the global regulatory survey (R11, R12) support avoiding paid randomness.
- **F6 changes no decision** for a Play-only build and should fold into F5. **F7's offline clause is unsupported;** memory budget is a real constraint at the entry tier (R14).
- Missing: a solo-developer feasibility lens, payer concentration, competitive density in puzzle, language localization, data cost on prepaid quotas, and organic acquisition channels.

### Evidence Auditor / Steelman

- 41 citations spot-checked; 36 trace cleanly. **Defects:** A1, S92 is cited as read at the primary PDF in `evidence.md` but its `sources.md` row still says "gated — not accessed"; A2, Adjust's 27% appears as both the all-genre average and the top genre's D1; A3, the local-share range drops the Agate 0.5% figure; A4, the phone-play High label drops its independent third source [S51]; A5, "2025 shipments" generalises one quarter; A6, the header still says S1..S209.
- **Confidence rulings:** gender is "High for direction only; Med for every figure; constructs differ", and the summary cap is not breached under that wording. Idle-time play is High only for the broad construct. The Q5 row should split Medium (when and why) from Low (how long). F1 must split its single Medium.
- **Coverage audit:** the set comparison passes. Rows Q1, Q2, Q5, Q7, Q8, Q9 and Q10 need edits, and Q8 must be re-pointed before F6 changes.
- **Adjudications:** R6 to R8 cannot carry F1's clause as a finding, only as external validation of a labelled inference, so the clause survives in a narrower form. Rejected the F2 lever swap because "acquisition" is not one of the four Structural Levers. Steelmanned F3's evening timing as a reach default, and F5's headline as a labelled design inference whose strongest part is its regulatory architecture. F6 should merge into F5, through a stub, because the coverage contract has no merged state.
- **Use of R1 to R14:** R1, R5, R10, R11, R12 are read academic sources; R6 to R9 and R14 are industry or vendor; R2, R3, R4 and R13 are weaker reads that must never be the sole support for a sentence.

### Moderator rulings on the contested points

1. **F1 hyper-casual clause.** Neither "remove" nor "keep as written". The Auditor's split of mechanic from business model resolves it. The IAP-rank argument is withdrawn because it measures the wrong revenue stream. The clause survives as "do not build a pure ad-funded hyper-casual business", labelled a Low design inference, with R6 to R8 logged as external validation. Two facts temper the Skeptic's counter-argument: the corpus already holds in-corpus support for the hybrid direction (AppsFlyer, hybrid monetization in Asia from about 8% to about 26 to 27% of gaming apps, Low, [S30][S31]), and the 27% "highest D1" for hyper- and hybrid-casual equals Adjust's rounded all-genre average in the primary report [S210], so only the ordering favours them.
2. **F2 lever.** Keep **Cognitive Load & Mental Models**, scoped to simulation and time-management cores as a hypothesis. "Acquisition and store conversion" is not one of the four Structural Levers in `PLAN.md` and the coverage contract, so a swap would fail the leverage gate. The featuring benefit is recorded as a labelled inference. Time-to-Aha moves off F2: **F4 owns the onboarding sequence; F2 owns the content of the world** the player onboards into. This closes the open F2/F4 overlap flag.
3. **F6.** Kept as a numbered stub pointing to F5, not retired as `Unsupported`. `Unsupported` means "not grounded enough to stand, or a surface-level tweak"; F6 is neither. Its rails content is grounded at Med and it maps to Flow Topology; only its standalone leverage for a Play-only build is low. A numbered item inside `## Design implications` is the litreview `F#` form the coverage contract defines, so the ID stays defined, nothing is renumbered, and a PRD can dispose of F6 as `Adopted` through F5's slice or as `Rejected`. Retiring it would also force step 6d to drop Q8 to `Unanswered` for content that is in fact supported. Q8 and Q10 are re-pointed to F5 in the same pass (actions 37 and 39).
4. **F3 evening and weekend timing.** The Auditor's reading holds: the confound weakens a claim about *casual* players, not a scheduling default for reaching phone gamers. Keep it as a reach default at Low, systemic not authored, optional and never gating.
5. **F5 quarantine.** A design implication is an inference by nature. The defect is the missing label, not the inference. Relabel, lead with the regulatory architecture, and do not raise confidence on external data.
6. **F4 metric.** D7 is the decision metric with D1 as a floor (R10, single-title study, used as rationale for the metric only).
7. **Target age rating.** A product decision for the user, not a research finding. The constraints are rewritten as conditionals on the rating.
8. **Gender summary cap.** The Auditor's ruling stands. A capped source can serve as an independence leg for direction; `evidence.md`'s confidence rule is ambiguous on this and the ambiguity is recorded under Gaps.

### Impact & Leverage Gate

| F# | Structural Lever | Gate result |
|---|---|---|
| F1 | Core Interaction Paradigm; Cognitive Load | Pass. Highest-leverage decision in the study. |
| F2 | Cognitive Load & Mental Models (sim and time-management cores) | Pass, as a hypothesis routed to a concept test. |
| F3 | Flow Topology; Time-to-Aha | Pass. |
| F4 | Time-to-Aha; Flow Topology | Pass. The recommendations are market-independent; the Indonesian and SEA evidence calibrates the go/no-go gate. |
| F5 | Flow Topology; Core Interaction Paradigm | Pass. |
| F6 | Flow Topology, through F5 | Pass in form; low standalone leverage, so folded into F5 as a stub. Not a surface tweak. |
| F7 | Time-to-Aha; Flow Topology | Pass. |

No finding is a surface-level UI, colour, button or micro-copy change. No `No-Go (Low Leverage)` verdict applies.

### Strengthened findings

| Finding | Verdict | Confidence Δ | Action |
|---|---|---|---|
| F1 — Genre architecture | Strengthen | ↓ (single Medium split: Medium core; High casino and wager constraint; Low hyper-casual exclusion and progression layer) | Narrow the claim: withdraw the IAP-rank argument against hyper-casual; restate as "not a pure ad-funded hyper-casual business", a labelled inference with R6 to R8 as external validation; add rank-not-share, classifier, Roblox and competitive-density caveats (action 18). |
| F2 — Mental-model transfer | Strengthen | unchanged (Low) | Add a caveat: mechanism becomes a hypothesis for sim and time-management cores; lever stays Cognitive Load only; add contrary cases and the award selection effect; concept test gets a threshold and a sample outside Java (action 19). |
| F3 — Interruptible micro-session loop | Strengthen | ↓ for the evening and weekend layer (now Low, stated); core unchanged (Medium) | Narrow the claim: evening and weekend as a reach default, not a casual finding; systemic, optional depth layer; name the midcore confound, the Undip tension, the Adjust 33-minute figure and the rescue-node tension (action 20). |
| F4 — Front-loaded first-session value | Strengthen | unchanged (Low to Medium) | Recalibrate the claim: drop "because"; split the cross-vendor figures; add the client-mix caveat; set a D7 go/no-go with D1 as a floor against the SEA and Indonesia benchmarks (action 21). |
| F5 — Hybrid monetization architecture | Strengthen | unchanged overall (Low to Medium); label split to show the constraint's existing High/Med | Add a caveat: label the headline a design inference; lead with the regulatory architecture; replace the bracket-to-price mapping with a ladder set from soft-launch data; prefer value-adding rewarded nodes; absorb F6's content (action 22). |
| F6 — Purchase-path topology | Strengthen | unchanged (Med for rails) | Narrow to a numbered stub pointing to F5; move its decision-bearing content into F5; record off-store sales as deferred; re-point Q8 and Q10 to F5 (actions 23, 37, 39). |
| F7 — Low-end, small-download, offline-tolerant architecture | Strengthen | ↓ for offline (now Low); core unchanged (Medium) | Narrow the claim: offline becomes interruption and reconnect tolerance; "Q3 2025" not "2025"; state the 2026 up-market shift; memory target from soft-launch analytics; full offline play is a hypothesis that trades against ad revenue (action 24). |

### Actions to apply

Each action names its target, quotes the original wording verbatim, and gives the replacement. Apply in order; the line-level edits (2 to 17) do not overlap the whole-block replacements (18 to 25).

**Sources and factual defects**

1. **Target:** `sources.md`, row S92 (Auditor A1). In the retention follow-up the GameAnalytics 2025 benchmarks PDF was opened directly at the investgame.net mirror and its SEA figures were extracted as text. The row was marked gated only because the genre tables are images. `evidence.md`'s rule that gated sources are never cited as support is therefore not breached, but the row must say so.

Original (`sources.md`):
```text
| S92 | GameAnalytics, 2025 Mobile Gaming Benchmarks PDF (genre tables) | https://investgame.net/wp-content/uploads/2025/02/2025-GameAnalytics-Mobile-Gaming-Benchmarks.pdf | found | 2026-12-15 | SDK vendor report mirror; not reached (S74 used instead); gated — not accessed. |
```
Replace with:
```text
| S92 | GameAnalytics, "2025 Mobile Gaming Benchmarks" (PDF mirror; primary of S74) | https://investgame.net/wp-content/uploads/2025/02/2025-GameAnalytics-Mobile-Gaming-Benchmarks.pdf | found | 2026-12-15 | SDK vendor report mirror. Read in the 2026-12-15 retention follow-up: the PDF was opened directly at this URL and its regional figures (SEA D1 18.28%, D7 3.33%, D28 0.82%; playtime; sessions per day) and genre prose were extracted as text. Not gated. The genre tables are images and were not machine-read, so no figure is taken from them. Vendor-sourced; not market-representative. |
```

2. **Target:** `SYNTHESIS.md`, `## Sources table (S1..Sn)`, row S92 (mirror of action 1).

Original (`SYNTHESIS.md`):
```text
| S92 | GameAnalytics, 2025 Mobile Gaming Benchmarks PDF (genre tables) | https://investgame.net/wp-content/uploads/2025/02/2025-GameAnalytics-Mobile-Gaming-Benchmarks.pdf | found | 2026-12-15 | SDK vendor report mirror; not reached (S74 used instead); gated — not accessed. |
```
Replace with the same row as action 1.

3. **Target:** `SYNTHESIS.md`, header (Auditor A6).

Original (`SYNTHESIS.md`):
```text
- **Evidence base:** `evidence.md` (verified claims only; refuted and weak claims are reproduced at the end and never used as findings) and `sources.md` (S1..S209, all `found`, accessed 2026-12-15).
```
Replace with:
```text
- **Evidence base:** `evidence.md` (verified claims only; refuted and weak claims are reproduced at the end and never used as findings) and `sources.md` (S1..S210, all `found`, accessed 2026-12-15). External sources used only to validate labelled rationales are in `references.md` (R1..R14).
```

4. **Target:** `SYNTHESIS.md`, Theme 1, local-share bullet (Auditor A3).

Original (`SYNTHESIS.md`):
```text
- Indonesian developers hold a single-digit share of the domestic market (2.5 to 5% in 2025 to 2026 statements).
```
Replace with:
```text
- Indonesian developers hold a single-digit share of the domestic market (about 0.5 to 5% in 2025 to 2026 statements; the figures conflict).
```

5. **Target:** `SYNTHESIS.md`, Theme 2, phone-play bullet (Auditor A4).

Original (`SYNTHESIS.md`):
```text
- 93 to 96% of gamers play on a phone (multi-answer item: 28% also play on PC/laptop, 16% on console). (confidence: High; online panels) [S49][S50]
```
Replace with:
```text
- 93 to 96% of gamers play on a phone (multi-answer item: 28% also play on PC/laptop, 16% on console); a second firm found 69% prefer a smartphone (Jan 2022). (confidence: High; Jakpat online panels, plus Vero × Decision Lab, pandemic-period, thin method) [S49][S50][S51]
```

6. **Target:** `SYNTHESIS.md`, Theme 4, bullets on the 27% figure (Auditor A2). The Adjust primary report [S210], as extracted in the retention follow-up, states both that all-genre D1 was 27% in 2025 and that hybrid-casual and hyper-casual had the highest D1, "both 27%". The two are consistent only within rounding, so only the ordering is usable.

Original (`SYNTHESIS.md`):
```text
- By genre (global only): hyper-casual and hybrid-casual have the highest D1 (27%);
```
Replace with:
```text
- By genre (global only): hyper-casual and hybrid-casual have the highest D1 in Adjust's data (27%, the same as Adjust's rounded all-genre average, so only the ordering is usable);
```
Original (`SYNTHESIS.md`):
```text
- Adjust 2025: all-genre D1 averages 27%, and hypercasual and hybrid-casual have the highest D1. (confidence: Med; vendor-sourced, global proxy) [S75]
```
Replace with:
```text
- Adjust (2025 data): all-genre D1 averages 27%, and hypercasual and hybrid-casual have the highest D1, also reported as 27%. Both figures appear in the primary report, so the genre lead over the average is within rounding. (confidence: Med; vendor-sourced, global proxy) [S75][S210]
```

7. **Target:** `SYNTHESIS.md`, Theme 4, first bullet (Skeptic X3, the cross-vendor splice). Split into two bullets.

Original (`SYNTHESIS.md`):
```text
- Southeast Asia, all genres: the median game has D1 18.28%, D7 3.33% and D28 0.82% (GameAnalytics 2025, 2024 data). In Indonesia, D1 across all genres is 21% (Adjust 2026). Roughly 1 in 5 players returns the next day and under 1 in 100 is still playing at four weeks. (confidence: Med; all-genre, vendor-sourced, not market-representative; SEA proxy for the GameAnalytics figures) [S92][S210]
```
Replace with:
```text
- Southeast Asia, all genres: the median game has D1 18.28%, D7 3.33% and D28 0.82% (GameAnalytics 2025, 2024 data). Under 1 in 100 players of the median SEA game is still playing at four weeks. (confidence: Med; SEA proxy, all-genre, vendor-sourced, not market-representative) [S92]
- Indonesia, all genres: D1 is 21% in Adjust's 2026 report (data Jan 2024 to Jan 2026). This is a different vendor and client base from the GameAnalytics figures, not the same cohort. (confidence: Med; all-genre, vendor-sourced, not market-representative) [S210]
```

**TL;DR**

8. **Target:** `SYNTHESIS.md`, TL;DR 2 (Skeptic X2; Auditor ruling 2).

Original (`SYNTHESIS.md`):
```text
2. **Play fills free time and peaks in the evening and at weekends.** 82% of gamers play to fill free time (all-genre). In one casual-specific sample (n=170, Semarang), 52% play while waiting. 78% play mostly between 18:00 and 00:00, and Sunday play (91%) far exceeds weekday play (52 to 54%) (all-genre, online panel). Session length is known only from an APAC vendor proxy (median about 5 minutes). [S53][S57][S76][S74]
```
Replace with:
```text
2. **Play fills idle time; reported play peaks in the evening and at weekends.** 82% of gamers play to fill free time (all-genre). In one casual-specific sample (n=170, Semarang, mostly aged 18 to 20), 52% play while waiting. 78% play mostly between 18:00 and 00:00, and Sunday play (91%) far exceeds weekday play (52 to 54%) (all-genre, one online-panel wave in which Mobile Legends dominates, so midcore play may drive the peak). Session length is known only from an APAC vendor proxy (median about 5 minutes). [S53][S57][S76][S74]
```

9. **Target:** `SYNTHESIS.md`, TL;DR 3 (Skeptic X1; Auditor ruling 1).

Original (`SYNTHESIS.md`):
```text
3. **Women are over-represented among casual, puzzle and simulation players.** Two independent survey firms agree on this; it is the only strong demographic signal. [S50][S55][S53][S54]
```
Replace with:
```text
3. **Women are over-represented among players who prefer casual, puzzle and simulation games.** Two independent survey firms agree on the direction, though they measure different constructs (stated preference for casual games vs for puzzle). It is the only strong demographic signal, and it is strong for direction only. [S50][S55][S53][S54]
```

10. **Target:** `SYNTHESIS.md`, TL;DR 4 (Skeptic: unsourced clause).

Original (`SYNTHESIS.md`):
```text
A pure-ads model pays only at large install volumes; a pure-IAP model meets a market where half of spenders stay under Rp100k.
```
Replace with:
```text
Read together, these figures argue against either pure model (researcher inference, not a sourced claim): ad yield per impression is lower here, and about half of spenders stay under Rp100k in total game spend.
```

11. **Target:** `SYNTHESIS.md`, TL;DR 5 (Skeptic; Auditor A5).

Original (`SYNTHESIS.md`):
```text
5. **The device floor is low and getting older.** About 77% of mobile web traffic is Android. Most 2025 shipments were entry-level phones.
```
Replace with:
```text
5. **The device floor is low.** About 77% of mobile web traffic is Android. More than half of Q3 2025 shipments were entry-level phones.
```

**Themes**

12. **Target:** `SYNTHESIS.md`, Theme 1, second bullet (Skeptic: independence of data.ai and Sensor Tower).

Original (`SYNTHESIS.md`):
```text
Two independent modelled sources describe the same high-volume, low-revenue-per-download shape.
```
Replace with:
```text
Two modelled sources describe the same high-volume, low-revenue-per-download shape; they were independent for the 2022 figure, though data.ai is now part of Sensor Tower.
```

13. **Target:** `SYNTHESIS.md`, Theme 1, sub-genre bullet and Designer's read (Skeptic: classifier, concentration, Roblox; Auditor F1).

Original (`SYNTHESIS.md`):
```text
- Q1 2025, Indonesia: 8 of the top 10 download sub-genres are casual.
```
Replace with:
```text
- Q1 2025, Indonesia: 8 of the top 10 download sub-genres are casual, by the researcher's classification of Sensor Tower's sub-genres (Driving/Flight, Sandbox and Customization counted as casual; Sensor Tower itself reads the list as "strong appetite for fresh casual titles").
```
Original (`SYNTHESIS.md`):
```text
Match-3 is the only casual sub-genre in the IAP top five, and Simulation|Sandbox is the only casual sub-genre in both the download and the revenue top 10.
```
Replace with:
```text
Match-3 is the only casual sub-genre in the IAP top five, and Simulation|Sandbox is the only casual sub-genre in both the download and the revenue top 10. These are ranks, not shares, from one quarter of one dataset, and a rank may reflect a single incumbent title: Candy Crush Saga is the only match-3 title in the Q1 2025 game revenue top 10. Roblox is #4 by downloads and #6 by revenue, and the study did not record its Sensor Tower sub-genre. If it is Simulation|Sandbox, the Sandbox overlap describes Roblox rather than an open casual opportunity. That is an open check.
```

14. **Target:** `SYNTHESIS.md`, Theme 2, gender confidence and local-life pattern (Auditor ruling 1; Skeptic selection effect).

Original (`SYNTHESIS.md`):
```text
  (confidence: High; two independent firms; online panels) [S50][S55][S53][S54]
```
Replace with:
```text
  (confidence: High for direction only; Med for every figure; two independent firms whose constructs differ, stated preference for casual games vs for puzzle; online panels) [S50][S55][S53][S54]
```
Original (`SYNTHESIS.md`):
```text
  (confidence: Med; association, not causation; editorial awards are not adoption metrics) [S18][S19][S2][S26][S28]
```
Replace with:
```text
  (confidence: Med; association, not causation; editorial awards are not adoption metrics) [S18][S19][S2][S26][S28]
- Against the pattern: none of the Q1 2025 top 10 games by downloads is local-themed [S2]; local developers hold about 0.5 to 5% of the market (Theme 1); Best Made in Indonesia is limited to Indonesian developers and so selects on local themes; and no source counts local-themed games that failed. (confidence: Med for the chart composition; the selection effect is a researcher reading)
```

15. **Target:** `SYNTHESIS.md`, Theme 3, idle-time and time-of-day bullets, plus a new bullet (Skeptic Theme 3; Auditor ruling 2).

Original (`SYNTHESIS.md`):
```text
- Among adult casual players in Semarang, 52% play while waiting and 27% in free time. They prefer lightweight, uncomplicated, quick games. The direction matches Jakpat's "fill free time". (confidence: High for direction; Med for exact figures; n=170 convenience sample) [S57][S53]
```
Replace with:
```text
- Among casual players in Semarang (n=170, mostly aged 18 to 20, convenience sample), 52% play while waiting, 27% in free time and 7% before bed. They prefer lightweight, uncomplicated, quick games. This agrees with Jakpat's all-genre "fill free time" only on the broad construct that play fills idle time; the two survey items differ. (confidence: High for the broad direction; Med for "while waiting" specifically, which is single-source, and for the exact figures) [S57][S53]
```
Original (`SYNTHESIS.md`):
```text
- 78% play mostly between 18:00 and 00:00. Play on Sunday (91%) and Saturday (83%) far exceeds Monday to Thursday (52 to 54%). (confidence: Med; all-genre, self-report, online panel) [S76]
```
Replace with:
```text
- 78% play mostly between 18:00 and 00:00. Play on Sunday (91%) and Saturday (83%) far exceeds Monday to Thursday (52 to 54%). The panel is the Jakpat 2025 wave in which Mobile Legends is played by 52% of gamers, so evening squad play in midcore games may drive the peak. On context it is in tension with the casual sample's waiting-time play above. (confidence: Med; all-genre, self-report, online panel) [S76]
```
Original (`SYNTHESIS.md`):
```text
- APAC/global proxy: the median game session is about 5 min in Asia, at about 4 sessions a day and 21 to 22 min per game per day. (confidence: Med; vendor-sourced, not market-representative) [S74]
```
Replace with:
```text
- APAC/global proxy: the median game session is about 5 min in Asia, at about 4 sessions a day and 21 to 22 min per game per day. (confidence: Med; vendor-sourced, not market-representative) [S74]
- Adjust gives an APAC *average* session of 33.14 min in 2025. Its base (top 5,000 apps, average not median) is likely midcore-skewed, so it is set aside as a casual benchmark. (confidence: Low; vendor-sourced, APAC proxy, all-genre) [S75]
```

16. **Target:** `SYNTHESIS.md`, Theme 4 heading (Skeptic; Domain Expert; Auditor). "Binding constraint" is a comparative causal claim no source tests.

Original (`SYNTHESIS.md`):
```text
## Theme 4 — Retention is the binding constraint, and Asia retains worst
```
Replace with:
```text
## Theme 4 — Retention is low everywhere, and lowest in Asia
```

17. **Target:** `SYNTHESIS.md`, Theme 4, decline bullet (Skeptic: vendor client-mix).

Original (`SYNTHESIS.md`):
```text
- Two vendor datasets agree that D1 declined into 2024/2025 and that median D7 is single-digit. (confidence: Med) [S74][S75]
```
Replace with:
```text
- Two vendor datasets agree that D1 declined into 2024/2025 and that median D7 is single-digit. Both are SDK client bases whose mix changes year to year, which may account for part of the decline. (confidence: Med) [S74][S75]
```

**Design implications (F1 to F7)**

18. **Target:** `SYNTHESIS.md`, F1 (whole item).

Original (`SYNTHESIS.md`):
```text
1. **F1 — Genre architecture: a puzzle or light-simulation core with a progression spine, not a one-mechanic hyper-casual or a casino game.**
   - **Lever:** Core Interaction Paradigm; Cognitive Load.
   - **Evidence:** Casual sub-genres win downloads (8 of the top 10 in Q1 2025), but only match-3, sandbox sim, virtual casino and tycoon reach the revenue top 10 [S2][S3]. Puzzle, board and card retain best over the medium term (global proxy) [S74]. The audience skews female for puzzle and simulation [S50][S55][S53].
   - **Recommendation:** choose a core mechanic from block or match puzzle or sandbox-style light simulation, the casual sub-genres with a download or revenue rank in Q1 2025. Wrapping it in a long progression structure (levels, a meta-layer to build or decorate) that IAP can be sold into is a hypothesis, inferred from match-3's revenue rank, not a finding; test it in soft launch.
   - **Constraint (Q10):** rule out domino/gaple/casino formats despite their revenue rank. Any chance-wager mechanic forces 18+ [S168]. Transferable chips are the exact mechanic that got Higgs Domino removed from the stores [S189][S190]. Confirm with Indonesian counsel before launch.
   - **Confidence:** Medium. Sub-genre ranks come from one modelled dataset for one quarter.
```
Replace with:
```text
1. **F1 — Genre architecture: a hybrid-casual game, meaning an instant puzzle or light-simulation core with a progression or meta layer; not a pure ad-funded hyper-casual business, and not a casino game.**
   - **Lever:** Core Interaction Paradigm; Cognitive Load.
   - **Evidence:**
     - Casual sub-genres take 8 of the top 10 download slots in Q1 2025 (researcher's classification of Sensor Tower's sub-genres). Only match-3, sandbox sim, virtual casino and tycoon reach the revenue top 10, ranked by gross IAP [S2][S3]. These are ranks, not shares, from one dataset for one quarter, and a rank may reflect one incumbent title (Candy Crush Saga for match-3; *Block Blast!* for block-puzzle download growth). Roblox's sub-genre is an open check (Theme 1).
     - Puzzle, board and card retain best over the medium term (global proxy) [S74].
     - Hyper- and hybrid-casual titles lead SEA download charts (Q1 2025, SEA proxy) [S2][S3]. Adjust ranks them highest on D1 globally, at 27%, which equals its rounded all-genre average, so only the ordering is usable [S210].
     - Hybrid monetization (IAP plus ads) in Asia rose from about 8% of gaming apps in 2023 to about 26 to 27% in Q1 2025 (Low; APAC proxy, vendor-sourced, snippet-only) [S30][S31].
     - Women are over-represented among players who prefer puzzle and simulation (direction only; constructs differ) [S50][S55][S53].
   - **Recommendation:**
     - Choose a core mechanic from block or match puzzle or sandbox-style light simulation, the casual sub-genres with a download or revenue rank in Q1 2025.
     - Wrap it in a progression or meta layer (levels, a meta-layer to build or decorate) that IAP can be sold into. This is a hypothesis inferred from match-3's revenue rank, not a finding; test it in soft launch.
     - Do not build a pure ad-funded hyper-casual business. This is a design inference, not an `evidence.md` claim. The gross-IAP ranks above cannot judge an ad-funded genre in a market where ads carry an estimated 55 to 70% of revenue [S94], so they are not the argument. The argument is that the pure hyper-casual model depends on a paid-UA testing pipeline a solo developer does not have, and that ad yield here is lower than in the markets where that model was built (interstitial eCPM about one-third of the US, Low) [S106]. External global-proxy industry sources report hyper-casual's commercial decline and the shift to hybrid-casual [ref: R6, R7, R8, see references.md]. UA and CPI are outside this study's scope, so the clause stays Low.
     - Puzzle is the most contested hybrid-casual segment globally [ref: R6, R9, see references.md], and competitive density in Indonesia is unmeasured (Q1). Differentiation (F2) is what makes the segment enterable.
   - **Constraint (Q10):** rule out domino/gaple/casino formats despite their revenue rank. Any chance-wager mechanic forces 18+ [S168]. Transferable chips are the exact mechanic that got Higgs Domino removed from the stores [S189][S190]. Confirm with Indonesian counsel before launch.
   - **Confidence:** split. Medium for the puzzle or light-sim core (one modelled dataset, one quarter). High for the casino and wager exclusion as a constraint (Permen 2/2024 text). Low for the pure hyper-casual exclusion and for the progression layer, both inferences.
```

19. **Target:** `SYNTHESIS.md`, F2 (whole item).

Original (`SYNTHESIS.md`):
```text
2. **F2 — Mental-model transfer: set the proven mechanic inside an everyday Indonesian schema.**
   - **Lever:** Cognitive Load & Mental Models; Time-to-Aha.
   - **Evidence:** *Ojol The Game* went viral in 2024 [S18][S19]; *Bus Simulator Indonesia* was on Indonesia's download-growth chart in Q1 2025 [S2]; the tenun match-3 and the satay time-manager won Google Play's Best Made in Indonesia in 2025 and 2026 [S26][S28]. Higgs Domino's appeal is linked to rules players already know [S20] (Low).
   - **Recommendation:** treat the theme as an onboarding device. A familiar setting (street food stall, ojol route, warung, market) lets players predict what objects do before the tutorial says so. Keep the mechanic global-proven and the skin local.
   - **Confidence:** Low. The evidence is cases and editorial picks, not measured effects. It is the first thing to concept-test (see Evidence gaps).
```
Replace with:
```text
2. **F2 — Mental-model transfer: set the proven mechanic inside an everyday Indonesian schema (a hypothesis to concept-test).**
   - **Lever:** Cognitive Load & Mental Models, for simulation and time-management cores. F4 owns the onboarding sequence (order, gates, first reward); F2 owns the content of the world the player onboards into.
   - **Evidence:** *Ojol The Game* went viral in 2024 [S18][S19]; *Bus Simulator Indonesia* was on Indonesia's download-growth chart in Q1 2025 [S2]; the tenun match-3 and the satay time-manager won Google Play's Best Made in Indonesia in 2025 and 2026 [S26][S28]. Higgs Domino's appeal is linked to rules players already know [S20] (Low). Against this: none of the Q1 2025 top 10 games by downloads is local-themed [S2]; local developers hold about 0.5 to 5% of the domestic market [S10][S11][S12][S16][S17]; the award is limited to Indonesian developers and so selects on local themes; and no source counts local-themed games that failed. External media research on cultural and genre proximity describes the same "shared genre structure, local content" preference, measured as appeal and selection, not comprehension [ref: R5, see references.md].
   - **Recommendation:**
     - Keep the mechanic global-proven and the skin local.
     - For a simulation or time-management core, a familiar setting (street food stall, ojol route, warung, market) may let players predict what objects do before the tutorial says so. This is an untested hypothesis. For abstract cores (match-3, block puzzle) the theme is unlikely to change rule comprehension, so there it works as appeal, not onboarding.
     - Concept-test the local skin against a neutral skin, with a pass/fail threshold fixed in the test plan before fielding, and sample outside Java, since proximity effects differ by region and class within a nation [ref: R5].
     - Possible side benefit (researcher inference): a local theme may make editorial featuring such as Best Made in Indonesia more reachable, an acquisition channel that costs no UA money.
   - **Confidence:** Low. The evidence is cases and editorial picks, not measured effects. It is the first thing to concept-test (see Evidence gaps).
```

20. **Target:** `SYNTHESIS.md`, F3 (whole item).

Original (`SYNTHESIS.md`):
```text
3. **F3 — Interruptible micro-session loop, with optional depth timed to the evening and weekend peaks.**
   - **Lever:** Flow Topology; Time-to-Aha.
   - **Evidence:**
     - 82% of gamers play to fill free time (all-genre) [S53]; in one casual sample, 52% play while waiting [S57].
     - Players prefer quick, lightweight games [S57].
     - Median sessions in Asia are about 5 min (proxy) [S74].
     - 78% play mostly from 18:00 to 00:00, and weekend play is far above weekday play [S76].
   - **Recommendation:**
     - Make the atomic unit (one level or one order cycle) completable inside a few minutes.
     - Persist state on every action so an interruption costs nothing.
     - Add a longer, optional layer (events, a meta build, a weekly challenge) that pays off in evening and weekend sessions. Whether evening and weekend sessions are longer is not measured (S76 shows when people play, not for how long); treat this layer as a hypothesis for soft-launch telemetry.
     - Schedule live events for the evening window and for weekends.
   - **Constraint (Q10):** if social features are added, a 3+/7+ rating forbids chat, and 13+/15+ requires filtered chat [S168]. PP Tunas reportedly requires chat closed for under-16s [S177]. Prefer non-chat social mechanics such as asynchronous gifting or leaderboards. Re-confirm leaderboards with counsel.
   - **Confidence:** Medium for time-of-day and context; Low for session length (proxy only).
```
Replace with:
```text
3. **F3 — Interruptible micro-session loop, with an optional, systemic depth layer defaulted to the evening and weekend windows.**
   - **Lever:** Flow Topology; Time-to-Aha.
   - **Evidence:**
     - 82% of gamers play to fill free time (all-genre, one Jakpat 2025 online-panel wave) [S53]. In one casual sample (n=170, one city, mostly aged 18 to 20, convenience), 52% play while waiting and 7% before bed [S57].
     - Players prefer quick, lightweight games [S57].
     - Median sessions in Asia are about 5 min (GameAnalytics proxy) [S74]. Adjust's APAC average of 33.14 min is set aside: it averages the top 5,000 apps and is likely midcore-skewed (Low) [S75].
     - 78% play mostly from 18:00 to 00:00, and weekend play is far above weekday play [S76]. This is all-genre data from the same Jakpat wave, in which Mobile Legends is played by 52%, so midcore squad play may drive it. On context it is in tension with the casual sample's waiting-time play.
   - **Recommendation:**
     - Make the atomic unit (one level or one order cycle) completable inside a few minutes.
     - Persist state on every action so an interruption costs nothing.
     - Add a longer, optional depth layer (a meta build, a weekly challenge). Make it systemic, generated from existing content, rather than authored live-ops that a solo developer would have to staff at peak hours (researcher inference). Keep it optional and never a gate.
     - Default any timed content to the evening and weekend windows in which Indonesian phone gamers of all genres report playing. This is a reach default, not a finding about casual players; replace it with soft-launch telemetry. Whether evening and weekend sessions are longer is not measured.
     - Prefer low-punishment failure states. Stress relief is a reported motive (60%, all-genre) [S53], and fail-walls placed to sell continues work against it (researcher inference; see F5). External research on casual play and stress points the same way [ref: R2, R13, see references.md; supportive only].
   - **Constraint (Q10):** if social features are added, a 3+/7+ rating forbids chat, and 13+/15+ requires filtered chat [S168]. PP Tunas reportedly requires chat closed for under-16s [S177]. Prefer non-chat social mechanics such as asynchronous gifting or leaderboards. Re-confirm leaderboards with counsel. If children are likely users, the reported PP Tunas ban on nudge techniques (Med; PP text not read) [S169][S178][S199] applies to how the depth layer and timed content are prompted.
   - **Confidence:** Medium for the micro-session core and the idle-time context. Low for session length (proxy only). Low for the evening and weekend depth layer and the timing of timed content.
```

21. **Target:** `SYNTHESIS.md`, F4 (whole item).

Original (`SYNTHESIS.md`):
```text
4. **F4 — Front-loaded first-session value, because retention is low and falling.**
   - **Lever:** Time-to-Aha; Flow Topology.
   - **Evidence:**
     - Median D7 is single-digit and declining [S74][S75].
     - Asia retains worst [S74].
     - Indonesia's all-genre D1 is 21%, and the median SEA game keeps 0.82% of players at D28 [S92][S210].
     - More than half of gaming apps are uninstalled within 30 days [S82].
     - Vendor reading links day-1 uninstalls to a gap between the ad's promise and the game [S82] (Low: vendor interpretation, not a user survey).
   - **Recommendation:**
     - Put the core mechanic in the player's hands in the first session, before any account, permission or download gate.
     - Make the first reward land inside the first session.
     - Make the store and ad creative show the actual core loop.
     - Defer asset downloads that are not needed for the first session (see F7).
   - **Confidence:** Low to Medium. Benchmarks are global/APAC vendor proxies, not Indonesian casual data.
```
Replace with:
```text
4. **F4 — Front-loaded first-session value, judged at soft launch against a regional retention benchmark.**
   - **Lever:** Time-to-Aha; Flow Topology.
   - **Evidence:**
     - Median D7 is single-digit and declined into 2024/2025 in two vendor datasets [S74][S75]. Vendor client-base mix changes year to year and may drive part of that decline.
     - Asia retains worst [S74].
     - GameAnalytics puts the median SEA game at D1 18.28%, D7 3.33% and D28 0.82% (all-genre) [S92]. Separately, Adjust puts Indonesia's all-genre D1 at 21% [S210]. These come from different vendors and are not one cohort.
     - More than half of gaming apps are uninstalled within 30 days [S82].
     - Vendor reading links day-1 uninstalls to a gap between the ad's promise and the game [S82] (Low: vendor interpretation, not a user survey).
   - **Recommendation:**
     - Put the core mechanic in the player's hands in the first session, before any account, permission or download gate.
     - Make the first reward land inside the first session.
     - Make the store and ad creative show the actual core loop.
     - Defer asset downloads that are not needed for the first session (see F7).
     - These four are standard practice in any market, and none was tested by these sources. What the Indonesian and SEA evidence adds is the gate: at soft launch, judge the loop on D7 as the decision metric, with D1 as a floor, against the SEA median D7 of 3.33% and the Indonesia all-genre D1 of 21%. External retention-prediction research finds that first-session data predicts later retention poorly and first-week data far better [ref: R10, see references.md; single-title study].
   - **Confidence:** Low to Medium. Benchmarks are all-genre vendor data and global or APAC proxies, not Indonesian casual data.
```

22. **Target:** `SYNTHESIS.md`, F5 (whole item).

Original (`SYNTHESIS.md`):
```text
5. **F5 — Hybrid monetization architecture: rewarded ads as an opt-in loop node, small-ticket IAP on top, and a fixed model at launch.**
   - **Lever:** Flow Topology (where ads and IAP sit in the loop); Core Interaction Paradigm (opt-in rewarded vs forced interstitial).
   - **Evidence:**
     - Ads deliver an estimated 55 to 70% of revenue in markets like Indonesia [S94].
     - eCPM is about one-third of the US (interstitial, one vendor) [S106].
     - Rewarded is the highest-paying format in global and APAC vendor data (no Indonesian format-level data) [S104][S103].
     - About half of spenders spend under Rp100k [S97][S98].
     - IAP-led hybrid-casual out-earns ad-dominated titles globally [S94].
     - A 2021 vendor survey says most Indonesian players prefer watching ads to paying [S96] (Low).
   - **Recommendation:**
     - Design rewarded-ad placements as player-chosen loop nodes: continue, double reward, extra move.
     - Keep forced interstitials rare and away from the first session (F4).
     - Price IAP in sachet tiers that sit inside the under-Rp100k bracket where about half of spenders sit.
     - Sell progression and convenience, not chance.
   - **Constraint (Q10):** paid random rewards are a grey zone with no published examiner standard. Luck or wager play that uses money or tradable assets *and* offers cash-out makes the game unclassifiable [S168]; transferable currency with a real-money resale market is the mechanic behind the Higgs Domino removal [S189][S190]. Every change to monetization, ads or payment features triggers re-classification [S168], so settle the model before wide launch and batch later monetization changes into planned re-classifications. The cost of a re-classification is not measured, and whether a soft launch in Indonesia itself needs classification should be confirmed with counsel. Reported PP Tunas rules on parental consent for under-17 transactions and on personalised ads [S178][S179] point the same way: if the target rating includes children, use contextual ads and gate purchases. Confirm with Indonesian counsel before launch.
   - **Confidence:** Low to Medium. eCPM and spend figures are vendor or all-genre, and there is no Indonesian payer-conversion data.
```
Replace with:
```text
5. **F5 — Monetization architecture fixed before classification: no paid randomness, rewarded ads as opt-in nodes that add value, and an IAP price ladder set from soft-launch data (design inference).**
   - **Lever:** Flow Topology (where ads and IAP sit in the loop, and the purchase path from intent to entitlement); Core Interaction Paradigm (opt-in rewarded vs forced interstitial).
   - **Status of the headline:** a design inference from S94, S97 and S106. `evidence.md` quarantines "A hybrid model ... is the default for a casual game in Indonesia" as inference, not evidence, and that ruling stands for the market claim. The hybrid direction is consistent with in-corpus APAC data (Low) [S30][S31] and with external global industry data [ref: R6, R7, R8, see references.md]. Neither raises the confidence.
   - **Evidence:**
     - Ads deliver an estimated 55 to 70% of revenue in markets like Indonesia (modelled, market group) [S94].
     - Indonesia's best-month interstitial eCPM was about one-third of the US best month (Low: one vendor network, peak to peak, different months) [S106].
     - Rewarded is the highest-paying format in global and APAC vendor data (no Indonesian format-level data) [S104][S103].
     - 52% of gamers report in-app purchases or top-up, and about half of spenders are under Rp100k in total game spend, which includes non-IAP items (all-genre, self-report, one Jakpat 2025 wave in which Mobile Legends is played by 52%) [S97][S98]. No transaction-size data exists.
     - The same source that puts ads at 55 to 70% also reports that IAP-led hybrid-casual titles out-earn ad-dominated ones globally, and that major studios are testing ads in markets with fewer payers [S94]. The evidence cuts both ways.
     - A 2021 vendor survey says most Indonesian players prefer watching ads to paying [S96] (Low; pandemic-period; no ad-vs-pay attitude data after 2021).
     - Absorbed from F6: Google Play in Indonesia already carries e-wallets, carrier billing and minimarket gift cards [S134][S135]. Telkomsel carrier billing adds about 31% to the item price in its worked example [S126]; part of that is PMSE and VAT, which may apply on any rail (inference from [S204][S205][S206]).
   - **Recommendation:**
     - Sell progression and convenience, not chance: no paid random rewards and no transferable currency.
     - Design rewarded-ad placements as player-chosen loop nodes that add value (double reward, bonus content, an extra move). Avoid rescue-type nodes that sell an exit from engineered failure: they work against the stress-relief motive (F3), and they may count as a nudge under PP Tunas if children are likely users.
     - Keep forced interstitials rare and away from the first session (F4).
     - Offer IAP on a price ladder: low entry tiers for conversion and at least one high-value tier (a bundle or pass) for a concentrated payer tail. Set the tier prices from soft-launch purchase data, net of rail fees and tax. The high tier rests on one external vendor figure for SEA payer concentration [ref: R7, see references.md], so it is a labelled rationale, not a finding.
     - Absorbed from F6: sell through Google Play billing, which exposes the local rails, and never make a card the only route to purchase.
   - **Constraint (Q10):** paid random rewards are a grey zone with no published examiner standard. Luck or wager play that uses money or tradable assets *and* offers cash-out makes the game unclassifiable [S168]; transferable currency with a real-money resale market is the mechanic behind the Higgs Domino removal [S189][S190]. Every change to monetization, ads or payment features triggers re-classification [S168], so settle the model before wide launch and batch later monetization changes into planned re-classifications. The cost of a re-classification is not measured, and whether a soft launch in Indonesia itself needs classification should be confirmed with counsel. Reported PP Tunas rules on parental consent for under-17 transactions and on personalised ads [S178][S179] point the same way: if the target rating includes children, use contextual ads and gate purchases. External loot-box research and the global regulatory direction support avoiding paid randomness [ref: R11, R12, see references.md]. Confirm with Indonesian counsel before launch.
   - **Confidence:** Low to Medium for the revenue mix and pricing: eCPM and spend figures are vendor or all-genre, and there is no Indonesian payer-conversion or transaction-size data. The Q10 constraint keeps its Theme 7 labels: High for the cash-out test and the re-classification trigger (Permen 2/2024 text); Med for how examiners treat paid randomness and for the Higgs precedent.
```

23. **Target:** `SYNTHESIS.md`, F6 (whole item, kept as a stub; see moderator ruling 3).

Original (`SYNTHESIS.md`):
```text
6. **F6 — Purchase-path topology built on local rails, priced for rail costs.**
   - **Lever:** Flow Topology (the purchase path from intent to entitlement).
   - **Evidence:**
     - About 44% of adults have no financial or mobile-money account (population-level) [S137][S138].
     - Google Play in Indonesia already carries e-wallets, carrier billing and minimarket gift cards [S134][S135].
     - Telkomsel carrier billing adds about 31% to the item price in its worked example, part of which is PMSE and VAT that may apply on any rail [S126].
     - Payment vendors describe e-wallets as the main rail for game spend [S99][S123][S124][S125] (Med, vendor-sourced); Ipsos shows which e-wallet brands are used for top-up [S122].
   - **Recommendation:**
     - Never make a card the only route to purchase.
     - Rely on Google Play billing, which exposes the local rails, rather than building a card checkout.
     - Set IAP price points so that the carrier rail's fee uplift still lands inside the spend brackets players occupy (F5).
   - **Constraint (Q10):** the self-assessment form discloses payment features, and changing them triggers re-classification [S168].
   - **Confidence:** Medium for the rails; Low for player-level rail shares, which are not measured.
```
Replace with:
```text
6. **F6 — Purchase-path topology on local rails (folded into F5).** Peer review (2026-12-15) found the content grounded (rails Med) but of low standalone leverage for a Google-Play-only build, where Play billing exposing the local rails is the platform default. Its decision-bearing content (rail fees and tax compress net revenue per tier; never card-only) now sits in F5's evidence and recommendation. Lever: Flow Topology, through F5. The ID is kept, not retired: a PRD disposes of F6 as `Adopted` through F5's slice, or as `Rejected`. The unbanked share (about 44% of adults, population-level) stays in Theme 5. Selling currency off-store is recorded as a deferred decision in `## Gaps & caveats`, not as a finding.
```

24. **Target:** `SYNTHESIS.md`, F7 (whole item).

Original (`SYNTHESIS.md`):
```text
7. **F7 — Low-end, small-first-download, offline-tolerant technical architecture.**
   - **Lever:** Time-to-Aha (download size and first-load time before first value); Flow Topology (offline and reconnect state transitions).
   - **Evidence:**
     - More than half of 2025 shipments were entry-level [S147][S148].
     - Q3 2026 shipments fell 43% YoY, and in Q1 2026 buyers deferred purchases or bought used phones [S148][S149]. That the installed base will age is an inference from this, not a measured fact.
     - The 10th-percentile download speed is 5.69 Mbps [S152].
     - Each +6 MB correlated with −1% install conversion, and size matters more in emerging markets (global proxy) [S160][S161].
   - **Recommendation:**
     - Budget performance for an older entry-level Android phone.
     - Keep the base install small, and stage non-essential assets via Play Asset Delivery (fast-follow or on-demand) after first value [S161].
     - Make the core loop playable without a connection, then sync and serve ads when a connection returns.
     - Treat "offline" as a state the loop handles, not an error screen.
   - **Confidence:** Medium for the device and network envelope. There is no Indonesian RAM/storage distribution and no evidence on offline-play preference, so the offline requirement rests on network data, not a stated player preference.
```
Replace with:
```text
7. **F7 — Low-end, small-first-download, interruption-tolerant technical architecture.**
   - **Lever:** Time-to-Aha (download size and first-load time before first value); Flow Topology (interruption and reconnect state transitions).
   - **Evidence:**
     - More than half of Q3 2025 shipments were entry-level [S147][S148].
     - Q3 2026 shipments fell 43% YoY, the sub-US$150 share fell from 55% to 23 to 24%, and in Q1 2026 buyers deferred purchases or bought used phones [S148][S149]. New shipments are moving up in price, so the low floor rests on the existing entry-level base staying in use. That the installed base will age is an inference from this, not a measured fact.
     - The 10th-percentile download speed is 5.69 Mbps, while 4G availability exceeds 90% on every major island group [S152][S153][S154]. This supports a small first download; it does not show that players are offline.
     - Each +6 MB correlated with −1% install conversion, and size matters more in emerging markets (global proxy, 2017, correlation only; one developer case study found a far smaller effect) [S160][S161][S162].
   - **Recommendation:**
     - Budget performance and memory for an entry-tier Android phone, with the RAM and memory target set from soft-launch device analytics, since no RAM or storage distribution exists. External platform guidance treats memory as a first-class constraint at that tier [ref: R14, see references.md].
     - Keep the base install small, and stage non-essential assets via Play Asset Delivery (fast-follow or on-demand) after first value [S161].
     - Make the loop tolerate interruption and reconnection; F3's persist-on-every-action rule covers most of this. Treat a dropped connection as a state the loop handles, not an error screen.
     - Full offline play is a hypothesis, not a requirement, and it trades against F5's ad revenue because offline sessions cannot serve ads. Whether prepaid data cost drives size sensitivity is also a hypothesis (per-GB price unverified at source; no quota-behaviour source).
   - **Confidence:** Medium for the device and network envelope and the small-download recommendation. Low for any offline requirement: the only offline-preference source is a quarantined 2017 survey.
```

25. **Target:** `SYNTHESIS.md`, the `> [Principal Researcher]` gaps-and-overlaps callout under `## Design implications`. Resolved by this review; replace the callout with a standing rule.

Original (`SYNTHESIS.md`):
```text
> [Principal Researcher] Gaps and overlaps across F1 to F7. (1) No implication decides the target age rating, yet F1 (no chance-wager mechanics), F3 (chat), and F5 (contextual ads, purchase gating) each branch on it. Without that decision, the constraints cannot be applied. (2) The reported PP Tunas bans on profiling and nudge techniques for under-18s [S169][S178][S199] are not carried into F3's live-event scheduling or F5's rewarded-ad prompts, both of which could count as nudges if children are in the audience. (3) F2 and F4 both claim first-session Time-to-Aha; state which one owns the onboarding sequence so the PRD does not double-count it. (4) F4 and F7 (deferred downloads) and F5 and F6 (price points) already cross-reference each other correctly.
```
Replace with:
```text
**Cross-implication rules (peer review, 2026-12-15).** The target age rating is a product decision for the user and is not yet made, so each Q10 constraint is conditional on it. If 3+/7+ is targeted: no chat, contextual ads only, no rescue-type rewarded nodes. If 13+/15+: chat only with a profanity filter, and PP Tunas reportedly requires chat closed for users under 16 [S168][S177]. Any chance-wager mechanic forces 18+ [S168]. If children are likely users, the reported PP Tunas bans on profiling and nudge techniques (Med; PP text not read) [S169][S178][S199] apply to F3's depth layer and timed content and to F5's rewarded prompts. F4 owns the onboarding sequence (order, gates, first reward); F2 owns the content of the world the player onboards into. F4 and F7 (deferred downloads) and F5 and its absorbed F6 content (price tiers net of rail costs) cross-reference each other.
```

**Gaps, evidence gaps and QA record**

26. **Target:** `SYNTHESIS.md`, `## Gaps & caveats`. Insert these bullets immediately before the existing `- **Unanswered:** Q11, by design.` line, which stays unchanged.

Original (`SYNTHESIS.md`):
```text
- **Unanswered:** Q11, by design.
```
Replace with:
```text
- **"Casual" is four constructs.** Sensor Tower's store sub-genre taxonomy, Jakpat 2023's session-length "casual", Rakuten's stated preference for casual games and the Undip self-identified casual sample are not one population. Where two are combined, their agreement is directional only. `evidence.md`'s confidence rule does not say whether a summary-capped source can count as an independence leg; this review treated it as one for direction only.
- **One Jakpat wave carries much of the behavioural data.** Motive, time of day, day of week, IAP incidence, spend brackets and device come from one 2025 online-panel wave with an unreconciled n (590, 1,203 or "811") in which Mobile Legends is played by 52%. Treat its figures as one source.
- **Solo-developer feasibility is outside the evidence.** Live-ops capacity, UA budget and the content cost of a progression layer bear on F1, F3 and F5. No source here measures them, and UA and CPI were out of scope.
- **Payer concentration is unmeasured for Indonesia.** One external vendor report puts the whale share of revenue higher in SEA [ref: R7, see references.md]; F5's high price tier rests on it as a labelled rationale.
- **Language localization and data cost.** No source measures the effect of a Bahasa Indonesia UI or store listing on downloads, or how prepaid data cost shapes tolerance for downloads and video ads. Both go to the store-listing A/B and the ads-vs-pay survey.
- **Deferred decision: off-store sales.** Store IAP estimates miss direct-to-consumer and web top-up spend, which is common in SEA [S32][S3]. Selling currency off-store is a scale-stage decision with re-classification consequences [S168], not a launch finding.
- **Unanswered:** Q11, by design.
```

27. **Target:** `SYNTHESIS.md`, `## Evidence gaps for primary research`, concept-test row (Skeptic F2; Domain Expert R5).

Original (`SYNTHESIS.md`):
```text
| Reception of our specific concept, theme and price points (Q11) | F1, F2, F5 | Concept test with 2 to 3 themed variants (local vs neutral skin), then a soft-launch A/B |
```
Replace with:
```text
| Reception of our specific concept, theme and price points (Q11) | F1, F2, F5 | Concept test with 2 to 3 themed variants (local vs neutral skin), with a pass/fail threshold fixed in the test plan before fielding and a sample that includes players outside Java; then a soft-launch A/B |
```

28. **Target:** `SYNTHESIS.md`, `## Evidence gaps for primary research`, telemetry row (Domain Expert F4).

Original (`SYNTHESIS.md`):
```text
| Indonesian casual session length, sessions per day, D1/D7/D30 | F3, F4 | Soft-launch telemetry in Indonesia; this is the only source that answers it |
```
Replace with:
```text
| Indonesian casual session length, sessions per day, D1/D7/D30 | F3, F4 | Soft-launch telemetry in Indonesia; this is the only source that answers it. F4's go/no-go reads D7 against the SEA median of 3.33%, with D1 as a floor |
```

29. **Target:** `SYNTHESIS.md`, `## Evidence gaps for primary research`, ads-vs-pay row (Domain Expert F5, F7).

Original (`SYNTHESIS.md`):
```text
| Willingness to watch ads vs pay, interstitial tolerance, 2023 onward | F5 | Survey (n ≥ 300 casual players) plus in-game rewarded-ad opt-in rates |
```
Replace with:
```text
| Willingness to watch ads vs pay, interstitial tolerance, 2023 onward; data-quota cost of ads and downloads | F5, F7 | Survey (n ≥ 300 casual players) with an item on prepaid data cost, plus in-game rewarded-ad opt-in rates |
```

30. **Target:** `SYNTHESIS.md`, `## Evidence gaps for primary research`, payment-rails row (F6 folded into F5).

Original (`SYNTHESIS.md`):
```text
| Player-level split of payment rails | F6 | Survey, or the store's payment-method mix after soft launch |
```
Replace with:
```text
| Player-level split of payment rails | F5 (absorbs F6) | Survey, or the store's payment-method mix after soft launch |
```

31. **Target:** `SYNTHESIS.md`, `## Evidence gaps for primary research`, counsel row (Skeptic X4).

Original (`SYNTHESIS.md`):
```text
| How IGRS examiners treat paid random rewards; whether Google Play IARC emits IGRS ratings | F5 | Indonesian counsel; IGRS portal inquiry |
```
Replace with:
```text
| How IGRS examiners treat paid random rewards; whether Google Play IARC emits IGRS ratings; whether PP Tunas applies to a game not built for children but "likely to be accessed by children" | F3, F5 | Indonesian counsel; IGRS portal inquiry |
```

32. **Target:** `SYNTHESIS.md`, `## Principal Researcher QA`, the "Still open" paragraph. Keep it and append the resolution.

Original (`SYNTHESIS.md`):
```text
**Still open, for `/review-research`:** the gaps-and-overlaps flag (no implication decides the target age rating, the PP Tunas bans on nudges and profiling are not carried into F3/F5, and F2 and F4 overlap). The target age rating is a product decision for the user.
```
Replace with:
```text
**Still open, for `/review-research`:** the gaps-and-overlaps flag (no implication decides the target age rating, the PP Tunas bans on nudges and profiling are not carried into F3/F5, and F2 and F4 overlap). The target age rating is a product decision for the user. Resolved at peer review (2026-12-15): the constraints are written as conditionals on the rating, the PP Tunas nudge reading is carried into F3 and F5, and F4 owns the onboarding sequence while F2 owns its content. The rating itself remains the user's decision.
```

**Coverage table refresh** (no row is retracted, so no `Status` drops; rows are corrected for scope, confidence and the F6 re-pointing)

33. **Target:** `SYNTHESIS.md`, coverage row Q1 (Skeptic; Auditor).

Original (`SYNTHESIS.md`):
```text
| Q1 | Which casual sub-genres lead downloads and revenue; mix shift; competitive density | Partial | F1. Sub-genre ranks for Q1 2025 only. Missing: Indonesian revenue shares by sub-genre, a comparable 2021 to 2026 series, and word/merge/idle download data. | Medium |
```
Replace with:
```text
| Q1 | Which casual sub-genres lead downloads and revenue; mix shift; competitive density | Partial | F1. Sub-genre ranks, not shares, for Q1 2025 only, from one dataset. Missing: Indonesian revenue shares by sub-genre, active-user splits by sub-genre, competitive density (local vs foreign publisher share per sub-genre), a comparable 2021 to 2026 series, and word/merge/idle download data. | Medium |
```

34. **Target:** `SYNTHESIS.md`, coverage row Q2 (Auditor: F2 carries no demographic content; gender ruling).

Original (`SYNTHESIS.md`):
```text
| Q2 | Who the casual player is | Partial | F1, F2. Gender split is strong. Missing: any age, region, urban/rural or income split of casual players. | Medium |
```
Replace with:
```text
| Q2 | Who the casual player is | Partial | F1. Gender direction is consistent across two firms (High for direction only; Med for every figure; their "casual" constructs differ). Missing: any age, region, urban/rural or income split of casual players. | Medium |
```

35. **Target:** `SYNTHESIS.md`, coverage row Q4 (Auditor).

Original (`SYNTHESIS.md`):
```text
| Q4 | Why they play | Partial | F3. One quantified all-genre survey and one small casual-specific academic sample. Missing: a peer-reviewed motivation study of Indonesian casual players. | Medium |
```
Replace with:
```text
| Q4 | Why they play | Partial | F3. One quantified all-genre survey (one Jakpat 2025 online-panel wave) and one small casual-specific academic sample. Missing: a peer-reviewed motivation study of Indonesian casual players. | Medium |
```

36. **Target:** `SYNTHESIS.md`, coverage rows Q5 and Q6 (Auditor ruling 3; A1).

Original (`SYNTHESIS.md`):
```text
| Q5 | When, where, how long they play | Partial | F3. Daily play time, time-of-day and day-of-week are Indonesian self-report. Session length is an APAC/global vendor proxy. Missing: Indonesian casual session telemetry. | Medium |
```
Replace with:
```text
| Q5 | When, where, how long they play | Partial | F3. Daily play time, time-of-day and day-of-week are Indonesian self-report (all-genre, one online-panel wave). Session length is an APAC/global vendor proxy. Missing: Indonesian casual session telemetry. | Medium (when and why); Low (how long) |
```
Original (`SYNTHESIS.md`):
```text
| Q6 | Retention benchmarks and uninstall reasons | Partial | F4. Indonesia D1 (21%) and SEA D1/D7/D28 now exist, but only as all-genre vendor medians; genre splits are global only. Missing: any casual-specific Indonesia/SEA benchmark and any Indonesian uninstall-reason survey. | Low to Medium |
```
Replace with:
```text
| Q6 | Retention benchmarks and uninstall reasons | Partial | F4. Indonesia D1 (21%, Adjust) and SEA D1/D7/D28 (GameAnalytics, read at the primary PDF; `sources.md` S92 corrected at peer review) exist only as all-genre vendor medians from two vendors; genre splits are global only. Missing: any casual-specific Indonesia/SEA benchmark and any Indonesian uninstall-reason survey. | Low to Medium |
```

37. **Target:** `SYNTHESIS.md`, coverage rows Q7 and Q8 (Auditor; F6 stub, moderator ruling 3).

Original (`SYNTHESIS.md`):
```text
| Q7 | Ads vs IAP, eCPM, payer conversion, spend | Partial | F5. Revenue mix (modelled), one interstitial eCPM data point, and spend brackets. Missing: rewarded/banner eCPM for Indonesia, payer conversion, ARPPU, and transaction size. | Low to Medium |
```
Replace with:
```text
| Q7 | Ads vs IAP, eCPM, payer conversion, spend | Partial | F5 (headline labelled a design inference). Revenue mix (modelled), one interstitial eCPM data point, and spend brackets. Missing: rewarded/banner eCPM for Indonesia, payer conversion, ARPPU, transaction size, and ad-vs-pay attitude data after 2021 (only a 2021 vendor survey, Low). | Low to Medium |
```
Original (`SYNTHESIS.md`):
```text
| Q8 | Payment rails and banking access | Partial | F6. Rails are documented and the e-wallet brand split exists. Missing: a player-level split by rail, and the size of the reseller market. | Medium |
```
Replace with:
```text
| Q8 | Payment rails and banking access | Partial | F5 (absorbs F6, which is kept as a pointer). Rails are documented and the e-wallet brand split exists; the unbanked share is population-level only (Theme 5). Missing: a player-level split by rail, and the size of the reseller market. | Medium |
```

38. **Target:** `SYNTHESIS.md`, coverage row Q9 (Auditor: planned items omitted).

Original (`SYNTHESIS.md`):
```text
| Q9 | Device, network, install-size, offline | Partial | F7. OS, price tier, coverage and speed are well covered. Missing: RAM/storage distribution and offline-play preference. | Medium |
```
Replace with:
```text
| Q9 | Device, network, install-size, offline | Partial | F7. OS, price tier, coverage and speed are well covered. Missing: RAM/storage distribution, offline-play preference, data-quota behaviour, and a per-GB data cost verified at source. | Medium |
```

39. **Target:** `SYNTHESIS.md`, coverage row Q10 (F6 re-pointed; Skeptic X4).

Original (`SYNTHESIS.md`):
```text
| Q10 | Regulatory constraints | Partial | F1, F3, F5, F6 (as constraints, per the plan's success criteria). Open: no published IGRS examiner standard for paid random rewards; PP Tunas and Permen Komdigi 9/2026 texts not read; IARC-to-IGRS conversion on Google Play unconfirmed. | High for Permen 2/2024 text; Medium for PP Tunas |
```
Replace with:
```text
| Q10 | Regulatory constraints | Partial | F1, F3, F5 (as constraints, per the plan's success criteria; F6's payment-feature constraint now sits in F5). Open: no published IGRS examiner standard for paid random rewards; PP Tunas and Permen Komdigi 9/2026 texts not read; IARC-to-IGRS conversion on Google Play unconfirmed; whether PP Tunas applies to a game not built for children. | High for Permen 2/2024 text; Medium for PP Tunas |
```

**External references**

40. **Target:** `references.md` (new file in the study folder). Create it with the content below. It records the Domain Expert's retrieved sources only; the four "searched, not cited" items stay out.

Original: none (new file).
Create with:
```text
# External references: Indonesian casual mobile gamer usage behavior

External sources used to validate labelled rationales in `SYNTHESIS.md`. They were retrieved by the Domain Expert during `/review-research` (2026-12-15), not by `/gather-evidence`, so they never went through this study's verification. None of them raises a confidence label, and none is cited as an `evidence.md` claim. Inline tags in the synthesis read `[ref: R#, see references.md]`.

**Use tiers (Evidence Auditor ruling).** *Read, academic:* R1, R5, R10, R11, R12. *Industry, vendor or first-party:* R6, R7, R8, R9, R14 (labelled vendor-sourced or global proxy). *Weaker reads, never the sole support for a sentence:* R2, R3, R4, R13.

| ID | Source | Venue / type | One-line finding | URL | Read status | Supports / challenges |
|---|---|---|---|---|---|---|
| R1 | Ryan, R. M., Rigby, C. S., & Przybylski, A. (2006). The motivational pull of video games: A self-determination theory approach. | *Motivation and Emotion*, 30(4), 344–360 (peer-reviewed) | A game's motivational pull comes from satisfying competence, autonomy and relatedness. | https://doi.org/10.1007/s11031-006-9051-8 | Read (PDF via publisher) | Supports F3: keep the depth layer optional and autonomy-preserving. |
| R2 | Pine, R., Fleming, T., McCallum, S., & Sutcliffe, K. (2020). The effects of casual videogames on anxiety, depression, stress, and low mood: A systematic review. | *Games for Health Journal*, 9(4), 255–264 (peer-reviewed systematic review) | Casual-game effects on anxiety, stress and low mood are promising on a limited evidence base. | https://openaccess.wgtn.ac.nz/articles/journal_contribution/The_effects_of_casual_videogames_on_anxiety_depression_stress_and_low_mood_A_systematic_review/20316294 | Citation details from search records; full text not read | Supports F3 stress-relief motive (supportive only); bears on F5's rescue-node tension. |
| R3 | Jeffries, L. B. (2010). Review of Jesper Juul, *A Casual Revolution: Reinventing Video Games and Their Players* (MIT Press). | PopMatters (book review) | Juul treats fit with the player's life, including interruptibility, as a defining property of casual games. | https://popmatters.com/120029-jesper-juuls-new-book-a-casual-revolution-2496158014.html | Review read; book not read (book page: https://jesperjuul.net/casualrevolution) | Supports F3 interruptible micro-session core (supportive only). |
| R4 | Pielot, M., Dingler, T., San Pedro, J., & Oliver, N. (2015). When attention is not scarce: Detecting boredom from mobile phone usage. | *Proceedings of ACM UbiComp 2015* | Boredom is detectable from phone usage, and bored users were more likely to engage with suggested content. | https://techxplore.com/news/2015-09-user-consume-content.amp | Press summary read; paper PDF returned 404 | Supports F3 idle-time context at mechanism level (supportive only). |
| R5 | La Pastina, A. C., & Straubhaar, J. D. (2005). Multiple proximities between television genres and audiences: The schism between telenovelas' global distribution and local consumption. | *Gazette*, 67(3), 271–288 (peer-reviewed) | Audiences tend to prefer local content (cultural proximity) inside macro-genres that travel (genre proximity); proximity varies by class and region within a nation. | https://doi.org/10.1177/0016549205052231 | Read (PDF: https://moody.utexas.edu/sites/default/files/straubhaar_4.pdf) | Supports F2's "global mechanic, local skin" as appeal and selection; challenges F2's comprehension mechanism; grounds sampling outside Java. |
| R6 | Byshonkov, D. (19 Mar 2026). Sensor Tower: State of Gaming 2026. | GameDev Reports (industry newsletter summarising modelled market data; global) | Hybrid-casual was the only segment with meaningful IAP revenue growth (+20% YoY); puzzle was among the two strongest revenue-growth genres of 2025; rewarded ads reached 17.7% of ad impressions (+53.9% YoY); hyper-casual was the only segment with download growth. | https://gamedevreports.substack.com/p/sensor-tower-state-of-gaming-2026 | Read | Supports F1 (hybrid over pure hyper-casual; puzzle contested) and F5 (hybrid direction, rewarded growth). Global proxy. |
| R7 | AppsFlyer. The State of Gaming App Marketing – 2024 Edition (data Jan 2023 to Jun 2024; page published 14 Nov 2025). | Vendor report | Hyper-casual iOS ad spend fell 34%; Android CPI rose 48%; hybrid adoption rose (19% to 26% within hyper-casual; 36% to 43% overall); whales account for a larger revenue share in SEA, up to 38%. | https://www.appsflyer.com/resources/reports/gaming-app-marketing-2024-report/ | Read | Supports F1 (pure hyper-casual decline) and F5 (hybrid direction; high price tier for a concentrated payer tail). Vendor-sourced. |
| R8 | Godley, D. (12 Dec 2024). Mobile gaming's shift from hyper to hybrid-casual games (interview with Supersonic). | Unity blog (vendor) | Rising UA costs and falling eCPMs pushed studios from hyper-casual to hybrid-casual, prioritising LTV and retention; practitioners weigh D7; economies are designed so ads and IAP coexist. | https://unity.com/en/blog/mobile-gaming-shift-hyper-hybrid-casual | Read | Supports F1, F4 (D7 weighting) and F5. Vendor-sourced. |
| R9 | AppMagic (23 Apr 2025). Top 10 Hybridcasual Games in Q1 2025: The Great Puzzle Takeover. | Vendor blog | Puzzle took 48% of top-10 hybrid-casual IAP revenue in Q1 2025. | https://appmagic.rocks/blog/hybridcasual-q1-2025 | Read | Supports F1's note that puzzle is the most contested hybrid-casual segment. Vendor-sourced; top-10 IAP only. |
| R10 | Drachen, A., Lundquist, E. T., Kung, Y., Rao, P. S., Klabjan, D., Sifa, R., & Runge, J. (2016). Rapid prediction of player retention in free-to-play mobile games. | arXiv:1607.03202 (AIIDE-16 draft) | For about 130,000 players of one casual puzzle game, single-session data had minimal power to predict day 7 to 14 retention; a one-week window predicted far better. | https://arxiv.org/abs/1607.03202 | Read | Supports F4's choice of D7 as the decision metric with D1 as a floor. Single-title study; rationale only, not a benchmark. |
| R11 | Zendle, D., & Cairns, P. (2018). Video game loot boxes are linked to problem gambling: Results of a large-scale survey. | *PLoS ONE*, 13(11), e0206767 (peer-reviewed) | In n = 7,422, loot-box spending was associated with problem-gambling severity far more strongly than other in-game spending (η² 0.054 vs 0.004); causality unresolved. | https://doi.org/10.1371/journal.pone.0206767 | Read | Supports F5's "no paid randomness" constraint. |
| R12 | Xiao, L. Y. (2023). Loot Box State of Play 2023: Law, Regulation, Policy, and Enforcement Around the World. | Stanford-Vienna TTLF Working Paper No. 110 | Probability disclosure is mandatory in Taiwan, South Korea and China, and gambling law has been enforced against loot boxes in Belgium and other states; Indonesia is not mentioned. | https://law.stanford.edu/wp-content/uploads/2023/12/TTLF-WP-110-Xiao.pdf | Read | Supports F5's constraint and is consistent with Theme 7 (no explicit Indonesian rule on gacha). |
| R13 | ECU News Services (28 Apr 2008). ECU study shows casual video games relieve stress (Russoniello et al.). | University press release on a PopCap-sponsored randomized study | Playing Bejeweled 2, Peggle and Bookworm Adventures was associated with mood and stress benefits. | https://news.ecu.edu/2008/04/28/ecu-study-shows-casual-video-games-relieve-stress/ | Press release read; study not read | Supports F3 stress-relief motive (supportive only; sponsor-funded). |
| R14 | Android Developers Blog (Sep 2022). Optimize for Android (Go edition): Lessons from Google apps, Part 1. | First-party platform engineering guidance | On entry-level devices, crashes from high memory use are a first-class KPI; tactics include RGB_565 bitmaps, which halve per-pixel memory. | https://android-developers.googleblog.com/2022/09/optimize-for-android-go-lessons-from-google-apps-part-1.html | Read | Supports F7's memory budget at the entry tier. App guidance, not game guidance. |

**Searched, not cited:** a Distomo localization-uplift figure (seen only second-hand on vendor blogs); AppMagic's Q3 2025 hybrid-casual post (search results only); the Pielot et al. paper PDF (404); a PubMed abstract page (cookie wall).
```

### Legend

- **Robust:** survives the debate as written. It maps to a Structural UX Lever and is grounded in `evidence.md`.
- **Strengthen:** valuable but flawed. One concrete action applies: narrow the claim, recalibrate confidence, add a caveat, or get corroboration. The finding keeps its `F#`.
- **Unsupported:** not grounded enough to stand, or a surface-level UI, colour, button or micro-copy tweak. It moves to `## Gaps & caveats` in the inline-bold form `**F# — <name> — Unsupported:**`, and its ID is retired, never reused.
- **Confidence Δ:** ↑ raised, ↓ lowered, unchanged. For litreview it refers to the explicit confidence label. External sources (R#) never raise a label.
- **Stub:** an `F#` kept as a one-line numbered item that points to the finding now carrying its content (here F6 to F5). It is still a defined `F#` for coverage and PRD §2.1.
- **[ref: R#]:** an external source logged in `references.md`, used only to validate a labelled rationale.
