# wile test

Runs the project's test suite: every `test/tc_*` file, in directory order.

## Help

```console
$ wile help test

## wile test ##
Usage:
  wile test [<match>+] # runs tests
```

## How it works

`lib/wile/tasks/test.rb:19-25`. `Test.test!`
(`lib/wile/autoloads/test.rb:10-19`) finds every file under `test/`
matching `/tc_\w+$` — note: no file extension, so the template's
extensionless `test/tc_*` scripts — optionally filtered by matchers against
the path, and runs each one directly as an executable with
`--verbose=important-only --ignore-name=test_rubocop_and_reek`. The first
failure raises `failed: <file>` and aborts the run. On success it prints the
elapsed time and `OK` — but a filter matching no files still prints the
elapsed time and `OK`: it iterates zero files and never fails, so `OK`
does not by itself mean any test ran.

See [[Project Tests|Project-Tests]] for what each `tc_*` test checks.

## Examples

```console
$ wile test
$ wile test tc_version
$ wile test dictionary lexicon
```

## Gotchas

- Matchers are regexes matched against the path (`tf.match?`), not plain
  substrings — plain words behave substring-like because the regex is
  unanchored, but metacharacters are active. So `wile test version`
  matches `test/tc_version`.
- A failing test aborts the whole run — later tests don't execute.
  [[wile publish|wile-publish]] runs this, so a red suite blocks releases.
