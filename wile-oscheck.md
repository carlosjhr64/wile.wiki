# wile oscheck

Checks that system commands known to Wile exist on the host, and
reports each command's installed version. It probes only — it
never compares against an expected version, because there are no
floors in this task: the probe list is `data/command_version.tsv`,
command plus probe, with no floor column. The gemspec's
`s.requirements` rows (`ncal: 2019` among them) are versions as
tested, not floors; the only enforced floors are the hardcoded
minima in the bootstrap scripts (fish `>= 4.0`, ruby `>= 4.0`,
fisher `>= 4.4`). Read the scope right: the probe list serves
every project Wile helps maintain, not just Wile itself — so a
missing row is not automatically a Wile problem. The lists below
say which rows Wile actually runs; missing rows in the third list
cost nothing.

## Help

```console
$ wile help oscheck

## wile oscheck ##
Checks for system commands and reports their installed versions.
By default, only displays found commands.
Options:
  --all # report all commands including missing ones (exits 2 on missing)
Usage:
  wile oscheck [--all] # check system command versions
```

## How it works

It iterates `CommandVersion`, which reads the TSV into a
command-to-probe map. Each probe is one of three kinds:

- a shell snippet, usually `<cmd> --version` — most rows;
- `:man` (e.g. `ncal`, `kill`) — scrapes a version or a year from
  the last line of the command's man page;
- `:fish_plugin` (`carlosjhr64/theme-local`) — reads the version
  from `~/.config/fish/fish_plugins`.

A string probe that yields no version falls back to the man page.
`CommandVersion#expected!` returns the probed version or raises;
it is test-only — the task itself reads `cmd_ver[cmd]`, which
returns nil on probe failure.

Each found command prints green with its version. Missing commands
print nothing by default. With `--all` they print red with `-`, and
the task exits 2 (`EX_STOP`) if any are missing. Without `--all`
the task always exits 0: it is a report, not a gate, unless you ask
for the audit. See also the `OSCHECK` section of the man page.

## What each command is, and how to install it (Debian/Ubuntu)

The list mixes three things: commands Wile itself invokes,
commands invoked only by the test files Wile generates into new
projects, and commands that are just part of the workstation
inventory (checked, but no Wile code ever runs them). The lists
below say which is which, so you know what a missing `-` really
costs you. The full probe list is the TSV; these lists cover only
the rows the install story cares about.

### Invoked by Wile

- `fish` — the shell for the optional fish workflow. Wile never uses
  fish itself, but the environment system below runs on it: jumping
  to a project applies its env. Install: Ubuntu
  `ppa:fish-shell/release-4`; Debian the `deb.griffo.io`
  `bookworm`/`trixie` suite. Distro archives carry old 3.x builds.
- `jorgebucaran/fisher` — fish plugin manager. Installs the two
  plugins below. Install fisher first via the upstream one-liner
  (see [[bootstrap_fisher_plugins|Bootstrap-Fisher-Plugins]]),
  then `fisher install jorgebucaran/fisher`.
- `carlosjhr64/pkg-goto` — directory jumper. Pattern-matches
  paths, `cd`s, then runs `fish_greeting`. Used by the
  environment system: jumping to a project applies its env.
  Install: `fisher install carlosjhr64/pkg-goto`.
- `carlosjhr64/theme-local` — provides `fish_greeting`: sources
  `./.config.fish` on arrival if present. Applies per-project env
  (`fish_user_paths bin .bin`, `RUBYLIB lib`, …). Install:
  `fisher install carlosjhr64/theme-local`.
- `tmux` — terminal multiplexer. Wile assumes the 11-pane layout
  defined in `.bin/pane`. Used by `.bin/pane`. Install:
  `sudo apt install tmux`.
