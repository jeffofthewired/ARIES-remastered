# ARIES Remastered

"ARIES: A Transaction Recovery Method Supporting Fine-Granularity Locking and
Partial Rollbacks Using Write-Ahead Logging" (Mohan et al., ACM TODS 17(1),
March 1992)

Build with:

    latexmk -pdf -outdir=build main.tex

- `main.tex`: preamble, title, and section order
- `src/`: one file per section
- `ref.bib`: bibliography
- `figs/`: TikZ diagrams, one file per figure, named after its `\label`;
  `figs/style.tex` holds the shared colours, styles and macros
