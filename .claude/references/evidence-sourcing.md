# Evidence sourcing standard

How benchmark evidence is sourced, cited, and kept publishable. This file is the
single source of truth; other instruction files reference it rather than restating it.

## Two sources

Every platform in a benchmark study declares one **Source** in `PLAN.md`:

| Source | What it is | Folder shape |
|---|---|---|
| `chrome` | First-party capture with Claude-in-Chrome: we open the live product and record what it does | `screenshots/` + `flow.gif` (committed) |
| `gallery` | Screens found on public reference sites, downloaded for reading and cited by URL | `references.md` (committed) + `reference/` (gitignored) |

**Pick per platform, and write the reason into `PLAN.md`.** Chrome is preferred whenever the
product can be opened for free in a browser, because it is the only source that shows what a
product actually does. Gallery is the route when it can't (mobile-only apps and games, paywalled
or region-locked products) and for visual exploration.

### Chrome-required triggers

Use Chrome, and record which trigger applies, when:

| ID | Trigger | Why a gallery cannot serve it |
|---|---|---|
| C1 | The product is ours (`solve.education`, anything under `design/`) | Unreleased or internal product is on no gallery |
| C3 | The question needs live behaviour: validation response, error states, timing, "what the system does" | Stills cannot demonstrate system response |
| C4 | Currency is itself the question | A gallery shot is a snapshot; the live product may have moved |

(C2 and C5 were coverage limits of the retired Mobbin connector and are no longer used.)

Usability studies (`--type usability`) are always first-party and unaffected by this standard.

## Gallery sites

| Site | Kind | Good for |
|---|---|---|
| Game UI Database (`gameuidatabase.com`) | shipped | Game screens by screen type (profile, achievements, inventory, shop) |
| Interface In Game (`interfaceingame.com`) | shipped | Game UI screens and HUDs |
| Google Play / App Store listings | shipped | The screens a product chose to show; current version |
| Press kits, official sites, patch notes | shipped | Feature screens with a date |
| Dribbble (`dribbble.com`), Behance (`behance.net`) | concept (unless the shot says it shipped) | Visual direction, layout ideas, component styling |
| Pinterest | find the original | Discovery only: follow the pin to its source and cite that |

Rules for the sites themselves:

- **Never pay, sign up for a paid tier, or start a trial** on a gallery site. Use what is
  free to view.
- **Download only what you cite.** No bulk scraping; respect each site's terms and robots
  rules. A few dozen chosen screens per study, not hundreds.
- **Cite the original.** A repost (Pinterest, a blog) is followed back to where the image
  first appeared; the citation is that page.

## Shipped vs concept

Every gallery row carries a **Kind**:

- `shipped`: the screen is from a released product (a game database entry, a store listing,
  a press kit, or a Dribbble shot that names the shipped product and links it).
- `concept`: a mockup or exploration that may never have shipped (most Dribbble and Behance
  shots).

**A concept shot is never evidence that a pattern works.** It may inspire a design direction
and may be cited as such ("a concept direction, not a shipped pattern"), but a finding about
what products do, or what users experience, cites `shipped` rows only.

## Folder shapes

**Gallery-sourced:**

```
platforms/<platform>/
├── references.md     committed: the screen ↔ URL mapping table
├── flow.md           committed: written flow
├── notes.md          committed: analysis
└── reference/        GITIGNORED: downloaded gallery images
```

**Chrome-sourced:**

```
platforms/<platform>/
├── screenshots/      committed: first-party PNGs
├── flow.gif          committed: first-party recording
├── flow.md           committed
└── notes.md          committed
```

The presence of `references.md` (vs `screenshots/`) is how a reader tells which shape
they are looking at.

## `references.md` format

Column order is fixed: `md_visualize.ps1` parses by position (URL is column 3, local
file is column 5).

```markdown
# References — <platform> (gallery-sourced)

| # | Screen | Source URL | Site | Local file | Accessed | Kind |
|---|---|---|---|---|---|---|
| 01 | Profile — badge shelf | https://www.gameuidatabase.com/gameData.php?id=123 | Game UI Database | reference/01-profile.png | 2026-12-15 | shipped |
| 02 | Achievement grid concept | https://dribbble.com/shots/123456-achievements | Dribbble | reference/02-achievements.png | 2026-12-15 | concept |
```

- **Source URL**: the page the image was found on (the original, not a repost). This is
  the citation used in committed prose.
- **Site**: the gallery or source name.
- **Local file**: path relative to the platform folder. A file in `reference/` with no
  matching row is an error: the row is what makes it citable.
- **Kind**: `shipped` or `concept` (see above).

Downloads are disposable: deleting `reference/` and re-downloading from `references.md`
must reproduce the same state.

## Evidence rules

- **`flow.gif` is Chrome-only.** A GIF stitched from gallery images is a derivative of
  someone else's work and could not be committed. Gallery platforms carry the flow in
  `flow.md` + `references.md`.
- **Gallery-sourced `flow.md` must mark system-response claims as inferred.** A screen
  sequence does not prove what the system did. Write "inferred from screen sequence", never
  assert observation.
- **No finding may claim first-party observation of a gallery screen.**
- Every gallery screen consulted is logged in the study's `sources.md` with provenance
  `gallery:<site>` and an access date.

## IP boundary: four gates

The repo is **public**, and gallery images are copyright of their respective owners
(the studio of a shipped product, or the designer of a concept shot). Republishing them
infringes that copyright.

1. **`.gitignore`**: `research/*/platforms/*/reference/`, `*.visual.md`, `research/*/docx/`
2. **The docx rule**: Word exports go in the gitignored `research/*/docx/` folder, because
   an export embeds images into a binary no markdown check can inspect
3. **`/publish-research` gate**: refuses to push when staged files include anything under
   `reference/`, any `*.visual.md`, or any `.docx` outside the ignored folder
4. **Provenance label**: `research/PATTERNS.md` entries sourced this way use
   **Kind:** `reference-library observed (<site>; not first-party captured)`

## Reading a synthesis with images

`SYNTHESIS.md` carries gallery links only and is always safe to commit. To read it with
the images inline:

```
powershell -File .claude/scripts/md_visualize.ps1 -Source research/<study>/SYNTHESIS.md
```

This writes `SYNTHESIS.visual.md` (gitignored). It never modifies the source. Regenerate
freely; the copy is disposable.

## History

Until 2026-12-15 the default source was the Mobbin MCP connector (`mobbin-sourcing.md`,
removed). Older studies under `research/` still cite `mobbin.com` URLs and use the label
`reference-library observed (Mobbin; not first-party captured)`; they are left as written.
