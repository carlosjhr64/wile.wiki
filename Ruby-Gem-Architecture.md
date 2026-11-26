# Ruby Gem Architecture

A gem is three things bundled together: code, a manifest, and a
contract with its users. The manifest is the gemspec. The code is
what you promise to keep stable. Everything else, tests, docs,
executables, and release tooling, exists to protect that promise.

This page states the conventional best practices for a Ruby gem's
architecture. For how Wile itself does it — where it follows them
and where it deliberately drifts — see
[[Wile Architecture|Wile-Architecture]].

## The conventional layout

```
my_gem/
  lib/my_gem.rb
  lib/my_gem/version.rb
  lib/my_gem/client.rb
  lib/my_gem/errors.rb
  bin/my_gem
  test/ or spec/
    test_helper.rb (or spec_helper.rb)
  README.md
  CHANGELOG.md
  LICENSE.txt
  my_gem.gemspec
```

`lib/my_gem.rb` is the entry point. It defines the public
namespace and loads, or registers for lazy loading, the rest.
Files under `lib/my_gem/` stay namespaced under `MyGem`, so they
do not collide with other gems.

## Best practices

### The gemspec is a manifest, not application code

The gemspec should be readable without loading the whole library.
That is why the usual pattern is a tiny, dependency-free
`version.rb` defining `MyGem::VERSION`, which the gemspec
requires. If the gemspec has to boot the library to find its own
version, files, or dependencies, the build becomes fragile.

The gemspec should also carry the metadata tools and humans use
to find the project: name, version, homepage, author, license
identifier, and, where they exist, source code, changelog, and
bug tracker URIs. Its file list should be generated from version
control rather than hand-maintained, so a moved file does not
silently disappear from the built gem.

### The entry point loads, it does not fix the environment

`bin/my_gem` should normally just require the gem and hand off
to its runner. It should not manipulate `$LOAD_PATH` to make
development work. In development that job belongs to Bundler or
`-Ilib`; in production it belongs to RubyGems. A gem that fixes
its own load path inside `lib/` is papering over an environment
problem in the wrong place.

For larger gems, autoloading or a loader like Zeitwerk keeps
startup fast and file organization predictable: one constant per
file, with matching names and paths. For smaller gems, explicit
requires are simpler and easier to reason about. Either is fine;
mixing both without a rule is where confusion starts.

### The library and the executable are separate concerns

A gem that is both a library and a command line tool should keep
those concerns separate. The library should raise errors, return
values, and know nothing about stdout, exit codes, or argument
parsing. The executable should be thin: parse arguments, call
the library, print human-friendly output, and translate
exceptions into exit codes. See [[Wile Sysexits|Wile-Sysexits]]
for one vocabulary for that translation.

When those layers mix, the library becomes hard to test and hard
to reuse, and the CLI becomes hard to change without breaking
programmatic users.

### One version source, and a version that means something

Version in one place only. Semantic versioning is the usual
contract: patch for bug fixes, minor for backward-compatible
features, major for breaking changes. See
[[Semantic Versions|Semantic-Versions]].

Changing the version string without changing behaviour, or
changing behaviour without changing the version, breaks trust
faster than almost anything else.

### Dependencies are a liability, not a feature list

Keep runtime dependencies as small as possible. Every dependency
is code you did not write, but whose breakage you will own. Use
pessimistic constraints like `~> 2.1` rather than exact pins for
runtime dependencies, so users can get patch fixes without a new
release from you. Put development tools, test frameworks, and
linters in development dependencies or the Gemfile, not in the
runtime list: users installing the gem should not pay for the
test suite. Declare `required_ruby_version` honestly, and test
against the oldest Ruby claimed, not just the newest one run.

Do not depend on a gem just for one trivial helper if the
standard library already does it well.

### A small public surface, no global side effects

Expose a few well-named entry points, a configuration object
rather than scattered globals, and a clear error hierarchy, for
example `MyGem::Error` with subclasses, rather than raising
generic `RuntimeError` everywhere.

Avoid monkey-patching core classes or other libraries. If an
extension is needed, do it in a clearly marked, opt-in
refinement or module, not as a side effect of requiring the gem.
Avoid global mutable state. If configuration is needed, prefer
an explicit object the caller passes in, or a single documented
configuration block, over hidden class variables that change
behaviour from a distance.

### Tests, docs, and release protect the contract

Tests belong in the repository but not in the shipped gem,
unless they are part of the product. Test the public API rather
than private internals, and include the awkward cases: bad
input, missing files, network failure, empty results.

The README should answer, in order: what this is, how to
install it, how to use it in five minutes, and where to go for
detail. Detailed API docs belong in guides or generated docs,
not crammed into the README. A changelog is human-written, per
release, and user-facing; a git log is not a substitute for it.
See [[Changelog|Changelog]] and
[[GitHub Releases|GitHub-Releases]].

For release, the checklist is short but worth automating:
version bumped in one place, changelog updated, tests and
linters green, `gem build` succeeding from a clean checkout,
and the gem pushed with MFA enabled or, better, trusted
publishing from CI.

### Shared test setup lives in test_helper.rb

Every test file should require one shared helper, and that
helper should have the name a newcomer will look for:
`test/test_helper.rb` for Minitest and Test::Unit,
`spec/spec_helper.rb` for RSpec. The helper owns everything
the tests share: the framework require, the load path and the
library require, global test configuration, and shared helper
modules. Small auxiliary libraries can live directly in it;
larger ones belong under `test/support/` (or `spec/support/`),
required from the helper, so each test file still has exactly
one require and never reaches for a support file on its own.

"Canonical" here needs one qualification: no RubyGems
specification mandates the name. It is a de facto standard,
established by Bundler's scaffold — `bundle gem
--test=minitest` and `--test=test-unit` both generate
`test/test_helper.rb`, and the generated test file requires
it — and by framework practice since. A bespoke name works
mechanically, but it is discoverable only by reading the
tree, and repeating the setup in each test file is how the
files drift apart: one gains a require the others lack, and
the suite starts depending on which file ran first.
