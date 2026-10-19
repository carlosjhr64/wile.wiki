# wile requirements

Checks that every system command Wile's workflow needs exists, and reports
each command's version against the expected one.

## Help

```console
$ wile help requirements

## wile requirements ##
Checks if required commands exist.
Reports the version of each command.
Usage:
  wile requirements # checks for missing system commands
```

## How it works

`lib/wile/tasks/requirements.rb:18-28`. It iterates `CommandVersion`
(`lib/wile/autoloads/command_version.rb`), which maps ~40 commands to a
version probe and an expected version — from `bash 5.2` and `git 2.39`
through Carlos's own fish plugins (`carlosjhr64/goto`, `theme-local`).
Probes are shell snippets (`COMMAND_VERSION`, `command_version.rb:7-48`),
`:fish_plugin` (greps `~/.config/fish/fish_plugins`), or `:man` (scrapes a
year from the man page).

Each result prints color-coded (`requirements.rb:31-41`): **green** exact
match, **blue** newer than expected (`2.1 > 2.0`), **magenta** older,
**red** `-` missing. This is the executable form of the wiki's "the
environment is part of the project".

## Examples

```console
$ wile requirements
```

## Gotchas

- The expected versions are Carlos's machine, hardcoded. Blue (newer) is
  fine; magenta (older) and red (missing) are the signals to act on.
- A command that exists but whose probe fails to parse a version reports
  missing with `-`, even though it's installed.
