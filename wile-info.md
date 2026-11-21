# wile info

Prints project info: name, version, author, README description, and gemspec
contents.

## Help

```console
$ wile help info

## wile info ##
Show as much info as found in gemspec.
Usage:
  wile info # show project info
```

## How it works

`lib/wile/tasks/info.rb:13-21`. It gathers three sources:

1. `Info.info` (`lib/wile/autoloads/info.rb`) — project name (directory
   basename), version (from `.version`, the authoritative source), username
   (from git config). Prints `# <project>`, version, author. (Email is
   also read from git config, but it surfaces in the generated gemspec,
   not in this header block.)
2. `Readme` (`lib/wile/autoloads/readme.rb`) — the `## DESCRIPTION` section
   of `README.md`. Prints `## Description`.
3. `Gemspec` (`lib/wile/autoloads/gemspec.rb`) — the generated gemspec's file
   list, executables, runtime gems, and development gems, each under its own
   heading. Note the scope: both `info` and `gemfile` build `Gemspec.new`
   with no token; both scan git-tracked files only.

## Examples

```console
$ wile info
```

## Gotchas

- The gemspec is *generated* on the fly from scraped dependencies, so `info`
  runs the full dependency scrape. It's not reading `<project>.gemspec`
  off disk.
