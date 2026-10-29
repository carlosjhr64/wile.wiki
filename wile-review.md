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

`lib/wile/tasks/review.rb:21-25`. The optional argument is a directory (its
top-level `.rb` files only — `Dir.glob("#{name}/**.rb")`
(`review.rb:30`) is not recursive, so `wile review lib` reviews only
`lib/*.rb` and silently misses `lib/wile/**/*.rb`), a file, or a filename
matcher. Otherwise the file list is
`NvimFiles#nvim_files` minus `README.md` — the same ranked list
[[wile nvim|wile-nvim]] uses.

`Review` (`review.rb:35-134`) loops: clears the screen, prints the file
header, and runs each check in `@checks` (`content`, `order`, `reek`,
`rubocop` by default). `content` and `order` shell out to `wile` itself;
`reek` and `rubocop` run with no `--config` at all in non-strict mode
(`reek` with `--no-documentation`, `rubocop` on its defaults); with
`--strict` they run with `--config .reek-strict.yml` /
`--config .rubocop-strict.yml` — never a `--strict` flag to either tool.
Then it prompts:

```console
Next(Enter) Quit(q) Redo(r) Previous(p) or file match:
```

`--check=CSV` (e.g. `--check=content,rubocop`) switches to auto mode: it
advances on pass and quits at the last file (or on `q`) — but on a failed
check it falls through to the interactive prompt. Auto mode prompts
exactly when something fails, including at the last file. Unknown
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
