# wile content

Shows a file's methods, constants, and names, color-coded by how each name
resolves. Think of it as a table of contents with a linter's eye.

## Help

```console
$ wile help content

## wile content ##
Options:
  -d, --dump   dumps AST
  -r, --raw    simple output
Usage:
  wile content <filename>+ [:option] # show file's contents
```

## How it works

`lib/wile/tasks/content.rb:18-34`. Each file is parsed through
`CodeContent` (`lib/wile/autoloads/code_content.rb`), which walks the Prism
AST and emits a normalized outline: `def Scope#name` lines for methods,
`casgn Scope::NAME Type` lines for constants, and indented `  name` lines for
everything a method body references. `Content`
(`lib/wile/autoloads/content.rb`) then colors each name:

- **green** — defined in this file (`@mlc`, from
  `CodeStats.method_line_count`, `lib/wile/autoloads/code_stats.rb`)
- **light blue** — a known stdlib method (checked against a pristine Ruby
  subprocess via `Responds`, `lib/wile/autoloads/responds.rb`)
- **cyan** — a `Kernel` method or reserved word (`private`, `using`, `pp`, ...)
- **magenta** — a constant of unknown or wrong type
- **red** — unresolvable; sets a flag and `content` exits `1`
  (`content.rb:25`)

`--raw` skips the colorized analysis and prints the normalized outline.
`--dump` skips everything and prints the raw Prism AST
(`CodeContent.ast`, `content.rb:37-42`).

## Examples

```console
$ wile content lib/wile/tasks/bump.rb
$ wile content --raw lib/wile.rb
$ wile content --dump lib/wile/usage.rb
```

## Gotchas

- Missing files warn (`File not found: ...`) and are skipped; with no valid
  files it raises and exits `70`.
- The stdlib check shells out to a fresh `ruby` per name (via `Responds`),
  so it is slow on files with many external calls.
