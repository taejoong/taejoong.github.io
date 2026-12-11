# Research Platforms page: redesign drafts

- Last updated: 2026-12-11
- Status: Adopted. The owner picked A2 (A's cards plus a small menu like C's). It was ported to `docs/` on 2026-12-11 in commit 1ffd2c5. These drafts are kept for reference only. The live page is `docs/research-platforms.html`, with its block at the end of `docs/styles.css` and its screenshots in `docs/assets/platforms/`.
- Scope: the Research Platforms page.

To compare the current page with the three drafts, open [index.html](index.html) (it works from `file://`).

## Why the current page feels off

Checked on 2026-12-11 at 1440 px and 390 px wide.

1. Five layers of preamble come before the first platform: eyebrow, two-line H1, lead paragraph, "Live Platforms", and one more intro line. Together they fill about half of the first screen.
2. It does not match the homepage. The homepage uses thin maroon section titles and small tags. This page uses a bold landing-page H1 and large buttons.
3. Rows stretch across the full 1290 px. Text sits on the left and buttons on the far right, which leaves an empty middle. The button groups have different widths, so their edges do not line up.
4. Seven filled buttons outweigh the platform names. The "+" icon on the paper buttons reads as "add".
5. The page shows no screenshots, although all four platforms are live dashboards.
6. On phones, the fixed top bar wraps to two lines and covers the top of the title. `index.html` uses the same fixed bar.
7. When the page is shorter than the window, the background gradient repeats as a band at the bottom.

History: until commit e3fca2a (2026-06-02) the page was an auto-fill card grid with icons. That commit replaced it with the current list when RPKI Warehouse was added.

## Drafts

| File | Layout | Notes |
|---|---|---|
| [a2-grid-menu.html](a2-grid-menu.html) | Draft A plus a small "On this page" menu. | **Current candidate.** At 1180 px and wider, the menu is a 164 px sticky column to the left of the cards. Below 1180 px it becomes a row of chips above the grid. At 760 px and narrower, the chip row sticks to the top of the screen. A short script at the bottom of the page highlights the entry (or the grid row) whose card is closest to a line 40% down the screen. Clicking an entry outlines the target card through `:target`. On a 1440 px screen the cards are about 530 px wide (630 px in A). |
| [a-grid.html](a-grid.html) | 2×2 cards. Each has a screenshot in a browser-window frame. | The base for A2. Four cards fill the 2×2 grid with no empty cell. Each card has one filled button. A fifth platform would leave an empty cell, which can be avoided by making the last card full width. |
| [b-rows.html](b-rows.html) | Feature rows: large screenshot on the left; description and three key facts on the right. | Shows the most information, but the page is about 2,400 px tall on desktop. |
| [c-list.html](c-list.html) | The homepage's two-column layout: sidebar with title and table of contents; list with small thumbnails and homepage `pub-tag` buttons. | Matches the homepage most closely and is the shortest. The thumbnails are too small to show much. |

- [drafts.css](drafts.css): shared styles, then one block per draft. It loads after `docs/styles.css`.
- `img/`: screenshots, `*-1200.webp` and `*-600.webp`.
- `previews/`: page captures used by `index.html`.

All three drafts make the same changes. The header becomes one title (homepage `.section-title` style) and one sentence. Each platform gets one primary link, plus paper and talk links. The DFixer link uses https (http redirects). On phones (≤760 px) the top bar is not fixed. The bottom background band is gone.

## Sources for the copy

- RoVista
  - In-the-wild tests and a per-AS ROV score: text on the rovista.netsecurelab.org home page.
  - Internet Society Pulse: the "Global Adoption of Route Validation" chart on pulse.internetsociety.org/technologies names RoVista as its data source. Checked 2026-12-11; its data runs through 2026-10.
  - FCC and NTIA (2024): `docs/data/updates.json` (2024-05-16 and 2024-07-18 entries) and the bio in `docs/data/profile.json`.
- ASINT
  - Search by ASN, list of ASNs, or company; copy or CSV export: asint.netsecurelab.org.
  - Presented at NANOG 95: `publications.json`.
- DFixer: the chain-of-trust trace, the "under a minute" check time, and the shareable result links all come from dnssec-debugger.netsecurelab.org.
- RPKI Warehouse: five RIRs, 2012 to today, rpki-client every 20 minutes, ASPA, and the CA hierarchy all come from the rpki.netsecurelab.org dashboard.
- Paper and talk links come from `docs/data/publications.json`.

## Screenshots

Captured 2026-12-11 with headless Chrome at 1200×750 from these pages:

- RoVista: `/analytics`
- ASINT: `/org/AS3356`
- DFixer: the home page
- RPKI Warehouse: `/analysis/countries`

The ASINT home page shows the visitor's own network (ASN), so it was not used. Capture the screenshots again when the platforms change.

## To adopt a draft

1. Copy `img/*.webp` to `docs/assets/platforms/`.
2. Put the chosen draft's `<main>` markup into `docs/research-platforms.html`. For A2, also bring the SVG icon sprite at the top of `<body>` and the menu script at the bottom. Then:
   - Keep the analytics scripts at the bottom of that file.
   - Point the stylesheet back to `styles.css`.
   - Change `img/` to `assets/platforms/`.
   - Point the nav back to `research-platforms.html` and `index.html#…`.
3. In `docs/styles.css`, replace the "Platforms Page specific styles" block with the shared part of `drafts.css` and the chosen draft's block. A2 uses the Draft A block, the Draft A2 block, and the A2 media rules at 1180 px and 760 px.
4. Check the page at 1440, 1280, 1024 and 390 px.

The A2 menu was tested on 2026-12-11 in headless Chrome:
- At 1440 px it highlights cards row by row.
- At phone width it highlights RoVista, ASINT, DFixer, and RPKI Warehouse in turn as the page scrolls.
- The menu stays at 100 px from the top on desktop and at 0 px on phones.

## Resolved on 2026-12-11

- A2 was ported to `docs/` (commit 1ffd2c5).
- The top bar on phones no longer covers the page, on every page (commit 1cab2be). At 760 px and below it uses `position: relative`. `static` would drop its orange `::after` underline to the bottom of the first screen.
- The RoVista talk ID in `publications.json` was fixed to `6i9pYDv0tNQ`, and the dead IRRedicator "Data" link was removed (commit 5516e45).

## Open questions for the owner

- RoVista lists "Lead: Weitong Li", who is now listed under alumni (postdoc ended 10/2026). Keep it as is?
- RPKI Warehouse has no lead or paper on the page. Add them?

## Other findings (2026-12-11)

- `https://irredicator.netsecurelab.org` returns HTTP 410 (Gone), so IRRedicator was not added as a platform. Its "Data" link was removed from `publications.json`.
