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

- Extensionless executables only count if they're executable *and* start
  with `#!...ruby`. A non-executable script is invisible to this task.
