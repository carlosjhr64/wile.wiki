# wile build

Builds the gem package. Refuses unless git status is clean, unless forced.

## Help

```console
$ wile help build

## wile build ##
Builds the gem pkg.
Will refuse(unless forced) if git status is not clean.
Usage:
  wile build [-f|--force] # build gem pkg
```

## How it works

`lib/wile/tasks/build.rb:14-20`. Without `--force`, it requires both a clean
git tree (`Git.clean!`, `lib/wile/autoloads/git.rb:13-15`) and no leftover
`.gem` file (`GemUtils#clean!`, `lib/wile/autoloads/gem_utils.rb:38-40`).
Then `GemUtils#ready!` (`gem_utils.rb:7-12`) requires the gemspec to have been
touched within the last 5 minutes — the point is to never build a stale
gemspec. Finally `GemUtils#build!` runs `gem build <project>.gemspec`
(`gem_utils.rb:24-28`).

## Examples

```console
$ wile build
$ wile build --force
```

## Gotchas

- If you get "gemspec has not been touched in the last 5 minutes", run
  `wile update gemspec` first.
- `--force` skips both the git-clean check and the leftover-gem check —
  but not the gemspec-freshness check: `ready!` runs unconditionally
  after them, so `wile build --force` still fails with a stale gemspec
  until `wile update gemspec` refreshes it.
