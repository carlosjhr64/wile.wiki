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
`colora --on='^#\sTODO' --off='^#' TODO.md` — highlighting the TODO section
heading of `TODO.md` via the `colora` gem. With matchers, it instead walks
every Ruby file whose path matches, runs `egrep '#\s+TODO'` on each
(shell-escaped filename), and prints the filename in blue with its TODO
lines.

## Examples

```console
$ wile todo
$ wile todo order
```

## Gotchas

- The no-argument form requires `TODO.md` to exist and the `colora` gem to
  be installed; otherwise it fails silently-ish (system returns false).
- The two forms are unrelated: one reads `TODO.md`, the other greps code
  comments. `# TODO` comments in code never appear in the plain `wile todo`
  output.
