# wile receivers

Lists variable and constant names whose assignments resolve to a
known built-in Ruby receiver type: Array, Float, Hash, Integer,
Set, String, and Time. Only `lib/**/*.rb` files are analyzed —
`bin/`, `test/`, and `features/` are invisible to `receivers`.
Unlike `methods`, the scan is over `Dir.glob`, so untracked files
under `lib/` are included.

## Help

```console
$ wile help receivers

## wile receivers ##
Lists variable and constant names assigned to known Ruby types in lib/**/*.rb.
Usage:
  wile receivers # list variable and constant names by receiver type
```

## How it works

`Wile::Receivers` walks each file's Prism AST (`Prism.parse_file`
plus a recursive `compact_child_nodes` walk) and records every
local, instance, class, global, and constant write (`=` and `||=`),
including constant paths (`Foo::ITEMS`). Each right-hand side is
classified by `Receivers.classify`, which unwraps a trailing
`.freeze` and matches literals and constructors against the seven
types — a bare call with no receiver (`Array(...)`, `String(...)`)
counts as a Kernel coercion.

Each type then prints under a blue heading, its names sorted and
deduplicated, via `Array#display`. Empty type tables are omitted.

Detected types:

- **Array** — array literals (`[...]`, `%w[...]`, `%i[...]`),
  `Array.new`, `Array[...]`, and `Array(...)`.
- **Float** — float literals and `Float(...)`.
- **Hash** — hash literals (`{...}`), `Hash.new`, `Hash[...]`, and
  `Hash(...)`.
- **Integer** — integer literals and `Integer(...)`.
- **Set** — `Set.new` and `Set[...]`.
- **String** — string and interpolated string literals, `String.new`,
  and `String(...)`.
- **Time** — `Time.new`, `Time.now`, `Time.at`, `Time.utc`, `Time.gm`,
  `Time.local`, `Time.mktime`, `Time.parse`, `Time.strptime`, and
  `Time.iso8601`.

## Examples

```console
$ wile receivers
```

## Gotchas

- Only `lib/` is analyzed. `bin/`, `test/`, and `features/` are
  invisible to `receivers` — but untracked files under `lib/` are
  included, unlike `methods`, which sees only git-tracked files.
- Only literals, constructors, and Kernel coercions are recognized.
  An assignment whose right-hand side is a method call or an
  expression (`x = get_list`, `x = 1 + 2`) is not listed at all.
- Only a single trailing `.freeze` is unwrapped: `[1].freeze.freeze`
  is not recognized as an Array.
- Only the leaf name is listed for constant paths, so `Foo::ITEMS`
  and `Bar::ITEMS` collapse into one `ITEMS` entry.
- The task takes no arguments; `wile receivers foo` exits 64 with
  the usage text.

See also the RECEIVERS section of the man page.
