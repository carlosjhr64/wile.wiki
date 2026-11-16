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
  wile todo [<match>+] # display TODO.md or scrape TODO comments
```

## How it works

`lib/wile/tasks/todo.rb:14-19`. With no arguments and a `TODO.md`
present, it runs `colora --on='^#\sTODO' --off='^#' TODO.md` — the
`--on`/`--off` highlighting is colora's doing, not wile's; wile just
shells out to it (`do_todo`, `todo.rb:25-29`). Otherwise — no
`TODO.md`, or matchers given — it walks `Project.rbfiles` (git-tracked
files, filtered to `.rb` files or executable files with a Ruby
shebang — including `cache/` template and `test/` files, excluding
non-executable shebang-less scripts), reads each matching file in Ruby
and greps the lines for `/#\s*TODO/` (`do_todo_files`,
`todo.rb:30-39`), and prints the filename in blue with its TODO lines.
`features/fixtures/` is skipped unless a matcher is given.

## Examples

```console
$ wile todo
$ wile todo order
```

## Gotchas

- The colora form runs only when `TODO.md` exists. With no `TODO.md`,
  bare `wile todo` scrapes the code comments instead — it does not
  shell out to colora at all. (Wile's own tree has no root `TODO.md`,
  only `cache/TODO.md`.)
- The two forms are unrelated: one reads `TODO.md`, the other greps code
  comments. `# TODO` comments in code never appear in the plain `wile todo`
  output.
