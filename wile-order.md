# wile order

Suggests a method ordering for a Ruby file that minimizes the distance
between methods and their dependencies.

## Help

```console
$ wile help order

## wile order ##
Suggests an order to your methods.
Sort types:
* bcmv:  best combination move
* nswp:  neighbour swap
* cswp:  combination swap
* bnswp: best neighbour swap
* bcswp: best combination swap
* bprm:  best permutation
Specials:
* dump: prints the data in JSON format
* index: prints the name.dependency index
* isolate: prints the isolated methods
* total: prints the total valuation
* qc: checks integrity of the data
Usage:
  wile order <filename> [<sort-type|specials>] # suggest a methods order
```

## How it works

`lib/wile/tasks/order.rb:24-35`. `CodeData`
(`lib/wile/autoloads/code_data.rb`) parses the file's Prism AST and records,
per method: its source lines, size, category (public/private/`# category:`
markers), and which other methods it calls (dependencies), is called by
(dependants), or references externally. `CodeDataValuation`
(`lib/wile/autoloads/code_data_valuation.rb`) scores an ordering: it penalizes
out-of-alphabetical pairs and adds the *squared* line-distance between each
method and each dependency (measured from the actual call site via the
dependency index). Orderings that mix categories are rejected outright
(`Float::INFINITY`).

`OrderOptimizer` (`lib/wile/autoloads/order_optimizer.rb`) then hill-climbs
from the current order with the chosen sort strategy — `bcmv` (best
combination *move*) by default, the swap variants living in
`lib/wile/autoloads/order_swap.rb`. `bprm` tries every permutation of each
7-method window and is the most thorough.

The report (`order_report`, `order.rb:41-54`) prints the suggested order:
methods already in place in green; moved methods in red with `↓`/`↑` arrows
and the distance moved, next to the method that used to be there.

The second argument can also be a *special* (`CodeDataFunction`,
`lib/wile/autoloads/code_data_function.rb`): `dump` (JSON of the raw data),
`index` (name→dependency line indexes), `isolate` (methods with no
dependencies or dependants), `total` (traced valuation of current order),
`qc` (dependency/dependant symmetry and mutual-dependency checks — only
direct mutual calls, A→B and B→A, are flagged; a longer cycle such as
A→B→C→A passes — exits `65` (`EX_DATAERR`) on failure).

## Examples

```console
$ wile order lib/wile/tasks/order.rb
$ wile order lib/wile/tasks/order.rb bprm
$ wile order lib/wile/tasks/order.rb qc
$ wile order lib/wile/tasks/order.rb dump
```

## Gotchas

- Exit `1` means the file is *not* already in the suggested order; exit `0`
  means it is. [[wile review|wile-review]] relies on this.
- Only methods within the same category block are reordered relative to
  each other; categories never mix.
- Method names containing regex metacharacters (notably `[]`) are safe:
  `String#namex` (`lib/wile/wile_refinements.rb:99-105`) builds the
  match with `Regexp.escape`, with `[]` handled specially.
