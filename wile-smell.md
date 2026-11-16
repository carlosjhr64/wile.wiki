# wile smell

Classifies every method in `lib/` into overlapping lists: undefined,
unused, independent, isolated, shared, reused. The lists are not a
partition — see below.

## Help

```console
$ wile help smell

## wile smell ##
Classify methods in your code:
* Undefined: methods that are not defined in your code
* Unused: methods that are defined but not used
* Independent: methods that are used but do not depend on other methods
* Isolate: methods that are not used and do not depend on other methods
* Shared: methods that are used by other files
* Reused: method names that are used by multiple classes
Usage:
  wile smell [match+] [--name=list-name] # classify methods in your code
```

## How it works

`lib/wile/tasks/smell.rb:31-38`. `Smell`
(`lib/wile/autoloads/smell.rb`) builds a `CodeData` per `.rb` file under
`lib/` — recording each method's dependencies, dependants, and external
references — then resolves cross-file references: an external call that
matches a defined method links the two files' dependency/dependant lists
(`add_undefined_methods`, `lib/wile/autoloads/smell.rb:97`). Whatever
external calls remain unresolved land in `undefined_methods` — unless
they resolve to a known constant (`known_constant?`), and some never
get that far: `CodeData`'s `add_external` already diverts stdlib calls
elsewhere and drops Kernel calls, so not every unresolved call lands
in Undefined.

Each list is then printed under a blue heading (`display`, `smell.rb:42-48`):

- **Undefined** — called but never defined (red, unless it's a known
  `Class` method like `String.new`, which prints uncolored).
- **Unused** — defined but never called.
- **Independent** — calls nothing itself, whether or not it is called.
- **Isolate** — neither calls nor is called.
- **Shared** — called from a different file than its own.
- **Reused** — the same method name defined in more than one scope
  (`initialize` excluded).

Matchers (regexes) filter methods by name; `--name=<pattern>` is an
unanchored pattern match over the list names, not an exact list name — a
short pattern matching several list names shows several lists (the
`--name=unused` example works because it matches only Unused).

The lists overlap: Isolate (neither calls nor is called) is a subset of
both Unused (not called) and Independent (calls nothing), so one method
can appear in three lists at once.

Note: the Help block above is quoted verbatim, and its Independent
wording ("methods that are used but do not depend on other methods")
differs from the implementation too — Independent never checks whether
a method is called.

## Examples

```console
$ wile smell
$ wile smell order --name=unused
$ wile smell --name=undefined
```

## Gotchas

- Only `lib/` is analyzed. `bin/`, `test/`, and `features/` are invisible
  to `smell`.
- The analysis is name-based (Prism AST, not runtime), so metaprogramming,
  `send`, and dynamic dispatch are misclassified or land in Undefined.
  Treat Undefined as a lead, not a verdict.
- A method used only by tests still counts as unused.
