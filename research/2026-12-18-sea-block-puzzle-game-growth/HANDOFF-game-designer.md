# Handoff: SEA block-puzzle game concept (for the game designer agent)

**Date:** 2026-12-19 (updated the same day with the player-profile study). **Status:** research done, no game built yet. **Owner decides:** the main mode (see Open decision).

**Research files (all paths from the repo root; read the SYNTHESIS first, the rest for detail and citations):**

Each study folder has the same files: `README.md` (goal, status, coverage, verdict), `PLAN.md` (research questions Q1 to Qn), `SYNTHESIS.md` (findings F#, the main read), `evidence.md` (verified claims with confidence labels, plus the quarantined weak claims), `sources.md` (S# source list with URLs), `references.md` (outside references used at peer review). Cite claims as `[S#]` from the study's own `sources.md`.

1. **Indonesia casual mobile gamer behaviour** (2026-12-15, closed): who plays casual games in Indonesia, why and when they play, spending, payments, devices, regulation.
   - `research/2026-12-15-indonesia-casual-mobile-gamer-behavior/SYNTHESIS.md` · `SYNTHESIS.pdf`
   - `research/2026-12-15-indonesia-casual-mobile-gamer-behavior/evidence.md` · `sources.md` · `references.md` · `PLAN.md` · `README.md`
2. **SEA casual block-puzzle games** (2026-12-15, closed): market, core loop, meta, difficulty, onboarding, monetization, per-market launch modules, device floor (findings F1 to F8; F6 retired into F5 and F7).
   - `research/2026-12-15-sea-casual-block-puzzle-games/SYNTHESIS.md` · `SYNTHESIS.pdf`
   - `research/2026-12-15-sea-casual-block-puzzle-games/evidence.md` · `sources.md` · `references.md` · `PLAN.md` · `README.md`
3. **SEA block-puzzle game growth** (2026-12-18, closed): market trajectory and player acquisition (findings F1 and F2; F3 folded into F2). This handoff lives here.
   - `research/2026-12-18-sea-block-puzzle-game-growth/SYNTHESIS.md` · `SEA-block-puzzle-growth-REPORT.pdf` · `EVIDENCE.pdf`
   - `research/2026-12-18-sea-block-puzzle-game-growth/evidence.md` · `sources.md` · `references.md` · `PLAN.md` · `README.md`
4. **SEA puzzle mobile game player profile** (2026-12-19, peer-reviewed, not yet closed): who the player is, children and teens, motives, sessions, spend, platforms; the audience and age-rating decision (finding F1).
   - `research/2026-12-19-sea-puzzle-mobile-game-player-profile/SYNTHESIS.md` · `SEA-puzzle-player-profile-REPORT.pdf`
   - `research/2026-12-19-sea-puzzle-mobile-game-player-profile/evidence.md` · `sources.md` · `references.md` · `PLAN.md` · `README.md`
5. **Cross-study pattern library:** `research/PATTERNS.md`, section "Casual game loop, monetization & platform (Indonesia / SEA)": reusable design principles harvested from studies 1 to 3 (study 4 is added when it closes).

Not relevant to this game: `research/2026-12-15-profile-achievements-tycoon-games` (a different, tycoon game) and the 2026-07 education-app studies.

**Markets:** Indonesia, Philippines, Vietnam, Thailand, Malaysia. Google Play first, iOS second.

## What the research says (evidence)

1. **The genre is growing, but each format has one dominant game.** The endless-grid leader dominates downloads and earns from ads only. The level/jam leader takes about 75% of block in-app revenue. A direct clone of either is a capital fight.
2. **SEA revenue is mostly ads.** Ads in SEA pay less than a third of what they pay in Tier-1 markets. About half of adults in the Philippines and Indonesia have no account, so rewarded ads are their only way to "pay".
3. **Design rules with the best support:**
   - put players on the board immediately and teach by playing;
   - the first game must not end in a quick loss;
   - ease difficulty quietly for struggling players;
   - make money at game over, with a rewarded continue next to a paid continue;
   - keep the install small for cheap phones.

   Most of this evidence comes from level-based or match-type games, not endless grids.
4. **Growth needs money or a publisher.** No documented block-puzzle hit grew on free channels alone. Ads must show real gameplay: misleading creatives are banned under Google policy.
5. **Biggest unknown:** no public evidence links any endless-grid mechanic to retention. Only playtests and a soft launch will answer that.

## Who the player is (evidence, mostly directions, not a measured persona)

No free source profiles puzzle players by age, gender or income in PH, VN, TH or MY, and no measured dataset profiles block-puzzle players anywhere. What is supported:

- **Adults, older on average and less male-skewed than midcore players**, with higher income than four midcore genres (Asia-wide ranks, no figures). In Indonesia, women far more often than men say they prefer puzzle games.
- **Block puzzle may skew younger and more gender-neutral than the "women 35+" stereotype** (one vendor persona: ages 16 to 35, all genders). A hypothesis, not a fact; do not design or target around either archetype.
- **They play to relax and to fill time; challenge ranks last** (a direction across different surveys, Low). Keep challenge as its own tunable variable; calm presentation is not the same as low challenge.
- **Short sessions, several times a day** (about 5.6 minutes, 4 to 5 a day, global puzzle data), in downtime, before bed and in work or study breaks.
- **Spending depth differs by market:** about 29% of mobile users spend over US$100 a year in-game in TH and VN, 11% in ID, 8% in PH (all genres, 2022).
- **Teens play a lot:** 43% (ID) to 81% (TH) of 12 to 17-year-olds play online games every week, including at least 46% of 12 to 13-year-olds. No source says which genres children play, so whether children play block puzzles is **not determinable from literature**.

## Hard constraints (confirm with local counsel before launch)

- **Vietnam:** needs a local publisher or licence. Players under 18 are capped at 60 min/day, including offline games. No ads for an unlicensed game.
- **Indonesia:** platform registration and IGRS age rating are required before marketing. Any change to monetization or ads triggers re-rating.
- **Thailand:** needs a Thai UI. **Malaysia:** needs Malay and English.
- **No paid random items** (loot boxes).
- **Mixed audience by default (new, player-profile F1).** Treat the game as possibly played by children in all five markets; this is no longer conditional. Indonesia's PP Tunas counts child-appealing art or ads as a sign the game is "likely used by children", so art and ad choices feed this test.
  - Until a player answers the age screen: no advertising ID, contextual ads only, no per-player difficulty modelling, aggregate-only analytics.
  - After it, restrictions switch per market: under 18 in VN (60 min/day cap) and ID (PP Tunas bands), under 20 in TH (data consent); MY and the ID under-13 account rule are open for counsel. Google Play Families sets no fixed age; it follows local law.
- **Consent screen and notifications:** tracking consent is its own active choice, never bundled with the terms. Ask for notifications only after the player has a reason to return.

## Concept recommendation (design inference, not proven)

- **Core:** the familiar 3-piece tray on a grid, turn-based, no timer. SEA players already know these rules.
- **Main mode:** short, beatable goal levels with a visible progress map that carries across sessions. Keep endless as a separate, switchable mode, so the two can be A/B tested.
- **Differentiator:** a locally flavoured SEA theme (street food, markets, festivals), not new mechanics. That this differentiates is analyst opinion only, and no source measures theme preference. Keep the art from reading as made for children (cartoon-style, child-aimed characters), or it pushes the game toward child-directed rules.
- **Difficulty:** a tunable piece generator, with the opening trays scripted so a line clear is reachable within the first few moves.
- **First-run flow:** board first, no gate. At the end of the scripted opening run (which cannot end in a game over), one neutral age screen (birth year or age, nothing pre-filled) merged with the tracking-consent choice. Its answer sets per-market restriction flags. In VN, reuse the date of birth from the required registration.
- **Monetization:** ads as the base. No interstitials in the first session, and none at game over. A rewarded continue as good as the paid one, and its own ads must have no fake close button or forced redirect (disruptive reward-screen ads triple stated quitting). One-off purchases only: continue, booster, remove ads. Whether minors see the paid continue is a counsel question.
- **Tech budget:** base install well under 200 MB, so pre-registration auto-installs over mobile data. Must run smoothly on a sub-US$200 Android phone. Save board state on every move.
- **Acquisition:** every ad, playable and store screenshot is cut from the real first level. Run the first creative test broad on age and gender and read who responds; never aim creatives at children.

## Open decision (owner's call, make it first)

**Is the main mode levels or endless?** This decides which half of the evidence applies. The recommendation above is levels-first. Endless is the bigger download market, but it has no retention evidence and is held by one ad-only giant.

## Validation plan (cheapest first)

0. **Counsel review per market** of the PP Tunas self-assessment and the Google Play Families audience declaration, before the age-screen branches are built.
1. **Playtest** with 8 to 12 players in the Philippines and Indonesia: do they grasp the board instantly, how long until the first line clear, do they enjoy the levels? Also: do they complete the age-and-consent screen, and can they say what they agreed to?
2. **Small paid creative test** (playable plus video made from the real first level) in the Philippines or Indonesia, where Android puzzle installs cost about $0.26 to $0.29. Read installs per ad view (IPM), then retention on a prototype.
3. **Soft launch A/B, levels-first vs endless-first:** D7 is the decision metric, with D1 as a floor. Set the thresholds before launch. Also read the share of players who declare an under-threshold age per market (a lower bound, since children overstate age) and ad revenue per restriction path. PH and ID are the two lowest-spend markets, so a paid-continue test there will read low and may not transfer to TH or VN.
4. **Then:** pitch publishers with a gameplay video, or open pre-registration and launch. Vietnam later, through a partner.
