# wile dependencies

Lists the project's Ruby gem and system-command dependencies by scraping the
source.

## Help

```console
$ wile help dependencies

## wile dependencies ##
If the 'git' token is given, then
it will only look at ruby file in git.
Usage:
  wile dependencies [git] # list ruby dependencies
```

## How it works

`lib/wile/tasks/dependencies.rb:20-30`. `Dependencies#dependencies`
(`lib/wile/autoloads/dependencies.rb:19-38`) walks every Ruby file
(`Project.rbfiles`, including shebang-ruby executables) and applies five
scrape patterns (`DEPENDENCY_SCRAPES`, `dependencies.rb:60-66`): `require`
and `autoload` lines become gem dependencies; backtick comments,
backtick commands, and `system`/`spawn` calls become OS dependencies. Files
matched by `.gemignore` count as development dependencies; the rest are
runtime. Each name is resolved: `gem which` for gems
(`gem_which`, `dependencies.rb:94-103`), `which` plus a version probe for
commands (`os_which`, `dependencies.rb:106-119`). Unresolvable names warn
in red and report as "Missing".

With the `git` token, `Project.rbfiles` switches to `Git.files` — git-tracked
files only. "Walks every Ruby file" is true only without the token.

Output is four sections: `## runtime ##`, `## development ##`,
`## system-run ##`, `## system-dev ##`, each `name  version` — the version
column prints `version || type`, so a found command with no version prints
`os`. Stdlib requires are silently dropped from the sections: `geminfo`
selects only `type == :gem`.

## Examples

```console
$ wile dependencies
$ wile dependencies git
```

## Gotchas

- This is the data source for `wile gemfile` and the generated gemspec's
  requirements (`lib/wile/autoloads/gemspec.rb`).
- Version probing for OS commands is fallback-only: `os_which` tries the
  `CommandVersion` registry first and only then probes `--version`, `-v`,
  `-V`, printing a magenta "trying" line (to stderr) for each attempt —
  noisy but honest.
- The scrape is regex-based and its patterns are unanchored, so commented
  lines count too: `wile dependencies` lists `reek`, `rubocop`, and
  `colora`, which in-tree occur only as `# Also:` / `# require` comments.
  That is the live behaviour today, but it is not the going-forward rule —
  settled [[Technical Debt|Technical-Debt]] #21 replaces `# Also:` +
  `# require` with `# wile: require` (a real `require` counts,
  `# wile: require` counts, a bare `# require` counts for nothing, and
  `DEPENDENCY_SCRAPES` must stop matching commented lines). The change is
  decided but unimplemented; see [[wile gemfile|wile-gemfile]] for the
  full transitional state.
- The scrape is regex-based, not AST-based; unusual formatting can miss or
  misclassify.
