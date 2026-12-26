# GEDCOM Viewer — AI Agent Instructions

## What This Repo Is

Two single-file family tree viewers for GEDCOM files, in [viewers/](viewers/). Published at https://theo-armour.github.io/gedcom-viewer/, where the front page is a TooToo install browsing this repo. The family files and Wiki biographies they show live in the [genealogy repo](https://github.com/theo-armour/genealogy).

## Organization

- [viewers/family-tree-2d.html](viewers/family-tree-2d.html) — GEDCOM Viewer 2D, the main viewer (formerly `index.html`): plain HTML, CSS and JavaScript, no libraries, no build step.
- [viewers/family-tree-3d.html](viewers/family-tree-3d.html) — GEDCOM Viewer 3D: a tree in 3D or flat, with Three.js from a CDN.
- [index.html](index.html) — a TooToo install, generated from a TooToo release. Edit only its config block; move it to a new release with the TooToo repo's `update` command.
- [README.md](README.md) — what the viewers do, and the `## Changelog`.
- [sample-ged-files/](sample-ged-files/) — sample trees offered in GEDCOM Viewer 2D's File menu, kept as downloaded; their sources and credits are in its README. A new sample goes in the folder, in `FILES` in `viewers/family-tree-2d.html`, and in that README's table.
- [0-gedcom-viewer-agenda.md](0-gedcom-viewer-agenda.md), [0-gedcom-viewer-journal.md](0-gedcom-viewer-journal.md) — to-dos and dated notes (newest first).

## Conventions for Edits

- **Keep the viewer addresses.** About 130 Wiki biographies in the genealogy repo link to `https://theo-armour.github.io/gedcom-viewer/viewers/family-tree-2d.html#wiki=<folder>`. Don't rename or move `family-tree-2d.html` without rewriting those links.
- **Release cycle, one backup per viewer.** GEDCOM Viewer 2D releases are tagged on GitHub (e.g. `v1.0.0`). Don't make timestamped backups. Instead, before the first edit to a viewer in a session, copy it to `<name>.html.bak` beside it (gitignored), replacing the old one. Other files (README, agenda, journal) need no backup.
- **Revised and version.** Update `<meta name="revised">` on every edit to GEDCOM Viewer 2D. Change its `<meta name="version">` and the `v…` in the footer only for a release.
- **Paths.** The viewers sit one folder down, so files in this repo are `../favicon.ico`, `../sample-ged-files/`.
- **Journal, not README.** Record each change as a short bullet under today's date in [0-gedcom-viewer-journal.md](0-gedcom-viewer-journal.md), not in the README changelog.
