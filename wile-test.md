# wile test

Runs the project's test suite: every `test/tc_*` file, sorted, optionally
filtered by file and by test method.

## Help

```console
$ wile help test

## wile test ##
Options:
  --batch      Run in non-interactive batch mode
  --list       Lists tests that will run
  --quiet      Fault-only
Usage:
  wile test [<filematch> [<methodmatch>]] [--batch|--list|--quiet] # tc tests
```

## How it works

`test` (`lib/wile/tasks/test.rb:22`) takes at most two positional
arguments — a filematch and a methodmatch — with optional `--batch`,
`--list`, and `--quiet` flags, and verifies the project root first.
`Test.test!` (`lib/wile/autoloads/test.rb:87-94`) discovers every file
under `test/` matching `/tc_\w+$/` — note: no file extension, so the
template's extensionless `test/tc_*` scripts — sorted, then filters by
the filematch regex against the path. With `--list` it prints the files
that would run and returns, without the elapsed time or `OK`. Otherwise
it runs each file directly as an executable with
`--verbose=important-only --ignore-name=test_rubocop_and_reek`, plus
`--progress-style=fault-only` when quiet and `--name=/<methodmatch>/`
when a methodmatch is given. In sequential mode (`sequential_test`,
`test.rb:77-82`) it prints each file in blue and the first failure
raises `failed: <file>` and aborts the run. With `--batch`
(`batch_test`, `test.rb:52-62`) the suites run in parallel worker
threads (at most `[1, (Etc.nprocessors * 0.5).round].max` of them, each
suite's output discarded), the `_slow` suites first (`SLOW_TESTS =
/_slow$/`, `test.rb:10`), and failures are collected and raised
together at the end as `failed: <file>` (or a newline-joined list).
On success the task prints the elapsed time and `OK`
(`tasks/test.rb:34-35`) — but a filter matching no files raises
`No tests matched: <filematch>` (`test.rb:66-74`) before anything
runs, so `OK` by itself means at least one test ran.

See [[Project Tests|Project-Tests]] for what each `tc_*` test checks.

## Examples

```console
$ wile test
$ wile test --batch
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
- A failing test aborts the whole sequential run — later tests don't
  execute. (In `--batch` mode all suites run and the failures are
  reported together at the end.)
  [[wile publish|wile-publish]] runs this, so a red suite blocks releases.
- More than two arguments, or a disallowed option such as `--force`,
  exits `64` with "Takes at most two arguments with optional batch/list/quiet
  flags."
