# wile install

Installs the current local project as a gem, uninstalling the existing
version first.

## Help

```console
$ wile help install

## wile install ##
Builds and installs current project locally,
uninstalling the version first if already installed.
Refuses to build unless git status is clean, unless forced.
Usage:
  wile install [--force] # install current local project
```

## How it works

Same guards (`verify`) as [[wile build|wile-build]] — clean git tree, no
leftover `.gem`, and a fresh gemspec (`GemUtils#ready!`) — all three run
only without `--force`: with `--force` the whole verify chain is skipped,
including `ready!`. Then it builds the gem, runs
`gem uninstall <project> --version <version> --executables` if that exact
version is installed (`GemUtils#installed?`), installs the freshly built
gem with `gem install --no-document --local`, and deletes the `.gem`
package (`rm_pkg`).

## Examples

```console
$ wile install
$ wile install --force
```

## Gotchas

- Only the *current* version is uninstalled. Other installed versions stay.
