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

It builds a project-file → template-file map from the template
(`p2c_and_missing`, via `Cache#p2c_hash`), honoring `.wileignore`.
Files present in the template but missing from the project print under
`# Missing:` in red. Each present file is diffed against its template
counterpart: `diff -sq` by default (output discarded, only the
pass/fail marker is shown), and `diff --color=always` — plain `diff`
when colorization is disabled (piped output, `NO_COLOR`, or
`TERM=dumb`) — when a matcher is given and the diff itself is shown.
`.erb` template files are rendered with the project's info before
diffing (`diff_erb`), so the comparison is against what the template
*would* generate.

Markers and colors: `✓` green identical, `Δ` blue expected-but-changed,
`✗` red different. The expected list is `EXPECTED_CHANGES`: README.md;
`.ruby-version`, `.version`, `.irbrc`, `.config.fish`; anything under
`lib/`, `bin/`, `.bin/`, `.git/`, `man/`, `.wile/`; `Gemfile`,
`TODO.md`, `CREDITS.md`, `History.txt`; the ignore files
(`.gemignore`, `.gitignore`, `.wileignore`); `.dictionary`,
`.lexicon`; the rubocop/reek/cucumber configs;
`features/support/env.rb` and
`features/step_definitions/command_steps.rb`; and
`test/test_helper.rb`. Template custom tasks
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
  exception is an empty result: `filter_p2c` raises `No files found.`
  when the map is empty, and `select_matches` raises `No match: …`
  when matchers filter everything out, so `wile compare zzznopezzz`
  exits `1`.
- `compare` takes no options: `wile compare --trace` exits `64`.
  `--trace` appears in the README's global options list, but `compare`'s
  usage takes only matchers.
