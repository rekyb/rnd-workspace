# Handoff: SEA block-puzzle game concept (for the game designer agent)

**Date:** 2026-12-19. **Status:** research done, no game built yet. **Owner decides:** the main mode (see Open decision).

**Sources (read these for detail and citations):**
- `research/2026-12-15-sea-casual-block-puzzle-games/SYNTHESIS.md`: market and design (findings F1 to F8)
- `research/2026-12-18-sea-block-puzzle-game-growth/SYNTHESIS.md`: growth and acquisition (findings F1 and F2)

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

## Hard constraints (confirm with local counsel before launch)

- **Vietnam:** needs a local publisher or licence. Players under 18 are capped at 60 min/day, including offline games. No ads for an unlicensed game.
- **Indonesia:** platform registration and IGRS age rating are required before marketing. Any change to monetization or ads triggers re-rating.
- **Thailand:** needs a Thai UI. **Malaysia:** needs Malay and English.
- **No paid random items** (loot boxes).
- **If children are a likely audience:** contextual ads only, a neutral age screen, and no profiling.
- **Consent screen and notifications:** tracking consent is its own active choice, never bundled with the terms. Ask for notifications only after the player has a reason to return.

## Concept recommendation (design inference, not proven)

- **Core:** the familiar 3-piece tray on a grid, turn-based, no timer. SEA players already know these rules.
- **Main mode:** short, beatable goal levels with a visible progress map that carries across sessions. Keep endless as a separate, switchable mode, so the two can be A/B tested.
- **Differentiator:** a locally flavoured SEA theme (street food, markets, festivals), not new mechanics. That this differentiates is analyst opinion only.
- **Difficulty:** a tunable piece generator, with the opening trays scripted so a line clear is reachable within the first few moves.
- **Monetization:** ads as the base. No interstitials in the first session, and none at game over. A rewarded continue as good as the paid one. One-off purchases only: continue, booster, remove ads.
- **Tech budget:** base install well under 200 MB, so pre-registration auto-installs over mobile data. Must run smoothly on a sub-US$200 Android phone. Save board state on every move.
- **Acquisition:** every ad, playable and store screenshot is cut from the real first level.

## Open decision (owner's call, make it first)

**Is the main mode levels or endless?** This decides which half of the evidence applies. The recommendation above is levels-first. Endless is the bigger download market, but it has no retention evidence and is held by one ad-only giant.

## Validation plan (cheapest first)

1. **Playtest** with 8 to 12 players in the Philippines and Indonesia: do they grasp the board instantly, how long until the first line clear, do they enjoy the levels?
2. **Small paid creative test** (playable plus video made from the real first level) in the Philippines or Indonesia, where Android puzzle installs cost about $0.26 to $0.29. Read installs per ad view (IPM), then retention on a prototype.
3. **Soft launch A/B, levels-first vs endless-first:** D7 is the decision metric, with D1 as a floor. Set the thresholds before launch.
4. **Then:** pitch publishers with a gameplay video, or open pre-registration and launch. Vietnam later, through a partner.
