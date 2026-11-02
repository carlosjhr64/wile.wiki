# wile requirements

Checks that every system command in Wile's version-probe registry exists,
and reports each command's version against the expected one. Read the
scope right: the registry serves every project Wile helps maintain, not
just Wile itself — so a red row is not automatically a Wile problem. The
tables below say which rows Wile actually runs; red rows in the third
table cost nothing.

## Help

```console
$ wile help requirements

## wile requirements ##
Checks if required commands exist.
Reports the version of each command.
Usage:
  wile requirements # checks for missing system commands
```

## How it works

`lib/wile/tasks/requirements.rb:18-28`. It iterates `CommandVersion`
(`lib/wile/autoloads/command_version.rb`), which maps ~40 commands to a
version probe and an expected version — from `bash 5.2` and `git 2.39`
through Carlos's own fish plugins (`carlosjhr64/pkg-goto`, `theme-local`).
Probes are shell snippets (`COMMAND_VERSION`, `command_version.rb:7-48`),
`:fish_plugin` (greps `~/.config/fish/fish_plugins`), or `:man` (scrapes a
year from the man page).

Each result prints color-coded (`requirements.rb:31-41`): **green** exact
match, **blue** newer than expected (`2.1 > 2.0`), **magenta** older,
**red** `-` missing. This is the executable form of the wiki's "the
environment is part of the project".

## What each requirement is, and how to install it (Debian/Ubuntu)

The list mixes three things: commands Wile itself invokes, commands invoked
only by the test files Wile generates into new projects, and commands that
are just part of Carlos's workstation inventory (checked, but no Wile code
ever runs them). The tables below say which is which, so you know what a
red `-` really costs you.

### Invoked by Wile

| Command | What it is | Used by | Install |
|---|---|---|---|
| `fish` | The shell. Wile assumes fish, not bash. | The whole environment system (below) | Ubuntu: `ppa:fish-shell/release-4`; Debian: the `deb.griffo.io` `bookworm`/`trixie` suite. Distro archives carry old 3.x builds. |
| `jorgebucaran/fisher` | Fish plugin manager | Installs the two plugins below | `curl -sL https://raw.githubusercontent.com/jorgebucaran/fisher/main/functions/fisher.fish \| source && fisher install jorgebucaran/fisher` |
| `carlosjhr64/pkg-goto` | Directory jumper. Pattern-matches paths, `cd`s, then runs `fish_greeting`. | The environment system: jumping to a project applies its env | `fisher install carlosjhr64/pkg-goto` |
| `carlosjhr64/theme-local` | Provides `fish_greeting`: sources `./.config/fish` on arrival if present | Applies per-project env (`fish_user_paths bin .bin`, `RUBYLIB lib`, …) | `fisher install carlosjhr64/theme-local` |
| `tmux` | Terminal multiplexer. Wile assumes the 11-pane layout defined in `.bin/pane`. | `.bin/pane` | `sudo apt install tmux` |
| `colora` | Carlos's own gem ([carlosjhr64/colora](https://github.com/carlosjhr64/colora)): colorizes terminal output via Rouge's `Terminal256` formatter; color-codes git diff | `wile todo` (`todo.rb:24`), `.bin/pane` | `gem install colora` |
| `pandoc` | Document converter: generates `man/<project>.1` from `man/<project>.md` | `wile update` (manpage target, when `man/<project>.md` exists; `lib/wile/autoloads/manpage.rb`) | `sudo apt install pandoc` |
| `ncal` | Calendar | `.bin/pane` calendar pane (`ncal -B 1 -A 1`) | `sudo apt install ncal` |
| `reek` | Ruby code-smell detector | `wile review` (`review.rb:135`) | `gem install reek` |
| `rubocop` | Ruby linter/formatter | `wile review` (`review.rb:145`), `.bin/pane` | `gem install rubocop` |
| `ruby`, `gem`, `irb` | The Ruby toolchain (Wile targets Ruby 4.0) | Everything | Via `rbenv` (below) |
| `rbenv` | Ruby version manager | Installing/managing the toolchain | `sudo apt install rbenv`, or from GitHub |
| `git` | Version control | `build`, `publish`, `compare`, `update`, … | `sudo apt install git` |
| `nvim` | Neovim editor | `wile nvim` exec's it with the matching files (`nvim.rb:21`) | Via [[bootstrap_install_neovim|Bootstrap-Install-Neovim]] — apt's `neovim` (0.7.2/0.9.5) is below the 0.12 floor |
| `bash`, `cat`, `clear`, `diff`, `egrep`, `grep`, `head`, `ls`, `md5sum`, `sort`, `tr`, `tput`, `which` | Base system utilities | Various tasks and refinements (`dependencies.rb:99` shells out to `which`) | Present on any reasonable Linux install (`coreutils`, `diffutils`, `grep`, `ncurses-bin`, `debianutils`) |
| `man` | Manual pages (probed by year, not version) | Help-adjacent checks | `sudo apt install man-db` |

