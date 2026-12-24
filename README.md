# technosig surveys

The pages served at https://3dthneal.github.io/technosig-surveys/.

Each `<repo>.html` is a technosig survey of one public Python repo at one commit: a map of its units, and three lists of candidates whose complexity their size does not explain. It is a single self-contained file. It needs nothing but a browser and sends nothing anywhere.

## What is here

- `index.html` lists the notes and the surveys.
- `notes/` holds write-ups of what the experiments behind the surveys found, including how far the surveys' lists hold up.
- `explainers/` holds an illustrated page for each lens, two for the watchmaker, drawn from the data it was tested on, which its note links to. Each is a single file too, but it loads its typefaces from Google Fonts, as some of the notes do.
- `methods/` sets the lenses' methods and tests side by side.
- `<repo>.html` is one survey, by the watchmaker lens.
- `demon/`, `fence/`, `kinnebrook/`, `life/`, `sandpile/` and `theseus/` hold the other lenses' survey pages, one for each repo the lens read.
- `licenses/<repo>/` holds the licence of each surveyed repo.

Everything here but this README is generated. An edit made by hand is overwritten the next time the pages are written.

## How pages are checked

Before a publish, the figures on the survey pages in those six lens folders are checked by [Drillcore](https://github.com/3DTHNeal/drillcore), a public fact checker by the same author, against that lens's own write-up and run outputs. A page that states a count or a percentage those sources don't give is not published.

The other pages are not held to it: the watchmaker's surveys (`<repo>.html`), `notes/`, `explainers/`, `methods/` and `index.html`.

A pass means every figure the check read is somewhere in the page's sources, not that the page or its sources are right. The check misses some errors: it sets dates, years, commit hashes and versions written like v2.1 aside, doesn't compare signs, doesn't judge whether the words around a figure are right, and passes a wrong figure that the sources happen to give for something else. The write-ups and outputs are in technosig's private repository, so a reader can't rerun it.

## Whose code this is

Each `<repo>.html` includes source code from the repo it surveys, so any unit can be opened. That code belongs to its authors and stays under its own licence, kept in `licenses/`.

technosig itself is not open source, and that includes the styles and script inside each page. This repository holds its output only, and grants no licence to it.
