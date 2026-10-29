# wile todo

Shows the project's TODO items — from `TODO.md`, or scraped from Ruby
files.

## Help

```console
$ wile help todo

## wile todo ##
Puts TODO.md's bullet lines.
If match, greps matching ruby files for TODO's.
Usage:
  wile todo [<match>+] # scrape file's TODO's
```

## How it works

`lib/wile/tasks/todo.rb:17-25`. With no arguments, it runs
`colora --on='^#\sTODO' --off='^#' TODO.md` — the `--on`/`--off`
highlighting is colora's doing, not wile's; wile just shells out to it.
With matchers, it instead walks `Project.rbfiles` (project files
excluding `.git`, filtered to `.rb` files or executable files with a Ruby
shebang — including `cache/` template and `test/` files, excluding
non-executable shebang-less scripts), runs `egrep '#\s+TODO'` on each
file whose path matches (shell-escaped filename), and prints the filename
in blue with its TODO lines.

## Examples

```console
$ wile todo
$ wile todo order
```

## Gotchas

- The no-argument form is just `system "colora … TODO.md"` — wile code
  itself establishes nothing about what happens if `colora` is missing or
  `TODO.md` does not exist; whether anything prints in those cases
  depends on the shell and colora, not wile. (Wile's own tree has no root
  `TODO.md`, only `cache/TODO.md`.)
- The two forms are unrelated: one reads `TODO.md`, the other greps code
  comments. `# TODO` comments in code never appear in the plain `wile todo`
  output.
