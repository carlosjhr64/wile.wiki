# wile tc

Lists the project's *custom* unit tests — `test/tc_*` files that are not
part of the template.

## Help

```console
$ wile help tc

## wile tc ###
Usage:
  wile tc # lists custom unit tests in project
```

## How it works

`lib/wile/tasks/tc.rb:19-40`. It takes the template's test list
(`Cache#p2c_hash` keys matching `^test/tc_`, honoring `.wileignore`) and
subtracts it from the project's `test/tc_*` files. What remains is custom —
tests the project added beyond the template. The ordered section prints
only the custom tests the ranked lib files imply (via `NvimFiles`), in
that order; custom tests with no ranked-lib counterpart are silently
dropped, never printed. If there are none, it warns `No custom test/tc_*`
in red.

The ranked-lib → test mapping is mechanical: strip `lib/`, join the
remaining path segments with `_`, strip `.rb`, and prefix `test/tc_` —
with one quirk, for a multi-segment path the first segment after `lib/`
(the top-level namespace directory) is dropped before joining. So
`lib/wile.rb` → `test/tc_wile`, `lib/wile/tasks.rb` → `test/tc_tasks`,
and `lib/wile/autoloads/readme.rb` → `test/tc_autoloads_readme`.

## Examples

```console
$ wile tc
```

## Gotchas

- This lists files; it doesn't run them. That's [[wile test|wile-test]].
- In Wile itself there are no custom tests — everything in `test/tc_*` is
  the template set — so `wile tc` just warns.
