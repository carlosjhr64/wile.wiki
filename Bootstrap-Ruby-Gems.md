# bootstrap_ruby_gems

Phase 2 of the fresh-machine install story: satisfy the project's gems.

**Status: planned — this script does not exist yet.** README's INSTALL
block lists it with a `# TODO`. This page records the agreed design
(2026-10-21) so the implementation has a spec to be reviewed against.

## Why it exists

Everything after this phase is Ruby that assumes the gems are present:
`bin/wile` does `require 'help_parser'` before anything else can happen,
and so does [[bootstrap_fish|Bootstrap-Fish]].
[[bootstrap_ruby_rbenv|Bootstrap-Ruby-Rbenv]] guarantees the Ruby itself
but installs none of the project's gems — and `wile install` can't fill
the gap later, because it installs with `gem install --local`, which
fetches nothing. This phase is the one that downloads.

## The agreed design

- **Steps:** `gem install bundler`, then `bundle update --all` in the
  project root.
  - "Install bundler" is really *upgrade* bundler: Ruby 4.0.7 already
    ships bundler as a default gem (4.0.20), so the end check must
    confirm `bundle -v` actually moved — default-gem shadowing is the
    classic way this silently no-ops.
  - `bundle update --all`, not `install`: a fresh clone has no
    lockfile commitments to honour, so resolve everything to the
    newest the Gemfile allows.
- **Gate — the right Ruby, first.** Before anything downloads, the
  running Ruby's version must match `./.ruby-version` exactly, and the
  running Ruby should be the rbenv one. Gems are cached per Ruby
  version (`~/.rbenv/versions/<ver>/…`): a run under the wrong Ruby
  spends the whole download building a cache nothing will ever use,
  and the right Ruby still has no gems afterwards. The abort follows
  the established shape — expected vs. found, run
  `./bin/bootstrap_ruby_rbenv` first, then re-run.
- **No Linux gate — deliberately.** Unlike the rbenv and fish phases,
  this script never leaves Ruby-land: `gem` and `bundle` behave the
  same on any OS with an rbenv Ruby, and as a standalone script it is
  fine anywhere. Gates mirror what a script actually depends on, not
  family uniformity. (Carlos's decision, 2026-10-21.)
- **End verification**, following the pattern
  [[bootstrap_ruby_rbenv|Bootstrap-Ruby-Rbenv]] set with its
  "Ruby verified" check: prove the gems the next phases need actually
  load — `help_parser` above all — and report the bundler version.
  Non-zero exit if the update or the check fails.
- **Known side effect, accepted:** `Gemfile.lock` is tracked, so
  `bundle update --all` dirties the tree whenever a version moves.
  That interacts with `wile install`'s clean-tree gate at the end of
  the sequence; in the clone-is-the-configuration model, the updated
  lockfile is the user's to commit. See
  [[Technical Debt|Technical-Debt]].
