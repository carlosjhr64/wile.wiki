# bootstrap_linux

Phase 5 of the fresh-machine install story: the Linux system tools
the workflow shells out to — the layer the README's INSTALL block
currently holds open as `# TODO more bootstraping to be determined`.

**Status: planned** — this page is the design spec, drafted
2026-10-21. The script has not been written yet. (Working name
`bin/bootstrap_linux`; naming is Carlos's call, as with the earlier
renames.)

## Why it exists

With [[bootstrap_ruby_rbenv|Bootstrap-Ruby-Rbenv]] (Ruby),
[[bootstrap_ruby_gems|Bootstrap-Ruby-Gems]] (gems),
[[bootstrap_fish|Bootstrap-Fish]] (the shell), and
[[bootstrap_fisher_plugins|Bootstrap-Fisher-Plugins]] (the plugins)
landed, every `wile requirements` row they cover is accounted for.
What remains uncovered is a short list of system tools — each one
actually invoked by Wile or by the template's pane scripts, none of
them installed by any earlier phase:

| Command | Invoked by | apt package | `wile requirements` expects |
|---|---|---|---|
| `tmux` | `.bin/pane`, `.bin/panes` (and their `cache/` copies) | `tmux` | ≥ 3.3 |
| `ncal` | `.bin/pane` (the calendar pane) | `ncal` | man-page year ≥ 2019 |
| `nvim` | the `wile nvim` task (`lib/wile/tasks/nvim.rb`), `.bin/pane` | `neovim` | ≥ 0.12 |
| `colordiff` | `wile dictionary`, `wile lexicon`, `wile compare`; `cache/test/tc_dictionary`, `cache/test/tc_lexicon` | `colordiff` | ≥ 3.8 |

(Expected versions are the `CommandVersion::COMMAND_VERSION`
entries, `lib/wile/autoloads/command_version.rb`. Note `ncal`'s
probe is the `:man` kind — it reads the year off the man page, so
there is no `ncal --version` number to compare.)

## Out of scope, deliberately

- **The base system.** The remaining requirements rows — `bash`,
  `cat`, `clear`, `diff`, `egrep`, `grep`, `head`, `kill`, `ls`,
  `man`, `md5sum`, `sort`, `tput`, `tr`, `which` — are coreutils,
  grep, diffutils, man-db, ncurses, and friends: what any sensible
  Linux already has. This phase assumes them, the same assumption
  [[bootstrap_ruby_rbenv|Bootstrap-Ruby-Rbenv]] makes; if one is
  genuinely missing, `wile requirements` shows it and the distro's
  base install is the fix, not this script.
- **The registry-only rows.** `COMMAND_VERSION` is a version-probe
  registry serving every project Wile helps maintain, not just
  Wile's own requirements (Carlos's reframing, 2026-10-22 — see
  [[Technical Debt|Technical-Debt]]). Rows like `GET`,
  `ripper-tags`, `stree`, `todo.sh`, and `xdg-open` are never
  invoked by Wile or its template; they belong to other projects.
  This script installs only what Wile and the template actually
  invoke — it does not install things just to turn rows green.
- **`tmuxinator`** — a Ruby gem, not an apt package, so it does
  not belong to this phase. It has its own gap; see below.

## The proposed design

- **Form:** a Ruby script in the family idiom (HelpParser CLI,
  project-root guard including `.version` from day one, unknown
  arguments exit 64, confirm prompts default No, and the family's
  exit codes as landed 2026-10-22: 66 wrong root, 69 prerequisite
  unavailable, 71 a command failed, decline exits 1). The constraint
  that forced [[bootstrap_ruby_rbenv|Bootstrap-Ruby-Rbenv]] to be
  bash — it runs before Ruby exists — does not apply here: this
  phase runs last, so Ruby and `help_parser` are guaranteed
  present.
- **A Linux gate is correct here** — the mirror image of the
  no-Linux-gate decisions for the gems and fisher phases. This
  script's whole job is apt/dpkg work on a Debian-family Linux,
  so like the rbenv script it gates on exactly what it needs:
  Linux, with `apt-get` and `dpkg-query` present, aborting
  otherwise. For users on other Linux systems the table above is
  the *what*; translating it to their package manager is theirs
  (Wile supports the methods its author's system runs —
  `apt-get`).
- **Install only what's missing,** following the rbenv script's
  established pattern: a `dpkg-query` pre-check per package, one
  confirm prompt naming the missing set, then
  `sudo apt-get update` and `sudo apt-get install -y` of the
  missing packages only. Packages already present are reported
  and left alone — no upgrade sweep; the system's apt state
  belongs to the user. Any failure aborts with the step named;
  no success line after a failure.
- **Version floors may be hardcoded at first.** This spec
  originally required the floors to come from the requirements
  table, minting no new constants. Carlos superseded that clause
  on 2026-10-22: `bootstrap_linux` may be implemented with
  hardcoded floors, and single-sourcing its floors joins the
  deferred [[Technical Debt|Technical-Debt]] single-sourcing work
  (best done after a full code review). One grounding fact for
  whichever way it lands: the sibling scripts'
  `require_relative '../lib/wile'` only *registers* the autoloads
  — reading `COMMAND_VERSION` takes a direct
  `require_relative '../lib/wile/autoloads/command_version'`.
- **`nvim` gets the `bootstrap_fish` treatment.** apt cannot
  currently satisfy the ≥ 0.12 floor: Debian 12 (bookworm) ships
  neovim 0.7.2, Ubuntu 24.04 ships 0.9.5. Installing either would
  leave the row red, so — mirroring `bootstrap_fish`'s
  `apt_fish_available?` pre-check — the spec is: check the apt
  candidate against the floor first; if the candidate is new
  enough, install `neovim` with the rest; if it is not, skip it
  in the apt batch and print manual instructions instead (the
  upstream release tarball/AppImage from the Neovim GitHub
  releases, unpacked under `/usr/local` or `~/.local`). The
  check is against the candidate, not a distro list, so the apt
  path takes over by itself whenever a distro catches up.
- **End verification with requirements' own probes.** Unlike the
  fisher plugins — where the successful install *is* the
  verification, there being no standard to probe — every tool
  here offers a version to read, so the script finishes by
  re-probing all four (`tmux -V`, `nvim --version`,
  `colordiff --version`, `ncal` via the `:man` year) and
  reporting found vs. expected for each. A green script means
  green requirements rows.

## The tmuxinator gap (open decision)

Noted by Carlos, 2026-10-21: the `tmuxinator` gem was missed by
the gems phase — and the miss is structural. Its only occurrence
in the entire repo is the requirements probe itself
(`command_version.rb:42`); it is in neither the `Gemfile` nor
`wile.gemspec`, so the bundle-driven
[[bootstrap_ruby_gems|Bootstrap-Ruby-Gems]] can never install it.
Two possible homes, undecided:

- **In the gems phase:** `bootstrap_ruby_gems` gains a post-bundle
  `gem install tmuxinator` step (confirm-gated like the rest).
  Turns the row green on a fresh machine.
- **Deferred until it has something to run:** nothing in Wile
  invokes `tmuxinator`, and there is still no tmuxinator
  configuration for it to run — installing the gem alone delivers
  nothing functional. On this view the install belongs with the
  missing-configuration work (see
  [[Technical Debt|Technical-Debt]], "The tmuxinator configuration
  is missing"), landing when the config does.

## On landing

- README's INSTALL block: the script takes the
  `# TODO more bootstraping to be determined` slot, between
  `./bin/bootstrap_fisher_plugins` and `wile install`.
- This page is rewritten to record the landed script and its
  review, like its siblings were.
