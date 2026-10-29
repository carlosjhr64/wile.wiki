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

`lib/wile/tasks/help.rb:15-25`. With no arguments it shows help for `help`
and `list`. Each task's help is scraped by `Help.scrape_help`
(`lib/wile/help.rb:25-38`): it reads `lib/wile/tasks/<task>.rb` and yields
every comment line from the first line starting `# #` down to the first
non-comment line. The trigger is any `# #` comment, not specifically the
`# ## wile <task> ##` header. Task names in the arguments go through the same fuzzy
matching as the dispatcher (`Tasks#find`).

## Examples

```console
$ wile help
$ wile help bump
$ wile help order review
```

## Gotchas

- `wile <task> --help` shows the *global* help (HelpParser intercepts it).
  Task help only comes from `wile help <task>`.
- Unmatched names are dropped silently: `tasks/help.rb` `.compact`s away
  names that fuzzy-match nothing, and `UsageError` fires only if *all*
  names fail to match. Names under 2 characters never match.
