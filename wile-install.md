# wile install

Installs the current local project as a gem, uninstalling the existing
version first.

## Help

```console
$ wile help install

## wile install ##
Installs current version of project,
uninstalling the version if it exists.
Usage:
  wile install [-f|--force] # install current local project
```

## How it works

`lib/wile/tasks/install.rb:18-28`. Same guards as [[wile build|wile-build]] —
clean git tree and no leftover `.gem`, both skippable with `--force` — plus
the fresh-gemspec check (`GemUtils#ready!`). Then it builds the gem, runs
`gem uninstall <project> --version <version> --executables` if that exact
version is installed (`GemUtils#installed?`, `lib/wile/autoloads/gem_utils.rb:55-58`),
installs the freshly built gem with `gem install --no-document --local`,
and deletes the `.gem` package (`rm_pkg`).

## Examples

```console
$ wile install
$ wile install --force
```

## Gotchas

- Only the *current* version is uninstalled. Other installed versions stay.
- First run from a fresh clone: `wile install` fails because `bin/wile`
  requires the gem before it exists. Run `ruby -Ilib bin/wile install`
  instead.
