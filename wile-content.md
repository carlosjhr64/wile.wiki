# wile content

Shows a file's methods, constants, and names, color-coded by how each name
resolves. Think of it as a table of contents with a linter's eye.

## Help

```console
$ wile help content

## wile content ##
Options:
  --dump       dumps SEXP
  --raw        simple output
Usage:
  wile content <filename>+ [--dump] [--raw] # show file's contents
```

## How it works

`lib/wile/tasks/content.rb:15`. Each file is parsed through
`CodeContent` (`lib/wile/autoloads/code_content.rb`), which walks the Prism
AST and emits a normalized outline: `def Scope#name` lines for methods,
`casgn Scope::NAME Type` lines for constants, and indented `  name` lines for
everything a method body references. `Content`
(`lib/wile/autoloads/content.rb`) then colors each name:

- **green** — defined in this file (`@mlc`, from
  `CodeStats.method_line_count`, `lib/wile/autoloads/code_stats.rb`)
- **light blue** — a `Const.method` form the pristine Ruby subprocess
  confirms responds to (checked via `Responds`,
  `lib/wile/autoloads/responds.rb`, `METHOD_CALL`:
  `/^[A-Z]\w*(?:::[A-Z]\w*)*[.#](?:\w+[!=?]?|\[\])$/` — `::` chains,
  `#` instance methods, and `?` / `!` / `[]` suffixes included; `.`
  checks `respond_to?`, `#` checks `method_defined?`)
- **cyan** — a `Kernel` method or reserved word (`private`, `using`, `pp`, ...)
- **magenta** — a constant of unknown or wrong type; also `.new` with no
  `#initialize`, and a method call on a constant of unknown type
- **red** — unresolvable; sets a flag and `content` exits `2`
  (`EX_STOP`), printing `unresolved calls` to stderr
  (`content.rb:18`)

`--raw` skips the colorized analysis but still prints the `pp`'d
method-line-count hash before the normalized outline.
`--dump` skips everything and prints the raw Prism SEXP
(`CodeContent.ast`, `content.rb:38`), warning a gray `# <filename>`
heading to stderr first.

## Examples

```console
$ wile content lib/wile/tasks/bump.rb
$ wile content lib/wile.rb --raw
$ wile content lib/wile/usage.rb --dump
```

## Gotchas

- Missing files warn (`File not found: ...`) and are skipped; with no valid
  files it raises `No files selected.` — a `RuntimeError`, so it exits `1`,
  not `70`.
- `--dump` and `--raw` together exit 64: `content.rb:24-25` raises
  `UsageError, 'content: Cannot combine --dump and --raw.'` Flags must
  follow the filenames.
- Exit 2 with the message `unresolved calls` is the `wile review`
  stop signal, not a failure: the raise (`content.rb:18`) prints
  the reason in red on stderr by design (2026-11-24; the bare
  `raise 'STOP:'` before it was silent), and `review` treats the
  nonzero exit as a failed check that stops auto-advance, printing
  its own "Failed: content" line.
- The stdlib check opens exactly one persistent `ruby` subprocess
  (`IO.popen`, via `Responds`) and reuses it for every name, so it is
  slow on files with many external calls but not one-subprocess-per-name
  slow.
