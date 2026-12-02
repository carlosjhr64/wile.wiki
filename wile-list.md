# wile list

Lists tasks, optionally filtered by matchers, in one of four formats.

## Help

```console
$ wile help list

## wile list ##
Available formats:
  * USAGE default
  * DICTIONARY
  * NAME
  * CODE
Usage:
  wile list [<match>+] [--format=WORD] # list tasks(by match)
```

## How it works

`list` takes matchers and an optional `--format=WORD`. With no
arguments, all tasks are listed. With matchers, tasks whose names match
any matcher are listed — the matcher is a regexp (`Symbol#match?`, so
`g.m` matches `gemcheck`). The format is resolved case-insensitively
by `resolve_format` against the `FORMATS` dispatch table; an
unrecognized format raises `UsageError` (exit `64`). `display_tasks`
prints a blank line, one line per task, and a blank line. The four
formats:

- `USAGE` (the default, `puts_usage`): each task prints its single
  usage line, with the trailing comment as a gray header above it and
  the task name in blue bold — not the full scraped help block `wile
  help` shows.
- `DICTIONARY` (`puts_dictionary`): each task prints as
  `+ <task>: <comment>`, the trailing comment from the usage line split
  off at `#`.
- `NAME` (`puts_name`): each task prints as its bare name.
- `CODE` (`puts_code`): each task prints its raw `Help.usage` line,
  comment included.

## Examples

```console
$ wile list
$ wile list --format=dictionary
$ wile list gem
$ wile list build bump
$ wile list test --format=name
$ wile list test --format=code
```

## Gotchas

- No match raises `'STOP: No task matched'` (`EX_STOP`, exit `2` — prints
  `No task matched` on stderr; `70` is only for exceptions neither
  `UsageError` nor `RuntimeError`).
- Plain `wile list` (the default `USAGE` format) is verbose, but it is
  not the README's TASKS input: that section is generated from a console
  block running `$ wile list --format=dictionary #>>`, and plain
  `wile list`'s usage lines appear nowhere in it.
- `--list` is not accepted by `list`: `wile list --list` exits `64`
  (disallowed option). `--list` still exists, but it belongs to other
  tasks — `wile test` and `wile nvim` — so the flag's meaning is
  per-task, not global.
- `--format` is a valued flag, so it takes `=`: the space form
  `wile list --format dictionary` is rejected by the parser with
  "Please match usage." (exit `64`).
