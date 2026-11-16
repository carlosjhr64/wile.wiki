# wile mkdir

Scaffolds a new project from the `cache/` template.

## Help

```console
$ wile help mkdir

## wile mkdir ###
Usage:
  wile mkdir <dirname> # creates project dirname
```

## How it works

`lib/wile/tasks/mkdir.rb:11-17`. The dirname must match `/^[\w-]+$/`
(letters, digits, underscore, dashes) and must not exist. Then
`Cache#make` (`lib/wile/autoloads/cache.rb:40`) does three things:

1. Copies the whole `cache/` tree to `<dirname>` (`FileUtils.cp_r`).
2. Renders every `.erb` file with the new project's info (`erb_convert`,
   `cache.rb:107-119`): the `.erb` suffix is dropped, and a *trailing*
   segment named `project` is renamed to the project name (the rename
   itself is `cfile2pfile`, `cache.rb:65`, called from `erb_convert`).
   A mid-path `project/` segment is not renamed; the trailing-segment
   rename is the same one `compare`/`cp` use. Template variables come
   from `Info` (`@project`, `@module` = PascalCase, `@username`,
   `@email`, `@year`, `@date`) plus `RUBY_VERSION`.
3. Runs `git init` in the new directory and moves the template's
   `git/hooks/` into `.git/hooks/` (`git_init`, `cache.rb:51`), so the
   pre-commit hook ships with the project.

## Examples

```console
$ wile mkdir mygem
$ cd mygem
```

## Gotchas

- Dirname is the project name. It must be a single word of letters,
  digits, underscores, and dashes, and the directory must not
  already exist.
- The project's `.wileignore` (root: excluding `examples/` *and*
  `test/tc_lib_tests`, the settled deliberate exclusion — only the
  template's `cache/.wileignore` excludes `examples/` alone) is honored by
  [[wile compare|wile-compare]], [[wile cp|wile-cp]], and [[wile tc|wile-tc]],
  but *not* by `mkdir` itself — `make` copies the whole cache tree, so
  `examples/` ships in new projects.
- The scaffold includes `tmp/README.md` (template `cache/tmp/`,
  upstream `0268ffa`), so `tmp/` exists for `wile test`,
  [[wile dictionary|wile-dictionary]], and [[wile lexicon|wile-lexicon]]
  on disk. But the project's `.gitignore` ignores `tmp` as a whole, so
  the README is not tracked by a normal `git add` — force-add it
  (`git add -f tmp/README.md`), as Wile itself does, if a clone of the
  new project must keep `tmp/` too.
