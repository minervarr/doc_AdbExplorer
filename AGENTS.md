# doc_AdbExplorer: documentation repository

SPLIT LAYOUT. The original single repository (adbExplorer) was split into three independent sibling repositories
without history. Old path -> new location:

- program files (adbnav, packaging/) -> src_AdbExplorer/ (same relative paths)
- README.md, docs/manual/ (LaTeX manual) -> doc_AdbExplorer/ (this repository, same relative paths)
- tests / smoke checks -> test_AdbExplorer/ (it has no tests of its own in the original; the split adds smoke tests)

Rules: always use `git_wrapper` instead of plain `git`; documentation is written in .tex files.
Build the manual with: cd docs/manual && latexmk -lualatex main.tex
