# wile methods

Classifies every method in `lib/` into seven overlapping lists:
undefined, implicit, unused, independent, isolated, shared, reused.
The lists are not a partition — see below. Only git-tracked
`lib/**/*.rb` files are analyzed, and only for a single-root gem
layout — a gem with both `lib/wile/*.rb` and `lib/coyote/*.rb` is
not supported (BUG-1, closed by design). Renamed from `smell` on
2026-11-21 (`2921cc3`).

## Help

```console
$ wile help methods

## wile methods ##
Classify methods in your code:
* Undefined: methods that are not defined in your code
* Implicit: constructors that are called but not defined
* Unused: methods that are defined but not used
* Independent: methods that do not depend on other methods
* Isolate: methods that are not used and do not depend on other methods
* Shared: methods that are used by other files
* Reused: method names that are used by multiple classes
Usage:
  wile methods [match+] [--name=list-name] # classify methods in your code
```

## How it works

`Wile::Methods` (`lib/wile/autoloads/methods.rb`) builds a `CodeData`
per git-tracked `.rb` file under `lib/` — recording each method's
dependencies, dependants, and external references — then resolves
cross-file references: an external call that matches a defined method
links the two files' dependency/dependant lists
(`selected_method`, `lib/wile/autoloads/methods.rb:49-54`): `.new`
becomes `#initialize`, `#method` becomes `Kernel#method`, and
`.method` becomes `#method`. Whatever external calls remain
unresolved land in `undefined_methods` — unless they resolve to a
known constant (`known_constant?`), or are skipped as a duck call, a
common Ruby method name, or a skipped receiver (`options`, `it`, or
a trailing underscore).

Each list is then printed under a blue heading (`DisplayLists`,
`lib/wile/tasks/methods.rb:67,89,98,114,119,136,146`):

- **Undefined** — called but never defined in this project. Standard
  library calls print magenta with a `☰` mark, `Object` methods cyan
  with a `◇` mark; the rest print uncolored. "Not defined in this
  project" is the semantic, not a verdict — the Responds gap is
  accepted by design (see [[Technical Debt|Technical-Debt]]). Live
  at `05aa1c8`: 16.
- **Implicit** — `.new` calls on project classes with no explicit
  `initialize`. Live at `05aa1c8`: 4 (`ConsoleBlocks.new`,
  `GemInfo.new`, `Wile::CodeContent.new`, `Wile::CodeStats.new`).
- **Unused** — defined but never called, including `attr_*` and
  `Struct` accessors. Live at `05aa1c8`: 117.
- **Independent** — calls nothing itself, whether or not it is
  called. Live at `05aa1c8`: 127.
- **Isolate** — neither calls nor is called. Live at `05aa1c8`: 25.
- **Shared** — called from a different file than its own. Live at
  `05aa1c8`: 158.
- **Reused** — the same method name defined in more than one scope
  (`initialize` excluded). Live at `05aa1c8`: 135.

Matchers (regexes, `Regexp.new`) filter methods by name;
`--name=<pattern>` is an unanchored, case-insensitive substring
match over the list names, not an exact list name — a short pattern
matching several list names shows several lists (`--name=un` shows
Undefined and Unused).

The lists overlap: Isolate (neither calls nor is called) is a subset
of both Unused (not called) and Independent (calls nothing), so one
method can appear in three lists at once.

## Examples

```console
$ wile methods
$ wile methods order --name=unused
$ wile methods --name=undefined
```

## Gotchas

- Only `lib/` is analyzed. `bin/`, `test/`, and `features/` are invisible
  to `methods`.
- The analysis is name-based (Prism AST, not runtime), so metaprogramming,
  `send`, and dynamic dispatch are misclassified or land in Undefined.
  Treat Undefined as a lead, not a verdict.
- A method used only by tests still counts as unused.
- The `recognized?` self-match fix is at `05aa1c8` (Unused 116 -> 117).
- There is no `features/wile_methods.feature` yet — a future TODO
  ([[Technical Debt|Technical-Debt]]).

See also the METHODS section of the man page (`man/wile.md:380-418`).
