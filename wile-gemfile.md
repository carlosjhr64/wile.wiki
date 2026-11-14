# wile gemfile

Writes a `Gemfile`, generated from the project's scraped
dependencies.

## Help

```console
$ wile help gemfile

## wile gemfile ##
Generates project Gemfile from dependencies.
Usage:
  wile gemfile # generate Gemfile from dependencies
```

## How it works

`lib/wile/tasks/gemfile.rb:13-18`. It builds a `Gemspec` object
(`lib/wile/autoloads/gemspec.rb`) — which runs the same dependency scrape as
[[wile dependencies|wile-dependencies]] — then writes the file
(default `Gemfile`, `File.write(file, gemfile_content(gemspec))`):
`source`, the literal directive `ruby file: '.ruby-version'` — no
version number is printed — and the runtime and development gem names
(deduped, sorted; `dev -= run` removes *runtime* gems from the *dev*
list, not the other way round).

## Declaring dependencies: real requires and `# wile: require`

The scrape (`lib/wile/autoloads/dependencies.rb`, `DEPENDENCY_SCRAPES`,
six patterns) matches a real `require '…'` in non-comment code, plus
`autoload` lines, alongside the OS patterns (backtick /
`system` / `spawn`) described on [[wile dependencies|wile-dependencies]].
A gem whose *commands* a file shells out to without loading the library
is declared with the special comment:

  ```ruby
  # wile: require 'colora'
  ```

(`.bin/pane`, which runs `system('colora')` and
`system('rubocop bin lib')`.) The same form appears in
`lib/wile/tasks/review.rb` (`reek`, `rubocop`) and `lib/wile.rb`
(`tmuxinator`). A bare `# require` counts for nothing — the #21
conversion landed in `19ab630` + `b60dd64`, and no `# Also:` sites
remain in the tree (21 `# wile: require` sites at `0a27f2d`). When
you add a `system('some-gem-command')` call, add the `# wile: require`
line with it.

The commented require is load-bearing, not decoration: a gem that is only
ever invoked as a command leaves no other trace for the scrape as a *gem*,
so without the comment it never reaches the Gemfile as a runtime gem.
(That is only the Gemfile half: the shelled-out command itself is still
scraped as an OS dependency and reaches the generated gemspec as an
`s.requirements` entry via `gemspec_os`.) That is how `colora` and `reek`
were missing from the Gemfile until upstream `381192b` added the missing
comments (and the entries).

## Examples

```console
$ wile gemfile
```

## Gotchas

- It always scans git-tracked files (`Project.rbfiles` over `Git.files`):
  an untracked `.rb` file is invisible until it is `git add`ed.
- Versions are not pinned — names only. The real dependency data lives in
  the generated gemspec.
