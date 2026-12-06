# Where Is the Cut? — deck

Source for the reveal.js slide deck for the ACMC 2026 talk *Where Is the Cut?
Material Agency in Intelligent Musical Instruments* by Charles Patrick Martin
(ANU). Australasian Computer Music Conference, University of Queensland,
7–8 December 2026.

Tuesday 8 December, 11:00am, Papers 4 (Agency, Sound & Mechatronics), Seminar
Room 460, Building 51. 20 minutes of talking; questions are a separate block
at the end of the session. *Hyphae* is in Concert 2 the same day, 2:15pm,
Nickson Room.

The deck is `where-is-the-cut.md` (pandoc Markdown; `##` = slide, speaker
notes in `:::notes`). Timing targets and TODOs are in the notes and in the
comment at the top of the file.

## Build

```
make reveal    # reveal.js HTML deck -> build/where-is-the-cut.html
make beamer    # Beamer PDF (needs lualatex + Noto fonts)
make           # both
make watch     # rebuild reveal on save (needs entr)
make html      # reveal deck, plus a copy at build/index.html
```

In VS Code (settings in `.vscode/`): saving the deck, `references.bib` or the
SCSS runs `make html` (Run on Save extension), and **Go Live** (Live Server
extension) serves `build/` so the deck opens at `index.html` and reloads after
each build.

Requires [pandoc](https://pandoc.org) and [Dart Sass](https://sass-lang.com).

## Where things came from

- Build setup, CSS, section 1 slides, `video/2-*`, `5-*`, `6-*`, `9-*` and most
  of `img/`: the NIME 2026 deck, `opening-the-design-space-slides`.
- Section 2 slides and the 溯 / Agentier figures: *Navigating relational agency
  in AI feedback musicianship* (Wang and Martin).
- Argument and abstract: `notes/acmc2026-title-abstract.md`, copied from the
  `material-agency-in-intelligent-musical-instruments` project, which also
  supplied `references.bib`.
- Section 3 (Andromeda is Coming / Hyphae) is waiting on new documentation.

## Publishing

`.github/workflows/deploy.yml` builds and deploys to GitHub Pages on push to
`main`, once the repo has a GitHub remote with Pages enabled.
