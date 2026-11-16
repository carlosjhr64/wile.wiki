# pane

The per-pane dashboard of the template's tmux workstation. `pane` is a
Ruby script shipped in the template's `.bin/` (and in Wile's own
`.bin/`; the two copies are identical), on the path in every project
via the per-project `.config/fish` (`fish_user_paths bin .bin`). It is
normally launched for every pane at once by [[panes]].

## Usage

```console
$ pane [<n>] [<cmd>]
$ pane [<cmd>]
$ pane [-h | --help]
```

With a number, that pane. Without one, it asks tmux which
pane it is running in (`tmux display-message -p '#P'`). A command
argument runs that command under a blue `# <cmd>:` header instead
of the preset, and any flag prints HELP — exiting 0 only for
`-h` or `--help` alone, and 64 for any other flag (wile
`e5d8fb9`). A flag prints HELP and exits before anything is
cleared; otherwise it clears the screen first, then fills the
pane:

| Pane | Display |
|---|---|
| 0 | `# Git Diff:` — the working-tree diff, coloured by [[colora]] |
| 1 | `# Git Status:` — `git status` |
| 2 | `# Lexicon:` — `wile lexicon --check` |
| 3 | `# Dictionary:` — `wile dictionary --check` |
| 4 | `# Rubocop:` — `rubocop bin lib` |
| 5 | *(no assignment)* |
| 6 | `wile todo` — the project's TODO items |
| 7 | [[ncal]] `-B 1 -A 1` — last month, this month, next month |
| 8 | `wile nvim --list` — the project's file list |
| 9 | `# Git Log:` — the last 7 commits, `--oneline --name-only --abbrev=7` |
| 10 | [[agy]] `-c` — the Antigravity CLI, continued |
| any other | `#<n>` alone |

Headings print in blue (via the `colorize` gem). Pane 9's log gets
extra treatment: each commit line is numbered from 0, its short hash
prints in magenta and the subject in blue, with the changed file
names underneath in plain text — a compact "what just happened here"
for the corner of the session.

Panes without an assignment — 5, and anything past 10 — print only
their `#<n>` heading. The heading *is* the display: it labels the
pane and holds the place until the user runs something there by
hand.

## Dependencies

`pane` requires the `colorize` gem, and its `# wile: require`
lines (`cache/.bin/pane:42-43`) register `colora` and `rubocop`
as dependencies — the "magic comments" the Gemfile/gemspec
generators scrape, since the script shells out to those commands
without requiring their libraries (see
[[wile gemfile|wile-gemfile]]). Everything else it runs is the
project's own tooling: `git`, `wile`, `ncal`, and `agy`, plus
`clear` (every run) and `tmux` (to learn its own pane number
when no argument is given). The gemspec carries the scraped
`agy: 1.5` requirement, and `wile oscheck` probes it from
`data/command_version.tsv:5` — see
[[Technical Debt|Technical-Debt]].

## The session it presumes

The assignments presume a tmux session of 11 panes, 0–10, in this
layout — that is the workstation model the whole template is built
around (see [[Home]]: "The environment is part of the project").
Nothing in the repo or the template *creates* that session: no
tmuxinator configuration ships in the template. The session is
defined by the user's own tmuxinator project — see [[Workstation]]
for Carlos's reference project — and `pane`/`panes` are the consumer
side that ships. The tmuxinator gem itself now arrives as a
runtime dependency of wile; the missing-configuration question
is still open in [[Technical Debt|Technical-Debt]].
