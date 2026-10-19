# wile compare

Compares the current project against the `cache/` template and prints
differences. Files matching a matcher are checked; others are skipped.

## Help

```console
$ wile help compare

## wile compare ###
Usage:
  wile compare [<match>+] # compares project with template
```

## How it works

`lib/wile/tasks/compare.rb:15-23`. It builds a project-file → template-file
map from the template (`Cache#p2c_hash`, `lib/wile/autoloads/cache.rb:48-50`),
honoring `.wileignore`. Files present in the template but missing from the
project print under `# Missing:` in red. Each present file is diffed against
its template counterpart (`compare.rb:96-110`): `diff -sq` by default,
`colordiff` when a matcher is given. `.erb` template files are rendered with
the project's info before diffing (`diff_erb`, `compare.rb:112-119`), so the
comparison is against what the template *would* generate.

Colors: green identical, blue different-but-tolerated, red different.
The tolerated list is `TOLERATE_DIFFERENT` (`compare.rb:27-38`): README.md,
version/dotfiles, anything under `lib/`, `bin/`, `.bin/`, `.git/`, Gemfile,
TODO.md, CREDITS.md, History.txt, the ignore files, `.dictionary`,
`.lexicon`, and the rubocop/reek/cucumber configs.

Optional matchers filter which project files are checked (regex against the
project path).

## Examples

```console
$ wile compare
$ wile compare rubocop
$ wile compare test/
```

## Gotchas

- `compare` always exits `0`, even with missing or drifted files. This is by
  design: the task is purely informational. You may diverge from the template
  in any way you like, so drift is not an error. The mismatch count is
  computed (`compare.rb:17,71-83`) but the dispatcher discards the task's
  return value (`lib/wile.rb:33`); it is not meant to gate CI.
- `--trace` is not a whitelisted option for `compare`; the README console
  markers claim otherwise, but `wile compare --trace` exits `64`.
