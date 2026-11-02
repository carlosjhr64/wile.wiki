# bootstrap_ruby_gems

Phase 2 of the fresh-machine install story: satisfy the project's gems.

**Status: landed** — upstream `a1b6e6c` (2026-10-21), preceded by
`3e7ed65` "Bundle update", the lockfile refresh the script itself
would produce. Current as of `5a1c812` (2026-11-01). It is a Ruby script, confirm-gated, and the README's INSTALL block no longer carries a `# TODO` marker on its line.

## Why it exists

Everything after this phase is Ruby that assumes the gems are present:
`bin/wile` loads `help_parser` (via the `HelpParser` autoload in `lib/wile.rb`) before anything else can happen,
and so does [[bootstrap_fish|Bootstrap-Fish]].
[[bootstrap_ruby_rbenv|Bootstrap-Ruby-Rbenv]] guarantees the Ruby itself
but installs none of the project's gems — and `wile install` can't fill
the gap later, because it installs with `gem install --local`, which
fetches nothing. This phase is the one that downloads.

## Gates (up front, in this order)

1. **Project root.** `.version`, `.ruby-version`, and `Gemfile` must
   all exist and be non-empty, else it exits **66** (`EX_NOINPUT`)
   with "run this from a Wile project's root directory." (HelpParser
   runs at load, *before* this gate, so `--help` outside a project
   root exits 0 — unlike the rbenv script, whose root gate runs
   first and makes `--help` outside a project root exit 66 by
   design.)
2. **Arguments.** `-h`/`--help` prints usage, `-v`/`--version` prints
   `.version`; anything else unknown exits **64**. A recognized flag
   anywhere wins first, so `--help --bogus` exits 0 — the known
   bootstrap-flags residue, kept family-wide.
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
   **78** (`EX_CONFIG`), naming expected vs. found, in the
   established shape.

Exit codes are classified by cause since 2026-10-22 (upstream
`2983a35`); see [[Exit Codes|Exit-Codes]]. Declining the confirm
prompt exits 1.

No Linux gate — deliberately. This script never leaves Ruby-land:
`gem` and `bundle` behave the same on any OS with an rbenv Ruby, and
as a standalone script it is fine anywhere. Gates mirror what a script
actually depends on, not family uniformity. (Carlos's decision,
2026-10-21.)

## What it does

After one confirm prompt (default No; `y`/`yes`, any case; EOF
declines cleanly):

1. `gem update bundler` — an *upgrade*, not an install: Ruby 4.0.7
   already ships bundler as a default gem (4.0.20).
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
prompt (declining exits 1). Decline it, and this LoadError is
what you will meet next.

Verified on the VM (2026-10-21): every gate aborts before the
prompt when it should — wrong `.ruby-version`, right version under a
wrong rbenv root, missing rbenv, missing project files — and a real
end-to-end run in a copy of the repo upgraded bundler
4.0.20 → 4.0.23, updated the bundle, and left `help_parser` loading
under `bundle exec`.

## Possible TODOs (review findings, 2026-10-21)

- **No end verification — landed in `e47fd7e` (2026-10-22).** The
  design called for proving, at the end, that the gems the next
  phases need actually load — `help_parser` above all — following
  the pattern [[bootstrap_ruby_rbenv|Bootstrap-Ruby-Rbenv]] set with
  its "Ruby verified" check. `verify_gems!` now does exactly that:
  after `rbenv rehash`, it runs the resolved Ruby with
  `-rbundler/setup -rhelp_parser` as a child, and any failure exits
  **69** (`EX_UNAVAILABLE`) instead of printing "setup complete".
  One nit survives, take-or-leave: on that failure path the child
  prints Bundler's ~20-line `GemNotFound` backtrace to stderr;
  `err: File::NULL` on the child call would silence it.
- **`.version` is read but not guarded — closed in `3591e3f`.**
  `--version` does `File.read('.version')`, but `.version` was
  not one of the project-root files checked in gate 1, so in a
  directory with `.ruby-version` and `Gemfile` but no `.version`,
  `--version` died with an `Errno::ENOENT` backtrace instead of
  the clean root-directory abort. `3591e3f` added `.version` to
  `ROOT_FILES`; verified fixed the same day (clean abort; the root
  abort exits 66 since the 2026-10-22 exit-code pass).

## Known side effect, accepted

`Gemfile.lock` is tracked, so `bundle update --all` dirties the tree
whenever a version moves. That interacts with `wile install`'s
clean-tree gate at the end of the sequence; in the
clone-is-the-configuration model, the updated lockfile is the user's
to commit. See [[Technical Debt|Technical-Debt]].
