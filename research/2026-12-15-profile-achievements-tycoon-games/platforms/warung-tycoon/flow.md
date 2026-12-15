# Flow: Warung Tycoon (baseline, our product)

**Summary:** Hub → icon buttons (Pelanggan / Prestasi / Supplier) for the permanent record; in-run, star targets on the Morning, star toasts on the Night, and a run-end receipt that says "Tersimpan di Prestasi". First-party evidence: PlayMode snapshots rendered from the current build (v0.2.13 code, 2026-12-15, `revamp/` set + `night-star`, `stars`, `stars-after`), 1080×1920 downscaled to 720×1280. Placeholder data, no PII.

1. **Land on the Hub.** Tabungan top left, ID/EN and settings top right, a **Beta Tester** chip under the title, LANJUT (the active run), PILIH WARUNG, then **three icon-only buttons**: Pelanggan (faces), Prestasi (trophy), Supplier (crate) [01, 02]. No streak, stars or records on the Hub itself; the earlier Hub location cards with best stars are gone.
2. **Pilih warung shows per-location records.** Each location card carries its stars and the record line ("Gang Mawar · hari 72"), plus MASIH BUKA / BARU tags and difficulty [03]. The per-location record therefore appears in two places: here and in Prestasi.
3. **Run start states the star targets** for the location [04].
4. **Morning: progress to the next star, inside the run.** The stats bar holds the streak flame (5), reputation (1.250) and "penilaian 117 hari lagi"; tapping it opens **Target bintang di hari ke-120**: five rows, each with its condition and a distance ("kurang Rp 4,5 jt lagi"), the current business value and the evaluation date [05].
5. **Streak popup** (tap the flame): day ladder with the bonus per day, tomorrow's bonus, the libur token, and a footer with **"Rekor: 9"** and total bonus [06]. A personal best lives here, not in Prestasi.
6. **Night: a star is earned.** A banner drops over the cash book: "Bintang ke-4! Hari ke-287" [15]. It is not tappable to a destination (the only CTA is LANJUT BESOK).
7. **First star / new location.** Celebration banners for the save's first star and the locations it opens [16, 17].
8. **Day-120 evaluation.** "Bintang pertama! 2 bintang di Toko Rumahan." banner, business value, a **REKOR BARU!** ribbon, and **BINTANG BERIKUTNYA** "Bintang 3: kurang Rp 4 jt" with the rising-rent warning; LANJUT MAIN or Jual warung [18, 19].
9. **Run end.** WARUNG DIJUAL / BANGKRUT with stars, the sale receipt, and a post-it **"Tersimpan di Prestasi. 131 hari · 123.456 pembeli"** with Paling laku / Paling untung; the only button is KE MENU UTAMA [20, 21]. The screen names where the run is kept but does not route there.
10. **Prestasi (trophy icon).** Title PRESTASI, tabs **Rekor** and **Semua warung** [07–09]:
    - Rekor: one trophy card per location (postcard, five stars, "1 bintang di hari 120", spot, "Tercapai 10 Des 2026", value and Tabungan chips); an open location without a record says "Belum ada rekor · Bintang pertamamu di Pinggir Jalan jadi rekor di sini." [07]
    - Semua warung: slim run cards newest first (stars, "Bangkrut di hari 132" / "2 bintang di hari 131", spot · location, chips, BANGKRUT / DIJUAL ribbon, ★ REKOR pill on the record run), 10 per page [09]; tap for the run detail card [10].
11. **Pelanggan (faces icon).** "3 dari 5 udah tercatat" with a progress bar, a 2-column grid of customer cards, unmet ones as silhouettes "??? · Bakal muncul setelah dia belanja di warungmu" [11]; tap for a profile card (name, figure, KAPAN DATANG…) [12].
12. **Settings.** PERMAINAN (language, sound, hints, ask-before-open, daily reminder) and **PROGRES** ("Pindahkan progres · Dari HP lama ke HP baru") [13]; the Beta Tester list sits under Settings [14]. There is no name, avatar or account identity anywhere.

**Friction:** progress is split across six surfaces (Pilih warung cards, Prestasi ×2 tabs, Pelanggan, the streak popup, the Beta Tester chip/list), each reached differently, and the Hub entries are icon-only. **Dead-end:** every unlock moment (star toast, REKOR BARU!, run-end post-it) names its result but none opens Prestasi. **Delight:** the in-run star ladder with "kurang Rp X lagi" is a clear next goal.

Screenshot index: `screenshots/NN-*.png` (01 hub first run … 21 run end bankrupt).
