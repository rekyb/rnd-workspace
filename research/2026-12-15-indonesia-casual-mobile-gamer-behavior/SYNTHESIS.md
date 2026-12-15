# Synthesis: Indonesian Casual Mobile Gamer Usage Behavior

- **Type:** litreview
- **Date:** 2026-12-15
- **Goal:** evidence on how Indonesian casual mobile gamers play, pay, and what they play on, as input to four build decisions for the user's own casual game: genre/concept, session and core-loop design, monetization model, and device/tech targets.
- **Evidence base:** `evidence.md` (verified claims only; refuted and weak claims are reproduced at the end and never used as findings) and `sources.md` (S1..S209, all `found`, accessed 2026-12-15).
- **Verdict:** Go. The evidence supports structural decisions on loop topology, monetization architecture, device envelope and compliance constraints. It supports genre choice only partially, and it cannot predict how a specific concept will be received (Q11, deferred).

## TL;DR

1. **Indonesia is a download market, not a revenue market.** Indonesia leads Southeast Asia on game downloads (about 41 to 45% of SEA downloads) but not on revenue. Casual sub-genres take 8 of the top 10 download slots and none of the top 4 revenue slots. Match-3 is the highest-earning casual sub-genre (#5 by IAP revenue, Q1 2025). This is a modelled estimate, Medium confidence. [S1][S2][S9][S32]
2. **Play fills free time and peaks in the evening and at weekends.** 82% of gamers play to fill free time (all-genre). In one casual-specific sample (n=170, Semarang), 52% play while waiting. 78% play mostly between 18:00 and 00:00, and Sunday play (91%) far exceeds weekday play (52 to 54%) (all-genre, online panel). Session length is known only from an APAC vendor proxy (median about 5 minutes). [S53][S57][S76][S74]

3. **Women are over-represented among casual, puzzle and simulation players.** Two independent survey firms agree on this; it is the only strong demographic signal. [S50][S55][S53][S54]
4. **Ads carry an estimated 55 to 70% of game revenue in markets like Indonesia, and about half of spenders spend under Rp100k.** Indonesia's best-month interstitial eCPM was about one-third of the US best month (Low confidence: one vendor network, peak to peak, different months). 52% of gamers report in-app purchases or top-up (all-genre, self-report). A pure-ads model pays only at large install volumes; a pure-IAP model meets a market where half of spenders stay under Rp100k. [S94][S106][S97][S98]

5. **The device floor is low and getting older.** About 77% of mobile web traffic is Android. Most 2025 shipments were entry-level phones. Q3 2026 shipments fell 43% YoY, and in Q1 2026 buyers deferred purchases or bought used phones (that the installed base will age is an inference from this). The slowest 10% of users download at 5.69 Mbps. [S146][S147][S148][S149][S152]

6. **Regulation shapes the loop, not just the launch checklist.** Any luck-based wager mechanic pushes a game to 18+. Cash-out makes it unclassifiable. 3+/7+ games must have no chat. Monetization changes trigger re-classification. Child-protection rules (PP Tunas) have been enforceable since 28 Mar 2026. Confirm all of this with Indonesian counsel before launch. [S168][S169][S177]

## Research questions — coverage

| Q# | Question | Status | Where answered | Confidence |
|---|---|---|---|---|
| Q1 | Which casual sub-genres lead downloads and revenue; mix shift; competitive density | Partial | F1. Sub-genre ranks for Q1 2025 only. Missing: Indonesian revenue shares by sub-genre, a comparable 2021 to 2026 series, and word/merge/idle download data. | Medium |
| Q2 | Who the casual player is | Partial | F1, F2. Gender split is strong. Missing: any age, region, urban/rural or income split of casual players. | Medium |
| Q3 | Themes and localization associated with adoption | Partial | F2. Case examples and editorial awards only. Missing: measured effects of localization, religious content, or Ramadan/Lebaran spending. | Low |
| Q4 | Why they play | Partial | F3. One quantified all-genre survey and one small casual-specific academic sample. Missing: a peer-reviewed motivation study of Indonesian casual players. | Medium |
| Q5 | When, where, how long they play | Partial | F3. Daily play time, time-of-day and day-of-week are Indonesian self-report. Session length is an APAC/global vendor proxy. Missing: Indonesian casual session telemetry. | Medium |
| Q6 | Retention benchmarks and uninstall reasons | Partial | F4. Indonesia D1 (21%) and SEA D1/D7/D28 now exist, but only as all-genre vendor medians; genre splits are global only. Missing: any casual-specific Indonesia/SEA benchmark and any Indonesian uninstall-reason survey. | Low to Medium |
| Q7 | Ads vs IAP, eCPM, payer conversion, spend | Partial | F5. Revenue mix (modelled), one interstitial eCPM data point, and spend brackets. Missing: rewarded/banner eCPM for Indonesia, payer conversion, ARPPU, and transaction size. | Low to Medium |
| Q8 | Payment rails and banking access | Partial | F6. Rails are documented and the e-wallet brand split exists. Missing: a player-level split by rail, and the size of the reseller market. | Medium |
| Q9 | Device, network, install-size, offline | Partial | F7. OS, price tier, coverage and speed are well covered. Missing: RAM/storage distribution and offline-play preference. | Medium |
| Q10 | Regulatory constraints | Partial | F1, F3, F5, F6 (as constraints, per the plan's success criteria). Open: no published IGRS examiner standard for paid random rewards; PP Tunas and Permen Komdigi 9/2026 texts not read; IARC-to-IGRS conversion on Google Play unconfirmed. | High for Permen 2/2024 text; Medium for PP Tunas |
| Q11 | Reception of our specific concept | Unanswered | Deferred by design in `PLAN.md`: literature cannot predict how an unbuilt game will be received. Carried to `## Evidence gaps for primary research` (concept test, then soft-launch A/B). | n/a |

## Theme 1 — A download market with a revenue ceiling

Indonesia leads Southeast Asia on game downloads and ranked third worldwide on Google Play game downloads in 2022, yet earns far less than its volume suggests. Casual games win the download charts. Midcore games win the money.

- Indonesia held about 41% of SEA game downloads in H1 2024, and about 870M downloads (around 45% of SEA) in Q1 2025. Thailand, not Indonesia, leads SEA revenue. (confidence: Med; modelled estimate, all-genre) [S1][S32]
- In 2022, data.ai reported 3.45B game downloads in Indonesia against US$370M consumer spend. Two independent modelled sources describe the same high-volume, low-revenue-per-download shape. (confidence: Med; modelled estimate, all-genre) [S1][S9][S32]
- Store IAP revenue reached US$436M in 2025 (+4.3%) while downloads fell 7.9% to 3.02B. This excludes ads and web top-up, so it understates total spend. (confidence: Med; modelled estimate, store IAP only) [S95][S32]
- Q1 2025, Indonesia: 8 of the top 10 download sub-genres are casual. They are led by Simulator (#1), Platformer/Runner and Other Arcade. Puzzle|Block grew 194% QoQ, driven by *Block Blast!*. (confidence: Med; modelled estimate, one dataset) [S2][S3]
- Q1 2025, Indonesia: the top 4 revenue sub-genres are MOBA, 4X, realistic sports and battle royale. The casual sub-genres in the revenue top 10 are match-3 (#5), sandbox sim (#7), virtual casino (#8) and tycoon/crafting (#9). (confidence: Med; modelled estimate, gross IAP) [S2][S3]
- *Block Blast!* was #1 by downloads in Indonesia for full-year 2025 (single press source citing Sensor Tower). Higgs Games Island (domino/gaple) and Candy Crush Saga are the only casual or casino titles in the Q1 2025 revenue top 10. (confidence: Med) [S25][S2]
- Hyper- and hybrid-casual titles lead SEA download charts in Q1 2025 (chart composition, SEA proxy). (confidence: Med) [S2][S3]
- Indonesian developers hold a single-digit share of the domestic market (2.5 to 5% in 2025 to 2026 statements). No method is stated and the figures conflict, but the direction is consistent across independent speakers. (confidence: Low; all-genre, all-platform) [S10][S11][S12][S16][S17]

**Designer's read.** Casual games already win installs here; the open question is whether a casual game can earn. Match-3 is the only casual sub-genre in the IAP top five, and Simulation|Sandbox is the only casual sub-genre in both the download and the revenue top 10. Tycoon/crafting earns (#9 by revenue) but has no Indonesian download signal, and block puzzle shows download growth with no revenue signal. No source here explains why match-3 earns; the common industry reading (its long level progression gives IAP something to sell into) is an inference this study did not verify.

## Theme 2 — Who plays, and the local-life theme pattern

- A minority of Indonesian internet users play online games: 24.27% in 2025 and 28.3% in 2026 (APJII, n=8,700, random sampling). (confidence: High for direction; Med for each figure) [S47][S48][S45]
- 93 to 96% of gamers play on a phone (multi-answer item: 28% also play on PC/laptop, 16% on console). (confidence: High; online panels) [S49][S50]

- Women are over-represented in casual, puzzle and simulation play, and men in MOBA. Supporting figures:
  - Rakuten Insight 2022: 32% of women vs 8% of men prefer casual games.
  - Jakpat 2025: 69% of women prefer puzzle; Mobile Legends is played by 65% of men vs 34% of women.

  (confidence: High; two independent firms; online panels) [S50][S55][S53][S54]
- No free Indonesian source splits casual players by age, region or income. (confidence: Med, absence finding) [S47][S48][S50][S53][S56]
- Local, everyday-life settings recur among Indonesian download drivers and award winners:
  - *Ojol The Game*, an ojek-online driver simulation, went viral in 2024.
  - *Bus Simulator Indonesia* was on Indonesia's download-growth chart in Q1 2025.
  - The 2025 Best Made in Indonesia winner on Google Play is a match-3 built on tenun motifs.
  - The 2026 winner is a satay-selling time-management game.

  (confidence: Med; association, not causation; editorial awards are not adoption metrics) [S18][S19][S2][S26][S28]
- Higgs Domino's adoption is linked in trade press to familiar local card rules that need no learning. (confidence: Low; one article, no data) [S20]

**Designer's read.** The "local life" pattern is a mental-model play. A satay queue, an ojol route and a tenun pattern are schemas the player already holds, so the game spends less of its first session teaching what things are. The evidence shows these games exist and get noticed. It does not show that the theme caused adoption. Treat it as a hypothesis worth a concept test, not a law.

## Theme 3 — Interruptible play: short sessions, evening and weekend peaks

- People play to fill free time (82%) and for entertainment (82%), then stress relief (60%). Socialising (21%) and earning money (20%) are minority motives. (confidence: Med; all-genre, single survey) [S53]
- Among adult casual players in Semarang, 52% play while waiting and 27% in free time. They prefer lightweight, uncomplicated, quick games. The direction matches Jakpat's "fill free time". (confidence: High for direction; Med for exact figures; n=170 convenience sample) [S57][S53]
- 78% play mostly between 18:00 and 00:00. Play on Sunday (91%) and Saturday (83%) far exceeds Monday to Thursday (52 to 54%). (confidence: Med; all-genre, self-report, online panel) [S76]

- Daily online-game time among players in 2025: 1 to 2 h 34.91%, 2 to 3 h 30.30%. From 2024 the >4 h band fell from 13.52% to 8.05%. (confidence: Med; all-genre, any device, APJII random sample) [S47]
- APAC/global proxy: the median game session is about 5 min in Asia, at about 4 sessions a day and 21 to 22 min per game per day. (confidence: Med; vendor-sourced, not market-representative) [S74]

**Designer's read.** The measured pattern is play that fills free and waiting time, with an evening and weekend peak in *when* people play. Session length is known only from an APAC vendor proxy (about 5 minutes). Whether evening and weekend sessions are also longer is a hypothesis, not a finding.

## Theme 4 — Retention is the binding constraint, and Asia retains worst

- Southeast Asia, all genres: the median game has D1 18.28%, D7 3.33% and D28 0.82% (GameAnalytics 2025, 2024 data). In Indonesia, D1 across all genres is 21% (Adjust 2026). Roughly 1 in 5 players returns the next day and under 1 in 100 is still playing at four weeks. (confidence: Med; all-genre, vendor-sourced, not market-representative; SEA proxy for the GameAnalytics figures) [S92][S210]
- By genre (global only): hyper-casual and hybrid-casual have the highest D1 (27%); action has the longest sessions but a D1 of 19%; multiplayer games have the lowest retention overall despite the longest sessions. No source gives MOBA retention for Indonesia or SEA; MOBA's lead in the region is reach and revenue, not measured retention. (confidence: Med; global proxy, vendor-sourced) [S92][S210]
- In GameAnalytics 2024, median D7 is 3.4 to 3.9% and top-quartile D1 is 26 to 28%. 75% of games keep under 3% at D28. Asia has the weakest retention of any region, and Android trails iOS. (confidence: Med; vendor-sourced, global and APAC proxy) [S74]
- Adjust 2025: all-genre D1 averages 27%, and hypercasual and hybrid-casual have the highest D1. (confidence: Med; vendor-sourced, global proxy) [S75]
- Two vendor datasets agree that D1 declined into 2024/2025 and that median D7 is single-digit. (confidence: Med) [S74][S75]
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

1. **F1 — Genre architecture: a puzzle or light-simulation core with a progression spine, not a one-mechanic hyper-casual or a casino game.**
   - **Lever:** Core Interaction Paradigm; Cognitive Load.
   - **Evidence:** Casual sub-genres win downloads (8 of the top 10 in Q1 2025), but only match-3, sandbox sim, virtual casino and tycoon reach the revenue top 10 [S2][S3]. Puzzle, board and card retain best over the medium term (global proxy) [S74]. The audience skews female for puzzle and simulation [S50][S55][S53].
   - **Recommendation:** choose a core mechanic from block or match puzzle or sandbox-style light simulation, the casual sub-genres with a download or revenue rank in Q1 2025. Wrapping it in a long progression structure (levels, a meta-layer to build or decorate) that IAP can be sold into is a hypothesis, inferred from match-3's revenue rank, not a finding; test it in soft launch.
   - **Constraint (Q10):** rule out domino/gaple/casino formats despite their revenue rank. Any chance-wager mechanic forces 18+ [S168]. Transferable chips are the exact mechanic that got Higgs Domino removed from the stores [S189][S190]. Confirm with Indonesian counsel before launch.
   - **Confidence:** Medium. Sub-genre ranks come from one modelled dataset for one quarter.

2. **F2 — Mental-model transfer: set the proven mechanic inside an everyday Indonesian schema.**
   - **Lever:** Cognitive Load & Mental Models; Time-to-Aha.
   - **Evidence:** *Ojol The Game* went viral in 2024 [S18][S19]; *Bus Simulator Indonesia* was on Indonesia's download-growth chart in Q1 2025 [S2]; the tenun match-3 and the satay time-manager won Google Play's Best Made in Indonesia in 2025 and 2026 [S26][S28]. Higgs Domino's appeal is linked to rules players already know [S20] (Low).
   - **Recommendation:** treat the theme as an onboarding device. A familiar setting (street food stall, ojol route, warung, market) lets players predict what objects do before the tutorial says so. Keep the mechanic global-proven and the skin local.
   - **Confidence:** Low. The evidence is cases and editorial picks, not measured effects. It is the first thing to concept-test (see Evidence gaps).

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

> [Principal Researcher] Gaps and overlaps across F1 to F7. (1) No implication decides the target age rating, yet F1 (no chance-wager mechanics), F3 (chat), and F5 (contextual ads, purchase gating) each branch on it. Without that decision, the constraints cannot be applied. (2) The reported PP Tunas bans on profiling and nudge techniques for under-18s [S169][S178][S199] are not carried into F3's live-event scheduling or F5's rewarded-ad prompts, both of which could count as nudges if children are in the audience. (3) F2 and F4 both claim first-session Time-to-Aha; state which one owns the onboarding sequence so the PRD does not double-count it. (4) F4 and F7 (deferred downloads) and F5 and F6 (price points) already cross-reference each other correctly.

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
| Reception of our specific concept, theme and price points (Q11) | F1, F2, F5 | Concept test with 2 to 3 themed variants (local vs neutral skin), then a soft-launch A/B |
| Indonesian casual session length, sessions per day, D1/D7/D30 | F3, F4 | Soft-launch telemetry in Indonesia; this is the only source that answers it |
| Whether a local-life theme lifts install conversion | F2 | Store-listing A/B (Google Play custom store listings) |
| Willingness to watch ads vs pay, interstitial tolerance, 2023 onward | F5 | Survey (n ≥ 300 casual players) plus in-game rewarded-ad opt-in rates |
| Indonesian rewarded/banner eCPM, payer conversion, ARPPU | F5 | Soft-launch ad-mediation and store data |
| Player-level split of payment rails | F6 | Survey, or the store's payment-method mix after soft launch |
| RAM/storage distribution of devices in use; offline-play preference | F7 | Soft-launch device analytics; short survey item |
| Ramadan/Lebaran spending effect on casual games | F3 (event calendar) | Year-on-year read of own soft-launch data across Ramadan |
| Age, region and income profile of casual players | F1, F2 | Survey with a casual-genre screener |
| How IGRS examiners treat paid random rewards; whether Google Play IARC emits IGRS ratings | F5 | Indonesian counsel; IGRS portal inquiry |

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
| S92 | GameAnalytics, 2025 Mobile Gaming Benchmarks PDF (genre tables) | https://investgame.net/wp-content/uploads/2025/02/2025-GameAnalytics-Mobile-Gaming-Benchmarks.pdf | found | 2026-12-15 | SDK vendor report mirror; not reached (S74 used instead); gated — not accessed. |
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

**Still open, for `/review-research`:** the gaps-and-overlaps flag (no implication decides the target age rating, the PP Tunas bans on nudges and profiling are not carried into F3/F5, and F2 and F4 overlap). The target age rating is a product decision for the user.
