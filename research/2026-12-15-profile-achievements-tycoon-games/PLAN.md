# Research Plan: Profile & Achievements in Tycoon Games

- **Status:** Approved (2026-12-15)
- **Type:** benchmark
- **Goal it serves:** Show how tycoon games structure profile and achievement surfaces (IA placement, how records, collections and achievements relate, progress-to-next), as input to Warung Tycoon's profile and achievement redesign. UX only, no mechanics.

## Research questions

Each question gets a stable ID. IDs are never renumbered and never reused — a dropped
question becomes a `Withdrawn` row. See `.claude/references/coverage-contract.md`.

| ID | Question | Method that will answer it | Answerable by this study? |
|---|---|---|---|
| Q1 | Where do profile and achievement surfaces sit in the navigation (hub entry, tab, nested in settings, behind the avatar), and how many steps from the home screen? | Gallery screen sequences + store listings across 6 platforms; baseline from Warung snapshots | Partial — gallery stills show the destination screens; the entry point and step count are inferred from screen sequence and need a full sequence per platform |
| Q2 | How do games group **records** (personal bests), **collections** (things met or owned), and **achievements** (goals completed): one trophy room, separate destinations, or tabs of one screen? | Gallery capture of each platform's profile / achievement / collection screens; compared with Warung's Prestasi + Pelanggan split | Partial — same-screen grouping (tabs, sections) is directly observable; whether surfaces are separate destinations is inferred from hub screens (see Q1) |
| Q3 | How are locked, in-progress and earned states shown, and how does a player see the **next** goal (progress bar, criteria text, tiers, hidden entries)? | Documentary sources describing achievement lists and detail views (see Method change) | Partial — states are documented in text (help centres, wikis, patch notes), not seen; visual treatment cannot be judged |
| Q4 | What composes the player profile in a single-player or offline-first tycoon game (name, avatar, level, lifetime stats, showcase of chosen achievements), and what is it for when nobody else sees it? | Gallery capture of profile screens; note which platforms are online-social, so their profile serves an audience Warung lacks | Partial — the composition is observable; the purpose without an audience is an inference to label as such |
| Q5 | How do games split **lifetime** progress (career totals, account level) from **per-session/per-run** records, the split Warung's runs-plus-Prestasi structure depends on? | Gallery capture of stats and history screens | Partial — none of the chosen platforms is run-based, so they show lifetime vs per-level/per-day splits, not run history; the run-history analogue is out of the sample. The run-history half is carried to Gaps & caveats / a future study with run-based titles |
| Q6 | What happens at the unlock moment, and does the celebration route the player to the surface that keeps the achievement? | Gallery screen sequences (unlock toast / popup → collection screen) | Partial — stills can show the toast and the destination, not the transition or timing; system response is inferred from screen sequence (C3 would need a live build, which none of these platforms offers in a browser) |
| Q7 | Do profile and achievement surfaces change motivation or retention for Warung Tycoon's players? | — | No — deferred to a usability study or an analytics read-out on Warung Tycoon after a redesign ships |
| Q8 | Do Indonesian casual players expect or use a player profile in an offline single-player game? | — | No — deferred to a usability study / survey with Indonesian players; the two Indonesian competitors only show what is shipped, not what is used |

## Method change (user decision, 2026-12-15)

During capture the Chrome extension was not connected, and the user chose to **skip the
gallery-screenshot phase** and source the six external platforms from **documentary
internet sources** instead: official help centres and FAQs, patch notes, official sites,
store-listing text, fan wikis, and published reviews or guides. Consequences:

- **Source label:** external platforms are `documentary` (not `gallery`): `references.md` lists the text sources (URL, site, accessed, kind), no `reference/` images are downloaded, and `flow.md` reconstructs the flow from the documents, marking every step **documented by [source]**, never observed.
- **Kinds:** `official` (developer help centre, patch notes, store listing) outranks `community` (fan wiki, guide, review). A finding resting only on `community` sources is labelled as such.
- **Answerability:** Q1, Q2, Q4, Q5, Q6 keep their Partial values; Q3 drops from Yes to Partial (states are described, not seen). Visual treatment is out of reach for the external platforms.
- **Contingency stop rule** now reads: fewer than 3 of the 4 mainstream platforms with a documented profile or achievement surface → check in with the user.
- **Baseline unchanged:** Warung Tycoon is still sourced first-party from its own rendered snapshots (C1).
- No Principal Researcher re-review was run for this change; the Mode B QA in `/synth-findings` judges the documentary evidence.

