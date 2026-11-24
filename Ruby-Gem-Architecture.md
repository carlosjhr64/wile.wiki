# Ruby Gem Architecture

A gem is three things bundled together: code, a manifest, and a
contract with its users. The manifest is the gemspec. The code is
what you promise to keep stable. Everything else, tests, docs,
executables, and release tooling, exists to protect that promise.

This page states the conventional best practices first, then how
Wile deliberately drifts from them, then the goal architecture
Wile is moving toward. A drift listed here is not, by itself, a
defect. Some drifts are the design. Where a point is still
undecided, it is marked as such.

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

Wile follows this since `310ad44` (in Wile `5a1c812`):
`test/test_module.rb` was renamed to `test/test_helper.rb`,
and the setup every runner used to repeat — the Encoding
line, `test/unit`, `colorize`, the colour gate — moved into
it, along with the shared helper modules it already held.
Every `tc_*` runner in `test/` and in the template
`cache/test/` now begins with a single
`require_relative 'test_helper'`. The `require_relative`
form, rather than the scaffold's plain `require
'test_helper'`, is Wile's: its runners are executed directly,
not through a task that puts `test/` on the load path.

## How Wile drifts, deliberately

Wile follows the conventional shape where that shape serves a
task dispatcher, and drifts where the dispatcher role, the
living template, or its own rules require something else.

- **Wile is an application, not a reusable library.** There is
  no documented public API beyond its CLI tasks. Judging it for
  lacking a library surface misses the point: its consumers are
  the projects it manages, not other gems requiring it.
- **The clone is the configuration.** There is no
  configuration file and no general-purpose configuration
  object. The `cache/` template plus the code itself are meant
  to be edited and installed locally. That inverts the usual
  advice to keep configuration separate from code, but it is
  the stated design.
- **The template ships inside the gem.** The gemspec file list
  is long because `cache/` is the product: scaffold files,
  template tests, hooks, and dotfiles. A conventional gem would
  look bloated here; Wile would be useless without that
  payload. Only `wile` is listed as an executable. The
  `bin/bootstrap_*` scripts are install tooling, excluded from
  the gem by `.gemignore`, as are `Gemfile`, `test/`, and
  `features/`.
- **The version source is `.version`, not `version.rb`.**
  `Info#version` reads `.version` directly
  (`lib/wile/autoloads/info.rb:47-49`). `lib/wile.rb` does *not*
  read it: `Wile::VERSION` (`lib/wile.rb:28`) is a propagated
  literal copy, as is the gemspec's version, both kept in sync by
  `wile bump` (which rewrites `.version` and substitutes the
  version into `lib/<project>.rb`, the README, and the gemspec)
  and `wile update gemspec`, not read dynamically from `.version`
  at build time. That propagation is a known lag point: any copy
  can trail the version until the next update run — including
  `Wile::VERSION` itself, which is what `wile --version` reports.
- **The version is not SemVer.** `wile bump` stamps the third
  segment with the date, `YYMMDD`, giving versions like
  `0.2.261026` (example; Wile's current version at this writing
  is `0.7.261121`). Major and minor still move, but the third
  segment is a build date, not a patch counter.
- **The toolchain is a runtime dependency.** The gemspec has
  ten runtime dependencies and zero development dependencies,
  including `cucumber`, `reek`, `rubocop`, and `test-unit`.
  Normally those would be development-only, but Wile runs them
  against other projects, so for its dispatcher role they are
  runtime needs.
- **System requirements are a probe registry.** The gemspec
  `requirements` list includes tools such as `git`, `tmux`,
  and `rbenv`. That list serves every project Wile helps
  maintain, not just Wile itself, so registry membership does
  not mean Wile strictly needs each row.
