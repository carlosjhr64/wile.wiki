# wile build

Builds the gem package. Refuses unless git status is clean, unless forced.

## Help

```console
$ wile help build

## wile build ##
Builds the gem pkg.
Will refuse(unless forced) if git status is not clean.
Usage:
  wile build [--force] # build gem pkg
```

## How it works

`lib/wile/tasks/build.rb:15-24`. Without `--force`, `verify_build`
(`build.rb:27-31`)
requires a clean git tree (`Git.clean!`,
`lib/wile/autoloads/git.rb:18-20`), no leftover `.gem` file
(`GemUtils#clean!`, `lib/wile/autoloads/gem_utils.rb:49-51`), and a
fresh gemspec (`GemUtils#ready!`, `gem_utils.rb:33-38`) — the gemspec
must have been touched within the last 5 minutes, so a stale gemspec
is never built. With `--force` the whole verify chain is skipped,
including `ready!`. Finally `GemUtils#build!` runs
`gem build <project>.gemspec` (`gem_utils.rb:53-56`).

## Examples

```console
$ wile build
$ wile build --force
```

## Gotchas

- If you get "gemspec has not been touched in the last 5 minutes", run
  `wile update gemspec` first.
- `--force` skips the whole verify chain — the git-clean check, the
  leftover-gem check, and the gemspec-freshness check (`ready!`) — so
  `wile build --force` builds even with a stale gemspec.
