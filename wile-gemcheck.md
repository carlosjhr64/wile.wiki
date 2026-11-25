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

It resolves the rbenv versions prefix from `rbenv root`
(`rbenv_versions_prefix`, `File.join(root, 'versions')`) with a fail-loud
guard — it raises `Unexpected gem command: ...` unless the prefix is a
real directory and `rbenv which gem` starts with it — then inventories
`gem list` for the searched versions (`build_inventory`). By default it
searches only the previous rbenv version plus the current one
(`target_versions`); `--all` searches every installed version. The
inventory maps each gem name to its sorted, unique major versions
(`collect_gems` / `gem_majors`), and a gem counts as missing keyed by
`[name, major]` (`missing`) — so a newer major counts as missing even
when an older major is installed. The report (`report`) lists each
missing pair as `name (~> major): versions`.

If anything is missing, it asks
`Would you like to install them all? [y/N]: `.
Answering `y` or `yes` in any case (`/^[Yy]([Ee][Ss])?$/`,
`Utilities.confirm?`) installs each missing gem with
`gem install <name> -v "~> <major>"` (`install_gem`), skipping gems
already installed at that requirement; anything else — including
declining the prompt (`raise('Aborted.')`) and an EOF on stdin, which
the nil-safe read handles — exits `EX_FAIL` (`1`), not `EX_NO`.
A failed install exits `EX_OSERR` (`71`); `69` only when the `gem`
command itself is missing. If nothing is missing, it prints `OK` in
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
