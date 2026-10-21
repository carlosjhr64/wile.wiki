# wile dictionary

Checks the project's words against `.dictionary` and offers to update it.

## Help

```console
$ wile help dictionary

## wile dictionary ##
Usage:
  wile dictionary [--check] # view changes and update dictionary
```

## How it works

`lib/wile/tasks/dictionary.rb:18-31`. It runs `test/tc_dictionary
--verbose=silent`. If the test passes, prints `OK`. If it fails, it shows a
`colordiff` of `.dictionary` vs the generated `tmp/dictionary`, and — unless
`--check` — prompts `Update dictionary(Yes/No)?: ` and copies
`tmp/dictionary` over `.dictionary` on confirmation. Any other outcome prints
`Fail` and exits `1`.

The test (`cache/test/tc_dictionary`) extracts every word from `README.md`,
`bin/*`, and `lib/**/*.rb`, lowercases and dedupes them, and flags words whose
3-letter chunks are all absent from the compressed word list `test/cons.gz`.
New words land in `tmp/dictionary`; `.dictionary` is the accepted list.

## Examples

```console
$ wile dictionary
$ wile dictionary --check
```

## Gotchas

- The prompt only accepts an answer containing an uppercase `Y`
  (`dictionary.rb:28`). Lowercase "yes" is rejected. Possible TODO:
  accept case-insensitive yes — see [[Technical Debt|Technical-Debt]] (L11).
- `--check` never prompts; it reports the diff and exits `1` on mismatch.
