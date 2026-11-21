# wile note

Prints every `# NOTE` comment found in the project's Ruby files.

## Help

```console
$ wile help note

## wile note ##
Puts each NOTE line.
Usage:
  wile note [<match>+] # scrape ruby files for NOTE comments
```

## How it works

`lib/wile/tasks/note.rb:16-27`. For each Ruby file (`Project.rbfiles` —
`.rb` files plus shebang-ruby executables, git-tracked only), optionally
filtered by matchers against the filename, it reads the file in Ruby
and greps the lines for `/#\s*NOTE/` (`File.foreach(fn).grep`,
`note.rb:26`) and prints the filename in blue followed by the matching
lines. Files with no matches are silent. `features/fixtures/` is
skipped unless a matcher is given.

## Examples

```console
$ wile note
$ wile note order
```

## Gotchas

- Matchers filter *files*, not note text. To search note contents, pipe
  through grep.
