# doc-adb-explorer: documentation repository

SPLIT LAYOUT. The original single repository (adbExplorer) was split into three independent sibling repositories
without history. Old path -> new location:

- program files (adbnav, packaging/) -> src-adb-explorer/ (same relative paths)
- README.md, docs/manual/ (LaTeX manual) -> doc-adb-explorer/ (this repository, same relative paths)
- tests / smoke checks -> test-adb-explorer/ (it has no tests of its own in the original; the split adds smoke tests)

Rules: always use `git_wrapper` instead of plain `git`; documentation is written in .tex files.
Build the manual with: cd docs/manual && latexmk -lualatex main.tex
