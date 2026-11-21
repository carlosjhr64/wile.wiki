# wile review

Interactive code review: walks the project's `lib/` files through `content`,
`order`, `reek`, and `rubocop` in turn. Anchored to wile `05aa1c8`
(version `0.7.261121`): selection uses `--only=CSV`, not `--check`
(since `175da55`), and auto mode rides on `--all`, not `--only`
(since `50d623b`) (see [[Options Dictionary|Options-Dictionary]]).

## Help

```console
$ wile help review

## wile review ##
Interactively reviews project files using content, order, reek, and rubocop.
With --all, auto-advances through passing files and stops only on issues.
  CSV is a comma separated list: content,order,reek,rubocop
Usage:
  wile review [<target>] [--all] [--strict] [--only=CSV] # runs review
```

## How it works

`lib/wile/tasks/review.rb:6-11`. The file list is
`NvimFiles#nvim_files` restricted to `lib/` — the same ranked list
[[wile nvim|wile-nvim]] uses, filtered to `lib/`-prefixed entries.
The optional argument is a file, a directory (its `.rb` files,
recursively — `File.join(target, '**/*.rb')`, `review.rb:65-68`),
or a filename matcher (a regex against the `lib/` list).

`Review` (`review.rb:32-155`, run from `Review#run`, `review.rb:50-52`)
loops: clears the screen, prints the file
header, and runs each check in `@checks` (`content`, `order`, `reek`,
`rubocop` by default, from `AVAILABLE_CHECKS`, `review.rb:35`).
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
checks. `--all` switches to auto mode: it
advances on pass and quits at the last file (or on `q`) — but on a failed
check it falls through to the interactive prompt. Auto mode prompts
exactly when something fails, including at the last file. Unknown
check names raise (`Unknown checks: ...`). `--only` is a valued,
long-only global flag (`CSV /^[\w-]+(,[\w-]+)*$/`, parsed by
`HelpParser.csv(:only)`); a spaced value like `--only="reek, rubocop"`
fails the pattern and exits 64. `wile review --check` is a `UsageError`,
exit 64 — `--check` is boolean check-only for `dictionary` /
`lexicon`, and no longer a review flag at all. `--batch` is a live
flag, but for the `test` task's parallel execution, not for review;
review's non-interactive execution is `--all` (since `50d623b`,
`review.rb:82`).

## Examples

```console
$ wile review
$ wile review --all
$ wile review lib/wile/tasks --only=content,order
$ wile review order --strict
```

## Gotchas

- This is interactive by design; script it with `--all`.
- `content` exiting 1 with no message is the stop signal, not a
  failure: the bare `raise` (`content.rb:18`) prints nothing by
  design, and review prints its own "Failed: content" line.
- `order` runs twice per file (`bcmv` then `bprm` — `review.rb:137-141`),
  and `bprm` is the slow permutation search. Large files take a while.
- The checks shell out to `wile`, `reek`, and `rubocop` on `PATH` — the
  installed ones, not necessarily the local tree.
