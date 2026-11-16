# Template Files

The `cache/` directory in the Wile repo *is* the project standard. Every new
project starts as a copy of it ([[wile mkdir|wile-mkdir]]), every project is
measured against it ([[wile compare|wile-compare]]), and drift is repaired
from it ([[wile cp|wile-cp]]).

## How templating works

`wile mkdir <dirname>` copies the whole `cache/` tree, then renders every
`*.erb` file with the new project's `Info` (`lib/wile/autoloads/cache.rb`):

- The `.erb` suffix is dropped.
- A path segment named `project` becomes the project name:
  `bin/project.erb` → `bin/mygem`, `lib/project.rb.erb` → `lib/mygem.rb`.
- Template variables: `@project`, `@module` (PascalCase), `@username`,
  `@email`, `@year`, `@date` (from `lib/wile/autoloads/info.rb`), plus
  `RUBY_VERSION`.
- Rendered files keep the template file's permission bits
  (`erb_cp`, `cache.rb:88-91`).
- `cache/git/` is renamed to `.git/` — the template ships a git repo
  skeleton with hooks.

`wile compare` diffs `.erb` files against their *rendered* form, so the
comparison is "what would the template generate here", not the raw ERB.

## Exclusions

`.wileignore` is a regex (extended mode) matched against template-relative
paths. The template's own file, `cache/.wileignore`, currently excludes
`examples/`:

```console
^(
examples
)
```

Wile's own root `.wileignore` additionally excludes `test/tc_lib_tests`
— which is why Wile's own suite lacks `tc_lib_tests` while template
projects keep and run it (see below).

Excluded files are invisible to `compare`, `cp`, and `tc` — but `mkdir`
still copies them.

## The files

### Root dotfiles

- **`.version`** — `0.0.0` in the template, the seed version. It is the
  authoritative version source: `wile bump` rewrites it (and the version
  elsewhere), and `tc_version` checks everything else against it.
- **`.ruby-version.erb`** → `.ruby-version` — the Ruby that scaffolded the
  project (`<%=RUBY_VERSION%>`). rbenv reads this.
- **`.ruby-version-floor`** — `4.0.0` in the template, the floor for the
  generated gemspec's `required_ruby_version`
  (`'~> 4.0', '>= 4.0.0'`); edit the file, not the generated gemspec,
  to raise the floor.
- **`.title.erb`** → `.title` — the project name in title case.
- **`.greeting.erb`** → `.greeting` — `Welcome to <Title>!`
- **`.prompt.erb`** → `.prompt` — `<Title>> ` shell prompt fragment.
- **`.irbrc`** — IRB config: requires the project, prints
  `### <Class>:<version> Ruby:<ruby> ###`, loads `colorize` and
  `irbtools` (via `# wile: require 'irbtools'`). The version comes
  from `Object.const_get`; a load failure falls back to printing
  the error message, and a missing `irbtools` is caught by a
  `LoadError` rescue that just warns the banner.
- **`.config.fish`** — fish shell config: puts `bin` and `.bin` on the path,
  sets `RUBYLIB=lib`.
- **`.dictionary`** — empty seed for the accepted-words list. See
  [[wile dictionary|wile-dictionary]] and `tc_dictionary`.
- **`.lexicon`** — empty seed for the accepted-symbols list. See
  [[wile lexicon|wile-lexicon]] and `tc_lexicon`.
- **`.gemignore`** — regex of paths excluded from the gem package *and*
  from runtime dependencies (matched files count as development): dotfiles
  except `.version`, `bin/bootstrap` and `bin/maint` executables, the gemspec,
  `cucumber.*`, `examples/`, `features/`, `Gemfile`, `History.*`, `img/`,
  `sig/`, `test/`, `tmp/`, `TODO.*`.
- **`.gitignore`** — `TODO.*`, `*.swp`, `pkg/*.gem`, `tags`, `tmp/*`,
  `!tmp/README.md`, `.git-backup-*`, `.solargraph.yml`.
- **`.wileignore`** — the template exclusion regex (see above); Wile's
  own root `.wileignore` additionally excludes `test/tc_lib_tests`.
- **`.rubocop.yml`** — `NewCops: enable`, line length 80. Enforced by
  `tc_rubocop`.
- **`.rubocop-strict.yml`** — identical to `.rubocop.yml` today; used by
  `wile review --strict`.
- **`.reek.yml` / `.reek-strict.yml`** — empty (`---`); reek defaults,
  with a strict variant for `wile review --strict`.

### Root project files

- **`README.md.erb`** — the README skeleton: title, version badge,
  DESCRIPTION, INSTALL, SYNOPSIS, HELP, LICENSE sections with TODO markers.
  Its ```` ```console ```` blocks with `$ <project> ... #>>` markers are
  executed and refreshed by `wile update`.
