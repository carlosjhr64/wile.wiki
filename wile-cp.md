# wile cp

Copies template files from `cache/` into the current project. Only copies
files that don't already exist, unless forced.

## Help

```console
$ wile help cp

## wile cp ##
The force option will overwrite existing files.
Usage:
  wile cp [<match>] [-f|--force|-t|--trace] # copy template files into project
```

## How it works

`lib/wile/tasks/cp.rb:11-23`. The template file map comes from
`Cache#p2c_hash` (`lib/wile/autoloads/cache.rb:48-50`), which pairs each
template file with its project path (`.erb` stripped, `project` renamed to
the real project name, `git/` mapped to `.git/`) and honors `.wileignore`.
With a matcher argument, only project paths matching the regex are copied.

`Cache#copy2project` (`cache.rb:28-44`): without `--force`, existing files
are left alone; with `--force`, they are overwritten. `.erb` files are
rendered with the project's info (`erb_result`, `lib/wile/autoloads/info.rb:22-24`);
`git/hooks/pre-commit` is installed into `.git/hooks/pre-commit`.
`--trace` prints skipped files in light black.

## Examples

```console
$ wile cp
$ wile cp rubocop --trace
$ wile cp --force
```

## Gotchas

- Without `--force` this is a safe "fill in what's missing" operation — it
  never overwrites.
- The single optional argument is a regex matched against the *project*
  path (e.g. `wile cp test/tc_` copies missing template tests).
