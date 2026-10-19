# wile gemfile

Prints a `Gemfile` to stdout, generated from the project's scraped
dependencies.

## Help

```console
$ wile help gemfile

## wile gemfile ##
Outputs to STDOUT a Gemfile.
If the 'git' token is given, then
it will only look at ruby files in git.
Usage:
  wile gemfile [git] # list ruby gems as in Gemfile
```

## How it works

`lib/wile/tasks/gemfile.rb:20-30`. It builds a `Gemspec` object
(`lib/wile/autoloads/gemspec.rb`) — which runs the same dependency scrape as
[[wile dependencies|wile-dependencies]] — then prints `source`, the current
`ruby` version, and the runtime and development gem names (deduped, sorted,
dev-only gems excluded from the runtime list). Nothing is written; redirect
to a file if you want one.

## Examples

```console
$ wile gemfile
$ wile gemfile git > Gemfile
```

## Gotchas

- Without the `git` token it scans all Ruby files on disk, including
  untracked ones. With it, only git-tracked files count.
- Versions are not pinned — names only. The real dependency data lives in
  the generated gemspec.
