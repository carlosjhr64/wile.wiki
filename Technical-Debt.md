# Technical Debt — Possible TODOs

Known technical debt in Wile, recorded here as **possible TODOs** — not
commitments, and not decisions. This page is the sole TODO list for
Wile, and lists only what remains to be done: closed items are
removed from it, and their history is in git. Carlos decides what
gets picked up; the standing labels say where an item stands:

- **Deferred** — Carlos has seen it and put it off on purpose.
- **Parked** — real, but explicitly separate from the work in progress.
- **Proposal** — a reviewer's suggestion, not yet adopted or rejected.
- **Known residue** — a surviving corner of an otherwise closed fix.

## CLI and usage surface

- **`wile publish` example version is stale — Open (found
  2026-11-26).** `wile-publish.md`'s console example shows
  `$ wile publish 0.7.261121`, but `publish` verifies the
  argument equals the current version
  (`Info#verify_version!`), so the literal command fails
  today (current version `0.8.261124`). Update the example
  to the release version when the `0.8.*` bump lands; the
  Wiki will then refer to `0.8`. Found in the 2026-11-26
  review of the wiki nits.
- **The probe registry vs. `wile oscheck` — Deferred
  (Carlos, 2026-10-22).** The probe registry
  (`data/command_version.tsv`) is not just Wile's
  requirements list: it is a version-probe registry serving
  every project Wile helps maintain, so registry membership
  ≠ Wile requirement, and `wile oscheck` iterating the whole
  registry is a semantic drift accumulated as Wile evolved
  across many projects. No registry/requirements-split design
  work for now. The related proposal stands separately: add an
  install hint to each entry and show it for missing/red rows,
  so the report tells a fresh user what to do. See
  [[wile oscheck|wile-oscheck]].

## Code health

- **Review `wile methods` for usefulness — needs beta testing.**
  `methods` is a standalone exploration tool, not in the review
  pipeline (`wile review` runs content, order, reek, rubocop,
  not methods), and it analyzes only `lib/` (not `bin/`,
  `test/`, or `features/`). Its lists are mostly false
  positives: **Unused** is dominated by methods called via
  dynamic dispatch (`Run` task dispatch,
  `method(key).call(md)`, `send(check)`) that name-based AST
  analysis cannot see, and methods used only from `bin/` or
  tests; **Undefined** is mostly real external/stdlib calls
  plus refinements it misses; **Isolate** repeats the unused
  false positives; **Shared** is the most plausible list;
  **Reused** is just common method names in multiple unrelated
  classes, which is not a smell by itself. Open question,
  deferred to beta testing: does any list actually find
  something in real refactoring use, or is the signal too
  buried in false positives to keep — keep as-is as a manual
  lead, fix the caller-blindness, or drop it (reek/rubocop
  already cover code smells in review and `wile test`, and
  `CodeData` itself, used by content/order, survives either
  way)?
