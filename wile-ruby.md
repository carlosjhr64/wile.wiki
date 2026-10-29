# wile ruby

Lists all Ruby files in the project.

## Help

```console
$ wile help ruby

## wile ruby ###
List all ruby files in the project.
If the 'git' token is given, then
it list all the ruby files in git.
Usage:
  wile ruby [git] # lists all ruby files
```

## How it works

`lib/wile/tasks/ruby.rb:18-21`. `Project.rbfiles`
(`lib/wile/autoloads/project.rb:30-34`) selects `.rb` files plus executable
files with a ruby shebang (`bang_ruby?`, `project.rb:36-40` — reads the first
80 bytes). With the `git` token it uses `git ls-files` instead of the
working tree (`Project.files` excludes `.git`, `project.rb:24-28`). Output
is sorted, one path per line.

## Examples

```console
$ wile ruby
$ wile ruby git
```

## Gotchas

- It's not extensionless-only: any executable file except `*.erb` counts
  if its first line (from the first 80 bytes, stripped) is a shebang
  ending in `ruby` — an executable `foo.txt` with a ruby shebang counts
  too, and `.rb` files count regardless of executability or shebang.
  Extensionless is the common case, not the rule. A non-executable,
  non-`.rb` script is invisible to this task, and a shebang with trailing
  flags does not match: `#!/usr/bin/env ruby -w` ends in `-w`, not `ruby`.
