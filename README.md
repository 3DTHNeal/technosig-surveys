# technosig surveys

The pages served at https://3dthneal.github.io/technosig-surveys/.

Each page is a technosig survey of one public Python repo at one commit: a map of its units, and three lists of candidates whose complexity their size does not explain. A page is a single self-contained file. It needs nothing but a browser and sends nothing anywhere.

## What is here

- `index.html` lists the notes and the surveys.
- `notes/` holds short write-ups of what the experiments behind the surveys found, including how far the surveys' lists hold up.
- `explainers/` holds an illustrated page for each of four lenses, drawn from the data it was tested on, which its note links to. Each is a single file too, but it loads its typefaces from Google Fonts.
- `<repo>.html` is one survey.
- `licenses/<repo>/` holds the licence of each surveyed repo.

Everything here but this README is generated. An edit made by hand is overwritten the next time the pages are written.

## Whose code this is

Each page includes source code from the repo it surveys, so any unit can be opened. That code belongs to its authors and stays under its own licence, kept in `licenses/`.

technosig itself is not open source, and that includes the styles and script inside each page. This repository holds its output only, and grants no licence to it.
