# wile gemcheck

Finds gems installed under other rbenv Rubies but missing from the current
one, and offers to install them.

## Help

```console
$ wile help gemcheck

## wile gemcheck ##
Checks for missing gems in the current Ruby version that is found installe in
other version on the system using `rbenv`.
Usage:
  wile gemcheck # Checks for missing gems
```

## How it works

`lib/wile/tasks/gemcheck.rb:18-28`. It locates the rbenv gem command
(`rbenv which gem`), derives the versions prefix from it
(`GEMCHECK_PREFIX`, `gemcheck.rb:15`), then inventories `gem list` for every
`rbenv versions --bare --skip-aliases` (`gemcheck_inventory`, `gemcheck.rb:32-43`).
Any gem present in another version but absent from the current Ruby is
reported as `name: versions` (`gemcheck_report`, `gemcheck.rb:45-51`).

If anything is missing, it asks `Would you like to install them all? (Y/n)`.
Answering exactly `Y` installs each missing gem with plain `gem install
<name>` (`gemcheck_install`, `gemcheck.rb:63-69`); anything else exits `1` —
but a failed install exits `EX_UNAVAILABLE` (`69`), and an EOF on stdin
raises `NoMethodError` instead (exit `70`).
If nothing is missing, it prints `OK`.

## Examples

```console
$ wile gemcheck
```

## Gotchas

- Requires rbenv. A non-rbenv `gem` command raises
  "Unexpected gem command: ...".
- Possible TODO (parked, separate from the bootstrap work):
  `GEMCHECK_PREFIX` (`gemcheck.rb:13`) assumes the rbenv root directory
  is *named* `.rbenv`. It could use the resolved root
  (`` `rbenv root`.strip ``) instead, with a fail-loud guard. See
  [[Technical Debt|Technical-Debt]].
- Installs the latest version of each gem — no version pinning, and it
  skips gems already installed.
