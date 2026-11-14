# wile gemcheck

Finds gems installed under other rbenv Rubies but missing from the current
one, and offers to install them.

## Help

```console
$ wile help gemcheck

## wile gemcheck ##
Checks for missing gems in the current Ruby version that are found installed
in other versions on the system using `rbenv`.
Usage:
  wile gemcheck [--all] # checks for missing gems
```

## How it works

`lib/wile/tasks/gemcheck.rb:16-19`. It resolves the rbenv versions
prefix from `rbenv root` (`rbenv_versions_prefix`,
`gemcheck.rb:22-29`, `File.join(root, 'versions')`) with a fail-loud
guard — it raises `Unexpected gem command: ...` unless the prefix
is a real directory and `rbenv which gem` starts with it — then
inventories `gem list` for the searched versions
(`gemcheck_inventory`, `gemcheck.rb:32-37`). By default it searches
only the previous rbenv version plus the current one
(`target_versions`, `gemcheck.rb:40-46`); `--all` searches every
installed version. The inventory maps each gem name to its sorted,
unique major versions (`collect_gems` / `gem_majors`,
`gemcheck.rb:59-76`), and a gem counts as missing keyed by
`[name, major]` (`gemcheck_missing`, `gemcheck.rb:113-122`) — so a
newer major counts as missing even when an older major is installed.
The report (`gemcheck_report`, `gemcheck.rb:78-85`) lists each
missing pair as `name (~> major): versions`.

If anything is missing, it asks `Would you like to install them all? (Y/n)`.
Answering `Y` (case-insensitive, `/^[Yy]/`) installs each missing gem
with `gem install <name> -v "~> <major>"` (`gemcheck_install`,
`gemcheck.rb:103-110`), skipping gems already installed at that
requirement; anything else — including an EOF on stdin, which the
nil-safe read handles — exits `EX_NO` (`1`). A failed install exits
`EX_UNAVAILABLE` (`69`). If nothing is missing, it prints `OK` in
green.

## Examples

```console
$ wile gemcheck
$ wile gemcheck --all
```

## Gotchas

- Requires rbenv. A non-rbenv `gem` command raises
  "Unexpected gem command: ...".
- Installs `~> <major>` for each missing major, not the latest version
  — and it skips gems already installed at that requirement.
