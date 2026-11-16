# ncal

A calendar utility — BSD in origin, not Linux-native. `cal`/`ncal`
come from the BSD General Commands: *"displays a calendar and the
date of Easter"*, where `ncal` is the newer form — an alternative,
more compact layout (a full year fits a 25×80 terminal) with more
options than the traditional `cal`. On Debian-family Linux it
arrives as its own apt package, `ncal` (historically part of
`bsdmainutils`).

## Managed by `.bin/pane`

Pane 7 of the workstation is the calendar pane, filled by one
command:

```ruby
system('ncal -B 1 -A 1')
```

`-B 1` adds one month *before* the current month and `-A 1` one
month *after*, so the pane always shows a three-month window —
last month, this month, next month — with today highlighted. See
[[pane]].

## Install and requirements

```console
$ sudo apt install ncal
```

`ncal` has no `--version` worth probing, so `wile oscheck` checks
it the `:man` way — the year read off its man page
(`data/command_version.tsv:143`); the gemspec carries the
surviving floor as the requirement `ncal: 2019`
(`wile.gemspec:173`). It is one of the four system commands
[[bootstrap_system_commands|Bootstrap-System-Commands]] installs
(landed 2026-10-23; required: `diff`, `pandoc`; optional: `tmux`,
`ncal`), since no earlier bootstrap phase covers it. See
[[wile oscheck|wile-oscheck]].
