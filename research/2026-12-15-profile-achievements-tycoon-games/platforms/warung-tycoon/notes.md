# Notes: Warung Tycoon (baseline, our product)

Source: first-party (C1), current-build snapshots rendered 2026-12-15 (all 63 snapshot tests passed). Earlier snapshots in the repo (2026-12-12) predated the UI revamp and were discarded. Reference docs: GDD v3.81 §3.1, §3.6, §11; revamp spec §5.6.

## What the player has today (the inventory)
| Kind | Surface | Entry | Evidence |
|---|---|---|---|
| Record, per location (best stars + fewest days) | Prestasi → Rekor; also Pilih warung cards | Trophy icon; PILIH WARUNG | 07, 03 |
| Run history (every finished run) | Prestasi → Semua warung → detail | Trophy icon | 09, 10 |
| Collection (customer types met) | Pelanggan, with a completion bar | Faces icon | 11, 12 |
| Streak + streak record ("Rekor: 9") | Streak popup | Flame in the in-run stats bar | 06 |
| Badge (Beta Tester) | Chip on the Hub; list in Settings | Always visible; Settings | 02, 14 |
| Goal ladder (next star) | Morning star-target popup; evaluation "Bintang berikutnya" | Stats bar; day 120 | 05, 18 |
| Identity | None (spot name per run only) | none | 13 |

## Observations
- **Progress is fragmented by where it was built, not by what the player wants to know** (Q1, Q2). Six surfaces hold "my progress", with four entry styles (icon button, card list, in-run stats bar, Settings). The streak record sits in a popup inside a run, the badge's list sits in Settings, and the per-location record appears twice (Pilih warung and Prestasi).
- **Prestasi is a records-and-history screen, not an achievements screen** (Q2). Both tabs look backward (best result, past runs). There is no list of goals, nothing locked-but-visible except locations, and no completion measure. Pelanggan, by contrast, has the only completion meter in the game ("3 dari 5") [11].
- **The next goal is strong inside a run and absent across runs** (Q3, Q5). The star-target popup and "Bintang berikutnya" give exact distances [05, 18]. At the meta level nothing says what to chase next across locations, other than a locked location's unlock condition [07].
- **Lifetime vs per-run is split by tab, but the lifetime layer has no totals** (Q5). Rekor is per location; Semua warung is per run; no screen sums lifetime results (total days, total customers served, total Tabungan earned). Per-run detail is rich (run-end post-it, detail card) [10, 20].
- **Unlock moments name the destination but never route to it** (Q6). The star toast [15], REKOR BARU! [18] and the "Tersimpan di Prestasi" post-it [20] all mark the event, and every CTA continues the run or returns to the main menu.
- **No identity layer** (Q4). No player name, avatar or shop name persists across runs; the spot name ("Gang Mawar") is per run. The PROGRES group in Settings is a save transfer, not an identity [13]. The Beta Tester chip is the only "about you" element on the Hub.
- **Hub entries are icon-only** (Q1): Pelanggan, Prestasi and Supplier are distinguished by pictures alone [02]. The trophy reads as achievements, but the screen behind it holds records and history.

## For the synthesis (baseline to compare every platform against)
- Q2: records + history in one place, collection apart, streak and badge elsewhere.
- Q3: in-run ladder yes; meta-level next goal no.
- Q6: no route from unlock to the keeping surface.
- Caveat: placeholder data and art; v0.2.13 code. The GDD mentions Play Games sign-in, but the snapshot's PROGRES group shows only save transfer; confirm with the owner.