- **The Ruby floor lives in `.ruby-version-floor`.**
  The file holds the floor — `4.0.0` in Wile itself —
  and `Gemspec#ruby_floor`
  (`lib/wile/autoloads/gemspec.rb:135-150`, verified at
  Wile `35eaf60`) reads it when generating the gemspec.
  A three-part floor writes `s.required_ruby_version =
  '~> 4.0', '>= 4.0.0'`; a two-part floor writes just
  `~> 4.0`. Without the file, the old major-only
  fallback returns: `~> 4.0` for any Ruby `4.*.*`, which
  claims the gem runs on every 4.x even when it was only
  developed and tested on one of them. To raise the
  floor, edit the root `.ruby-version-floor` — new
  projects inherit their copy from the template
  (`cache/.ruby-version-floor`). Unlike a hand edit to
  the generated gemspec, the file survives `wile update
  gemspec`, because regeneration reads it. Keep the file
  well-formed: an empty or malformed file raises `DATAERR: Invalid
  .ruby-version-floor: ...` instead of writing a requirement — the
  file's presence shows intent, so it errors rather than proceeding
  with an unintended version (Carlos, 2026-11-24).
  To test the floor, develop on the Ruby in
  `.ruby-version`, then run the suite under the floor
  Ruby — with the floor at `4.0.0`, for example:
  `RBENV_VERSION=4.0.0 bundle install`, then
  `RBENV_VERSION=4.0.0 wile test` (that Ruby must be
  installed under rbenv). If the tests fully cover the
  gem, passing there verifies the gem works on the floor
  version, not just on the development Ruby. The other
  two requirement kinds do not have this trap: runtime
  gems are written as `s.add_runtime_dependency 'name',
  '~> major.minor', '>= installed'` from the versions
  actually installed and scraped, so those constraints
  resolve against versions that exist in RubyGems; and
  the system tools go in as plain `s.requirements <<
  'name: version'` strings, which RubyGems records but
  does not enforce at install — they tell the installer
  what the gem was tested with, and a missing or older
  tool does not break the install.
- **The license lives in the README, not in `LICENSE.txt`.**
  The full MIT text is the final section of `README.md`, and
  the same text is embedded in the template
  `cache/README.md.erb`. The gemspec declares `MIT` only. The
  section does not currently bloat the README: it is 26 lines
  (229-254) of a 255-line file.
- **`History.txt` is not a changelog.** `Project.archive`
  moves a built gem into `pkg/` and appends only version,
  timestamp, and md5sum to `History.txt`. It records no
  description of changes. The changelog lives in the wiki, as
  [[Changelog|Changelog]], and as of 2026-10-27 it has no
  entries, because no version of Wile has been published or
  released yet.
- **Linux, fish, and tmux only, by design.** That is a
  deliberate scope narrowing, not a portability gap. Other
  platforms get the generic what-to-do, not a supported path.
  Methods follow the system Wile's author runs, Debian-family
  `apt-get`, rather than every Linux flavour.

Current notes, not design points: as of Wile `35eaf60`, the gemspec
still has no `metadata` block, so no `source_code_uri`,
`changelog_uri`, or `bug_tracker_uri`, even though the README
links to GitHub and to releases. The gemspec date can also lag
the version date until the next `wile update gemspec` run.

## The intended goal architecture

This is the direction stated 2026-10-27, in progress. Most of
it already matches Wile's current layout; points still to be
worked out are marked below.

```
bin/<project>
  Handles the option-parsing effects.
  Keeps a minimal require. Currently just one in bin/wile.

lib/<project>.rb
  Entry manifest: defines the namespace and version, and
  the core libraries the project always needs. It does
  not have to load every library; features load on
  demand, and tasks load on dispatch.

lib/<project>/requires.rb
  The list of required local libraries, loaded by Run.

lib/<project>/run.rb
  Holds Run, called as Run.new from bin/<project>.
  A pattern used in other projects as well.

lib/<project>/autoloads/
  On-demand additional features, not core files.
  Implicitly autoloaded when a constant is first referenced.

lib/<project>/tasks/
  Almost like autoloads, but not implicitly autoloaded.
  The registry knows a task by its filename, and Run
  explicitly requires that one task file when dispatching
  to it.
```

### Public and internal libraries

Like a Ruby class has public and private methods, a project
has public and internal libraries. The distinction is about
what is meant to be available outside the project's core, not
about where a file happens to live.

- Public: a library intended for use outside the core. In
  Wile, `Wile::Sysexits` is the example. Its constants are a
  vocabulary other code, including the bootstrap scripts and
  tasks, can use, and its exit codes are observable from
  outside the process.
