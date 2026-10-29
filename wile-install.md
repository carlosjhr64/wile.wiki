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
the fresh-gemspec check (`GemUtils#ready!`), which runs regardless of
`--force`. Then it builds the gem, runs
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
- First run from a fresh clone: `wile install` fails on load path, not on
  a missing gem — `bin/wile` requires only `../lib/wile` via
  `require_relative` and never requires the wile gem. The autoloads in
  `run.rb` are load-path-relative, so `lib` must be on `$LOAD_PATH`.
  Run `ruby -Ilib bin/wile install` instead.
- Possible TODOs for the final step of the install sequence (see
  [[Technical Debt|Technical-Debt]]): `--force` only skips the clean-tree
  and leftover-`.gem` gates; the fresh-gemspec check (`GemUtils#ready!`)
  runs regardless, so a fresh clone still fails until the gemspec is
  regenerated — `-f` alone does not fix a fresh clone.
  (The `Gemfile`'s old exact `ruby '4.0.7'` pin is gone as of
  `6cb0684`: the Gemfile now reads the version from `.ruby-version`
  via `ruby file: '.ruby-version'`, so the Gemfile and rbenv can no
  longer disagree.)
