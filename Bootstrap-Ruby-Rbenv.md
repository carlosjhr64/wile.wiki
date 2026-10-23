# bootstrap_ruby_rbenv

Phase 1 of the fresh-machine install story: a standalone bash script
(`bin/bootstrap_ruby_rbenv`) that guarantees a working Ruby via rbenv —
before anything Ruby-side can run. It is interactive throughout: every
step asks, every prompt defaults to No, and EOF/closed stdin declines
cleanly instead of hanging. Current as of upstream `697a4da` (2026-10-22).

It is *not* a `wile` task — it can't be, since Ruby isn't guaranteed to
exist yet. The follow-on phases are written in Ruby now that this script
guarantees one: [[bootstrap_ruby_gems|Bootstrap-Ruby-Gems]] (landed)
and [[bootstrap_fish|Bootstrap-Fish]] (landed) so far.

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
  plus usage and exits 64 (`EX_USAGE`, Wile's convention). A recognized
  flag anywhere wins first (`--help --bogus` still exits 0) — known
  residue, kept as-is.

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
   `wile gemcheck` scanning `~/.rbenv/versions`, `wile requirements`
   checking rbenv >= 1.3 — then offers to clone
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

## Gotchas

- Nothing runs without your confirmation; the script aborts (exit 1)
  rather than forcing anything.
- README's INSTALL block runs it as `./bin/bootstrap_ruby_rbenv` right
  after `cd wile`.
- The full install sequence is settled and shown in README's INSTALL
  block: this script, then `bootstrap_ruby_gems`,
  `bootstrap_fish`, `bootstrap_fisher_plugins` (the gems and plugins
  scripts still marked TODO there), and a final `wile install`.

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
