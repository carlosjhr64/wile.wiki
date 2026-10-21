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

## Declaring dependencies: real requires and `# Also:`

The scrape (`lib/wile/autoloads/dependencies.rb`, `DEPENDENCY_SCRAPES`)
matches a `require '…'` anywhere in a line — **including inside
comments** — plus `autoload` lines. Files therefore declare two kinds of
gem dependency:

- a real `require`, for a library the file actually loads, and
- an `# Also:` block of commented-out requires, for gems whose
  *commands* the file shells out to without loading the library:

  ```ruby
  require 'colorize'
  # Also:
  # require 'colora'
  # require 'rubocop'
  ```

  (`.bin/pane`, which runs `system('colora')` and
  `system('rubocop bin lib')`.) The same pattern appears in
  `lib/wile/tasks/review.rb` (`reek`, `rubocop`) and
  `test/test_module.rb` (`reek`, `rubocop`).

The `# Also:` block is load-bearing, not decoration: a gem that is only
ever invoked as a command leaves no other trace for the scrape, so
without the comment it never reaches the Gemfile or the gemspec. That
is how `colora` and `reek` were missing from the Gemfile until upstream
`381192b` added the missing comments (and the entries). When you add a
`system('some-gem-command')` call, add the `# Also:` line with it.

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
