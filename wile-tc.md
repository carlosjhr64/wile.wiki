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

It takes the template's test list (`Cache#p2c_hash` keys matching
`^test/tc_`, honoring `.wileignore`) and subtracts it from the
project's `test/tc_*` files. What remains is custom — tests the
project added beyond the template. The ordered section prints the
custom tests the ranked lib files imply (via `NvimFiles`), in that
order — each ranked file implies both its `tc_ut_*` name and a
`*_slow` variant; any other custom test — one with no ranked-lib
counterpart — is appended after them, sorted (`order_custom`). If
there are none, it warns `No custom test/tc_*` in red.

The ranked-lib → test mapping is mechanical (see
[[Test Naming Conventions|Test-Naming-Conventions]]): strip `lib/`;
for a multi-segment path, drop the first segment (the top-level
namespace directory); drop any `autoloads` segment; join what
remains with `_`, strip `.rb`, and prefix `test/tc_ut_`. So
`lib/wile.rb` → `test/tc_ut_wile`, `lib/wile/tasks.rb` →
`test/tc_ut_tasks`, and `lib/wile/autoloads/readme.rb` →
`test/tc_ut_readme`. The mapping is mechanical only:
`test/tc_ut_tasks` does not exist as named — the actual file is
`test/tc_ut_tasks_slow`.

## Examples

```console
$ wile tc
$ wile tc wile
$ wile tc all --raw
```

## Gotchas

- This lists files; it doesn't run them. That's [[wile test|wile-test]].
- In Wile itself the custom tests are the `test/tc_ut_*` files.
