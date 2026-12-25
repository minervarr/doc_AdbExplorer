# adbExplorer

`adbnav` is a tiny terminal file browser for an Android phone connected over
`adb` (USB or wireless debugging). It opens at `/sdcard`, lists folders first
with sizes and dates, and copies the highlighted file or folder to
`~/adb_pulled` on the computer with one key (`p`). It is read-only on the
phone: it never uploads, deletes or renames anything.

- Single Python 3 script (`adbnav`, curses UI), no dependencies besides `adb`.
- Keys: arrows or `j`/`k` move, Enter/Right/`l` open, Backspace/Left/`h` up,
  `p` pull, `g` go to a path, `q` or Esc quit.
- Set `ANDROID_SERIAL` to pick a phone when several are connected.
- Manual (APA, LaTeX): `docs/manual/` (build with `latexmk`).
- Arch package: `packaging/arch/PKGBUILD` (`makepkg -f`).
- No tests (it needs a real phone); check syntax with `python -m py_compile adbnav`.
