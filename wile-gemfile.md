# wile gemfile

Writes a `Gemfile`, generated from the project's scraped
dependencies.

## Help

```console
$ wile help gemfile

## wile gemfile ##
Generates project Gemfile from dependencies.
Options:
  --dump       prints Gemfile to stdout instead of writing
Usage:
  wile gemfile [--dump] # generate Gemfile from dependencies
```

## How it works

It builds a `Gemspec` object — which runs the same dependency scrape as
[[wile dependencies|wile-dependencies]] — then writes the file
(default `Gemfile`). `GemfileWriter` emits `source`, then
`## runtime ##` and `## development ##` sections listing the runtime
and development gem names (deduped, sorted; `dev -= run` removes
*runtime* gems from the *dev* list, not the other way round).
`--dump` prints the Gemfile to stdout instead of writing it.

## Declaring dependencies: real requires and `# wile: require`

The scrape (`DEPENDENCY_SCRAPES`, four patterns) matches a real
`require '…'` in non-comment code, plus `autoload` lines, alongside the
`# wile: os` directive described on
[[wile dependencies|wile-dependencies]]. OS dependencies come only from
`# wile: os` declarations, not from scraping shell-outs. A gem whose
*commands* a file shells out to without loading the library is declared
with the special comment:

  ```ruby
  # wile: require 'colora'
  ```

(`.bin/pane`, which runs `system('colora')` and
`system('rubocop bin lib')`.) The same form appears in
`lib/wile/tasks/review.rb` (`reek`, `rubocop`), `lib/wile.rb`
(`tmuxinator`), `test/test_helper.rb` (`reek`, `rubocop`),
`test/tc_reek` (`reek`), `test/tc_rubocop` (`rubocop`),
`test/tc_cucumber_slow` (`cucumber`), `test/tc_tags`
(`ripper-tags`), `test/tc_lexicon` (`parser`), and `.irbrc`
(`irbtools`). A bare `# require` counts for nothing. When
you add a `system('some-gem-command')` call, add the `# wile: require`
line with it.

The commented require is load-bearing, not decoration: a gem that is only
ever invoked as a command leaves no other trace for the scrape as a *gem*,
so without the comment it never reaches the Gemfile as a runtime gem.
(That is only the Gemfile half: the shelled-out command reaches the
generated gemspec as an `s.requirements` entry via `format_requirements`
only if it is also declared with `# wile: os`.)

## Examples

```console
$ wile gemfile
$ wile gemfile --dump
```

## Gotchas

- Run `wile` standalone, not under `bundle exec`. Bundler's
  environment changes what `gem which` resolves: default gems
  (`erb`, `json`, `prism`) resolve into `gems/<name>-<version>/`
  paths and get counted as gem dependencies, so a `bundle exec
  wile gemfile` dump lists three runtime gems the project never
  requires. The standalone dump is the correct one; the
  `bundle exec` variance is out of scope by design.
- It always scans git-tracked files (`Project.rbfiles` over `Git.files`):
  an untracked `.rb` file is invisible until it is `git add`ed.
- Versions are not pinned — names only. The real dependency data lives in
  the generated gemspec.
