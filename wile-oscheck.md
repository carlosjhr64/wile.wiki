# wile oscheck

Checks that system commands known to Wile exist on the host, and
reports each command's installed version. It probes only — it
never compares against an expected version, because there are no
floors in this task: the probe list is `data/command_version.tsv`,
281 rows of command plus probe, with no floor column. The gemspec's
18 `s.requirements` rows (`ncal: 2019` at `wile.gemspec:177` among
them) are versions as tested, not floors; the only enforced floors
are the hardcoded minima in the bootstrap scripts (fish `>= 4.0`,
ruby `>= 4.0`, fisher `>= 4.4`).
Read the scope right: the probe list serves every project Wile
helps maintain, not just Wile itself — so a missing row is not
automatically a Wile problem. The lists below say which rows
Wile actually runs; missing rows in the third list cost nothing.

## Help

```console
$ wile help oscheck

## wile oscheck ##
Checks for system commands and reports their installed versions.
By default, only displays found commands.
Options:
  --all # report all commands including missing ones (exits 1 on missing)
Usage:
  wile oscheck [--all] # check system command versions
```

## How it works

`lib/wile/tasks/oscheck.rb:19-22`. It iterates `CommandVersion`
(`lib/wile/autoloads/command_version.rb`), which reads the TSV
into a command-to-probe map (`command_version.rb:14-20`). Each
probe is one of three kinds:

- a shell snippet, usually `<cmd> --version` — most rows;
- `:man` (28 rows, e.g. `ncal`, `kill`) — scrapes a version or a
  year from the last line of the command's man page;
- `:fish_plugin` (one row, `carlosjhr64/theme-local`) — reads the
  version from `~/.config/fish/fish_plugins`.

A string probe that yields no version falls back to the man page.
`CommandVersion#expected!` (`command_version.rb:29-31`) returns the
probed version or raises; it is test-only — the task itself reads
`cmd_ver[cmd]`, which returns nil on probe failure.

Each found command prints green with its version
(`command_found?`, `oscheck.rb:33-38`). Missing commands print nothing by
default. With `--all` they print red with `-`, and the task
exits 1 (`EX_FAIL`) if any are missing (`oscheck.rb:27-31`).
Without `--all` the task always exits 0: it is a report, not a
gate, unless you ask for the audit. See also the `OSCHECK`
section of the man page (`man/wile.md:535-556`).

## What each command is, and how to install it (Debian/Ubuntu)

The list mixes three things: commands Wile itself invokes,
commands invoked only by the test files Wile generates into new
projects, and commands that are just part of Carlos's
workstation inventory (checked, but no Wile code ever runs
them). The lists below say which is which, so you know what a
missing `-` really costs you. The full probe list is the TSV;
these lists cover only the rows the install story cares about.

### Invoked by Wile

- `fish` — the shell. Wile assumes fish, not bash. Used by the
  whole environment system below. Install: Ubuntu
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
  `./.config/fish` on arrival if present. Applies per-project env
  (`fish_user_paths bin .bin`, `RUBYLIB lib`, …). Install:
  `fisher install carlosjhr64/theme-local`.
- `tmux` — terminal multiplexer. Wile assumes the 11-pane layout
  defined in `.bin/pane`. Used by `.bin/pane`. Install:
  `sudo apt install tmux`.
