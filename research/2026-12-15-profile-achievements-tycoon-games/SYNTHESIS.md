# Synthesis: Profile & Achievements in Tycoon Games

- **Type:** benchmark
- **Date:** 2026-12-15
- **Study:** `research/2026-12-15-profile-achievements-tycoon-games/`

## Overview

**Goal.** Show how management and tycoon games structure the player's profile and achievement surfaces: where they sit in the navigation, how records, collections and achievements relate, and how progress toward the next goal is shown. The output feeds the build decision on Warung Tycoon's profile and achievement redesign. UX and IA only; no mechanics.

**Platforms.**
- **Warung Tycoon** (baseline, first-party): 21 screens rendered from the current build on 2026-12-15.
- **Mainstream mobile tycoon** (documentary): Hay Day, Good Pizza Great Pizza, Idle Miner Tycoon, Monopoly GO.
- **Indonesian direct competitors** (documentary): Warung Simulator: Tycoon (AGS), Warteg Simulator.

**Method note.** The Chrome extension was unavailable, so the user chose to source the six external games from documents: help centres, store listings, patch notes, fan wikis and guides (`PLAN.md`, Method change). No external screen was seen. Every claim about an external game is "documented by [source]", and many rest on community sources or on search-engine excerpts of blocked wiki pages, marked *(snippet)*. Confidence is low to medium-low throughout. The findings are strong on **structure** (what lives where, what is grouped with what) and weak on **presentation** (how a state looks).

**Headline takeaways.**
1. Warung Tycoon's between-run progress sits on four surfaces reached four different ways, its streak record is reachable only inside a run, and the trophy button opens records and history, not goals (first-party). In three of the four mainstream games the achievement list has one learnable home (Hay Day's farmhouse, GPGP's MyPad, Monopoly GO's profile); Idle Miner spreads progress across map islands (F1). GPGP documents goals kept apart from records; Hay Day and Monopoly GO place a lifetime figure beside their achievements (F2).
2. The strongest existing Warung pattern, the in-run star ladder with "kurang Rp X lagi", has no equivalent across runs: the meta level has no goal object, and no record-making moment routes to one. Tiered achievements in Hay Day and GPGP (community sources) give each achievement a next rung (F3).
3. Warung shows no lifetime activity totals such as days run or customers served. Hay Day and Monopoly GO document a cumulative total on a persistent surface; whether a run-based game gains from one is an untested hypothesis (F4).
4. A profile screen is documented only in Monopoly GO and Idle Miner, both social. Warung has no persistent identity object, so the redesign faces a three-way identity-layer choice (F5).
5. In both documented cases (Hay Day, GPGP) the in-game and platform achievement lists differ. Warung's list of record depends on the unconfirmed Play Games sign-in and is decided together with F5 (F7). F6 was retired in peer review; its routing content now sits in F3.

- **Verdict:** Go. The structural gaps (fragmented between-run progress, no cross-run goal object, no lifetime activity layer, no persistent identity, no list of record) are established by the first-party Warung inventory. The six external games serve as existence proofs that the alternative structures ship, not as a norm Warung should match. Peer review (2026-12-15) confirmed the Go on that basis.

## Research questions — coverage

| Q# | Question | Status | Where answered | Confidence |
|---|---|---|---|---|
| Q1 | Where profile and achievement surfaces sit in the navigation, and steps from home | Partial | F1, F5: entry points documented for 2 of 6 external games (Hay Day farmhouse [H1], Idle Miner friends icon [I3]); GPGP's MyPad opening is not documented and Monopoly GO's entry path conflicts between sources [M3, M4]; AGS and Warteg document none; step counts not documented for any | Low |
| Q2 | How records, collections and achievements are grouped | Partial | F1, F2: a single home for the achievement list documented for Hay Day, GPGP and Monopoly GO (community); all progress kinds under one container for GPGP only; Idle Miner groups by map island [I5 to I7]; visual layout not seen | Medium-Low |
| Q3 | How locked / in-progress / earned states and the next goal are shown | Partial | F3: tier structure and count criteria documented (Hay Day ribbons [H2], GPGP milestones [G5], community); one official progress-to-next display, Idle Miner's Season Pass tracker [I7]; GPGP lists available vs completed [G1]; hidden collectibles in Warteg (secret outfits [P3r]); baseline locked states: empty Rekor card [07], Pelanggan "???" silhouettes [11]; visual states of achievement entries not seen | Low |
| Q4 | What composes a profile in a single-player / offline-first game, and its purpose without an audience | Partial | F5: composition documented for Monopoly GO only (community); Idle Miner documents a username alone (official); purpose without an audience is inference, framed as a three-option identity-layer choice | Low |
| Q5 | How lifetime progress is split from per-session / per-run records | Partial | F4: lifetime totals documented for Hay Day and Monopoly GO only; no run-based title in the sample, so the run-history half has no benchmark (Sample limits) | Low |
| Q6 | What happens at the unlock moment, and whether it routes to the keeping surface | Partial | F3 (F6 retired in peer review, 2026-12-15; its routing content moved to F3): baseline half answered first-party, no record-making moment routes to Prestasi [15, 18, 20]; external half unanswered, no unlock-to-destination sequence documented for any external game, so PLAN's two-platform criterion is unmet (`## Gaps & caveats`) | Low |
| Q7 | Effect on motivation / retention for Warung players | Unanswered | Out of method by design; → usability study or analytics read-out after the redesign ships (`## Gaps & caveats`) | n/a |
| Q8 | Whether Indonesian casual players expect a profile offline | Unanswered | Listings show what ships, not what is used; → usability study / survey with Indonesian players (`## Gaps & caveats`) | n/a |

## F1 — One named home for progress, with typed sections

**Short description.** In three of the four mainstream games the achievement list has one learnable home: Hay Day's farmhouse, GPGP's MyPad (a general in-game menu that also holds the progress apps) and Monopoly GO's profile. GPGP alone documents all progress kinds under one container. Idle Miner is the counter-pattern, with each progress system on its own map island. Warung has no such home: its between-run progress sits on four surfaces reached four different ways, and its streak record is reachable only inside a run. External sources are community unless marked official.

**Key findings.**

*What the user sees.* In Warung Tycoon the Hub offers three icon-only buttons, for Pelanggan, Prestasi and Supplier, below LANJUT and PILIH WARUNG, with a Beta Tester chip under the title.

![Warung Hub, returning player](platforms/warung-tycoon/screenshots/02-hub-returning.png)

Progress then appears in six surfaces, each reached a different way: Prestasi's two tabs (Rekor and Semua warung), the Pilih warung cards that repeat each location's record, Pelanggan with its completion bar, the streak popup that holds its own "Rekor: 9", and the Beta Tester chip, whose list sits in Settings (see the inventory in `platforms/warung-tycoon/notes.md`). Counted between runs only, progress spans four surfaces (Pilih warung, Prestasi, Pelanggan, the Settings tester list) reached by a labelled button, two icon-only buttons and the Settings menu [02, 03, 13, 14]. The streak record ("Rekor: 9") is reachable only from the in-run stats bar [06]. No external game was inventoried to this depth, so surface counts are not comparable across games.

