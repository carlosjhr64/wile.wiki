# wile review

Interactive code review: walks every project file through `content`,
`order`, `reek`, and `rubocop` in turn. Anchored to wile `175da55`
(version `0.3.261104`): since that pull, selection uses
`--only=CSV`, not `--check` (see [[Options Dictionary|Options-Dictionary]]).

## Help

```console
$ wile help review

## wile review ##
  CSV is a comma separated list: content,order,reek,rubocop
Usage:
  wile review [<match>] [--strict, --only=CSV] # runs review
```

## How it works

`lib/wile/tasks/review.rb:20-24`. The optional argument is a directory (its
top-level `.rb` files only — `Dir.glob("#{name}/**.rb")`
(`review.rb:30-31`) is not recursive, so `wile review lib` reviews only
`lib/*.rb` and silently misses `lib/wile/**/*.rb`), a file, or a filename
matcher. Otherwise the file list is
`NvimFiles#nvim_files` minus `README.md` — the same ranked list
[[wile nvim|wile-nvim]] uses.

`Review` (`review.rb:42-152`, run from `Review#run`, `review.rb:59-61`)
loops: clears the screen, prints the file
header, and runs each check in `@checks` (`content`, `order`, `reek`,
`rubocop` by default, from `AVAILABLE_CHECKS`, `review.rb:46`).
`content` and `order` shell out to `wile` itself;
`reek` and `rubocop` run with no `--config` at all in non-strict mode
(`reek` with `--no-documentation`, `rubocop` on its defaults); with
`--strict` they run with `--config .reek-strict.yml` /
`--config .rubocop-strict.yml` — never a `--strict` flag to either tool.
Then it prompts:

```console
Next(Enter) Quit(q) Redo(r) Previous(p) or file match:
```

`--only=CSV` (e.g. `--only=content,rubocop`) selects a subset of the
checks and switches to auto mode: it
advances on pass and quits at the last file (or on `q`) — but on a failed
check it falls through to the interactive prompt. Auto mode prompts
exactly when something fails, including at the last file. Unknown
check names raise (`Unknown checks: ...`). `--only` is a valued,
long-only global flag (`CSV /^[\w-]+(,[\w-]+)*$/`, parsed by
`HelpParser.csv(:only)`); a spaced value like `--only="reek, rubocop"`
fails the pattern and exits 64. `wile review --check` is a `UsageError`,
exit 64 — `--check` is boolean check-only for `dictionary` /
`lexicon`, and no longer a review flag at all. A separate `--batch`
flag for non-interactive execution has not landed; auto mode still
rides on `--only`.

## Examples

```console
$ wile review
$ wile review lib/wile/tasks --only=content,order
$ wile review order --strict
```

## Gotchas

- This is interactive by design; script it with `--only`.
- `order` runs twice per file (`bcmv` then `bprm` — `review.rb:134-138`),
  and `bprm` is the slow permutation search. Large files take a while.
- The checks shell out to `wile`, `reek`, and `rubocop` on `PATH` — the
  installed ones, not necessarily the local tree.
