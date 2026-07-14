# LaTeX project template

## Structure

- `main.tex` assembles the document.
- `preamble.tex` contains imports and project-wide formatting.
- `frontpage.tex` contains the title page.
- `sections/` contains chapters or sections.
- `figures/` contains images and diagrams.
- `references.bib` contains bibliography entries.

## Build

With TeX Live, `latexmk`, and Biber installed, run:

```powershell
latexmk -pdf main.tex
```
