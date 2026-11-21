# wile dictionary

Checks the project's words against `.dictionary` and offers to update it.

## Help

```console
$ wile help dictionary

## wile dictionary ##
Usage:
  wile dictionary [--check] [--yes] # view changes and update dictionary
```

## How it works

`lib/wile/tasks/dictionary.rb:14-40`. It runs `test/tc_dictionary
--verbose=silent`. If the test passes, prints `OK`. If it fails, it
shows a `diff` of `.dictionary` vs the generated `tmp/.dictionary`
(`diff --color` unless colorization is disabled, plain `diff`
otherwise), and — unless
`--check` — prompts `Update dictionary? [y/N]: ` and copies
`tmp/.dictionary` over `.dictionary` on confirmation. Any other
outcome prints `Fail` and exits `1`.

The test (`cache/test/tc_dictionary`) extracts every word from `README.md`,
`bin/*`, and `lib/**/*.rb`, lowercases and dedupes them, and flags a word
when *any* of its 3-letter chunks is absent from the compressed word list
`test/cons.gz` (`unrecognized?` is `!each_cons(3).all? { VALID.include? }`).
Words shorter than 3 letters are assumed good — `each_cons(3)` is empty
and `.all?` on it is true. The test writes the *entire* unrecognized set
(sorted) to `tmp/.dictionary` and asserts the diff against `.dictionary` is
empty, so `.dictionary` must equal `tmp/.dictionary` exactly: extra
hand-added entries fail just as missing ones do.

To rebuild `test/cons.gz` itself (system dictionary plus
Ruby stdlib, top 6,583 trigrams by default), see
[[maint_generate_cons|Maint-Generate-Cons]].
Remember to copy the result to `cache/test/cons.gz` as
well — the script writes `test/cons.gz` only.

## Examples

```console
$ wile dictionary
$ wile dictionary --check
$ wile dictionary --yes
```

## Gotchas

- The prompt (`Utilities.confirm?`, `utilities.rb:76-82`) accepts
  `Y`, `y`, `Yes`, or `yes` (`/^[Yy]([Ee][Ss])?$/`) — nothing longer.
  `--yes` skips the prompt entirely
  and copies `tmp/.dictionary` over `.dictionary` on a mismatch.
- `--check` never prompts; it reports the diff and exits `1` on mismatch.
