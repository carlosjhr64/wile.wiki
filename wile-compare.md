# wile compare

Compares the current project against the `cache/` template and prints
differences. Files matching a matcher are checked; others are skipped.

## Help

```console
$ wile help compare

## wile compare ##
Compares project files with template.
Usage:
  wile compare [<match>+] # compares project with template
```

## How it works

`lib/wile/tasks/compare.rb:15-22`. It builds a project-file → template-file
map from the template (`p2c_and_missing`, `compare.rb:55`, via
`Cache#p2c_hash`, `lib/wile/autoloads/cache.rb:36`),
honoring `.wileignore`. Files present in the template but missing from the
project print under `# Missing:` in red. Each present file is diffed against its template counterpart (`compare.rb:86-95`): `diff -sq` by default (output discarded, only the pass/fail marker is shown), and `diff --color=always` — plain `diff` when colorization is disabled (piped/non-tty output) — when a matcher is given and the diff itself is shown. `.erb` template files are rendered with
the project's info before diffing (`diff_erb`, `compare.rb:103`), so the
comparison is against what the template *would* generate.

Markers and colors: `✓` green identical, `Δ` blue expected-but-changed, `✗` red different. The expected list is `EXPECTED_CHANGES` (`compare.rb:37-45`): README.md, version/dotfiles, anything under `lib/`, `bin/`, `.bin/`, `.git/`, `man/`, `.tasks/`, Gemfile,
TODO.md, CREDITS.md, History.txt, the ignore files, `.dictionary`,
`.lexicon`, and the rubocop/reek/cucumber configs. Template custom tasks
follow the same scheme: a modified one shows blue `Δ`, and a deleted
one is rejected from `# Missing:` rather than warned about. A custom
task with no template counterpart is invisible to compare by design —
compare only iterates template files. See
[[Custom Tasks|Custom-Tasks]].

Optional matchers filter which project files are checked (regex against the
project path).

## Examples

```console
$ wile compare
$ wile compare rubocop
$ wile compare test/
```

## Gotchas

- `compare` exits `0` with missing or drifted files. This is by
  design: the task is purely informational. You may diverge from the template
  in any way you like, so drift is not an error. No mismatch count is even
  computed — `compare` just prints, and the dispatcher discards the task's
  return value (`lib/wile/run.rb`); it is not meant to gate CI. The one
  exception is an empty comparison: `check_p2c!` raises when the map is
  empty or matchers filter everything out, so `wile compare zzznopezzz`
  exits `1`.
- `--trace` is not a whitelisted option for `compare`; the README's
  *global* options list (not any compare passage) is the only place
  `--trace` appears there, but `wile compare --trace` exits `64`.
- Possible TODOs (see [[Technical Debt|Technical-Debt]]): the ERB diff
  branch (`diff_erb`) doesn't `Shellwords.escape` the filename the way
  the plain branch does (M7), and `COMPARE_USAGE`'s wording wrongly
  implies matchers are required (L3).
