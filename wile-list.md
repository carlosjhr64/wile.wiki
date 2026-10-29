# wile list

Lists tasks, optionally filtered by matchers, in one-line or usage form.

## Help

```console
$ wile help list

## wile list ##
Usage:
  wile list [<match>+] [--list] # list tasks(by match)
```

## How it works

`lib/wile/tasks/list.rb:17-30`. With no arguments, all tasks are listed.
With matchers, tasks whose names match any matcher are listed — the
matcher is a regexp (`Symbol#match?`, so `g.m` matches `gemcheck`).
With `--list`, each task prints as `+ <task>: <comment>` (the trailing
comment from the usage line, split off in `puts_task`, `list.rb:34-38`).
Without it, each task prints only its single usage line, not the full
scraped help block `wile help` shows.

## Examples

```console
$ wile list --list
$ wile list gem
$ wile list build bump
```

## Gotchas

- No match raises "No task matched" (exit `1` — a plain `RuntimeError`,
  so `EX_FAIL`; `70` is only for exceptions neither `UsageError` nor
  `RuntimeError`).
- Plain `wile list` (no `--list`) is verbose, but it is not the README's
  TASKS input: that section is generated from a console block running
  `$ wile list --list #>>`, and plain `wile list`'s usage lines appear
  nowhere in it.
