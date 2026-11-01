# Project Tests

Every Wile project ships a `test/` suite from the template. The suite is
mostly the project checking itself: style, syntax, version agreement,
vocabulary, and README examples. `wile test` runs each `test/tc_*`
executable with `--verbose=important-only`; the first failure aborts the
run (`lib/wile/autoloads/test.rb:10-19`).

Note the extensionless names: these are executable scripts, not `*_test.rb`
files.

## tc_rubocop

`rubocop --format quiet --config .rubocop.yml` over every git-tracked Ruby
file (plus extensionless ruby-shebang executables). Fails the suite on any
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

`ruby -c` over every git-tracked Ruby file. Catches syntax errors before
anything else runs.

## tc_version

Checks that the version string agrees everywhere. The reference is
`.version` itself, when it exists (only if it is missing does the test
fall back to the first `\d+\.\d+\.\d+` found in `lib/*.rb`, warning
that `.version` should be the authoritative source):

- the first version string in `lib/*.rb` equals it
- `data/VERSION` equals it (if the file exists)
- `bin/* --version` prints it (if a bin executable exists)
- the gemspec's first version string equals it
- the README's first version string equals it, *and* the README's
  `Ruby version:` line matches the running Ruby's major.minor

This is the automated half of the "hygiene is automated" rule — `wile bump`
writes the version everywhere, `tc_version` proves it.

## tc_dictionary

Spelling hygiene for prose and identifiers. Extracts every word from
`README.md`, `bin/*`, and `lib/**/*.rb` (egrep → strip escapes → split
camelCase → lowercase → sort unique), then flags words with any 3-letter
chunk missing from the compressed word list `test/cons.gz` — a word is
known only when every trigram is present. (Words shorter than 3 letters
are assumed good.) The survivors are written to `tmp/dictionary` and
diffed against `.dictionary`. Any difference fails. `wile dictionary` shows the diff and offers to accept the
new words. Regenerating the underlying `test/cons.gz`
is documented in
[[bootstrap_generate_cons|Bootstrap-Generate-Cons]].

## tc_lexicon

Vocabulary hygiene for code. Runs `ruby-parse` over `bin/*` and
`lib/**/*.rb`, extracts every symbol, sorts and dedupes into `tmp/lexicon`,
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
threshold is conservative. Warns — never fails — printed in red but
non-blocking.

## tc_cucumber

Runs `cucumber -f progress`. Fails on "Rotten cucumber!" — i.e. any failing
scenario. The template's features check `--help` and `--version` behavior.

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

Requires every `lib/**/*.rb` to have a corresponding `test/tc_*` unit test
(`lib/a/b.rb` → `test/tc_a_b`). Missing files are listed in red and fail
the test. Wile itself does not keep this file (it's the one template test
Wile excludes), which is why `wile tc` reports no custom tests in the Wile
repo.

## tc_encoding

Reports non-ASCII lines and fails on invalid UTF-8 sequences in
git-tracked text files (binary files, detected by a NUL byte, are
skipped). Entry points are expected to set
`Encoding.default_external = Encoding::UTF_8` first, so this test
guards the data the project actually reads.

## tc_weird_filenames

Checks every filename in the tree (pruning `./.git` and `./tmp`) is
valid-encoded and matches `/\A[a-zA-Z0-9._][a-zA-Z0-9._-]*\z/` — no
spaces, no leading dash, no characters outside letters, digits, dot,
underscore, and hyphen.

## tc_tags

Wile's own suite only — not shipped in the template. Regenerates the
`tags` file with `ripper-tags` over `lib/**/*.rb`, `bin/*`,
`test/tc_*`, and `test/test_module.rb`, and reports if it changed.
It never fails on a change; it just keeps the tags file current.

## test_module.rb

Not a test — shared helpers required by the `tc_*` scripts:

- `TestModule::Coverage` — given a class and a test context, warns about
  every method lacking a corresponding `test_*` method (color-coded by
  visibility; refinements included).
- `TestModule#rubocop` / `#reek` — run the linters on a file (no-fail).
- `MissingCalls` / `MockUp` — mock utilities that record calls via
  `method_missing`.
