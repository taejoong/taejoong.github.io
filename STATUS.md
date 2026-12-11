# Status

- Last updated: 2026-12-11
- Status: Done. No work in progress.
- Scope: this repository (taejoong.github.io)

## Recent changes

- 2026-12-11: The iplog pixel and `track.js` now send a browser ID (`v=`, kept in this site's localStorage as `nsl_vid`), so the iplog dashboard can recognize one browser across IP changes. The dashboard side (an "Active now" count and a Browsers table) is in `~/research/cf-workers/iplog`. Commit 9e8aac2. Pushes from pharah use the deploy key `~/.ssh/id_ed25519_github_taejoong`.
- 2026-12-11: Research Platforms page redesign (draft A2) is live. The page has 2×2 cards with screenshots of each platform and a small "On this page" menu. Commit 1ffd2c5. The drafts and the reasoning behind them are in [drafts/research-platforms/](drafts/research-platforms/README.md).
- 2026-12-11: On phones (760 px and below), the top bar now scrolls away instead of covering the top of every page. Commit 1cab2be.
- 2026-12-11: In `publications.json`, fixed the RoVista NANOG 90 talk link and removed IRRedicator's dead "Data" link (the site returns 410). Commit 5516e45.

## Open (owner's call, not blocking)

- RoVista shows "Lead: Weitong Li", who is now listed under alumni. Keep it?
- RPKI Warehouse shows no lead or paper. Add them when there are some.
- The screenshots in `docs/assets/platforms/` date from 2026-12-11. Capture them again if a platform's look changes. How they were captured is in the drafts README.
