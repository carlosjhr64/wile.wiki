# wile lexicon

Checks the project's code lexicon against `.lexicon` and offers to update it.

## Help

```console
$ wile help lexicon

## wile lexicon ##
Usage:
  wile lexicon [--check] [--yes] # view changes and update lexicon
```

## How it works

`lib/wile/tasks/lexicon.rb:14-40`. Same shape as
[[wile dictionary|wile-dictionary]]. It runs `test/tc_lexicon
--verbose=silent`. On failure it shows a `diff` of `.lexicon` vs the
generated `tmp/.lexicon` (`diff --color` unless colorization is
disabled, plain `diff` otherwise), and — unless `--check` — prompts
`Update lexicon? [y/N]: `, copying `tmp/.lexicon` over `.lexicon`
on confirmation. Prints `OK` on success, `Fail` and exit `1` otherwise.

The test (`cache/test/tc_lexicon`) runs `ruby-parse` over `bin/*` and
`lib/**/*.rb`, extracts every symbol via Ruby `text.scan(/:@?(\w+)/)`
over the `ruby-parse` output, sorts and dedupes
them into `tmp/.lexicon`, and fails if it differs from `.lexicon`. So the
lexicon is the project's accepted vocabulary of symbols.

## Examples

```console
$ wile lexicon
$ wile lexicon --check
$ wile lexicon --yes
```

## Gotchas

- Like `dictionary`, the prompt (`Utilities.confirm?`,
  `utilities.rb:76-82`) accepts `Y`, `y`, `Yes`, or `yes`
  (`/^[Yy]([Ee][Ss])?$/`). `--yes`
  skips the prompt entirely.
- The task's diff is plain native `diff` (`diff --color` unless
  colorization is disabled): the old `colordiff` dependency is retired (`15dff42`), so there is no missing-colordiff failure mode any more. The `system` result is still ignored, and the test itself uses `diff` vs `diff --color=always` by the same colorization gate (`diff_output`, `test_helper.rb:41-44`).
- Requires the `parser` gem (`ruby-parse`); `parser` / `ruby-parse`
  are declared at `cache/test/tc_lexicon:6-7` (`# wile: require` and
  `# wile: os`).
