# wile smell

Classifies every method in `lib/` into lists: undefined, unused,
independent, isolated, shared, reused.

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
(`add_undefined_methods`, `smell.rb:53-65`). Whatever external calls remain
unresolved land in `undefined_methods`.

Each list is then printed under a blue heading (`display`, `smell.rb:42-48`):

- **Undefined** — called but never defined (red, unless it's a known
  `Class` method like `String.new`, which prints uncolored).
- **Unused** — defined but never called.
- **Independent** — called but calls nothing itself.
- **Isolate** — neither calls nor is called.
- **Shared** — called from a different file than its own.
- **Reused** — the same method name defined in more than one scope
  (`initialize` excluded).

Matchers (regexes) filter methods by name; `--name=<list>` shows only one
list, e.g. `--name=unused`.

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
