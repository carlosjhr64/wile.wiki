# wile dependencies

Lists the project's Ruby gem and system-command dependencies by scraping the
source.

## Help

```console
$ wile help dependencies

## wile dependencies ##
List ruby dependencies.
Usage:
  wile dependencies # list ruby dependencies
```

## How it works

`lib/wile/tasks/dependencies.rb:15-23`. `Dependencies#dependencies`
(`lib/wile/autoloads/dependencies.rb:22-30`) walks every Ruby file
(`Project.rbfiles`, including shebang-ruby executables) and applies six
scrape patterns (`DEPENDENCY_SCRAPES`, `dependencies.rb:57-64`): the
`# wile: os` directive and backtick commands, `system`/`spawn` calls
become OS dependencies; `# wile: require`, real `require` lines in
non-comment code, and `autoload` lines become gem dependencies. Files
matched by `.gemignore` count as development dependencies; the rest are
runtime. Each name is resolved: `gem which` for gems
(`gem_which`, `dependencies.rb:112`), `which` plus a version probe for
commands (`os_which`, `dependencies.rb:144`). Unresolvable names warn
in red and report as "Missing".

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
  requirements (`lib/wile/autoloads/gemspec.rb`).
- Version probing for OS commands is fallback-only: `os_which` asks
  `CommandVersion#version`, which tries the registry probe first and
  then guesses silently (`--version`, `-v`, `-V`, then the man page)
  — nothing is printed for the attempts.
- The scrape counts commented lines only through the special form:
  `wile dependencies` lists `reek`, `rubocop`, and `colora`, which
  in-tree occur as `# wile: require` comments (`review.rb`,
  `.bin/pane`) — a real `require` counts, `# wile: require` counts,
  and a bare `# require` counts for nothing, since the #21 conversion
  landed (`19ab630` + `b60dd64`). See [[Technical Debt|Technical-Debt]]
  and [[wile gemfile|wile-gemfile]].
- The scrape is regex-based, not AST-based; unusual formatting can miss or
  misclassify.
