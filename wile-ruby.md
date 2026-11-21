# wile ruby

Lists all Ruby files in the project.

## Help

```console
$ wile help ruby

## wile ruby ##
List ruby files in the project.
Usage:
  wile ruby [<match>+] # lists ruby files
```

## How it works

`lib/wile/tasks/ruby.rb:16-24`. `Project.rbfiles`
(`lib/wile/autoloads/project.rb:43-45`) selects `.rb` files plus executable
files with a ruby shebang (`bang_ruby?`, `project.rb:47-55` — reads the first
80 bytes and requires `ruby` after `#!`). It always walks git-tracked files (`Git.files`): an untracked
`.rb` file is invisible until it is `git add`ed. Output
is sorted, one path per line.

## Examples

```console
$ wile ruby
$ wile ruby tasks
```

## Gotchas

- It's not extensionless-only: any executable file except `*.erb` counts
  if its first line (from the first 80 bytes, stripped) contains `ruby`
  as a word — an executable `foo.txt` with a ruby shebang counts
  too, and `.rb` files count regardless of executability or shebang.
  Extensionless is the common case, not the rule. A non-executable,
  non-`.rb` script is invisible to this task, and a shebang with trailing
  flags matches too: `#!/usr/bin/env ruby -w` contains `ruby` as a word
  (`\bruby\b`), so it counts.