- Internal: a library that is machinery, not meant to provide
  public access. In Wile, `Wile::Tasks` is the example. Only
  `Run` instantiates it to dispatch a command; its task
  methods are commands, not a library API to depend on.

This is a design classification, not yet a Ruby enforcement
mechanism. Ruby does not hide a module merely because it is
called internal. The point of naming it is to say which
libraries carry a promise to outside users, and which may
change as internal machinery without that promise.

### Where libraries are loaded

The loading rule, stated 2026-10-27, is to limit the locations
where libraries are loaded, so `require` statements are not
sprinkled all over the place:

- Any external library should be stated in
  `lib/<project>.rb`.
- Anything else must be loaded in `lib/<project>/run.rb`,
  and may only load internal libraries.

In other words, there are two loading locations to check:
external libraries in the entry manifest, internal libraries
in `Run`. A task file, an autoload file, or any other feature
file should not introduce its own external require, and should
not become a third loading location.

Current tensions at Wile `35eaf60`, recorded here rather than
resolved, because the changes to meet this rule are still to
be made. Two tensions from the `00fff62` snapshot are now
resolved and are not repeated here: the bootstrap scripts no
longer pre-load `utilities`, and `bin/bootstrap_install_neovim`
no longer requires `digest` and `tmpdir` directly, nor
`bin/bootstrap_ruby_gems` `rbconfig` — all six install scripts, plus `maint_generate_cons`, do a single `require_relative '../lib/wile'` (with the one exception below — and `maint_generate_cons` additionally requires `zlib` directly at its line 6, a further direct require outside `lib/wile.rb` / `run.rb` that the tensions list should record), and `lib/wile.rb` carries `tmpdir`, the `Digest`
autoload, and the `RbConfig` autoload:

- `bin/bootstrap_ruby_rbenv`'s preamble does a dynamic
  `require gem_name` (`bin/bootstrap_ruby_rbenv:79`) for
  `help_parser` and `colorize` before its
  `require_relative '../lib/wile'`. That is a third loading
  location outside `lib/wile.rb` / `run.rb`, forced by the
  preamble's job — the main script needs those gems before
  `lib/wile.rb` can load `colorize` — but it is a loading
  location all the same.
- `lib/wile.rb` itself autoloads internal modules (`Run`,
  `Sysexits`, `Utilities`, `UtilitiesRefinements`,
  `WileRefinements`) as well as external ones. Whether those
  core internal autoload registrations
  count as loading in `lib/wile.rb`, or as an exception for
  the entry point that must start `Run`, is part of the
  change to be worked out, not settled here.
- No task or autoload file currently has a real `require`
  statement; the only `require` mentions there are comments
  and scrape patterns. That part already fits the rule.

In Wile today, that shape is already visible: `bin/wile` requires only `../lib/wile` (via `require_relative`) and hands the parsed options to
`Wile::Run`; `lib/wile.rb` is the entry manifest, with stdlib
autoloads (including `RbConfig`), an autoloaded `HelpParser`, an eager `colorize`
require, and autoload entries for `Run`, `Sysexits`, `Utilities`,
`UtilitiesRefinements`, and `WileRefinements`; `lib/wile/run.rb`
holds `Run` together with `Wile.autoloads` and the task dispatch; and
`lib/wile/tasks/` files reopen `Wile::Tasks` with one task
method each, loaded only on dispatch.

Decided 2026-10-27: `lib/wile/requires.rb` is kept, and it
is to be considered as a list of required local libraries
being loaded by `Wile::Run`, so it is OK as it stands. It
stays loaded from `Run#initialize`, which loads the local
libraries (`help`, `usage`, `tasks`) before dispatch. That
is the internal-loading side of the rule above, not a move
into `lib/wile.rb`.

The through-line, and the point of the
[[Developers Trilemma|Developers-Trilemma]] discussion, is
that loading is a budget: core stays small and always present,
features load on demand, and tasks load only when commanded.
Nothing in the goal architecture changes that budget; it names
where each kind of file belongs in it.

Current as of Wile `0.7.261121` (`05aa1c8`), 2026-11-21.
