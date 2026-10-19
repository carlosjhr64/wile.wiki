# wile note

Prints every `# NOTE` comment found in the project's Ruby files.

## Help

```console
$ wile help note

## wile note ##
Puts each NOTE line.
Usage:
  wile note [<match>+] # scrape ruby files for note's
```

## How it works

`lib/wile/tasks/note.rb:17-27`. For each Ruby file (`Project.rbfiles` —
`.rb` files plus shebang-ruby executables), optionally filtered by matchers
against the filename, it runs `egrep '#\s*NOTE'` on the (shell-escaped)
filename and prints the filename in blue followed by the matching lines.
Files with no matches are silent.

## Examples

```console
$ wile note
$ wile note order
```

## Gotchas

- Matchers filter *files*, not note text. To search note contents, pipe
  through grep.