- **`Gemfile`** — seed Gemfile: `help_parser` runtime, `wile` dev.
  Meant to be replaced by `wile gemfile` output. Was `Gemfile.erb`
  until `6cb0684` (2026-10-21): its ruby line is now
  `ruby file: '.ruby-version'`, so no ERB substitution remains and
  the file is copied verbatim like any non-ERB template file.
- **`Gemfile.lock`** — placeholder: `# TODO: use `bundle lock` to generate
  this file`.
- **`History.txt`** — empty. `wile publish` appends `# <version> /
  <timestamp>` plus the gem's md5sum on every release.
- **`TODO.md`** — `# TODO` with one bullet. Read by `wile todo`.
- **`CREDITS.md`** — credits boilerplate.
- **`cucumber.yml`** — `default: --publish-quiet`.

### `bin/`

- **`bin/project.erb`** → `bin/<project>` — executable skeleton using
  `help_parser`. `tc_version` expects a version flag here (it runs the first `bin/*` executable with `--version`).

### `.bin/`

- **`.bin/pane`** — tmux pane dashboard: shows git diff, git status, lexicon/dictionary checks, rubocop, calendar, nvim file list, todos, git log, or the `agy` CLI depending on the pane number (pane 5 has no assignment and prints only its `#5` heading). On the path via `.config.fish`.
  The 11-pane session it expects is not created by anything in the
  template — no tmuxinator configuration ships with it; see
  [[Technical Debt|Technical-Debt]]. Full documentation: [[pane]].
- **`.bin/panes`** — broadcasts a command (default: `pane <n>`) to all
  tmux panes running fish. Full documentation: [[panes]].

### `.tasks/`

- **`cache/.tasks/example.rb`** → `.tasks/example.rb` — the custom-task
  demo: `wile example` prints `Hello, World!` (green), with optional
  `[<name>]`, `--detailed`, `--limit=N`, and `--reverse`. It is the
  template copy that ships in the gem; the root `.tasks/example.rb`
  in Wile itself is its twin,
  excluded from the gem by `.gemignore`. A project's own `.tasks/` files
  are project-local. Full documentation: [[Custom Tasks|Custom-Tasks]].

### `lib/`

- **`lib/project.rb.erb`** → `lib/<project>.rb` — the version constant
  reads the authoritative source at runtime:
  `VERSION = File.read("#{ROOT}/.version").chomp`. `tc_version` and
  `wile bump` key off `.version`, not off the lib constant.

### `git/`

- **`git/hooks/pre-commit`** — installed to `.git/hooks/` by
  `mkdir`. On commit it runs `ruby -c` over `lib/` and `bin/`
  (when `bin/` exists), verifies the VERSION build segment starts
  with the last commit date for `lib/`/`bin/` (or today's date,
  when anything there is staged or there is no log), and checks
  the README copyright year. If a `wile` executable is found and
  a terminal is attached, it then asks `Run wile test? [y/N]:`
  and runs `wile test --batch`, aborting the commit on failure.
  A failing check aborts the commit.

### `man/`

- **`man/project.md.erb`** → `man/<project>.md` — man-page mockup for the project: NAME, SYNOPSIS, DESCRIPTION (with a TODO for the project description), OPTIONS (`-h`/`--help`, `-v`/`--version`), and SEE ALSO. See also Wile's own `man/wile.md`, the filled-in counterpart.

### `test/`

The project test suite. Every `tc_*` file is an executable
`test-unit` script run by `wile test` (`test_helper.rb` is
required by them, not run; `cons.gz` is data). The template ships
15 `tc_*` files; Wile's own `test/` has 14 of them (all but
template-only `tc_lib_tests`) plus 16 custom unit tests,
`test/tc_ut_*` — 30 `tc_*` files in all. See
[[Project Tests|Project-Tests]] for details, and
[[Test Naming Conventions|Test-Naming-Conventions]] for the
`tc_ut_*` naming form.

- **`test/tc_rubocop`** — all git-tracked Ruby files pass
  `rubocop --config .rubocop.yml`.
- **`test/tc_reek`** — all git-tracked `.rb` files (excluding `cache/`)
  pass `reek --config .reek.yml`.
- **`test/tc_ruby_syntax`** — all git-tracked Ruby files pass `ruby -c`.
- **`test/tc_tags`** — regenerates the `tags` file with `ripper-tags` over `lib/**/*.rb`, `bin/*`, `test/tc_*`, and `test/test_helper.rb`, and reports if it changed. It never fails on a change.
- **`test/tc_version`** — `.version`, the first `bin/*`
  executable's `--version`, the gemspec, and the README all agree
  with `.version`, the authoritative version source; the README's
  `Ruby version:` line must also match the running Ruby's
  major.minor.
- **`test/tc_dictionary`** — every word in README/`bin`/`lib` is a known
  word (3-letter chunks against `test/cons.gz`) or listed in `.dictionary`.
- **`test/tc_lexicon`** — every symbol in `bin`/`lib` (via `ruby-parse`)
  is listed in `.lexicon`.
- **`test/tc_encoding`** — git-tracked text files are valid UTF-8;
  non-ASCII lines are reported.