### Invoked by generated projects, not by Wile itself

Wile's `mkdir` template ships test files that shell out to these, so they
matter when you run `wile test` inside a *generated* project — not for
Wile's own tasks. Dropping them from `wile requirements` would break test
setup on fresh `wile mkdir` projects.

| Command | What it is | Used by | Install |
|---|---|---|---|
| `cucumber` | BDD test runner | `cache/test/tc_cucumber:12` (`system 'cucumber -f progress'`); the template also ships `cache/cucumber.yml` + `cache/features/` | `gem install cucumber` |
| `ruby-parse` | Ruby AST inspector | `cache/test/tc_lexicon:34`; provided by the `parser` gem (see the comment at `tc_lexicon:9` — the old bare `# require` pattern, stale under Technical Debt #21; the real provenance is the gemspec `parser` dependency) | `gem install parser` |

Note: `cache/Gemfile` — the template's Gemfile — declares only
`help_parser` (runtime) and `wile` (development), but these two gems are
not undeclared: both are runtime dependencies of Wile itself
(`wile.gemspec`: `cucumber ~> 12.0, >= 12.0.0`, `parser ~> 3.3`), so a generated
project gets them transitively via `gem 'wile'`. Note the registry's own
expected `cucumber` version (`11.1`, `command_version.rb`) sits below
that gemspec floor. (An earlier version of
this page called this an undeclared-deps gap; that was wrong and has
been corrected.)

### In the registry, not invoked by Wile

A red `-` here costs you nothing unless you personally use the tool. These
appear only in the `COMMAND_VERSION` table itself — no code under
`lib/`, `bin/`, `.bin/`, or `cache/` ever runs them. That does *not* make
them vestigial: `COMMAND_VERSION` is a version-probe registry serving
every project Wile helps maintain, not just Wile's own requirements —
`GET`, for instance, was added while Carlos was working on a project
that uses it (its probe, `'GET -v 2>&1'`, redirects stderr because
`GET` writes its version banner there). `wile requirements` iterating
the whole registry is a known semantic drift, noted and deferred on
2026-10-22 — no registry/requirements split is designed yet. See
[[Technical Debt|Technical-Debt]]. (`kill` is a base-system command,
only `:man`-probed, never invoked.)

| Command | What it is | Install |
|---|---|---|
| `GET` | HTTP client from `libwww-perl` | `sudo apt install libwww-perl` |
| `ripper-tags` | ctags for Ruby | `gem install ripper-tags` |
| `stree` | SyntaxTree Ruby formatter | `gem install syntax_tree` |
| `todo.sh` | todo.txt command-line client | From GitHub: [todotxt/todo.txt-cli](https://github.com/todotxt/todo.txt-cli) |
| `xdg-open` | Opens files/URLs with the default app | `sudo apt install xdg-utils` |
| `kill` | Probed via its man page (`:man` probe) | Base system (`procps`) |

The fortieth registry entry, `wile` (`wile --version`, expected `0.0`,
`command_version.rb:46`), appears in none of the tables above: it probes
the installed wile gem itself. With the tables above (30 invoked, 2
generated, 6 registry-only) plus the `tmuxinator` paragraph below, that
accounts for all 40 entries in `COMMAND_VERSION`
(`command_version.rb:7-48`).

**No longer in this table: `tmuxinator`** (expected version `3.4`;
now a runtime dependency of wile itself, so it arrives with the
gem). An earlier version of this page listed it as
a removal candidate; that was wrong. The gem has a job — it maintains
tmux configurations, and Wile's workflow assumes a tmux session. The
real gap runs the other way: no tmuxinator configuration ships in the
repo or the `cache/` template, while `.bin/pane` and `.bin/panes`
presume an existing 11-pane session that nothing in the project
creates. See [[Technical Debt|Technical-Debt]].

## Examples

```console
$ wile requirements
```

## Gotchas

- The expected versions are Carlos's machine, hardcoded. Blue (newer) is
  fine; magenta (older) and red (missing) are the signals to act on.
- A command that exists but whose probe fails to parse a version reports
  missing with `-`, even though it's installed.
- Wile is Linux-only. The probes assume GNU userland (`--version`
  semantics, `man-db`, apt-style package names above); macOS/BSD will
  report noise.
- The task itself needs no install: from a fresh clone run
  `ruby -Ilib bin/wile requirements`. (Plain `./bin/wile` only works once
  `RUBYLIB=lib` is set, which on Carlos's machine happens via
  `.config/fish` on `goto` arrival.)
- Possible TODOs (see [[Technical Debt|Technical-Debt]]): the table tells
  a fresh user *that* a row is red, but not what to do about it — an
  install hint per `COMMAND_VERSION` entry, shown for red rows, would
  close that gap; and the required vs workstation-inventory split in the
  tables above could be made explicit in the task's own output.
