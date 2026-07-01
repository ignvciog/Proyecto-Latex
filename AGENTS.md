# AGENTS.md

## Cursor Cloud specific instructions

This repository is a single-file LaTeX document (`main.tex`). The "application" is
the compiled PDF, produced with a TeX Live toolchain (installed via `apt`, so it is
baked into the VM snapshot; the update script keeps it present idempotently).

### Build / run

- Build (recommended): `latexmk -pdf -interaction=nonstopmode -halt-on-error main.tex` → produces `main.pdf`.
- Single pass alternative: `pdflatex -interaction=nonstopmode main.tex`.
- Clean build artifacts: `latexmk -c` (leaves `main.pdf`), or `latexmk -C` (also removes `main.pdf`).
- Preview a rendered page without a GUI PDF viewer: `pdftoppm -png -r 120 main.pdf page` (from `poppler-utils`).

### Non-obvious notes

- `minted` is intentionally commented out in `main.tex`, so `-shell-escape`/Pygments are NOT needed.
- The document uses `babel` Spanish (`texlive-lang-spanish`) and `tikz` (`texlive-pictures`); these are separate TeX Live packages beyond the base install.
- There is no lint or automated test suite; successful compilation (exit 0, no `main.log` errors) is the correctness signal.
- Build byproducts (`main.aux`, `main.log`, `main.out`, `main.fls`, `main.fdb_latexmk`, `main.pdf`) are generated in the repo root and are not tracked; do not commit them.
