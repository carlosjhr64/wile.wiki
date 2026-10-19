# wile review

Interactive code review: walks every project file through `content`,
`order`, `reek`, and `rubocop` in turn.

## Help

```console
$ wile help review

## wile review ##
  CSV is a comma separated list: content,order,reek,rubocop
Usage:
  wile review [<match>] [--strict, --check=CSV] # runs review
```

## How it works

`lib/wile/tasks/review.rb:21-25`. The optional argument is a directory (all
its `.rb` files), a file, or a filename matcher. Otherwise the file list is
`NvimFiles#nvim_files` minus `README.md` — the same ranked list
[[wile nvim|wile-nvim]] uses.

`Review` (`review.rb:35-134`) loops: clears the screen, prints the file
header, and runs each check in `@checks` (`content`, `order`, `reek`,
`rubocop` by default). `content` and `order` shell out to `wile` itself;
`reek` and `rubocop` run with `--config .reek.yml` / default configs, or the
`-strict` variants with `--strict`. Then it prompts:

```console
Next(Enter) Quit(q) Redo(r) Previous(p) or file match:
```

`--check=CSV` (e.g. `--check=content,rubocop`) switches to auto mode: no
prompt — it advances on pass and quits at the last file (or on `q`). Unknown
check names raise.

## Examples

```console
$ wile review
$ wile review lib/wile/tasks --check=content,order
$ wile review order --strict
```

## Gotchas

- This is interactive by design; script it with `--check`.
- `order` runs twice per file (`bcmv` then `bprm` — `review.rb:103-107`),
  and `bprm` is the slow permutation search. Large files take a while.
- The checks shell out to `wile`, `reek`, and `rubocop` on `PATH` — the
  installed ones, not necessarily the local tree.
