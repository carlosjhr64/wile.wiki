# wile dependencies

Lists the project's Ruby gem and system-command dependencies by scraping the
source.

## Help

```console
$ wile help dependencies

## wile dependencies ##
List ruby and system dependencies.
Usage:
  wile dependencies # list ruby dependencies
```

## How it works

`Dependencies#dependencies` walks every Ruby file (`Project.rbfiles`,
including shebang-ruby executables) and applies four scrape patterns
(`DEPENDENCY_SCRAPES`): the `# wile: os` directive becomes OS
dependencies; `# wile: require`, real `require` lines in non-comment
code, and `autoload` lines become gem dependencies. Backtick / `system` /
`spawn` scrapes are gone — OS dependencies come only from `# wile: os`
declarations. Files matched by `.gemignore` count as development
dependencies; the rest are runtime. Each name is resolved: `gem which`
for gems (`gem_which`), `which` plus a version probe for commands
(`os_which`). Unresolvable names warn in red and report as "Missing".

It always walks git-tracked files: `Project.rbfiles` is `Git.files`
filtered to Ruby files, so an untracked `.rb` file is invisible until
it is `git add`ed.

Output is four sections: `## runtime ##`, `## development ##`,
`## system-run ##`, `## system-dev ##`, each `name  version` — the version
column prints `version || type`, so a found command with no version prints
`os`. Stdlib requires are silently dropped from the sections: `geminfo`
selects only `type == :gem`.

## Examples

```console
$ wile dependencies
```

## Gotchas

- This is the data source for `wile gemfile` and the generated gemspec's
  requirements.
- Version probing for OS commands is fallback-only: `os_which` asks
  `CommandVersion#version`, which tries the registry probe first and
  then guesses silently (`--version`, `-v`, `-V`, then the man page)
  — nothing is printed for the attempts.
- The scrape counts commented lines only through the special form:
  `wile dependencies` lists `reek`, `rubocop`, and `colora`, which
  in-tree occur as `# wile: require` comments (`review.rb`,
  `.bin/pane`, `test/test_helper.rb`, `test/tc_reek`,
  `test/tc_rubocop`, `test/tc_cucumber_slow`, `test/tc_tags`,
  `test/tc_lexicon`, `.irbrc`) — a real `require` counts, `# wile: require` counts,
  and a bare `# require` counts for nothing. See
  [[Technical Debt|Technical-Debt]] and [[wile gemfile|wile-gemfile]].
- The scrape is regex-based, not AST-based; unusual formatting can miss or
  misclassify.
- OS commands are surfaced by the Prism `OsScanner` in `tc_comments`
  (visiting xstring and call nodes): an undeclared shell-out prints a
  yellow `Unregistered os command` alert — unless the line ends with
  `# permit` — fail-less, like the rest of that check.
