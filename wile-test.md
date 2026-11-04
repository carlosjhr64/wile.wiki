# wile test

Runs the project's test suite: every `test/tc_*` file, sorted, optionally
filtered by file and by test method.

## Help

```console
$ wile help test

## wile test ##
Options:
  -l --list    Lists tests that will run
  -q --quiet   Fault-only
Usage:
  wile test [<filematch> [<methodmatch>]] [--list|--quiet] # runs tests
```

## How it works

`test` (`lib/wile/tasks/test.rb:20`) takes at most two positional
arguments — a filematch and a methodmatch — with optional `--list` and
`--quiet` flags, and verifies the project root first. `Test.test!`
(`lib/wile/autoloads/test.rb:25`) discovers every file under `test/`
matching `/tc_\w+$/` — note: no file extension, so the template's
extensionless `test/tc_*` scripts — sorted, then filters by the filematch
regex against the path. With `--list` it prints the files that would run
and returns, without the elapsed time or `OK`. Otherwise it runs each
file directly as an executable with
`--verbose=important-only --ignore-name=test_rubocop_and_reek`, plus
`--progress-style=fault-only` when quiet and `--name=/<methodmatch>/`
when a methodmatch is given. The first failure raises `failed: <file>`
and aborts the run. On success it prints the elapsed time and `OK` — but
a filter matching no files still prints the elapsed time and `OK`: it
iterates zero files and never fails, so `OK` does not by itself mean any
test ran.

See [[Project Tests|Project-Tests]] for what each `tc_*` test checks.

## Examples

```console
$ wile test
$ wile test --list
$ wile test tc_version
$ wile test tc_version test_initialize
$ wile test --quiet
```

## Gotchas

- Matchers are regexes, not plain substrings — plain words behave
  substring-like because the regex is unanchored, but metacharacters are
  active. The filematch is matched against the path, so `wile test version`
  matches `test/tc_version`; the methodmatch is passed through as a
  `--name` regex against test method names.
- A failing test aborts the whole run — later tests don't execute.
  [[wile publish|wile-publish]] runs this, so a red suite blocks releases.
- More than two arguments, or a disallowed option such as `--force`,
  exits `64` with "Takes at most two arguments with optional list/quiet
  flags."
