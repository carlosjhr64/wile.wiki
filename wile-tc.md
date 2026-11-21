# wile tc

Lists the project's *custom* unit tests — `test/tc_*` files that are not
part of the template.

## Help

```console
$ wile help tc

## wile tc ##
Lists custom unit tests in project, or wile template gates.
Scopes:
  * project    Custom project unit tests (default)
  * wile       Wile template quality gates
  * all        Both project and Wile tests
Options:
  --raw        Suppress headers and spaces
Usage:
  wile tc [<scope>] [<match>+] [--raw] # lists unit tests
```

## How it works

`lib/wile/tasks/tc.rb:25-44` (TC_USAGE at `:18`). It takes the template's test list
(`Cache#p2c_hash` keys matching `^test/tc_`, honoring `.wileignore`) and
subtracts it from the project's `test/tc_*` files. What remains is custom —
tests the project added beyond the template. The ordered section prints
the custom tests the ranked lib files imply (via `NvimFiles`), in
that order; any other custom test — one with no ranked-lib
counterpart — is appended after them, sorted (`order_tc_custom`,
`tc.rb:64-74`). If there are none, it warns `No custom test/tc_*`
in red.

The ranked-lib → test mapping is mechanical (see
[[Test Naming Conventions|Test-Naming-Conventions]]): strip `lib/`, join the
remaining path segments with `_`, strip `.rb`, and prefix `test/tc_ut_` —
with one quirk, for a multi-segment path the first segment after `lib/`
(the top-level namespace directory) is dropped before joining. So
`lib/wile.rb` → `test/tc_ut_wile`, `lib/wile/tasks.rb` → `test/tc_ut_tasks`,
and `lib/wile/autoloads/readme.rb` → `test/tc_ut_autoloads_readme` —
mechanical mapping only: none of the three files exists as named. The
actual files are `test/tc_ut_tasks_slow` and `test/tc_ut_readme`, and
`lib/wile.rb` has no unit test at all (`tc_lib_tests` reports
`Missing: test/tc_ut_wile`).

## Examples

```console
$ wile tc
```

## Gotchas

- This lists files; it doesn't run them. That's [[wile test|wile-test]].
- In Wile itself there are now 20 custom tests, the `test/tc_ut_*`
  files; `test/tc_ut_tasks` is now
  `test/tc_ut_tasks_slow`.