- `colora` ([carlosjhr64/colora](https://github.com/carlosjhr64/colora))
  — colorizes terminal output via Rouge's `Terminal256` formatter;
  color-codes git diff. Used by `wile todo` and `.bin/pane`.
  Install: `gem install colora`.
- `pandoc` — document converter: generates `man/<project>.1` from
  `man/<project>.md`. Used by `wile update` (manpage target, when
  `man/<project>.md` exists). Install: `sudo apt install pandoc`.
- `ncal` — calendar. Used by the `.bin/pane` calendar pane
  (`ncal -B 1 -A 1`). Install: `sudo apt install ncal`.
- `reek` — Ruby code-smell detector. Used by `wile review`.
  Install: `gem install reek`.
- `rubocop` — Ruby linter/formatter. Used by `wile review` and
  `.bin/pane`. Install: `gem install rubocop`.
- `ruby`, `gem`, `irb` — the Ruby toolchain (Wile targets Ruby
  4.0). Used by everything. Install via `rbenv` (below).
- `rbenv` — Ruby version manager. Used for installing and
  managing the toolchain. Install: `sudo apt install rbenv`, or
  from GitHub.
- `git` — version control. Used by `build`, `publish`, `compare`,
  `update`, … Install: `sudo apt install git`.
- `nvim` — Neovim editor. `wile nvim` exec's it with the matching
  files. Install via
  [[bootstrap_install_neovim|Bootstrap-Install-Neovim]] — apt's
  `neovim` is too old for the workflow; see that page.
- `ripper-tags` — ctags for Ruby. Used by `test/tc_tags` (and the
  template twin `cache/test/tc_tags` in generated projects).
  Install: `gem install ripper-tags`.
- `cat`, `clear`, `diff`, `grep`, `head`, `ls`,
  `md5sum`, `sort`, `tput`, `which` — base system
  utilities. Used by various tasks and refinements. Present on
  any reasonable Linux install (`coreutils`, `diffutils`, `grep`,
  `ncurses-bin`, `debianutils`).
- `man` — manual pages (probed by `man --version`, reporting e.g.
  2.12). Used by bare `wile`, which shows the man page with it.
  Install: `sudo apt install man-db`.

### Invoked by generated projects, not by Wile itself

Wile's `mkdir` template ships test files that shell out to these, so they
matter when you run `wile test` inside a *generated* project — not for
Wile's own tasks. Dropping them from the probe list would break test
setup on fresh `wile mkdir` projects.

- `cucumber` — BDD test runner. Used by
  `cache/test/tc_cucumber_slow` (`test_cucumber`); the template also ships
  `cache/cucumber.yml` + `cache/features/`. Install:
  `gem install cucumber`.
- `ruby-parse` — Ruby AST inspector. Used by
  `cache/test/tc_lexicon`; provided by the `parser` gem.
  Install: `gem install parser`.

Note: `cache/Gemfile` — the template's Gemfile — declares only
`help_parser` (runtime) and `neovim` and `wile` (development):
the presumption is that wile is a development requirement for a
project using Wile, with neovim likewise assumed. Cucumber and
parser are not declared there, but they are runtime
dependencies of Wile itself, so a generated project gets them
transitively via `gem 'wile'`.

### In the probe list, not invoked by Wile

A missing `-` here costs you nothing unless you personally use the tool.
These appear only in the TSV probe list — no code under `lib/`, `bin/`,
`.bin/`, or `cache/` ever runs them. That does *not* make them vestigial:
the probe list serves every project Wile helps maintain, not just
Wile's own requirements — `GET`, for instance, was added for a
project that uses it (its probe is `GET -v`; the prober appends
`2>&1` because `GET` writes its version banner to stderr).
(`kill` is a base-system command, only `:man`-probed, never invoked.)

- `GET` — HTTP client from `libwww-perl`. Install:
  `sudo apt install libwww-perl`.
- `stree` — SyntaxTree Ruby formatter. Install:
  `gem install syntax_tree`.
- `todo.sh` — todo.txt command-line client. Install from GitHub:
  [todotxt/todo.txt-cli](https://github.com/todotxt/todo.txt-cli).
- `xdg-open` — opens files/URLs with the default app. Install:
  `sudo apt install xdg-utils`.
- `kill` — probed via its man page (`:man` probe). Base system
  (`procps`).
- `bash`, `egrep`, `tr` — base-system commands no code under `lib/`,
  `bin/`, `.bin/`, or `cache/` ever invokes (`bash` appears only as a
  word in `SUPPORTED_SHELLS` and an instruction string in
  `bin/bootstrap_ruby_rbenv`).

**`tmuxinator`** is a runtime dependency of Wile itself, so it
arrives with the gem, and the configuration is the wiki-only
reference project in [[Workstation]] — a sample, not a config
shipped in project git.

## Examples

```console
$ wile oscheck
$ wile oscheck --all
```

## Gotchas

- There are no expected versions. A row reports the installed
  version, whatever it is; oscheck never says newer or older.
  Floors live only where a script hardcodes one (fish `>= 4.0`,
  ruby `>= 4.0`, fisher `>= 4.4`).
- A command that exists but whose probe fails to parse a version reports
  missing with `-`, even though it's installed.
- The probes assume GNU/Linux userland (`--version`
  semantics, `man-db`, apt-style package names above); macOS/BSD will
  report noise.
- The task itself needs no install: from a fresh clone run
  `ruby -Ilib bin/wile oscheck`. (Plain `./bin/wile` works too once
  the project Ruby and gems are active; `bin/wile` loads `lib/`
  with `require_relative`.)
