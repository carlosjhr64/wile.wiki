# Project Tests

Every Wile project ships a `test/` suite from the template. The suite is
mostly the project checking itself: style, syntax, version agreement,
vocabulary, and README examples. `wile test` runs each `test/tc_*`
executable with `--verbose=important-only` and
`--ignore-name=test_rubocop_and_reek`
(`lib/wile/autoloads/test.rb:20`); it has three modes — sequential
(the default), `--batch`, and `--list` — plus `--quiet`. In sequential
mode the first failure aborts the run (`test.rb:77`); in batch mode
all workers run first and the failures are reported together
(`test.rb:52`), with `_slow` suites prioritised to the front of the
queue (`SLOW_TESTS`, `test.rb:10`). `--list` only prints the matched
files.

Note the extensionless names: these are executable scripts, not `*_test.rb`
files.

Test names follow [[Test Naming Conventions|Test-Naming-Conventions]]:
template quality gates are `test/tc_<gate>`, domain unit tests are
`test/tc_ut_<component>`, and feature tests live in `features/`. That
convention was adopted 2026-11-03 and landed in code at wile `f01fab1`;
the `tc_*` names below are the template gate set, and unit tests use
the `tc_ut_*` form.

## tc_rubocop

`rubocop --format quiet --config .rubocop.yml` over every git-tracked Ruby file (excluding `cache/`, plus extensionless ruby-shebang executables). Fails the suite on any
offense. This is why Wile projects stay rubocop-clean: the test fails
otherwise.

## tc_reek

`reek --no-progress --config .reek.yml` over every git-tracked `.rb`
file (excluding `cache/`). Added 2026-10-22 (`7e906da`; template twin
`cache/test/tc_reek` in `5e3dd73`), mirroring `tc_rubocop`'s shape.
The `.rb`-only scope is deliberate: reek 6.6.0 recognizes only `.rb`
files (a hardcoded extension check — no shebang detection, no config
option), so extensionless scripts are silently skipped, and Carlos
ruled the refactoring reek would demand on them not worth it. See
[[Technical Debt|Technical-Debt]] (L8, closed).

## tc_ruby_syntax

`ruby -c` over every git-tracked Ruby file. Catches syntax errors (run order is `Find.find('test')` order, so it is not guaranteed to run first).

## tc_version

Checks that the version string agrees everywhere. The reference is
`.version` itself, when it exists (only if it is missing does the test
fall back to the first `\d+\.\d+\.\d+` found in `lib/*.rb`, warning
that `.version` should be the authoritative source):

- the first version string in `lib/*.rb` equals it
- the first `bin/*` executable's `--version` prints it (if a bin executable exists)
- the gemspec's first version string equals it
- the README's first version string equals it, *and* the README's
  `Ruby version:` line matches the running Ruby's major.minor

This is the automated half of the "hygiene is automated" rule — `wile bump`
writes the version everywhere, `tc_version` proves it.

## tc_dictionary

Spelling hygiene for prose and identifiers. Extracts every word from
`README.md`, `bin/*`, and `lib/**/*.rb` (split camelCase → scan for letter tokens → strip escape prefixes → lowercase → dedupe), then flags words with any 3-letter
chunk missing from the compressed word list `test/cons.gz` — a word is
known only when every trigram is present. (Words shorter than 3 letters
are assumed good.) The survivors are written to `tmp/.dictionary` and
diffed against `.dictionary`. Any difference fails. `wile dictionary` shows the diff and offers to accept the
new words. Regenerating the underlying `test/cons.gz`
is documented in
[[maint_generate_cons|Maint-Generate-Cons]].

## tc_lexicon

Vocabulary hygiene for code. Runs `ruby-parse` over `bin/*` and
`lib/**/*.rb`, extracts every symbol, sorts and dedupes into `tmp/.lexicon`,
and diffs against `.lexicon`. New symbols fail the test until accepted via
`wile lexicon`.

## tc_comments

Not a style rule — a parsing guard. It fails on side comments containing
`' " / ) \ } ]` anywhere in the comment, because a quote or bracket in
the comment makes it harder to split the comment out from the Ruby code
on that line. The boundary stays unambiguous when side comments never
contain a character that could belong to the code's strings or brackets.
Full-line comments are exempt.

## tc_long_chains

