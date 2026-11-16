# bootstrap_ruby_rbenv

Phase 1 of the fresh-machine install story: a Ruby script
(`bin/bootstrap_ruby_rbenv`) that guarantees the *project* Ruby via
rbenv. It is interactive throughout: every step asks, every prompt
defaults to No, and EOF/closed stdin declines cleanly instead of
hanging. Current as of upstream `35eaf60` (2026-11-15), version `0.5.261115`.

It is *not* a `wile` task — it can't be, since the project Ruby and
its gems aren't guaranteed to exist yet. The script itself is Ruby,
so it runs on whatever Ruby you already have — the bootstrap Ruby.
The policy floor for that bootstrap Ruby is 3.3: distinct from
Wile's own `>= 4.0` project Ruby and from the gemspec floors
(`help_parser >= 0`, `colorize >= 2.6`). The script itself enforces
no Ruby-version gate, so a sub-3.3 bootstrap Ruby gets no warning
from it — README's framing is "less than 4, just try it and see"
(Carlos's own system Ruby is 3.1, below the floor). The follow-on
phases are written in Ruby now that this script guarantees the
project Ruby: [[bootstrap_ruby_gems|Bootstrap-Ruby-Gems]] (landed)
and [[bootstrap_fish|Bootstrap-Fish]] (landed).

## Gates (up front, in this order)

- **Linux-only.** `uname -s != Linux` prints the detected OS and
  exits 69 (`EX_UNAVAILABLE`).
- **Run from a project root.** `.version` and `.ruby-version` must both
  exist and be non-empty, or it exits 66 (`EX_NOINPUT`). That means
  `--help` from outside a Wile project exits 66 too — by design.
- **Exit codes** (since 2026-10-22, upstream `2983a35`) are classified
  by cause: 64 usage, 66 missing project files, 69 unavailable
  prerequisite, 71 a command failed (apt, `git clone`, `rbenv
  install`), 78 configuration state (unsupported shell, shell not yet
  restarted, Ruby not on PATH at the end); declining a prompt exits 1.
  See [[Exit Codes|Exit-Codes]].
- **Flags only.** `-v`/`--version` prints `.version`; `-h`/`--help`
  prints usage. Any other argument prints `Error: Unknown argument(s): …`
  plus usage and exits 64 (`EX_USAGE`, Wile's convention). From a
  project root, a recognized flag anywhere wins first (`--help --bogus`
  still exits 0) — known residue, kept as-is. Outside a project root
  the root gate runs first, so `--help --bogus` there exits 66 like
  any other invocation.

## The preamble: gems for the bootstrap Ruby

The gates above run first; the preamble runs next, before
`lib/wile` is even loaded — because the phases below need gems
that may be missing. `REQUIRED_BOOTSTRAP_GEMS` is `help_parser`
and `colorize`. If either is missing from the *running*
bootstrap Ruby, the script offers a confirm-gated
`gem install --user-install` of the missing ones. Declining
exits 1; an install failure exits 71; after installing, each
gem is required, and a load failure exits 69. Decline and
failure here are not success — a user who goes on to the next
script anyway is not following instructions, and the failure
that follows is user error, not a script gap.

Only then does the script load `lib/wile` and run the four
phases.

## The four phases

1. **Build dependencies.** If `dpkg-query` and `apt-get` exist, each of
   the 12 required packages is checked and only the missing ones go to
   `sudo apt-get install` (confirm first; declining aborts with exit 1):
   `autoconf`, `build-essential`, `git`, `patch`, `rustc`,
   `libffi-dev`, `libgmp-dev`, `libncurses-dev`, `libreadline-dev`,
   `libssl-dev`, `libyaml-dev`, `zlib1g-dev`. Without apt, it prints the
   generic parts list and asks you to proceed on your word. Wording nit
   (known): the prompt calls them all "packages required to compile
   Ruby", but `git` is the script's own requirement (the clone/pull
   steps below).
2. **rbenv.** If not on PATH, it explains how Wile uses rbenv — the
   `.ruby-version` auto-switch, user-space gem installs without sudo,
   `wile gemcheck` scanning `~/.rbenv/versions`, `wile oscheck`
   reporting the installed rbenv version — then offers to clone
   `https://github.com/rbenv/rbenv.git` into `~/.rbenv` (skipped if
   `~/.rbenv/bin/rbenv` already exists but isn't on PATH). Your shell is
   detected from the parent process (`ps -p $PPID`), falling back to the
   `$SHELL` basename (bash|fish|zsh|ksh whitelist; anything else gets an
   error naming what was found plus the manual init lines). On confirm it
   runs `rbenv init <shell>` — modern rbenv writes the config itself —
   then exits **78** (`EX_CONFIG`) telling you to restart the shell
   and re-run: the bootstrap is not complete, and since 2026-10-22
   the exit code says so (this ending previously exited 0).
3. **ruby-build.** Located at `$(rbenv root)/plugins/ruby-build`; cloned
   if its `.git` is absent, otherwise it offers `git pull` to refresh the
   Ruby definitions — a failed pull just prints "proceeding anyway…" and
   continues.
4. **The Ruby itself.** Reads the version from `.ruby-version`; if
   `rbenv versions --bare` lacks it, offers `rbenv install` plus `rehash`.
   Sanity check: `` ruby -e 'print RUBY_VERSION' `` must equal that
   version, else it exits 78 (`EX_CONFIG`) with the fish/bash
   `rbenv init` lines (your shell's shims aren't initialized). On success: `Ruby verified: …`

## The postamble: gems for the target Ruby

After the four phases complete, the script does the same gem
check once more — this time in the *target* Ruby just
installed, read from `.ruby-version`. It probes each of
`help_parser` and `colorize` in that Ruby via
`Wile::Utilities.gem_installed?` — a `gem list -i` probe run
with `RBENV_VERSION` set to the target — and, if any are
missing, offers a confirm-gated `gem install` into the target
Ruby. Declining exits 1; an install failure exits 71; after a
successful install it runs `rbenv rehash` if rbenv is
available. Decline and failure are not success, as in the
preamble.

This is what closes the clean-gem-home gap for the documented
sequence: `lib/wile.rb` requires `colorize` at load, so
`bootstrap_ruby_gems` run standalone on a Ruby whose gem home
lacks `colorize` dies with a LoadError before its gates run.
The postamble prevents that for the rbenv-first sequence —
but only if you accept its prompt. Decline it, and the gems
phase will meet that LoadError next.

## Gotchas

- Nothing runs without your confirmation; the script aborts (exit 1)
  rather than forcing anything.
- README's INSTALL block runs it as `./bin/bootstrap_ruby_rbenv` right
  after `cd wile`.
- The full install sequence is shown in README's INSTALL
  block: this script, then `bootstrap_ruby_gems`,
  `bootstrap_fish`, `bootstrap_fisher_plugins`,
  `bootstrap_system_commands`, `bootstrap_install_neovim`,
  and a final `wile install`.

## Possible TODOs

- **Exit code on an incomplete bootstrap — landed (2026-10-22).**
  The rbenv-install path once exited 0 after telling you to restart
  the shell and re-run, even though the bootstrap hadn't completed.
  The exit-code pass fixed it family-wide: that ending now exits
  **78** (`EX_CONFIG`), reserving 0 for a verified completion, so
  callers can tell "done" from "restart and re-run". The
  `REQUIRED_PACKAGES` wording nit closed the same day (`bff6984`,
  `697a4da` — the wording was broadened, the single list kept). See
  [[Technical Debt|Technical-Debt]] for the one residue that remains:
  the `--help --bogus` flag corner, kept family-wide.