## Per-platform capture plan


**Source check (done before choosing gallery):** none of the six external products runs
free in a desktop browser. All are Android/iOS apps (Good Pizza, Great Pizza also ships
on Steam, which is paid and not a browser). So every external platform is `gallery`.
Game UI Database blocked an automated fetch (HTTP 403) on 2026-12-15; it will be
browsed with Claude-in-Chrome at capture time, and the store listings and official sites
are the fallback.

### Warung Tycoon (baseline, our product)
- **Source:** first-party, from the repo's PlayMode snapshots (`warung-tycoon-game/Builds/snapshots/`, written by `tools/unity/unity.sh test PlayMode --category Snapshot`)
- **Why this source:** trigger C1 (our own product). It is a Unity Android build, not a browser product, so Claude-in-Chrome cannot open it; the snapshot test renders every screen at 1080×1920 / 1080×2400 with placeholder art and no account or PII. No `flow.gif` (none can be recorded); `flow.md` cites the snapshot files.
- **Flows/screens to capture:** `hub`, `hub-first` (empty/locked state, Q3), `hub-stars`, `hub-streak`, `hub-tester`, `riwayat` / `riwayat-stars` (Prestasi: Rekor + Semua warung), `customers` / `customers-end` (Pelanggan grid + profile), `celebrate-streak`, `celebrate-step`, `settings` (Google Play Games sign-in, the nearest thing to an account surface, Q4), `settings-tester`. Record-making moments (Q3, Q5, Q6): `runstart-stars`, `morning-stars`, `night-star`, `stareval` / `stareval-4`, `stars` / `stars-after`, `runend-win`, `runend-bankrupt`. ID and EN variants where present.
- **What we're looking for:** the current IA of records vs collections vs badges; how many entry points; what a returning player sees as "my progress". This is the baseline every finding is compared against.
- **Risks:** the snapshots reflect v0.2.13; regenerate if the build moves during the study. Copy is placeholder in places.

### Hay Day
- **Source:** gallery
- **Why this source:** mobile-only (Android/iOS); no browser build. Sites: Game UI Database, Google Play / App Store listing, Supercell's official site and patch notes.
- **Flows/screens to capture:** farm home → profile/level, achievements list (tiered), achievement detail and claim, any town/neighbourhood profile card.
- **What we're looking for (expectations to verify; record an absence as an absence):** whether achievements are tiered and carry progress bars (Q3), whether the profile is a level-centred card (Q4), whether lifetime stats are shown (Q5).
- **Risks:** gallery may hold older versions; date each screen. Social features (neighbourhood) are context only.

### Idle Miner Tycoon
- **Source:** gallery
- **Why this source:** mobile-only. Sites: Game UI Database, store listing, Kolibri official site.
- **Flows/screens to capture:** main HUD → achievements / missions, any stats or prestige screen, profile.
- **What we're looking for (expectations to verify):** whether an idle tycoon separates repeatable missions from permanent achievements (Q2), and whether prestige acts as a lifetime-vs-session split (Q5).
- **Risks:** missions and achievements may be conflated with monetised offers; record but don't treat offers as achievements.

### Monopoly GO
- **Source:** gallery
- **Why this source:** mobile-only. Sites: Game UI Database, store listing, Scopely help pages.
- **Flows/screens to capture:** profile screen, achievement list, net-worth / stats.
- **What we're looking for (expectations to verify):** whether the profile carries a player-curated showcase of chosen achievements (reported in a 2026-12-15 web search, unverified) (Q4), and whether the profile is reached from the avatar (Q1).
- **Risks:** heavily social and monetised; its profile serves friends, an audience Warung lacks. Flag that context in every finding drawn from it. **PII:** skip any screen showing a real player's name, avatar or handle (leaderboards, friends, other players' profile cards); if the only profile screen available shows one, record the pattern in prose from the source URL without downloading it.

### Good Pizza, Great Pizza
- **Source:** gallery
- **Why this source:** mobile-first (Steam version is paid; we never pay). Sites: Game UI Database, store listing, TapBlaze official site.
- **Flows/screens to capture:** day-end summary, achievements / goals list, shop stats.
- **What we're looking for:** a single-shop sim with a day loop closest to Warung's; how per-day results relate to lifetime records (Q5) and how goals are surfaced without a profile (Q4).
- **Risks:** may have no profile screen at all; that absence is itself a data point for Q4.

