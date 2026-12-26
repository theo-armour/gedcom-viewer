# GEDCOM Viewer

Two family tree viewers for [GEDCOM files](#whats-a-gedcom-file), the standard export format of Ancestry, MyHeritage, Geni, WikiTree and most genealogy programs.

* **[GEDCOM Viewer 2D](https://theo-armour.github.io/gedcom-viewer/viewers/family-tree-2d.html)** ~ browse a GEDCOM file as a fan, family or tree chart, with links to the Wiki biographies
* **[GEDCOM Viewer 3D](https://theo-armour.github.io/gedcom-viewer/viewers/family-tree-3d.html)** ~ see a family as a growing tree, in 3D or flat, and save a tree as one file to share

**Live:** [theo-armour.github.io/gedcom-viewer](https://theo-armour.github.io/gedcom-viewer/) opens this repo in [TooToo](https://github.com/pushme-pullyou/tootoo); the viewers are in [viewers/](viewers/).

## GEDCOM Viewer 2D

* Draws a tree around one person: horizontal, vertical or a fan chart of ancestors, with the person's spouses if wanted, and the siblings of the person and every ancestor
* Family view: a person with each spouse, both sets of parents above and each marriage's children below, and their siblings if wanted
* Colors each of the four grandparent branches, or male and female
* Click a person to see their facts, family, notes, pictures and sources, and their line back to the root. Double-click to make them the root
* Arrow keys move the selection to the nearest box in that direction, in any layout; Enter makes that person the root
* The browser's Back and Forward buttons step through the people you've made root, across files too
* Reads a person's Wiki biography in a panel over the tree, and the READMEs from the ❓ Help… menu
* Search everyone in the file
* Drag to pan; scroll, pinch or use the + and − buttons to zoom
* On a phone or tablet: the tree comes first, the people list opens when you tap the search box, and the toolbar swipes sideways
* Full screen: the ⛶ button at the tree's top right, or the F key, shows the tree alone; Esc leaves
* Shows Wiki portraits in the tree boxes and the fan
* Links that open the tree on a person, e.g. `#wiki=Ida-Watkins-Shirk-1864-1951` or `#root=@I08@`, with `&layout=`, `&siblings=1`, `&spouses=0` and `&file=` if wanted (no `&file=` means the master tree); "🔗 Copy link" in the details panel makes one
* Shows everyone in a file, living or not
* Saves the drawing as SVG or PNG (portraits included), or prints it to PDF

## Your own file

Use **📂 Open…** or drag a `.ged` file onto the tree. The file is read in your browser and never leaves your computer.

Or use **🔗 URL…** and paste the web address of a `.ged` file. It's added to the File menu and remembered next time. A GitHub file page link works too. Some sites don't let other pages read their files; for those, download the file and use 📂 Open….

## My family files

The File menu opens the master tree in my [genealogy repo](https://github.com/theo-armour/genealogy), `GEDCOM-files/armour-genealogy.ged`. It's the only family file offered, because the online-service exports hold details of living people. People with a biography in my [family Wiki](https://theo-armour.github.io/genealogy/) are marked 📖. In the details panel, **Read biography** opens their page over the tree, read straight from the Wiki's GitHub Pages site; links to other biographies open in the same reader, with ← Back. **Open in Wiki ↗** opens the page in the Wiki itself.

The **❓ Help…** menu opens this README, the [sample files](sample-ged-files/README.md) README and the genealogy repo's [GEDCOM files](https://theo-armour.github.io/genealogy/#GEDCOM-files/README.md) README in the same reader.

The menu also has sample trees from [sample-ged-files/](sample-ged-files/): the Brontës, the Gramps example tree, the Kennedys, the US presidents, the royals of Europe (Royal92) and Shakespeare. Their sources and credits are in that folder's README. The menu is the `FILES` list in `viewers/family-tree-2d.html`. To add a biography, add a line to `WIKI`.

## GEDCOM Viewer 3D

* Draws a family as a tree: a trunk, a branch for every child, and leaves and blossom, in 3D you can turn, or flat
* Starts with my own ancestors, drawn by hand; edit anyone, add photos and relatives, Undo
* **Options → Open GEDCOM file**: *ancestors* draws the first person's ancestors; *family* draws everyone descended from their earliest father-line ancestor, with every spouse and each child branching from the right one
* Cards show a person's education, work, homes and notes from the file
* **Family from here** and **Ancestors from here** on a card redraw the tree from that person
* A tree can be saved as one HTML file, with its GEDCOM inside, to send to someone; it opens by double-click

## What's a GEDCOM file?

GEDCOM (GEnealogical Data COMmunication) is the common language of family trees. It was created in the 1980s by The Church of Jesus Christ of Latter-day Saints for FamilySearch, and nearly every genealogy program and website can read and write it: Ancestry, MyHeritage, Geni, WikiTree, Gramps and many more.

A `.ged` file is plain text. Each line starts with a level number and a tag, so it can be read by people as well as programs. Here's George Armour, shortened a little, from my master tree:

```text
0 @I20@ INDI
1 NAME George /Armour/
1 SEX M
1 BIRT
2 DATE 24 APR 1812
2 PLAC Campbeltown, Argyll, Scotland
1 DEAT
2 DATE 13 JUN 1881
2 PLAC Brighton, Sussex, England
```

People (`INDI`) are joined into families (`FAM`) that name the husband, the wife and the children, and that's how the tree is built. Because it's a shared, open format, my family history isn't locked into any one website or program.

## How it's made

Each viewer is one file in [viewers/](viewers/): plain HTML, CSS and JavaScript, no build step. GEDCOM Viewer 2D uses no libraries; GEDCOM Viewer 3D loads Three.js for the 3D view. Hosted on GitHub Pages, with a [TooToo](https://github.com/pushme-pullyou/tootoo) install as the front page.

## Changelog

### 2026-12-25

* Release 1.7.0
* New names: GEDCOM Viewer 2D and GEDCOM Viewer 3D, formerly Family Tree 2D and 3D; their web addresses are the same
* The browser's Back and Forward buttons step through the people you've made root, across files too
* Pinch to zoom on a phone or tablet, and + and − buttons on the chart
* Small screens: the tree comes first, the people list opens from the search box, the toolbar is one row that swipes sideways, and the chart starts with three generations of ancestors
* More room for the chart: the help line sits beside the title, and the toolbar is more compact
* The Read me… menu is now ❓ Help…
* Biographies and portraits from the Kudashev side of the family come from the [Koudacheff family site](https://koudacheff.github.io/)

### 2026-12-22

* Release 1.6.0
* Shows everyone in a file, living or not; the living-people rule is gone
* The fan says it leaves out descendants, and greys out the Descendants menu
* Copy link carries the layout and settings in use when it is pressed
* A file opened from your computer can be shown again from the File menu, or opened twice in a row
* A file with no people clears the people list and details
* Outside the master tree, a Wiki biography is matched by years and name only when two words of the name agree
* A slow file load can no longer overwrite a later one
* 102 more Wiki folders, for the wider Kudashev family

### 2026-12-05

* Release 1.5.2
* Reader: links to a heading (`#whats-a-gedcom-file`) scroll to it, within the page on show or after opening another; headings get GitHub's anchors
* Reader: always shows the newest copy of a page, instead of one the browser kept for up to 10 minutes
* What's a GEDCOM file? section, moved here from the genealogy repo's README
* Release 1.5.1
* Geni ↗ link on the biography line for everyone with a Geni id in the file (`REFN geni:…`)
* Sources leave out the citation of the person's own biography, which Read biography already links to
* Release 1.5.0
* Double-click makes a person the root again (it had stopped working); double-clicking the root leaves the view alone
* Arrow keys move the selection to the nearest box in that direction, in any layout; Enter makes that person the root
* Siblings checkbox: in the horizontal and vertical trees, every ancestor's brothers and sisters too, so each couple shown has all their children
* Header: ⤢ Fit moved onto the chart beside ⛶ (it works in full screen too), SVG, PNG and Print in one 💾 Save… menu, and a shorter help line
* Save… and Read me… ignore stray keys while closed
* Release 1.4.0
* Spouses checkbox: the root's husbands or wives beside them in the horizontal, vertical and family layouts, on by default; `&spouses=0` / `&spouses=1`
* Siblings checkbox works in the family view too
* Living people are left out of every file
* A link to a person without `&file=` opens the master tree, so the Wiki's "See in the family tree" links always land there
* A file opened from your computer no longer changes the master tree's remembered person or offers a Copy link
* The fan is sized to the generations it draws
* Many more Wiki biographies listed, and Theo's portrait

### 2026-11-22

* Release 1.3.0
* Family layout: a person with each spouse, both sets of parents above and each marriage's children below; `&layout=family`
* Siblings checkbox: the root's brothers and sisters in the horizontal and vertical trees, oldest first; `&siblings=1`
* Theo Armour's biography link follows its rename to `README-Norman-Theo-Armour-III-1947-.md`
* Release 1.2.0
* Opens the master tree from the genealogy repo, `GEDCOM-files/armour-genealogy.ged`. It's the only family file in the menu; the online-service exports are left out for privacy
* Six sample trees: Brontë, Gramps, Kennedy, US presidents, Royal92 and Shakespeare
* Biography links read from the file (`REFN` of `TYPE Wiki`), falling back to matching by years
* Biography reader: Wiki pages open over the tree, with links between them and ← Back
* 📄 Read me… menu for the viewer, sample files and GEDCOM files READMEs; sample file links in them open in the viewer
* Full screen tree: ⛶ button or F key, Esc to leave
* Wiki portraits in the tree and fan, included in SVG and PNG saves
* Links that open the tree on a person (`#wiki=…`, `#root=…`), and a 🔗 Copy link button
* Opens in the fan layout by default
* Shorter footer

### 2026-11-21

* Release 1.1.0 — Octocat link, title clean reload, biography links fixed and opening in a new tab, load by URL
* Release 1.0.0 — first release, after moving the viewer out of the genealogy repo
* Panel layout and resizing
