# bootstrap_ruby_gems

Phase 2 of the fresh-machine install story: satisfy the project's
gems. See [[Install]] for the sequence.

## Why it exists

Everything after this phase is Ruby that assumes the gems are present:
`bin/wile` loads `help_parser` (via the `HelpParser` autoload in
`lib/wile.rb`) before anything else can happen,
and so does [[bootstrap_fish|Bootstrap-Fish]].
[[bootstrap_ruby_rbenv|Bootstrap-Ruby-Rbenv]] guarantees the Ruby itself
but installs only `help_parser` and `colorize` (what the bootstrap
scripts themselves need), not the rest of the project's gems — and
`wile install` can't fill the gap later, because it installs with
`gem install --local`, which fetches nothing. This phase is the one
that downloads.

## Gates (up front, in this order)

1. **Arguments.** `-h`/`--help` prints usage, `-v`/`--version` prints
   `Wile::VERSION`; anything else unknown exits **64**. A recognized
   flag anywhere wins first, so `--help --bogus` exits 0. (HelpParser
   runs at load, *before* the root gate, so `--help` outside a project
   root exits 0 — unlike the rbenv script, whose root gate runs
   first and makes `--help` outside a project root exit 66 by
   design.)
2. **Project root.** `.version`, `.ruby-version`, and `Gemfile` must
   all exist, else it exits **66** (`EX_NOINPUT`)
   with "run this from a Wile project's root directory."
3. **`verify_rbenv!`.** `~/.rbenv/bin/rbenv` must be executable *and*
   `rbenv` must resolve in `PATH`; otherwise it exits **69**
   (`EX_UNAVAILABLE`) with run-`./bin/bootstrap_ruby_rbenv`-first and
   re-run. On success it prints the `rbenv --version`.
4. **`verify_ruby_project_version!`.** The running Ruby must match
   `.ruby-version` exactly **and** `RbConfig.ruby` must sit under
   `` `rbenv root`/versions/<expected>/ `` — the resolved root, not a
   hard-coded path, and not version equality alone (a system Ruby of
   the same version fails this probe, as it should: gems are cached
   per rbenv version, `~/.rbenv/versions/<ver>/…`, and a run under the
   wrong Ruby builds a cache nothing will ever use). A mismatch exits
   **78** (`EX_CONFIG`), naming expected vs. found.

No Linux gate — deliberately. This script never leaves Ruby-land:
`gem` and `bundle` behave the same on any OS with an rbenv Ruby.
Gates mirror what a script actually depends on, not family
uniformity.

## Exit codes

Exit codes are classified by cause: 64 usage, 66 missing project
files, 69 unavailable prerequisite (rbenv missing, or the gems
don't load after the update), 71 a command failed (`gem update`,
`bundle update`, `rbenv rehash`), 78 configuration state (the
running Ruby is not the project Ruby). Declining the confirm
prompt exits 2 (`EX_NO`). See
[[Exit Codes|Exit-Codes]] and [[Wile Sysexits|Wile-Sysexits]].

## What it does

After one confirm prompt (default No; `y`/`yes`, any case; EOF
declines cleanly):

1. `gem update bundler` — an *upgrade*, not an install: bundler
   already ships as a default gem with the project Ruby.
2. `bundle update --all` — not `install`: a fresh clone has no
   lockfile commitments to honour, so resolve everything to the
   newest the Gemfile allows.
3. `rbenv rehash` — so the new gem executables get their shims.
4. `verify_gems!` — runs the resolved Ruby with
   `-rbundler/setup -rhelp_parser` as a child, proving the gems
   the next phases need actually load.

Failures in steps 1–3 exit **71** (`EX_OSERR`) with the command
named; there is no rehash or success line after a failure. A
failure in step 4 exits **69** (`EX_UNAVAILABLE`) instead of
printing "setup complete". Success prints
"Ruby gems setup complete for Ruby *version*."

Clean-gem-home caveat: `lib/wile.rb` requires `colorize` at
load, so this script run standalone on a Ruby whose gem home
lacks `colorize` dies with a LoadError before its gates run.
In the documented sequence the rbenv postamble installs
`colorize` into the target Ruby — but only if you accept its
prompt (declining exits 2). Decline it, and this LoadError is
what you will meet next.

## Known side effect, accepted

`Gemfile.lock` is tracked, so `bundle update --all` dirties the tree
whenever a version moves. That interacts with `wile install`'s
clean-tree gate at the end of the sequence; in the
clone-is-the-configuration model, the updated lockfile is the user's
to commit.