### Warung Simulator: Tycoon (AGS Creative)
- **Source:** gallery
- **Why this source:** Android-only. Site: Google Play listing (`com.agscreative.warungsimulator`), its screenshots only.
- **Flows/screens to capture:** whatever listing screenshots show of levels, achievements and the leaderboard the listing names.
- **What we're looking for:** what Indonesian players in this sub-genre are already shown (local expectation baseline for Q1–Q3).
- **Risks:** thin coverage (store screenshots are marketing picks); small title (10K+ downloads). Findings from it are "shipped and shown", never "shown to work". **PII:** skip any screen showing a real player's name, avatar or handle (the listed global leaderboard especially); if the only such screen shows one, record the pattern in prose from the source URL without downloading it.

### Warteg Simulator (Perlium Developer)
- **Source:** gallery
- **Why this source:** Android-only. Site: Google Play listing, its screenshots only.
- **Flows/screens to capture:** any profile, achievement, level or record screen in the listing.
- **What we're looking for:** same as AGS; second local data point.
- **Risks:** listing may show no profile/achievement screens at all; if so, record the absence and keep the platform as a one-line note rather than a full write-up.

## Success criteria (what "done" looks like)
- Every platform has `references.md` (or `screenshots/` for the baseline), `flow.md` and `notes.md`; every screen consulted is in `sources.md` with its access date and `gallery:<site>` provenance.
- At least 4 of the 6 external platforms show a profile **or** achievement screen (shipped, not concept); platforms with none are recorded as absences, not dropped.
- Q2 and Q3 are each answered with screens from ≥ 3 platforms; Q1, Q4, Q5, Q6 carry their partial-answer gaps explicitly.
- Every finding is structural (IA, grouping, progress model, entry topology), compared against the Warung baseline, and none claims first-party observation of a gallery screen.
- Q6 is answered with an unlock-to-destination sequence from ≥ 2 platforms, or recorded as absent.
- No mechanics recommendations (what to reward, how much).
- If the benchmark shows only surface variation over Warung's current IA, the study records `No-Go: Low Research Leverage` instead of forcing findings.

## Contingency
- **Fallback order per platform:** Game UI Database (via Claude-in-Chrome) → official site / help centre / patch notes → store listing.
- **Stop rule:** if after the fallback order fewer than 3 of the 4 mainstream platforms show a profile or achievement screen, stop and check in with the user before substituting a platform or adding a source type.
- **Substitution keeps the chosen families:** a replacement is another mainstream mobile tycoon or another Indonesian warung/toko sim, never a title from a declined family.

## Sample limits (user decision, 2026-12-15)
- **No run-based / roguelite title.** The run-history half of Prestasi (*Semua warung*) has no benchmark; Q5 answers only lifetime vs per-day / per-prestige splits. The gap is carried to the synthesis `Gaps & caveats`.
- **No Google Play Games layer.** The study cannot say whether achievements belong in-game or on the platform surface. Warung already uses Play Games for sign-in and cloud save (GDD v3.49), so this is a real open question for the redesign, carried to `Gaps & caveats`.

## Principal Researcher review
**Mode A, 2026-12-15 — verdict: Plan needs revision → revised.** Strengths noted: honest
`Answerable?` values, recorded source check, PII-free C1 baseline with verified snapshot
files, testable success criteria. Must-fixes, all applied:
1. Baseline extended to the record-making screens (star evaluation, night star, run end,
   run start, empty Hub, settings sign-in) so Q3/Q5/Q6 have a comparison.
2. Third-party PII rule added for Monopoly GO and the AGS leaderboard.
3. `## Contingency` added (fallback order, stop rule at < 3 mainstream platforms, family-preserving substitution).
4. `## Sample limits` added recording what the declined run-based and Play Games families cost.

Should-fixes applied: Q2 downgraded to `Partial`; expected features reworded as
expectations to verify; No-Go clause and a Q6 threshold added to success criteria.
Not applied pending the user: gameplay videos (trailers, dated gameplay cited by URL) as
an extra shipped source for Q1/Q6, which `evidence-sourcing.md` does not list.

**User approval:** approved 2026-12-15, as revised. Gameplay videos were not added; the sourcing standard stays as written.