![Pilih warung repeats the per-location record](platforms/warung-tycoon/screenshots/03-pilih-warung-records.png) ![Streak popup holds its own record](platforms/warung-tycoon/screenshots/06-streak-popup.png)

Good Pizza, Great Pizza puts its progress on one in-game tablet, the MyPad, which holds eight separate apps, Achievement, Collection, Quest and Pie Chart among them ([GPGP Wiki: MyPad](https://good-pizza-great-pizza.fandom.com/wiki/MyPad), community, snippet). In Hay Day the achievement list is reached by tapping the farmhouse on the farm, not through a menu ([PocketGamer](https://www.pocketgamer.com/hay-day/hay-day-all-the-ways-to-get-free-diamonds), community). In Monopoly GO the achievement list is a section of the player's profile, while the Sticker Album is a separate destination ([Game Rant](https://gamerant.com/how-unlock-achievements-list-guide-monopoly-go/), community; [Dot Esports](https://dotesports.com/monopoly-go/guides/how-to-get-monopoly-go-stickers), community, snippet). Idle Miner Tycoon is the documented counter-pattern: Collectibles, Season Pass and Expeditions each sit on their own map island, grouped by world location rather than a hub screen ([Kolibri help centre](https://kolibri-games.helpshift.com/hc/en/3-idle-miner-tycoon/faq/51-what-are-collectibles-and-how-do-i-get-them/), official [I5 to I7]).

*What the user does.* In Warung, to answer "how am I doing overall?" the player opens Prestasi for location bests and past runs, Pelanggan for the collection, a run's Morning stats bar for the streak record, and Settings for the tester list. In GPGP the player opens the MyPad and picks an app. In Hay Day the player taps the farmhouse.

*What the system does.* Hay Day also changes the farmhouse's appearance as achievements accumulate, so the entry point doubles as a progress display on the home screen ([PocketGamer](https://www.pocketgamer.com/hay-day/hay-day-all-the-ways-to-get-free-diamonds), community, 2020 [H1]). GPGP's Achievement app unlocks on Day 3 of Chapter 1, so the achievement surface appears only once there is something to put in it ([GPGP Wiki: Achievement app](https://good-pizza-great-pizza.fandom.com/wiki/Achievement_app), community, snippet [G1]). When the MyPad itself arrives is not documented separately. Warung's revamp removed the best stars from the Hub and moved them to Pilih warung, so the home screen now carries no progress summary at all.

**Why this feature works (rationale).** A single container answers the player's question "where is my progress?" with one location to learn (recognition over recall, Nielsen heuristic 6), while typed sections keep unlike things apart, because a record, a collection and a goal each answer a different question. Warung's split follows where each feature was built, so the player must remember four entry styles, one of them inside a run. Placing a summary on the home object (Hay Day's farmhouse) also puts progress where the player already looks every session, at zero navigation cost. Heuristic 6 supports a learnable location, not necessarily a single one, so Hay Day's farmhouse, a world object on the home screen, is a closer precedent than GPGP's MyPad, a general menu. The consolidation applies to between-run surfaces: moving the in-run streak record or star ladder out of the run would add load during play. [ref: Nielsen 1994/2020, heuristic 6; see references.md]

**How to validate this feature in the future.**
- **Tree test** on two IA candidates (today's six surfaces vs one "Prestasi" home with Rekor / Riwayat / Pelanggan / goals sections): tasks such as "find your longest streak" and "find which customer you haven't met"; target first-click success of at least 80% on the consolidated IA.
- **Prototype first-click test** on the Hub, labelled vs icon-only entries.
- After shipping, compare the share of sessions that open any progress surface before and after.

## F2 — Separate what you did (records) from what you can do next (goals)

**Short description.** Warung's Prestasi holds only backward-looking records, and its meta level has no forward-looking goal section [07, 09]. In the sample, GPGP is the one documented existence proof of a separation (daily Quests, permanent Achievements and Pie Chart reputation as separate apps, community snippets), while Hay Day and Monopoly GO place a lifetime figure beside their achievements. The finding rests on the first-party gap, not on a norm across the sample.

**Key findings.**

*What the user sees.* Warung's Prestasi shows Rekor, one trophy card per location with the best stars, day and date, and Semua warung, a paged list of every finished run with a BANGKRUT or DIJUAL ribbon.

![Prestasi Rekor](platforms/warung-tycoon/screenshots/07-prestasi-rekor.png) ![Prestasi Semua warung](platforms/warung-tycoon/screenshots/09-prestasi-semua-warung.png)

Both tabs look backward. There is no list of goals; the only visible "not yet" is a location's empty card ("Belum ada rekor"). The only completion measure in the game is Pelanggan's "3 dari 5 udah tercatat".

![Pelanggan completion bar](platforms/warung-tycoon/screenshots/11-pelanggan-collection.png)

In 2025 Hay Day added "Hay Day Highlights", which shows farming stats and milestones, as a feature separate from the farmhouse achievement list ([App Store](https://apps.apple.com/us/app/hay-day/id506627515), official). GPGP keeps daily Quests in their own app, apart from the permanent Achievement list, and keeps reputation in Pie Chart ([Quest app](https://good-pizza-great-pizza.fandom.com/wiki/Quest_app), [Pie Chart app](https://good-pizza-great-pizza.fandom.com/wiki/Pie_Chart_app), community, snippet).

*What the user does.* In GPGP the player chooses between "what is due today" (Quest), "what can I earn" (Achievement) and "how am I rated" (Pie Chart). In Warung the player can review results, but to find a goal must be inside a run and open the star-target popup.

*What the system does.* In Monopoly GO, achievements reward completing an album or collecting a token, so the achievement list indexes the other systems without absorbing them ([Game Rant](https://gamerant.com/how-unlock-achievements-list-guide-monopoly-go/); [TheGamer](https://www.thegamer.com/monopoly-go-profiles-achievements-player-level-info-club/), community). Warteg Simulator (100K+ downloads, 4.9 stars and #9 top-grossing in Simulation per its listing [P3]) ships no documented goal list, and some reviewers ask for missions ("misi") ([Play listing](https://play.google.com/store/apps/details?id=com.wartegsim.perlium&hl=id&gl=ID), official listing; reviews community [P3r], a self-selected sample).

**Why this feature works (rationale).** Records and goals answer different questions, "how did I do?" and "what next?", and mixing them, or offering only one, leaves the other unanswered. A goal layer is the forward-looking half of a meta-progression loop (goal-gradient effect: effort rises as a goal nears), and Warung already applies it inside a run (F3); its effect on Warung players is unmeasured (Q7). Keeping repeatable and permanent goals apart stops a daily task from burying a long-term milestone. Hay Day adding a separate Highlights stats feature in 2025 is a data point consistent with the split; the release note gives no design reason, and the feature's placement is undocumented [H5]. A goal layer also shapes what players do [R9, abstract only], so which goals exist is a PRD dependency owned by the mechanics owner. F2's lever is content separation inside the progress home (a forward-looking section beside the records); F3 defines the goal object that section holds. A PRD may ship them as one slice. The literature supports a visible next goal [R1, R2]; neither source speaks to whether records and goals must be on separate screens. [ref: Kivetz, Urminsky & Zheng 2006; Locke & Latham 2002; Montola et al. 2009; see references.md]

**How to validate this feature in the future.**
- **Card sort** with 8–12 Warung players over the existing progress items plus candidate goal items: do players separate "results" from "to do"?
- **Prototype A/B** of Prestasi with and without a goals section; measure whether players can name their next goal after the post-run return to the Hub (comprehension rate).
- Before building, confirm with the owner that a goal list is in mechanics scope; this study defines only where it lives.

## F3 — A tiered ladder so there is always a next step, carried from the run to the meta level

**Short description.** Hay Day and GPGP structure one achievement as a ladder of tiers (community sources only), so each achievement carries a next rung; whether the next tier is visible before it is reached is not documented. Warung already applies this pattern inside a run, the five-star ladder with exact distances, but its meta level has no goal object, and none of its record-making moments routes to one.

**Key findings.**

*What the user sees.* On Warung's Morning, tapping "penilaian 117 hari lagi" opens Target bintang: five rows, each with its condition and a distance ("kurang Rp 4,5 jt lagi"), plus the current business value. At the day-120 evaluation, "BINTANG BERIKUTNYA · Bintang 3: kurang Rp 4 jt" names the next step.

![Star target ladder](platforms/warung-tycoon/screenshots/05-morning-star-goal.png) ![Evaluation, next star](platforms/warung-tycoon/screenshots/18-star-evaluation-record.png)

Hay Day gives each achievement three levels shown as green, blue and red ribbons, with count criteria such as "Collect 12 Eggs" ([Hay Day Wiki: Achievements](https://hayday.fandom.com/wiki/Achievements), community, snippet). GPGP has milestones such as "Happy Customers" running from 1 to 100 days ([GPGP Wiki: List of achievements](https://good-pizza-great-pizza.fandom.com/wiki/List_of_achievements), snippet). Monopoly GO's 14 achievements are documented as one-time, with no tiers ([Game Rant](https://gamerant.com/how-unlock-achievements-list-guide-monopoly-go/)). The sample's one official progress-to-next display is Idle Miner's Season Pass: two hexagons with a tracker between them show the pass level, current points and points to the next level ([Kolibri help centre](https://kolibri-games.helpshift.com/hc/en/3-idle-miner-tycoon/faq/179-what-is-the-free-pass-premium-pass/), official, page about 4 years old [I7]). All other external citations in this finding are community, and three are search-engine snippets.

*What the user does.* In Warung the player reads the ladder, plays toward the next line, and after LANJUT MAIN keeps chasing stars 4 and 5. Between runs, Prestasi's Rekor shows the stars earned at each location, but no row says "next: 3★ at Pinggir Jalan, best is 2★". The baseline's only forward-looking cues between runs are a locked location's unlock condition, the empty Rekor card ("Belum ada rekor · Bintang pertamamu di Pinggir Jalan jadi rekor di sini") [07] and Pelanggan's "???" silhouettes [11]. These are the seed of a meta ladder and the baseline's only locked-state treatments.

*What the system does.* Warung checks the value every night after day 120 and records each new star with its day (GDD §11). How the external games show in-progress state (progress bars, counters, hidden tiers) is not documented in any source consulted.

Every record-making moment dead-ends. The night star banner "Bintang ke-4! Hari ke-287" offers only LANJUT BESOK [15]. The day-120 evaluation's REKOR BARU! ribbon offers LANJUT MAIN or Jual warung [18]. The run-end post-it reads "Tersimpan di Prestasi", but its only button is KE MENU UTAMA [20]. Only the run-end note names Prestasi, and none opens it (warung-tycoon/flow.md steps 6, 8, 9). External unlock moments are barely documented: Hay Day reportedly makes the player return to the farmhouse to claim a completed level (SuperCheats, community, snippet, page unverified [H3]), and some GPGP achievements unlocked with no visible trigger, leaving players unsure of the cause ([Steam guide](https://steamcommunity.com/sharedfiles/filedetails/?id=3126312129), community [G8]).

![Night star banner](platforms/warung-tycoon/screenshots/15-night-star-earned.png) ![Run end note names Prestasi](platforms/warung-tycoon/screenshots/20-runend-sold.png)

**Why this feature works (rationale).** A ladder converts one end state into a sequence of near goals, and the goal-gradient effect predicts more effort as each rung nears. Warung's in-run ladder already applies this, with distance-to-goal in currency the player understands. The structural gap is that the meta level (across runs and locations) has no goal object, only trophies and two empty-state cues, so after a run ends the next goal must be reconstructed from memory. Platform achievement research describes this kind of goal list as "mental scaffolding" for casual players [R8]. Reusing the in-run ladder's form at the meta level costs the player no new concept: same stars, same "kurang … lagi" distance. The lever is the cross-run goal object **and** the routes into it. The run-end screen is the end of the run episode, which the peak-end rule weights in the player's retrospective evaluation [R4], so it is the sound point to route into the next goal. An unlock must also state its cause (heuristic 1) [R6], as GPGP's confused players show. A "next: 3★" label added to today's Rekor card, with no goal object and no routing, would be a Direct Design Track change, not this finding. [ref: Kivetz, Urminsky & Zheng 2006; Hamari & Eranti 2011; Jakobsson 2011; Kahneman et al. 1993; Nielsen 1994/2020; see references.md]

**How to validate this feature in the future.**
- **Prototype test**: a Prestasi Rekor card that adds "next: ★3 · best so far ★2 in hari 131". After a run, ask players what they would do next and measure how often their answer names a concrete goal.
- **Analytics after ship**: the share of players who start a new run at a location where they have not reached 5★ within the same session.
- **Usability task**: "you just earned a star; where can you see it again, and what is your next goal?" Measure time-on-task and success, today vs a prototype where each record-making moment routes to the cross-run goal.
- **Prototype A/B** of the run-end screen: KE MENU UTAMA alone vs a route into the cross-run goal. Measure tap-through and, at the next Hub visit, whether players can name a concrete next goal.
- First-party capture of 2 or 3 games' unlock moments (blocked in this study) before finalising the routing pattern.

## F4 — A lifetime layer above the per-run record

**Short description.** Hay Day and Monopoly GO document a cumulative total on a persistent surface (community sources; Hay Day's is a snippet). Warung records every run in detail and keeps some cumulative state (Tabungan on the Hub, Pelanggan completion, Rekor bests) [01, 02, 07, 11], but shows no lifetime activity totals such as days run or customers served [09, 10, 20]. Whether a run-based game gains from a lifetime layer is an untested hypothesis, because the sample has no run-based title. Not ready for PRD adoption until the run-based desk follow-up below is done.

**Key findings.**

*What the user sees.* Warung's run end shows a rich per-run summary: the sale receipt, and a note "Tersimpan di Prestasi. 131 hari · 123.456 pembeli" with best-selling and most-profitable items. Each run's detail card repeats this. No screen shows lifetime totals such as days run, customers served, or Tabungan earned across all runs.

![Run end, per-run summary](platforms/warung-tycoon/screenshots/20-runend-sold.png) ![Run detail](platforms/warung-tycoon/screenshots/10-prestasi-run-detail.png)

Hay Day shows a "farm score", total lifetime XP, on the achievement board itself ([Hay Day Wiki: Achievements](https://hayday.fandom.com/wiki/Achievements), snippet), and since 2025 a Highlights stats feature ([App Store](https://apps.apple.com/us/app/hay-day/id506627515), official). Monopoly GO's profile shows Net Worth and boards cleared, both cumulative ([TheGamer](https://www.thegamer.com/monopoly-go-profiles-achievements-player-level-info-club/)). Both documented totals sit in social-comparison contexts (Hay Day's achievement board in a game with visitors and friend lists, Monopoly GO's public profile), so neither shows a lifetime total serving a solo player. GPGP has lifetime-count achievements such as playing 10,000 days ([Steam forum](https://steamcommunity.com/app/770810/discussions/0/583876375391296952), community).

*What the user does.* In Idle Miner Tycoon the player prestiges one mine, resetting it for a higher multiplier while the other mines, remaining Cash and Super Cash carry over ([Kolibri help centre: prestige](https://kolibri-games.helpshift.com/hc/en/3-idle-miner-tycoon/faq/48-how-does-the-prestige-system-work/), official). That is the sample's closest structure to Warung's runs: a reset with a permanent layer above it.

*What the system does.* How Idle Miner displays "this mine now" against "lifetime" is not documented. The sample has no run-based title, so how a roguelite shows run history against lifetime totals is unbenchmarked (`PLAN.md`, Sample limits).

**Why this feature works (rationale).** Hypothesis, not a benchmarked effect. In a run-based game each run ends in a reset, often a loss (BANGKRUT). A monotonic lifetime activity total would let a bad run still add to a visible figure. This is reasoning: the counter-position from the permadeath literature, that loss is what gives a run its meaning, was not retrieved and stays an open question. Showing performance over time raised competence need satisfaction in an experimental non-game task [R5], which supports showing progress over time but does not test a lifetime total after a lost run. Without such a total, the player's sense of accumulated activity rests on scanning a paged run list [09]. [ref: Sailer et al. 2017; see references.md]

**How to validate this feature in the future.**
- **Desk follow-up (prerequisite before PRD adoption)**: benchmark two or three run-based roguelites for how they show lifetime against per-run results (candidate titles are from domain knowledge and unverified). This closes the sample gap.
- **Prototype test**: a Prestasi header with 3 lifetime activity figures. After a bankrupt run, ask players to rate how much progress they made overall on a single 7-point perceived-progress item, with vs without the header.
- **Analytics**: next-session return rate after a bankrupt run, before vs after the lifetime layer ships.

## F5 — Identity layer: no profile, a persistent warung name, or the platform profile

**Short description.** Warung has no persistent identity object: no name, avatar or account identity, and the spot name lasts one run [13]. In this sample a profile screen is documented only in two social games, Monopoly GO (community only) and Idle Miner (official; a username alone). Hay Day, which is social, documents no profile screen and uses the farm name. GPGP uses an editable store name. The redesign faces a three-way identity-layer choice: no profile, a persistent warung name carried across runs, or the Play Games profile as the audience layer [R8]. Decided jointly with F7.

**Key findings.**

*What the user sees.* Monopoly GO's profile shows username, avatar, Net Worth, current board, boards cleared and skins, plus up to three achievements the player chooses to display; other players open it by tapping your icon ([TheGamer](https://www.thegamer.com/monopoly-go-profiles-achievements-player-level-info-club/); [Game Rant](https://gamerant.com/how-unlock-achievements-list-guide-monopoly-go/), community only, no official confirmation). Idle Miner's profile is "Your Profile", the second tab of the "Play with Friends" panel, and its only documented action is a username change ([Kolibri help centre: username](https://kolibri-games.helpshift.com/hc/en/3-idle-miner-tycoon/faq/12-how-do-i-change-my-username/), official). Hay Day shows no documented profile; identity is the farm name, shown to visitors and in friend lists ([Tom's Guide](https://forums.tomsguide.com/faq/how-to-change-your-farm’s-name-in-hay-day.21964), community, 2014). In GPGP the store name is edited on the Pie Chart screen, next to reputation ([Steam guide](https://steamcommunity.com/sharedfiles/filedetails/?id=3126312129), community). Warteg Simulator asks the player to choose a character and type their own name at the start ([Play listing](https://play.google.com/store/apps/details?id=com.wartegsim.perlium&hl=id&gl=ID), official). Warung shows no name or avatar anywhere; the per-run spot name ("Gang Mawar") is the only named thing, and Settings' PROGRES group holds a save transfer, not an identity.

![Warung Settings, PROGRES](platforms/warung-tycoon/screenshots/13-settings-progres.png)

*What the user does.* In Monopoly GO the player curates a showcase with a pencil icon. In Hay Day and GPGP the player names the place. In Warung the player names each spot per run and nothing persists. In Idle Miner the player picks the active card among their collectibles ([Kolibri help centre](https://kolibri-games.helpshift.com/hc/en/3-idle-miner-tycoon/faq/51-what-are-collectibles-and-how-do-i-get-them/), official [I6]), a second self-curation pattern next to Monopoly GO's showcase, and one not tied to an audience. Warteg's typed name is a player name, not a shop name [P3].

*What the system does.* The AGS competitor's only documented player data is level and revenue on a global leaderboard ([Play listing](https://play.google.com/store/apps/details?id=com.agscreative.warungsimulator&hl=id&gl=ID), official), an identity layer built for comparison, not self-presentation.

**Why this feature works (rationale).** Reasoning, not an established effect. A profile is a self-presentation surface, and its job depends on an audience; without one, a profile screen is a stats page wearing an avatar. Identity elements served social relatedness rather than competence in an experimental non-game task [R5]. Platform achievement systems give even single-player games an audience by tying play to a platform identity (gamertag and gamerscore on Xbox 360) [R8]. So Warung has three options: no profile; a persistent warung name carried across runs and surfaced in Prestasi and the run-end screen (resting on one community GPGP source [G8] and Hay Day's farm name [H4]); or the Play Games profile. Which fits depends on whether Warung uses Play Games sign-in (unconfirmed; see Gaps) and on what Indonesian players expect (Q8). Whether self-curation (Monopoly GO's showcase, Idle Miner's active card) has value without an audience cannot be tested here (Q8). [ref: Sailer et al. 2017; Jakobsson 2011; see references.md]

**How to validate this feature in the future.**
- **Survey / interview** (Q8): do Indonesian casual players expect a profile in an offline game, and which of the three identity options (none, persistent warung name, Play Games profile) do they prefer? Sample by player orientation (casual, hunter, completist).
- **Prototype test**: a persistent warung name set once and shown on Prestasi and run-end, vs today. Measure attachment (single 7-point item) and whether players reuse or change the name.
- Decide jointly with F7: if Play Games sign-in is in use, its gamer profile already supplies a name.

## F7 — One achievement list of record: in-game or platform, not two that drift

**Short description.** In the two documented cases where a game keeps both an in-game list and a platform list (Hay Day, GPGP), the two differ in contents. Label: first-party decision gap plus incidental evidence, outside the planned sample (the Play Games layer was out of scope). Where the list of record lives is an architecture choice, because a platform achievement list is also an identity and audience system [R8]. Decided jointly with F5, and blocked on the unconfirmed Play Games sign-in fact.

**Key findings.**

*What the user sees.* GPGP's developer cut the Steam list to 40 in January 2025 while legacy achievements remain in-game ([Steam forum, developer post](https://steamcommunity.com/app/770810/discussions/0/604144884892350953), community, developer post [G12]). For Hay Day, community aggregators list a Google Play Games set that differs from the in-game three-tier list ([nerdburglars](https://nerdburglars.net/android/achievementlist/hay-day); [VGTimes](https://vgtimes.ru/games/hay-day/achievements-and-trophies/google-play/), community, snippet [H7, H8]), and players report Game Center sync problems ([Apple Community](https://discussions.apple.com/thread/255340910), community, snippet [H9]). The aggregators' counts disagree with each other (different scrape dates), so no count is cited.

*What the user does.* Inferred, not documented: a player who checks both lists would see different totals and items. No source shows a player comparing them.

*What the system does.* The Idle Miner help centre documents no in-game achievement list in any of its 25 sections ([Kolibri help centre](https://kolibri-games.helpshift.com/hc/en/3-idle-miner-tycoon/), official [I1]), while Game Center achievements exist ([App Store](https://apps.apple.com/us/app/idle-miner-tycoon-gold-games/id1116645064), official [I9]) and a community aggregator lists a Google Play Games set ([nerdburglars](https://nerdburglars.net/android/achievementlist/idle-miner-tycoon), community, snippet [I10]). That suggests the list may be delegated to the platform, an inference from absence. Monopoly GO's US App Store page mentions no Game Center, so its in-game list appears to be the only one ([App Store](https://apps.apple.com/us/app/monopoly-go/id1621328561), official).

**Why this feature works (rationale).** Two lists with different contents violate consistency (Nielsen heuristic 4) and make the player doubt both. A platform list also carries identity and audience, so choosing it is choosing part of F5's identity layer [R8]. [ref: Nielsen 1994/2020; Jakobsson 2011; see references.md] Choosing one source of truth, in-game for an offline game whose progress must be visible without a Play Games sign-in, or the platform for a game that relies on it, removes the drift by construction. Warung's choice depends on whether it uses Play Games sign-in, which is unconfirmed (see Gaps).

**How to validate this feature in the future.**
- **Owner decision** first: confirm whether Warung uses Play Games sign-in today (the GDD says so; the current Settings screen shows only "Pindahkan progres").
- **Desk follow-up**: benchmark the Play Games achievement and gamer-profile surfaces, which the user declined from this sample, before deciding to mirror any list.
- **Usability task**: "find how many achievements you have", run with and without Play Games sign-in. Measure success rate and time-on-task.

## Gaps & caveats

- **No external screen was seen.** The six external games are documentary-sourced after the method change; every claim about them is what a document says, not what we observed. Presentation questions (Q3 visual states, Q6 transitions, Q1 tap counts) stay open.
- **Thin and blocked sources.** Fandom wikis for Hay Day, GPGP and Idle Miner blocked fetching; several claims rest on search-engine excerpts, marked *(snippet)*. Some sources are old (Tom's Guide 2014, PocketGamer 2020). Monopoly GO's profile rests on community guides only, and its entry path conflicts between sources (hamburger menu vs "Tycoon Club", which Scopely describes as a purchase-loyalty programme).
- **Indonesian competitors are near-absences.** Both listings describe no profile or achievement UX; they support only "AGS advertises achievements and a leaderboard" and "Warteg ships none, and reviewers ask for missions".
- **Sample limits (user decision).** No run-based or roguelite title, so the run-history half of Prestasi has no benchmark (F4). No Play Games layer, so F7 rests on incidental evidence.
- **Unconfirmed product fact.** The GDD and plan say Warung uses Play Games sign-in; the current Settings snapshot shows only a save transfer. This changes F5 and F7, which are decided jointly and are blocked on this fact.
- **Baseline caveat.** Warung screens use placeholder data and art (v0.2.13 code, rendered 2026-12-15); the customer profile card and run detail are as rendered by the snapshot tests, not a live device.
- **Q7 (motivation and retention) and Q8 (Indonesian expectations of a profile)** are unanswered by design; they need a usability study, a survey, or analytics after a redesign ships, sampled by player orientation. The literature found no source on Indonesian casual players' profile expectations, so Q8 must be primary research.
- **Mechanics excluded.** Findings say where goals, records and identity live and how they are shown, not which goals exist or what they pay. F2 and F3 assume a goal list can exist; whether it does is an owner decision.
- **Evidence asymmetry.** Warung is a complete first-party inventory; each external game is a few documentary fragments, and any omission in those documents makes the external side look cleaner. Four of the six external games are free-to-play live-service titles, three of them social; Warung is an offline roguelite. The findings' weight therefore rests on the Warung inventory. The external games show that the alternative structures exist and ship, not that they generalise to Warung.
- **PLAN success criteria not met after the method change.** "Q2 and Q3 are each answered with screens from ≥ 3 platforms" and "Q6 is answered with an unlock-to-destination sequence from ≥ 2 platforms" are unmet: no external screen was seen, and no external unlock-to-destination sequence is documented. Q2, Q3 and Q6 are recorded as Partial accordingly.
- **No player segmentation.** Achievement research distinguishes casual players, hunters and completists [R8]; completists need completion percentages, casual players a next goal. Q7 and Q8 fieldwork should sample by orientation.
- **Finding boundaries (peer review).** Each surviving finding has a distinct lever: F1 entry topology (one learnable home for between-run progress); F2 content separation inside that home (a forward-looking section); F3 the cross-run goal object and the routes into it; F4 the lifetime activity model; F5 the identity layer; F7 the list-of-record architecture. F2 and F3 may ship as one PRD slice. F5 and F7 are one prerequisite decision, blocked on the Play Games sign-in fact. F4 is deferred until the run-based desk follow-up.
- **F6 — The unlock moment should explain itself and open where the result is kept — Unsupported:** Retired in peer review (2026-12-15). On its own, its recommendation reduces to one optional "Lihat di Prestasi" link on the run-end screen, a Direct Design Track change. Its short description overclaimed the baseline: only the run-end post-it names Prestasi [20], while the night star banner [15] and REKOR BARU! [18] do not. Its external evidence is one unverified snippet (Hay Day claim step [H3]) and one confusion report (GPGP [G8]), short of PLAN's two-platform criterion for Q6. Its structural content, that every record-making moment dead-ends and should route into the cross-run goal object, is grounded first-party and now lives in F3, where the peak-end framing is corrected. The ID F6 is retired and not reused. A citing PRD records it as `Retired upstream` (peer review marked Unsupported, 2026-12-15; routing content carried by F3).

## Principal Researcher QA (2026-12-15)
- Prose pass: 0 AI-slop rewrites (prose was already plain; no anti-keyword hits), 30 em-dashes removed (15 in SYNTHESIS.md: coverage cells, two empty-cell placeholders, seven link labels; 15 in platform notes and flows: titles and one table cell). The `## F# —` headings and `## Research questions — coverage` keep their dash, because the coverage contract fixes that form and downstream gates parse it. references.md files were not in scope and are untouched.
- Coverage (B0): passes the set check. Every Q# has one row, no Status exceeds PLAN's Answerable value, Q7/Q8 have reason and destination. Two cells flagged (Q1 count, Q2 confidence); PLAN success criteria for Q2/Q3/Q6 not met after the method change and should be named in Gaps.
- Structural leverage (B1): Go stands. F1 (entry topology), F2 (IA separation), F3 and F4 (progress model), F5 (identity layer), F7 (system architecture) map to structural levers. F6 is at risk of reducing to a single link and is flagged to be reframed as flow topology.
- External validation (B4): 7 sources logged in `references.md` (study level, new). Corroborated: F1 and F7 (Nielsen heuristics 6 and 4), F2 and F3 (goal-gradient; goal-setting; F3 also Hamari & Eranti on achievements as a meta-game layer), F4 (performance graphs and competence, Sailer et al.), F6 cause statement (heuristic 1). Challenged: F4's use of "endowed progress" (Nunes & Drèze 2006) and F6's use of the peak-end rule (Kahneman et al. 1993). F5 partially supported only.
- Flagged for resolution: 14 inline callouts. Headlines (quantifiers); coverage (Q1 count, Q2 confidence, unmet PLAN criteria); F1 one-container overclaim; F1 stale Hay Day note; F2 records/goals overclaim and F4 tension; F2 rationale ("proves", "direct evidence", "most successful"); F3 community labelling and omitted meta-level cues; F4 "each" overclaim; F4 Tabungan fact and "endowed progress"; F5 thesis contradicted by Hay Day; F5 external check (informational); F6 peak-end and leverage risk; F7 citation attribution and validation; cross-feature overlaps and the Q3 gap.
- Overall: needs the flagged items resolved first. The overclaims in F1, F2, F4 and F5 and the F6 reframe change what the findings say, so fix them before `/review-research`; the citation, wording and overlap items can be carried into the debate.

## Peer Review

### Peer review, 2026-12-15 (Principal Researcher, Mode C)

Panel: Skeptic / Methodologist, Domain Expert / Contextualist, Evidence Auditor / Steelman, chained, moderated by the Principal Researcher. Ran over the synthesis with the 14 Mode B flags still open; all 14 are resolved by the actions below.

#### Skeptic / Methodologist
- Agreed with all 14 Mode B flags and added one cross-cutting threat: **evidence asymmetry**. Warung is a complete first-party inventory of 21 rendered screens; each external game is a few documentary fragments, and every omission makes the external side look cleaner. Four of the six external games are free-to-play live-service titles, three social; Warung is an offline roguelite. The sample shows that a pattern exists, not that it suits Warung.
- F1 confounded counting (in-run surfaces counted for Warung only; GPGP's MyPad is a general menu; Idle Miner is a counter-example). F2 selective support. F3 leverage threat (a "next: 3★" label alone is a Direct Design Track tweak; "never runs out" overclaims). F4 fatal as a benchmark finding, fixable as a labelled hypothesis. F5 causal overreach on two games; Hay Day falsifies the title. F6 near-zero external evidence. F7 aggregator counts may be measurement error; demote to a decision item.
- Go holds, but on the Warung inventory, not on the benchmark.

#### Domain Expert / Contextualist
- Agreed the weight rests on the Warung inventory. Retrieved R8 to R10 (see references.md).
- F3 is the strongest finding: the lever is a cross-run goal object, and R8's "mental scaffolding" names what Warung lacks after a run. F4 not fatal: a monotonic meta layer above resets is a domain convention, but this benchmark cannot show it, so a run-based desk follow-up comes before any PRD. F5: platform achievement systems give single-player games an audience [R8], adding a third identity option and tying F5 to F7. F7: do not demote; the list-of-record location is an architecture choice. F2: R9 cautions that a goal layer shapes behaviour, so goal choice is a PRD dependency. F1: heuristic 6 supports a learnable location, not necessarily a single one; count between-run surfaces only.
- Missing: player segmentation (casual, hunter, completist) and the Indonesian context (no literature found).

#### Evidence Auditor / Steelman
- Sided with the Skeptic on what is citable as evidence and with the Domain Expert on F4's lever and on F7. Found four grounding errors the others missed, verified against the files during moderation: (1) G1 says the Achievement app unlocks on Day 3, F1 said the MyPad does; (2) F3 and Q3 missed the sample's only official progress-to-next display, Idle Miner's Season Pass tracker [I7]; (3) F4's "nothing sums what a player has done across runs" overclaimed (Tabungan, Pelanggan completion and Rekor bests are cumulative; the gap is lifetime activity totals); (4) F6 said every result names Prestasi, but only the run-end post-it does [20].
- Coverage: Q1 2 documented entry points, not 4; Q2 Medium-Low; Q4 Low; Q6's external half effectively unanswered.

#### Moderator's rulings
- **F4, fatal or deferred:** Strengthen, deferred. The narrowed F4 no longer claims the benchmark establishes a lifetime layer for a run-based game; it states a first-party gap, two existence cases and a labelled hypothesis. PRD adoption is gated on the run-based desk follow-up.
- **F7, demote or merge:** neither. Kept as Strengthen (its lever is structural, so Unsupported would misstate it, and merging would retire the ID for the wrong reason). Cross-linked with F5 and decided jointly; counts dropped.
- **F6:** retired in place as Unsupported (as written it reduces to a single run-end link); its structural routing content moves to F3. Q6 is re-pointed to F3, which now carries Q6's baseline half, so Q6 stays Partial.
- **F2 and F3:** not merged; distinct levers (content separation vs goal object). A PRD may ship them as one slice.
- **Go:** confirmed, restated to rest on the first-party Warung inventory. All six surviving findings map to a structural lever. No-Go does not apply.

### Strengthened findings

| Finding | Verdict | Confidence Δ | Action |
|---|---|---|---|
| F1 One named home for progress | Strengthen | ↓ (external claim narrowed; baseline unchanged) | Narrowed to "achievement list has one learnable home in 3 of 4 mainstream games"; between-run surfaces only; Idle Miner as counter-pattern; G1 attribution fixed; citation kinds labelled. |
| F2 Records vs goals | Strengthen | ↓ | Recast as a first-party gap with GPGP as existence proof; three rationale overclaims fixed; R9 goal-choice dependency; distinct lever stated. |
| F3 Tiered ladder, run to meta | Strengthen | ↑ (official I7 and R8 added; routing content absorbed) | Lever stated as a cross-run goal object plus routes into it; sources labelled community; I7 and baseline meta-level cues added; F6's routing absorbed with corrected peak-end use. |
| F4 Lifetime layer | Strengthen | ↓ | Baseline gap plus labelled hypothesis; "nothing sums" overclaim fixed; Tabungan claim and "endowed progress" removed; run-based desk follow-up made a PRD prerequisite. |
| F5 Identity layer | Strengthen | ↓ | Retitled and re-scoped as a three-option identity-layer decision (none, persistent warung name, Play Games profile [R8]); decided jointly with F7. |
| F6 Unlock routes to keeping surface | Unsupported | n/a (retired) | Retired in place in Gaps (contract form); routing content moved to F3; Q6 re-pointed to F3. |
| F7 One list of record | Strengthen | ↓ | Counts dropped; three attributions fixed; player comparison marked inferred; R8 framing and a player-facing validation task added; decided jointly with F5. |

Totals: 0 Robust, 6 Strengthen, 1 Unsupported.

### Mode B flags: resolution
All 14 resolved: headlines (Action 1); coverage cells and unmet PLAN criteria (Actions 3 and 15); F1 one-container overclaim (5); F1 stale Hay Day note (17); F2 overclaim and rationale (6); F3 labelling and meta-level cues (7); F4 overclaim, Tabungan, "endowed progress", SEQ misnomer (8); F5 thesis and external check (9); F6 peak-end and leverage (7, 10); F7 attribution and validation (11); overlaps and Q3 gap (3, 7, 15). The inline callouts were removed as the actions landed; the `## Principal Researcher QA (2026-12-15)` record stays as history.

### Actions to apply
Applied 2026-12-15 on user approval (all actions). Original wording of every changed passage is preserved verbatim below; insertion-only actions changed no existing wording.

- **Action 1** Overview headlines rewritten without universal quantifiers. **2** Verdict restated on the first-party inventory. **3/4** Coverage rows Q1 to Q6 corrected; Q6 re-pointed to F3 after F6's retirement (stays Partial). **5** F1 narrowed, between-run count added, Idle Miner counter-pattern, G1 fix, citation kinds, heuristic-6 scope. **6** F2 recast as a first-party gap; Warteg figures; rationale fixes; R9 dependency; distinct lever. **7** F3 lever as goal object plus routes; I7; baseline cues; dead-end evidence from F6; corrected peak-end; three validation items carried from F6. **8** F4 narrowed to activity totals and labelled a hypothesis; Tabungan sentence and "endowed progress" removed; desk follow-up a prerequisite; perceived-progress item renamed. **9** F5 retitled as a three-option identity-layer decision; Idle Miner active card; R8 framing. **10** F6 retired in place in Gaps (contract form). **11** F7 counts dropped, attributions fixed, inference marked, R8 framing, usability task. **12 to 14** Cross-links checked; F3 heading and Method note unchanged. **15** Gaps: evidence asymmetry, unmet PLAN criteria, player segmentation, finding boundaries, F6 retraction; two bullets edited. **16** references.md: R8 to R10 added with verification status; closing note replaced. **17** platforms/hay-day/notes.md stale Hub comparison fixed. **18** platforms/good-pizza-great-pizza/flow.md step 1 attribution fixed.

#### Original wording (verbatim)

**Action 1, Overview, Headline takeaways:**

> 1. Warung Tycoon's progress is spread over six surfaces with four entry styles, and the trophy button opens records and history, not goals. Every benchmarked game with an achievement layer gives it one named home and keeps goals apart from records and collections (F1, F2).
> 2. The strongest existing Warung pattern, the in-run star ladder with "kurang Rp X lagi", has no equivalent across runs. Tiered ladders in Hay Day and Good Pizza give the player a next goal that never runs out (F3).
> 3. Warung has no lifetime layer: nothing sums what a player has done across runs. The benchmarked games each put a lifetime total in a visible place (F4).
> 4. A profile screen appears only where other players can see it. The offline-friendly games use the shop or farm itself as identity (F5).
> 5. Warung's celebrations name the place where a result is kept but never open it (F6). In-game and platform achievement lists drift apart wherever both exist (F7).

**Action 2, Overview, Verdict:**

> - **Verdict:** Go. The benchmark shows structural differences in IA, progress model and identity layer, not surface variation.

**Action 3/4, Coverage row Q1:**

> | Q1 | Where profile and achievement surfaces sit in the navigation, and steps from home | Partial | F1, F5: entry points documented for 4 of 6 external games; step counts not documented for any | Low–Medium |

**Action 3/4, Coverage row Q2:**

> | Q2 | How records, collections and achievements are grouped | Partial | F1, F2: same-container grouping documented (GPGP, Monopoly GO, Hay Day); visual layout not seen | Medium |

**Action 3/4, Coverage row Q3:**

> | Q3 | How locked / in-progress / earned states and the next goal are shown | Partial | F3: tier structure and count criteria documented; progress bars, hidden entries and visual states not documented | Low |

**Action 3/4, Coverage row Q4:**

> | Q4 | What composes a profile in a single-player / offline-first game, and its purpose without an audience | Partial | F5: composition documented for Monopoly GO and Idle Miner (both social); purpose without an audience is inference | Medium-Low |

**Action 3/4, Coverage row Q5:**

> | Q5 | How lifetime progress is split from per-session / per-run records | Partial | F4: lifetime totals documented; no run-based title in the sample, so the run-history half has no benchmark (Sample limits) | Low–Medium |

**Action 3/4, Coverage row Q6:**

> | Q6 | What happens at the unlock moment, and whether it routes to the keeping surface | Partial | F6: Hay Day manual claim and GPGP unexplained unlocks documented; no toast or transition documented for any external game | Low |

**Action 5a, F1 short description:**

> Each benchmarked game with an achievement layer gives the player's progress one container with one entry point, and that container fans out to separate single-purpose sections. Warung Tycoon has no such container: its progress sits in six places.

**Action 5c, F1 system:**

> GPGP unlocks the MyPad itself on Day 3 of Chapter 1, so the container appears only once there is something to put in it ([GPGP Wiki: Achievement app](https://good-pizza-great-pizza.fandom.com/wiki/Achievement_app), snippet).

**Action 5c, F1 system citation:**

> as a progress display on the home screen ([PocketGamer](https://www.pocketgamer.com/hay-day/hay-day-all-the-ways-to-get-free-diamonds)).

**Action 6a, F2 short description:**

> The benchmarked games keep backward-looking records and stats apart from forward-looking goals, and keep repeatable tasks apart from permanent ones. Warung's Prestasi holds only the backward-looking half.

**Action 6b, F2 system, Warteg:**

> Warteg Simulator, the most successful new Indonesian shop sim, ships no goal list at all, and reviewers ask for missions ("misi") ([Play listing](https://play.google.com/store/apps/details?id=com.wartegsim.perlium&hl=id&gl=ID), official listing; reviews community).

**Action 6c, F2 rationale:**

> A goal layer is the forward-looking half of a meta-progression loop (goal-gradient effect: effort rises as a goal nears), and Warung already proves it works inside a run (F3).

**Action 6c, F2 rationale:**

> Hay Day splitting stats out after twelve years of a single achievement list is direct evidence that the two do not sit well in one list. [ref: Kivetz, Urminsky & Zheng 2006; Locke & Latham 2002; see references.md]

**Action 7a, F3 short description:**

> Hay Day and GPGP make one achievement a ladder of tiers, so finishing one tier reveals the next. Warung already has the strongest version of this pattern inside a run, the five-star ladder with exact distances, but nothing equivalent across runs.

**Action 7e, F3 rationale:**

> The structural gap is that the meta level (across runs and locations) has only trophies, so after a run ends the next goal must be reconstructed from memory. Reusing the in-run ladder's form at the meta level costs the player no new concept: same stars, same "kurang … lagi" distance. [ref: Kivetz, Urminsky & Zheng 2006; Hamari & Eranti 2011; see references.md]

**Action 8a, F4 short description:**

> The benchmarked games each place a lifetime total where the player sees it. Warung records every run in detail but never sums them.

**Action 8c, F4 rationale:**

> In a run-based game, each run ends in a reset, often a loss (BANGKRUT). A lifetime total is the one number that only goes up, so a bad run still adds to something (endowed progress). Warung's Tabungan is a lifetime currency, but it is spent, so it can fall. Without a monotonic lifetime figure, the player's sense of accumulated mastery rests on scanning a paged run list. [ref: Sailer et al. 2017; Nunes & Drèze 2006 (challenges the term); see references.md]

**Action 8d, F4 validation:**

> - **Desk follow-up** (cheap, before design): benchmark two or three run-based roguelites for how they show lifetime against per-run results. This closes the sample gap.

**Action 8d, F4 validation:**

> - **Prototype test**: a Prestasi header with 3 lifetime figures. After a bankrupt run, ask players to rate how much progress they made overall (SEQ-style 7-point), with vs without the header.

**Action 9a, F5 heading:**

> ## F5 — Identity follows the audience: a profile where others look, the shop name where they don't

**Action 9b, F5 short description:**

> A profile screen appears only in the social games in the sample. The games that work offline express identity through the shop or farm and its name. Warung has neither a profile nor a persistent name.

**Action 9d, F5 rationale:**

> A profile is a self-presentation surface, and its job depends on an audience. Without one, a profile screen is a stats page wearing an avatar. The offline-friendly pattern makes the shop the character: the name the player chose is what the game hands back. For Warung, the structural option is a persistent owner or warung name carried across runs and surfaced in Prestasi and the run-end screen, not a new profile destination. Whether self-curation (Monopoly GO's showcase) has value without an audience is a hypothesis this study cannot test (Q8). [ref: Sailer et al. 2017; see references.md]

**Action 9e, F5 validation:**

> - **Survey / interview** (Q8): do Indonesian casual players expect a profile in an offline game, and what would they put on it?

**Action 10, F6 section (removed, retired in place):**

> ## F6 — The unlock moment should explain itself and open where the result is kept
>
> **Short description.** Warung marks each result with a banner or note that names Prestasi, but none of these moments opens it. Documented external cases show both sides: a claim step that brings the player back to the list, and unexplained unlocks that confuse players.
>
> **Key findings.**
>
> *What the user sees.* On the Night, "Bintang ke-4! Hari ke-287" drops over the cash book, and the only button is LANJUT BESOK. At the evaluation a "REKOR BARU!" ribbon appears. At run end the note reads "Tersimpan di Prestasi", and the only button is KE MENU UTAMA.
>
> ![Night star banner](platforms/warung-tycoon/screenshots/15-night-star-earned.png) ![Run end note names Prestasi](platforms/warung-tycoon/screenshots/20-runend-sold.png)
>
> In Hay Day, a completed achievement level is collected by returning to the farmhouse and tapping "Claim Reward" (SuperCheats, community, snippet; page unverified). In GPGP some achievements unlocked with no visible trigger, and players could not tell what had caused them ([Steam guide](https://steamcommunity.com/sharedfiles/filedetails/?id=3126312129), community).
>
> *What the user does.* In Warung the player sees the banner and continues; to see the record in context they must finish the run, return to the Hub and tap the trophy icon. In Hay Day the player must go back to the list to collect.
>
> *What the system does.* Which toast, popup or badge the external games show at the moment of unlock, and whether it links to the list, is not documented for any of them.
>
> **Why this feature works (rationale).** The unlock moment is the peak of the peak-end rule and the point of highest interest in the record. A route from the moment to the keeping surface turns a one-off banner into a visit to the full record and the next goal (F3). Hay Day's claim step gets that visit by making collection mandatory; the cheaper structural option is an optional link ("Lihat di Prestasi") at the end of a run, where the player is already leaving the run. GPGP's confused players show the other half: an unlock must state its cause. [ref: Nielsen 1994/2020, heuristic 1; Kahneman et al. 1993 (challenges the framing); see references.md]
>
> **How to validate this feature in the future.**
> - **Prototype A/B** of the run-end screen: KE MENU UTAMA alone vs plus "Lihat di Prestasi". Measure the tap-through rate and, at the next Hub visit, whether players can name their best location.
> - **Usability task**: "you just earned a star; where can you see it again?" Measure time-on-task and success.
> - First-party capture of 2–3 games' unlock moments (blocked in this study) before finalising the pattern.

**Action 11a, F7 short description:**

> Where a game keeps an in-game list and a Game Center or Google Play Games list, the two diverge. This is incidental evidence outside the planned sample (the Play Games layer was out of scope), recorded because it bears directly on a Warung decision.

**Action 11b, F7 sees:**

> *What the user sees.* Hay Day's Google Play Games list holds about 103–108 achievements, against an in-game list of three-tier achievements of a different count ([nerdburglars](https://nerdburglars.net/android/achievementlist/hay-day); [VGTimes](https://vgtimes.ru/games/hay-day/achievements-and-trophies/google-play/), community, snippet), with reported Game Center sync problems ([Apple Community](https://discussions.apple.com/thread/255340910), snippet). GPGP cut its Steam list to 40 in January 2025 while legacy achievements stay in-game, and its Google Play lists show 52–62 ([Steam forum, developer post](https://steamcommunity.com/app/770810/discussions/0/604144884892350953)).

**Action 11c, F7 does:**

> *What the user does.* A player who checks both lists sees different totals and different items.

**Action 11d, F7 system, Idle Miner:**

> The Idle Miner help centre documents no in-game achievement list in any of its 25 sections, while Game Center and Google Play Games carry about 36 achievements ([Kolibri help centre](https://kolibri-games.helpshift.com/hc/en/3-idle-miner-tycoon/); [App Store](https://apps.apple.com/us/app/idle-miner-tycoon-gold-games/id1116645064), official).

**Action 11e, F7 rationale:**

> Two lists with different contents violate consistency (Nielsen heuristic 4) [ref: Nielsen 1994/2020; see references.md] and make the player doubt both.

**Action 15f, Gaps, unconfirmed product fact:**

> - **Unconfirmed product fact.** The GDD and plan say Warung uses Play Games sign-in; the current Settings snapshot shows only a save transfer. This changes F5 and F7.

**Action 15f, Gaps, Q7 Q8:**

> - **Q7 (motivation and retention) and Q8 (Indonesian expectations of a profile)** are unanswered by design; they need a usability study, a survey, or analytics after a redesign ships.

### Legend
- **Robust**: survives the debate, maps to a structural UX lever, and is well grounded as written.
- **Strengthen**: valuable but flawed; kept with one concrete fix (narrow the claim, recalibrate confidence, add a caveat, or get corroboration).
- **Unsupported**: not grounded enough to stand, or reduces to a surface-level tweak. Retired in place in `## Gaps & caveats` with the contract form `**F# — name — Unsupported:**`; the ID is never renumbered or reused.
- **Confidence Δ**: ↑ stronger, ↓ narrowed or caveated. Benchmark findings carry no numeric label, so the change shows in the wording.

**Readiness:** 6 Strengthen, 1 Unsupported (F6, retired; routing in F3). Go stands on the first-party Warung inventory. F4 cannot enter a PRD until the run-based desk follow-up is done; F5 and F7 cannot be decided until the Play Games sign-in fact is confirmed.
