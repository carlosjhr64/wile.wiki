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
generated `tmp/.lexicon` (`diff --color` on a tty, plain `diff`
otherwise), and — unless `--check` — prompts
`Update lexicon (Yes/No)?: `, copying `tmp/.lexicon` over `.lexicon`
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

- Like `dictionary`, the prompt accepts either case: an answer
  starting with `Y` or `y` (`/^[Yy]/`, `lexicon.rb:35`). `--yes`
  skips the prompt entirely.
- The task's diff is plain native `diff` (`diff --color` on a tty): the old `colordiff` dependency is retired (`15dff42`), so there is no missing-colordiff failure mode any more. The `system` result is still ignored, and the test itself uses `diff` vs `diff --color=always` by the same colorization gate (`cache/test/tc_lexicon:23`).
- Requires the `parser` gem (`ruby-parse`); the test file notes this in a
  commented-out require. Forward note: under the decided Technical Debt
  #21 semantics, that bare `# require 'parser'` comment
  (`cache/test/tc_lexicon:9`) will count for nothing and will need
  `# wile: require 'parser'` — the `ruby-parse` invocation via
  `IO.popen` matches no system/spawn OS scrape, so the comment is its
  only declaration.
