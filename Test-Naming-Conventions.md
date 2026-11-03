# Test Naming Conventions

**Status: adopted 2026-11-03** — written by Fluffy from the amended
proposal by Carlos and Antigravity (2026-11-03), reviewed by Fluffy the
same day. The convention below is adopted policy, not a proposal.

**Migration pending at wile `e4a0b93` (version `0.3.261102`):** the code
does not yet follow this convention. Wile still carries
`test/tc_wile_tasks_ut`, `lib/wile/tasks/tc.rb` still maps lib files to
`test/tc_*`, and `cache/test/tc_lib_tests` still expects `test/tc_*`.
The migration lands as a single atomic commit (see *Migration* below);
until it lands, the pages describing current behaviour —
[[Project Tests|Project-Tests]], [[wile tc|wile-tc]], and
[[Template Files|Template-Files]] — still describe the old mapping, and
this page describes the adopted convention that replaces it. When the
migration lands, this status note comes out and those pages get updated
to the new mapping.

## Why

`test/` used to be flat: every runner was `test/tc_*`, whether it was a
repository health check or a unit test for a class in `lib/`. That
conflated two different jobs, and it broke the tooling. `wile tc` and
`tc_lib_tests` both expect a mechanical mapping from a `lib/` file to a
test file, and an ad-hoc name breaks it: `test/tc_wile_tasks_ut` maps to
nothing under the old mapping, so `wile tc` silently drops it and prints
nothing. The `tc_ut_` infix separates the two jobs at a glance and
restores a mapping you can compute from the filename alone.

## The three tiers

### Tier 1: Template quality gates (`test/tc_<gate>`)

Universal repository health checks shipped from `cache/test/` to every
scaffolded project. These 14 filenames are a reserved vocabulary,
tracked via template parity (`wile compare`):

- `test/tc_comments` — inline comment formatting and standards.
- `test/tc_cucumber` — feature scenario test runner.
- `test/tc_dictionary` — spelling whitelist verification.
- `test/tc_encoding` — UTF-8 and file encoding validation.
- `test/tc_lexicon` — code symbol vocabulary tracking.
- `test/tc_lib_tests` — 1-to-1 per-lib unit test coverage gate (see
  below).
- `test/tc_long_chains` — method chaining length auditor.
- `test/tc_readme_rocket_check` — README code example output
  verification.
- `test/tc_reek` — code smell static analysis.
- `test/tc_rubocop` — code style and syntax static analysis.
- `test/tc_ruby_syntax` — abstract syntax tree and parser validation.
- `test/tc_tags` — ctags / ripper-tags generator and check.
- `test/tc_version` — authoritative `.version` synchronization check.
- `test/tc_weird_filenames` — filename character set enforcement.

Rule: domain unit tests must never reuse these 14 names. The `tc_ut_`
infix is what keeps them apart — `tc_ut_version` is a unit test, not
the `tc_version` gate.

### Tier 2: Domain unit tests (`test/tc_ut_<component>`)

Every unit test for a class or method in `lib/` uses the `tc_ut_`
prefix. The mapping drops `lib/` and, for namespaced files, the
project directory, then joins the rest with `_`:

- Top-level root manifest: `lib/<project>.rb` →
  `test/tc_ut_<project>`. So `lib/wile.rb` → `test/tc_ut_wile`, and in
  a downstream project `lib/acme_gem.rb` → `test/tc_ut_acme_gem`.
- Namespaced files: `lib/<project>/<path>.rb` →
  `test/tc_ut_<path with / replaced by _>`. So `lib/wile/tasks.rb` →
  `test/tc_ut_tasks`, `lib/wile/run.rb` → `test/tc_ut_run`,
  `lib/wile/help.rb` → `test/tc_ut_help`,
  `lib/wile/tasks/bump.rb` → `test/tc_ut_tasks_bump`, and
  `lib/acme_gem/router.rb` → `test/tc_ut_router`.

The test class inside the file follows the same mapping in PascalCase:
`test/tc_ut_tasks` → `class TestUtTasks < Test::Unit::TestCase`.

Note the extensionless names: like every other `tc_*` runner, these
are executable scripts, not `*_test.rb` files.

### Tier 3: Feature and integration tests (`features/*.feature`)

End-to-end command execution and user-facing CLI behaviour stays in
`features/*.feature`, run via Cucumber through `test/tc_cucumber`.
Nothing about feature tests changes under this convention.

## Tooling

- **Runner ([[wile test|wile-test]]):** no change needed.
  `Wile::Test#test!` finds every file under `test/` matching
  `/tc_\w+$/`, and `tc_ut_*` matches that pattern, so domain unit
  tests run automatically alongside the gates.
- **`wile tc`:** the mapping in `lib/wile/tasks/tc.rb` changes to
  the Tier 2 formula above — single-segment `lib/<project>.rb` →
  `test/tc_ut_<project>`, multi-segment
  `lib/<project>/<path>.rb` → `test/tc_ut_<path with / replaced by _>`.
  A correctly named unit test then appears in the ranked list; the
  existing behaviour for tests with no ranked-lib counterpart —
  silently dropped, never printed — is unchanged by this convention.
- **`tc_lib_tests`:** `cache/test/tc_lib_tests` changes from
  expecting `test/tc_<s>` to expecting `test/tc_ut_<s>`, where `<s>`
  is the same joined path the old formula produced. It stays a
  template file: it is shipped in `cache/test/` and excluded from
  Wile's own root suite via `.wileignore`.

## Scope

Adopting the naming standardizes names for when unit tests land; it
does not enforce per-lib coverage on Wile itself. `tc_lib_tests`
remains template-only, Wile's own suite still excludes it, and the
cucumber-first testing direction stands. The convention is about
what a unit test is called, not about how many of them Wile must
have.

## Migration

To avoid a window where the rename, the `wile tc` mapping, and the
`tc_lib_tests` expectation disagree, the following land together in
a single atomic commit:

1. Rename Wile's first unit test: `test/tc_wile_tasks_ut` →
   `test/tc_ut_tasks`, class `TestWileTasksUt` → `TestUtTasks`.
2. Update `lib/wile/tasks/tc.rb` to the Tier 2 mapping.
3. Update `cache/test/tc_lib_tests` to expect `test/tc_ut_*`.
4. Run `./bin/wile compare` and `./bin/wile test` as the parity and
   suite check.

Until that commit lands, the status note at the top of this page
stays, and nothing in Wile's own `test/` follows the new names yet.

## Open notes

- The underscore joining is still ambiguous in the same way the old
  mapping was: `lib/a/b_c.rb` and `lib/a/b/c.rb` would both map to
  `test/tc_ut_b_c`. The `tc_ut_` infix separates gates from unit
  tests; it does not disambiguate underscore-joined paths.
- Atomicity is atomic in the Wile repo, not across downstream
  checkouts. A downstream project that already satisfied the old
  `tc_lib_tests` with a `tc_*` name will need to rename that test
  when it syncs the updated template.