- `colora` — Carlos's own gem
  ([carlosjhr64/colora](https://github.com/carlosjhr64/colora)):
  colorizes terminal output via Rouge's `Terminal256` formatter;
  color-codes git diff. Used by `wile todo` (`todo.rb:30`) and
  `.bin/pane`. Install: `gem install colora`.
- `pandoc` — document converter: generates `man/<project>.1` from
  `man/<project>.md`. Used by `wile update` (manpage target, when
  `man/<project>.md` exists; `lib/wile/autoloads/manpage.rb`).
  Install: `sudo apt install pandoc`.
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
  files (`launch_nvim`, `nvim.rb:37-45`). Install via
  [[bootstrap_install_neovim|Bootstrap-Install-Neovim]] — apt's
  `neovim` is too old for the workflow; see that page.
- `cat`, `clear`, `diff`, `grep`, `head`, `ls`,
  `md5sum`, `sort`, `tput`, `which` — base system
  utilities. Used by various tasks and refinements. Present on
  any reasonable Linux install (`coreutils`, `diffutils`, `grep`,
  `ncurses-bin`, `debianutils`).
- `man` — manual pages (probed by `man --version`, reporting e.g.
  2.12). Used for
  help-adjacent checks. Install: `sudo apt install man-db`.

### Invoked by generated projects, not by Wile itself

Wile's `mkdir` template ships test files that shell out to these, so they
matter when you run `wile test` inside a *generated* project — not for
Wile's own tasks. Dropping them from the probe list would break test
setup on fresh `wile mkdir` projects.

- `cucumber` — BDD test runner. Used by
  `cache/test/tc_cucumber_slow:11-16` (`test_cucumber`); the template also ships
  `cache/cucumber.yml` + `cache/features/`. Install:
  `gem install cucumber`.
- `ruby-parse` — Ruby AST inspector. Used by
  `cache/test/tc_lexicon:26`; provided by the `parser` gem.
  Install: `gem install parser`.

Note: `cache/Gemfile` — the template's Gemfile — declares only
`help_parser` (runtime) and `wile` (development), but these two gems are
not undeclared: both are runtime dependencies of Wile itself
(`wile.gemspec`: `cucumber ~> 12.0, >= 12.0.1`, `parser ~> 3.3,
>= 3.3.13`), so a generated project gets them transitively via
`gem 'wile'`.

### In the probe list, not invoked by Wile

A missing `-` here costs you nothing unless you personally use the tool.
These appear only in the TSV probe list — no code under `lib/`, `bin/`,
`.bin/`, or `cache/` ever runs them. That does *not* make them vestigial:
the probe list serves every project Wile helps maintain, not just
Wile's own requirements — `GET`, for instance, was added while Carlos
was working on a project that uses it (its probe is `GET -v`; the
prober appends `2>&1` because `GET` writes its version banner to
stderr).
(`kill` is a base-system command, only `:man`-probed, never invoked.)

- `GET` — HTTP client from `libwww-perl`. Install:
  `sudo apt install libwww-perl`.
- `ripper-tags` — ctags for Ruby. Install:
  `gem install ripper-tags`.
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

**No longer in this list: `tmuxinator`** (probed at TSV:238, and a
runtime dependency of wile itself, `wile.gemspec:166`, so it arrives
with the gem). An earlier version of this page listed it as
a removal candidate; that was wrong. The gem has a job — it maintains
tmux configurations, and Wile's workflow assumes a tmux session. The
real gap runs the other way: no tmuxinator configuration ships in the
repo or the `cache/` template, while `.bin/pane` and `.bin/panes`
presume an existing 11-pane session that nothing in the project
creates. See [[Technical Debt|Technical-Debt]].

## Examples

```console
$ wile oscheck
$ wile oscheck --all
```

## Gotchas

- There are no expected versions. A row reports the installed
  version, whatever it is; oscheck never says newer or older.
  Floors live only where a script hardcodes one (fish `>= 4.0`,
  `bin/bootstrap_fish:28`; fisher `>= 4.4`,
  `bin/bootstrap_fisher_plugins:29`) or in the gemspec
  (`ncal: 2019`, `wile.gemspec:173`).
- A command that exists but whose probe fails to parse a version reports
  missing with `-`, even though it's installed.
- Wile is Linux-only. The probes assume GNU userland (`--version`
  semantics, `man-db`, apt-style package names above); macOS/BSD will
  report noise.
- The task itself needs no install: from a fresh clone run
  `ruby -Ilib bin/wile oscheck`. (Plain `./bin/wile` only works once
  `RUBYLIB=lib` is set, which on Carlos's machine happens via
  `.config/fish` on `goto` arrival.)
- Possible TODOs (see [[Technical Debt|Technical-Debt]]): the task tells
  a fresh user *that* a row is missing, but not what to do about it — an
  install hint per probe-list entry, shown for missing rows, would
  close that gap; and the required vs workstation-inventory split in the
  lists above could be made explicit in the task's own output.
