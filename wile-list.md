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
With matchers, tasks whose names match any matcher (substring) are listed.
With `--list`, each task prints as `+ <task>: <comment>` (the trailing
comment from the usage line, split off in `puts_task`, `list.rb:34-38`).
Without it, each task prints its full usage block.

## Examples

```console
$ wile list --list
$ wile list gem
$ wile list build bump
```

## Gotchas

- No match raises "No task matched" (exit `70`).
- Plain `wile list` (no `--list`) is verbose: it's the input the README's
  TASKS section is generated from.