Not a style lint — a guard for a `CodeContent` blind spot.
`CodeContent.ast` line-regexes Prism-translated S-expressions, and
`invocation` only recognizes a bare send or a `Const.method` receiver, so
outer calls in a chain are silently lost as dependencies:
`foo.bar.baz.qux` collapses to only `#foo`, `Foo::Bar.baz.qux` to only
`Foo::Bar.baz`. Loss already starts at 2 segments, so the 4-segment
threshold is conservative. Warns — never fails — printed in yellow but non-blocking.

## tc_cucumber_slow

Runs `cucumber -f progress`. Fails on "Rotten cucumber!" — i.e. any failing
scenario. The template's features check `--help` and `--version` behavior.
Renamed from `tc_cucumber` at wile `e9447d3`; the `_slow` suffix
prioritises it in batch mode.

## tc_dependency_scrapes

Lints the lines the dependency scraper reads — `require`,
`require_relative`, `autoload`, and the `# wile: require` and
`# wile: os` directives — across the project's Ruby files (plus
`.irbrc` when present). Requires single quotes on requires and
autoloads, a symbol constant for `autoload`, a bare gem name with
no `/` in `# wile: require`, and backticks in `# wile: os`.
Malformed lines fail, naming the file and line. Six test methods
(`test_require_lines`, `test_valid_lines`, and so on) — none of
them named `test_dependency_scrapes`.

## tc_readme_rocket_check

Tests the README's Ruby examples. Walks ```` ```ruby ```` blocks in
`README.md`, evals the code up to each marker line, and asserts:

- `#=>` — exact string equality with the evaluated result
- `#~>` — regex match against the result
- `#!>` — a declaration line; prints it in yellow, and stops the walk if
  it starts with `TODO`

Failures report the README line number. This keeps documentation examples
honest — the README is executable.

## tc_lib_tests

Requires every `lib/**/*.rb` to have a corresponding `test/tc_ut_*` unit test (see [[Test Naming Conventions|Test-Naming-Conventions]]). The name drops `lib/` and the first path segment, then joins the rest with `_` and prefixes `test/tc_ut_`: `lib/wile.rb` → `test/tc_ut_wile`, `lib/wile/tasks/compare.rb` → `test/tc_ut_tasks_compare`, `lib/a/b.rb` → `test/tc_ut_b`. Missing files are listed in red and fail the test. Wile itself does not keep this file (it's the one template test
Wile excludes); Wile's own custom unit tests, `test/tc_ut_*`, are
listed by `wile tc`.

## tc_encoding

Walks the whole tree with `Find` (pruning `./.git` and `./tmp`)
and fails on invalid UTF-8 sequences. Files with an allowed binary
extension (`.gem`, `.gz`, `.ico`, `.jpeg`, `.jpg`, `.pdf`, `.png`)
are skipped; any other file with binary content fails with
"Unexpected binary content in text file". Non-ASCII lines in text
files print in gray — unless quiet — but do not fail. Entry points
are expected to set
`Encoding.default_external = Encoding::UTF_8` first, so this test
guards the data the project actually reads.

## tc_weird_filenames

Checks every file and directory basename in the tree (pruning `./.git` and `./tmp`) is valid-encoded and matches `/\A[a-zA-Z0-9._][a-zA-Z0-9._-]*\z/` — no
spaces, no leading dash, no characters outside letters, digits, dot,
underscore, and hyphen.

## tc_tags

Shipped in the template (`cache/test/tc_tags`, identical to `test/tc_tags`) as well as in Wile's own suite. Regenerates the `tags` file with `ripper-tags` over `lib/**/*.rb`, `bin/*`, `test/tc_*`, and `test/test_helper.rb`, and reports if it changed. It never fails on a change; it just keeps the tags file current.

## test_helper.rb

Not a test — shared helpers required by every `tc_*` script via
`require_relative 'test_helper'` (the file was `test_module.rb`
before `310ad44`; the module inside is still `TestModule`). It
also sets `Encoding.default_external = Encoding::UTF_8` and the
colour gate (colour only on a tty, with `NO_COLOR` unset and `TERM`
not `dumb`), so every runner inherits both — which is how the
Encoding parity gap for `tc_comments`, `tc_cucumber_slow`, and
`tc_lib_tests` closed without a line in each runner.

- `TestModule::Coverage` — given a class and a test context, warns about
  every method lacking a corresponding `test_*` method (all in
  `:yellow`, whatever the visibility; refinements included).
- `TestModule#rubocop` / `#reek` — run the linters on a file (no-fail).
- `MissingCalls` / `MockUp` — mock utilities that record calls via
  `method_missing`.