- **`test/tc_comments`** — no side-comments contain `'"/)\}]`
  (Prism-based).
- **`test/tc_dependency_scrapes`** — lints `require`,
  `require_relative`, `autoload`, and `# wile: require` /
  `# wile: os` lines so the dependency scraper can read them:
  single quotes, no `/` in a `# wile: require` name, backticks for
  `# wile: os`, and a symbol constant for `autoload`. Six methods,
  none named `test_dependency_scrapes`.
- **`test/tc_long_chains`** — warns (never fails) on 4+ method chains in
  `lib/`.
- **`test/tc_cucumber_slow`** — `cucumber -f progress` passes
  (renamed with the `_slow` suffix for batch prioritisation).
- **`test/tc_readme_rocket_check`** — ` ```ruby ` blocks in README.md
  with `#=>` / `#~>` / `#!>` markers are executed and their output
  asserted.
- **`test/tc_lib_tests`** — every `lib/**/*.rb` has a matching
  `test/tc_ut_*` file (see
  [[Test Naming Conventions|Test-Naming-Conventions]]). (Excluded from
  Wile's own suite via `.wileignore` semantics — Wile doesn't keep
  this one.)
- **`test/tc_weird_filenames`** — every filename (pruning `./.git` and
  `./tmp`) is valid-encoded and matches
  `/\A[a-zA-Z0-9._][a-zA-Z0-9._-]*\z/`.
- **`test/test_helper.rb`** — shared helpers, required by every `tc_*` runner (`require_relative 'test_helper'`): `TestModule::Coverage` (warns about methods lacking tests), `rubocop`/`reek` runner helpers, mock utilities. It also sets `Encoding.default_external = Encoding::UTF_8` and the colour gate (colour only on a tty, with `NO_COLOR` unset and `TERM` not `dumb`), so every runner inherits both. The module inside is still named `TestModule`; only the filename changed (`310ad44`).
- **`test/cons.gz`** — gzipped word list backing the dictionary test.

Wile's own `test/` and the template's `test/` now carry the same
gate set except for `tc_lib_tests` (template-only, below): both
ship `tc_tags`. The root-only files under `test/` are the 16 custom
unit tests, `test/tc_ut_*`; there is no `test/local/sample.rb` —
the `sample.rb` fixture lives in `features/fixtures/`.

### `features/`

Cucumber suite, run by `tc_cucumber_slow`.

- **`features/help.feature.erb`** — `--help`/`-h` exit `0` with empty
  stderr.
- **`features/version.feature.erb`** — `--version`/`-v` exit `0`, print
  `\d+\.\d+\.\d+`.
- **`features/support/env.rb`** — requires `open3`, `json`,
  `digest`, and `fileutils`.
- **`features/step_definitions/command_steps.rb`** — generic command
  steps: run, exit status, stdout/stderr assertions, JSON and digest
  matchers.

### `examples/`

- **`examples/README.md`** — placeholder: "Examples scripts are placed
  here." Excluded from `compare`/`cp`/`tc` by `.wileignore`, but shipped
  by `mkdir`.

### `pkg/`

- **`pkg/README.md`** — "# Gem Package Archive / Copies of published
  gems are placed here." Tracked so `pkg/` exists in fresh clones and
  `wile mkdir` projects: [[wile publish|wile-publish]] archives the
  built gem here, and `.gitignore` ignores only `pkg/*.gem`, not the
  directory itself (upstream `f63f3c2`).

### `tmp/`

- **`tmp/README.md`** — "# Temporary Files". Explains that temporary
  working files — `tmp/.dictionary` and `tmp/.lexicon`, generated by
  `wile test`, [[wile dictionary|wile-dictionary]], and
  [[wile lexicon|wile-lexicon]] — are placed here; the tests write
  those files unconditionally. The tests create the directory themselves (`tc_dictionary` and `tc_lexicon` both `mkdir_p('tmp')` before writing), so the scaffolded `tmp/` is belt-and-braces, not a precondition — but the tracked `README.md` is what guarantees the directory on every clone and scaffold. In the
  Wile repo the README was force-added (upstream `0268ffa`), because
  `.gitignore` then ignored `tmp` as a whole, and `mkdir` copies it
  into new projects along with the rest of `cache/`. That changed
  at wile `12b4e86`: both `.gitignore` files now read `tmp/*` plus
  `!tmp/README.md`, the way `pkg/` already ignores only `pkg/*.gem`,
  so the tracked `README.md` is kept without a force-add.

  Standing rule: `tmp/` is part of the project's directory
  structure — the staging area where dictionary and lexicon outputs
  land before you approve copying them to the dotfiles — not cruft
  to be cleaned up. Do not delete it. The tests write there, and
  anything else temporary belongs there too. The tracked `README.md` is what
  guarantees the directory on every clone and scaffold, and nothing
  removes it automatically: the system tmp cleaners only touch the
  OS `/tmp`, and `git clean` preserves the directory while the
  README is tracked.
