# wile help

Shows the help text for one or more tasks. Task help is scraped from the
comment header of each task file, so it can't drift from the code.

## Help

```console
$ wile help help

## wile help ##
Usage:
  wile help [<task>+] # show task's help
```

## How it works

`lib/wile/tasks/help.rb:11-18`. With no arguments it shows help for `help`
and `list`. Each task's help is scraped by `Help.scrape_help`
(`lib/wile/help.rb:22-30`): it checks `.tasks/<task>.rb` first and falls
back to `lib/wile/tasks/<task>.rb`, then yields every comment line from
the first line starting `# #` down to the first non-comment line. The
trigger is any `# #` comment, not specifically the
`# ## wile <task> ##` header. Task names in the arguments go through the same fuzzy
matching as the dispatcher (`Tasks#find`). Custom tasks are documented
in [[Custom Tasks|Custom-Tasks]].

## Examples

```console
$ wile help
$ wile help bump
$ wile help order review
```

## Gotchas

- `wile <task> --help` shows the *global* help (HelpParser intercepts it).
  Task help only comes from `wile help <task>`.
- Unmatched names warn, they are not dropped silently: `tasks/help.rb`
  prints `Missing task: <name>` in yellow for each name that
  fuzzy-matches nothing, and `UsageError` fires only if *all* names
  fail to match. Names under 2 characters never match.
