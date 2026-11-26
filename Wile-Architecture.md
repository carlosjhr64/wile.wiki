# Wile Architecture

How Wile itself is built: where it follows the conventional shape
(see [[Ruby Gem Architecture|Ruby-Gem-Architecture]]), where it
deliberately drifts from it, and the goal architecture it is
moving toward. A drift listed here is not, by itself, a defect.
Some drifts are the design.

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
  `Info#version` reads `.version` directly. `lib/wile.rb` does
  *not* read it: `Wile::VERSION` is a propagated literal copy,
  as is the gemspec's version, both kept in sync by
  `wile bump` (which rewrites `.version` and substitutes the
  version into `lib/<project>.rb`, the README, and the gemspec)
  and `wile update gemspec`, not read dynamically from `.version`
  at build time. That propagation is a known lag point: any copy
  can trail the version until the next update run — including
  `Wile::VERSION` itself, which is what `wile --version` reports.
- **The version is not SemVer.** `wile bump` stamps the third
  segment with the date, `YYMMDD`, giving versions like
  `0.2.261026`. Major and minor still move, but the third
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
  and `Gemspec#ruby_floor` reads it when generating the gemspec.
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
  well-formed: an empty or malformed file raises `DATAERR:
  Invalid .ruby-version-floor: ...` instead of writing a
  requirement — the file's presence shows intent, so it errors
  rather than proceeding with an unintended version.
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
  `cache/README.md.erb`. The gemspec declares `MIT` only.
- **`History.txt` is not a changelog.** `Project.archive`
  moves a built gem into `pkg/` and appends only version,
  timestamp, and md5sum to `History.txt`. It records no
  description of changes. The changelog lives in the wiki, as
  [[Changelog|Changelog]], and no version of Wile has been
  published or released yet, so it has no entries.
- **Linux only, by design.** That is a deliberate scope
  narrowing, not a portability gap. Other platforms get the
  generic what-to-do, not a supported path. Methods follow
  Debian-family `apt-get`, rather than every Linux flavour.
  Fish and tmux belong to the workstation workflow (see
  [[Workstation]]), not to Wile: Wile never uses fish, and the
  tmux session is maintained outside the project.

Notes, not design points: the gemspec has no `metadata` block,
so no `source_code_uri`, `changelog_uri`, or `bug_tracker_uri`,
even though the README links to GitHub and to releases. The
gemspec date can also lag the version date until the next
`wile update gemspec` run.

### Shared test setup

Wile follows the `test_helper.rb` convention: `test/test_helper.rb`
holds the shared setup — the Encoding line, `test/unit`,
`colorize`, the colour gate — along with the shared helper
modules. Most `tc_*` runners begin with a single
`require_relative 'test_helper'`; 25 of them require a stdlib
helper (`tmpdir`, `stringio`, `etc`, `fileutils`) first, then
`test_helper` — those loads read no external data, so the
Encoding line still runs before any file I/O or project code.
The `require_relative` form is Wile's: its runners are executed
directly, not through a task that puts `test/` on the load path.
Bundler's scaffold generates a plain `require 'test_helper'`
instead, because its tests run through Rake's TestTask, which
puts `test/` on the load path.

## The intended goal architecture

The direction Wile is moving toward. Most of it already matches
the current layout; points still to be worked out are marked
below.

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
  Wile, [[Wile Sysexits|Wile-Sysexits]] is the example. Its
  constants are a vocabulary other code, including the bootstrap
  scripts and tasks, can use, and its exit codes are observable
  from outside the process.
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

The loading rule is to limit the locations where libraries are
loaded, so `require` statements are not sprinkled all over the
place:

- Any external library should be stated in
  `lib/<project>.rb`.
- Anything else must be loaded in `lib/<project>/run.rb`,
  and may only load internal libraries.

In other words, there are two loading locations to check:
external libraries in the entry manifest, internal libraries
in `Run`. A task file, an autoload file, or any other feature
file should not introduce its own external require, and should
not become a third loading location.

Tensions, recorded here rather than resolved, because the
changes to meet this rule are still to be made:

- `bin/bootstrap_ruby_rbenv`'s preamble does a dynamic
  `require gem_name` for `help_parser` and `colorize` before its
  `require_relative '../lib/wile'`. That is a third loading
  location outside `lib/wile.rb` / `run.rb`, forced by the
  preamble's job — the main script needs those gems before
  `lib/wile.rb` can load `colorize` — but it is a loading
  location all the same.
- `lib/wile.rb` itself autoloads internal modules (`Run`,
  `Sysexits`, `Utilities`, `UtilitiesRefinements`,
  `WileRefinements`) as well as external ones. Whether those
  core internal autoload registrations count as loading in
  `lib/wile.rb`, or as an exception for the entry point that
  must start `Run`, is part of the change to be worked out,
  not settled here.
- `bin/maint_generate_cons` requires `zlib` directly, a
  further direct require outside `lib/wile.rb` / `run.rb`.
- No task or autoload file currently has a real `require`
  statement; the only `require` mentions there are comments
  and scrape patterns. That part already fits the rule.

In Wile today, that shape is already visible: `bin/wile`
requires only `../lib/wile` (via `require_relative`) and hands
the parsed options to `Wile::Run`; `lib/wile.rb` is the entry
manifest, with stdlib autoloads (including `RbConfig`), an
autoloaded `HelpParser`, an eager `colorize` require, and
autoload entries for `Run`, `Sysexits`, `Utilities`,
`UtilitiesRefinements`, and `WileRefinements`;
`lib/wile/run.rb` holds `Run` together with `Wile.autoloads`
and the task dispatch; and `lib/wile/tasks/` files reopen
`Wile::Tasks` with one task method each, loaded only on
dispatch.

`lib/wile/requires.rb` is kept, as a list of required local
libraries loaded by `Wile::Run`. It stays loaded from
`Run#initialize`, which loads the local libraries (`help`,
`usage_error`, `usage`, `tasks`) before dispatch. That is the
internal-loading side of the rule above, not a move into
`lib/wile.rb`.

The through-line, and the point of the
[[Developers Trilemma|Developers-Trilemma]] discussion, is
that loading is a budget: core stays small and always present,
features load on demand, and tasks load only when commanded.
Nothing in the goal architecture changes that budget; it names
where each kind of file belongs in it.
