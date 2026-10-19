# wile lexicon

Checks the project's code lexicon against `.lexicon` and offers to update it.

## Help

```console
$ wile help lexicon

## wile lexicon ##
Usage:
  wile lexicon [--check] # view changes and update lexicon
```

## How it works

`lib/wile/tasks/lexicon.rb:18-31`. Same shape as [[wile dictionary|wile-dictionary]].
It runs `test/tc_lexicon --verbose=silent`. On failure it shows a `colordiff`
of `.lexicon` vs the generated `tmp/lexicon`, and — unless `--check` —
prompts `Update lexicon(Yes/No)?: `, copying `tmp/lexicon` over `.lexicon`
on confirmation. Prints `OK` on success, `Fail` and exit `1` otherwise.

The test (`cache/test/tc_lexicon`) runs `ruby-parse` over `bin/*` and
`lib/**/*.rb`, extracts every symbol (`egrep -o ':@?\w+'`), sorts and dedupes
them into `tmp/lexicon`, and fails if it differs from `.lexicon`. So the
lexicon is the project's accepted vocabulary of symbols.

## Examples

```console
$ wile lexicon
$ wile lexicon --check
```

## Gotchas

- Like `dictionary`, the prompt only accepts an answer containing uppercase
  `Y` (`lexicon.rb:28`).
- Requires the `parser` gem (`ruby-parse`); the test file notes this in a
  commented-out require.
