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
[[wile dependencies|wile-dependencies]] — then prints `source`, the literal directive
`ruby file: '.ruby-version'` — no version number is printed — and the
runtime and development gem names (deduped, sorted; `run` is unfiltered
and `dev -= run` removes *runtime* gems from the *dev* list, not the
other way round). Nothing is written; redirect
to a file if you want one.

## Declaring dependencies: real requires, `# Also:` today, `# wile: require` going forward

The scrape (`lib/wile/autoloads/dependencies.rb`, `DEPENDENCY_SCRAPES`)
matches a `require '…'` anywhere in a line — **including inside
comments** — plus `autoload` lines, alongside the OS patterns (backtick /
`system` / `spawn`) described on [[wile dependencies|wile-dependencies]].
Files therefore declare two kinds of gem dependency:

- a real `require`, for a library the file actually loads, and
- a commented-out require, for gems whose
  *commands* the file shells out to without loading the library:

  ```ruby
  require 'colorize'
  # Also:
  # require 'colora'
  # require 'rubocop'
  ```

  (`.bin/pane`, which runs `system('colora')` and
  `system('rubocop bin lib')`.) The same pattern appears in `lib/wile/tasks/review.rb` (`reek`, `rubocop`) and `test/test_helper.rb` (`reek`, `rubocop`; renamed from `test/test_module.rb` in `310ad44`).

The commented require is load-bearing, not decoration: a gem that is only
ever invoked as a command leaves no other trace for the scrape as a *gem*,
so without the comment it never reaches the Gemfile as a runtime gem.
(That is only the Gemfile half: the shelled-out command itself is still
scraped as an OS dependency and reaches the generated gemspec as an
`s.requirements` entry via `gemspec_os`.) That is how `colora` and `reek`
were missing from the Gemfile until upstream `381192b` added the missing
comments (and the entries).

Transitional state, settled in [[Technical Debt|Technical-Debt]] #21:
`# Also:` still works today, because today's scrape matches commented
requires — but it is no longer the going-forward rule. The decided
replacement is `# wile: require`:

```ruby
# wile: require 'colora'
```

A real `require` counts, `# wile: require` counts, and a bare `# require`
counts for nothing — once `DEPENDENCY_SCRAPES` stops matching commented
lines, which it has not yet done. No `# wile: require` sites exist yet;
all the `# Also:` sites are still in the tree. When you add a
`system('some-gem-command')` call, add the `# wile: require` line with it:
it already matches today's unanchored scrape, and it is the form that
survives the decided change.

## Examples

```console
$ wile gemfile
$ wile gemfile git > Gemfile
```

## Gotchas

- Without the `git` token it scans all Ruby files on disk, including
  untracked ones. With it, nothing changes — this is a code bug the help
  text repeats, not a fixed behaviour: `tasks/gemfile.rb` passes the raw
  string token to `Gemspec.new(token:)`, and `Project.rbfiles` only treats
  the *symbol* `:git` as git, so the string falls through to all on-disk
  files, identical to no token. Contrast [[wile dependencies|wile-dependencies]],
  which does `token&.to_sym` and really does switch to git-tracked files.
- Versions are not pinned — names only. The real dependency data lives in
  the generated gemspec.
