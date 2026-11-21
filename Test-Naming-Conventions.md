# Test Naming Conventions

**Status: adopted 2026-11-03** — written by Fluffy from the amended
proposal by Carlos and Antigravity (2026-11-03), reviewed by Fluffy the
same day. The convention below is adopted policy, not a proposal.

**Migration landed at wile `f01fab1` (version `0.3.261103`):** the code
now follows this convention. Wile carries `test/tc_ut_tasks_slow`,
`lib/wile/tasks/tc.rb` maps lib files to `test/tc_ut_*`, and
`cache/test/tc_lib_tests` expects `test/tc_ut_*` (see *Migration*
below). The pages describing current behaviour —
[[Project Tests|Project-Tests]], [[wile tc|wile-tc]], and
[[Template Files|Template-Files]] — are updated to the new mapping.

**Test method naming adopted 2026-11-04** — written by Fluffy from
the amended proposal by Carlos and Antigravity (2026-11-04),
reviewed by Fluffy the same day. The method convention in the
*Test method naming* section below is adopted policy, not a
proposal. Its code harmonization has landed at wile `fc7ab3c`
(version `0.3.261103`, unchanged by that commit — see
*Harmonization* below): `test_helper.rb` now maps `?` to
`_predicate` with the operator mapping, and
`tc_readme_rocket_check` now uses `TestReadmeRocketCheck` /
`test_readme_rocket_check`. The method section below now describes
current code behaviour.

**Feature naming adopted 2026-11-04** — written by Fluffy from
the amended proposal by Carlos and Antigravity (2026-11-04),
reviewed by Fluffy the same day. The expanded Tier 3 section below
is adopted policy, not a proposal. Unlike method naming, it needs
no code harmonization: the current tree already conforms, at wile
`fc7ab3c` (version `0.3.261103`) with 7 feature files, 14
scenarios, and 94 steps; the tree has since grown to 24 files,
105 scenarios, and 645 steps.

**Feature content adopted 2026-11-04** — written by Fluffy from
the amended proposal by Carlos and Antigravity (2026-11-04),
reviewed by Fluffy the same day. Only sections 2–6 of that
proposal are adopted, as the *Feature content* subsection under
Tier 3 below. Title disambiguation (the proposal's section 7)
was deferred at adoption and has since landed at wile `32ebd2d`
(see Open notes, closed). No feature file, template, or
step-definition change was needed for the content adoption
itself; the title landing was a separate 9-file, title-only
commit.

## Why

`test/` used to be flat: every runner was `test/tc_*`, whether it was a
repository health check or a unit test for a class in `lib/`. That
conflated two different jobs, and it broke the tooling. `wile tc` and
`tc_lib_tests` both expect a mechanical mapping from a `lib/` file to a
test file, and an ad-hoc name breaks it: before the migration,
`test/tc_wile_tasks_ut` mapped to nothing under the old mapping, so
`wile tc` silently dropped it and printed nothing. The `tc_ut_` infix
separates the two jobs at a glance and restores a mapping you can
compute from the filename alone.

## The three tiers

### Tier 1: Template quality gates (`test/tc_<gate>`)

Universal repository health checks shipped from `cache/test/` to every
scaffolded project. These 16 filenames are a reserved vocabulary,
tracked via template parity (`wile compare`):

- `test/tc_comments` — inline comment formatting and standards.
- `test/tc_cucumber_slow` — feature scenario test runner.
- `test/tc_dependency_scrapes` — dependency-scraper line lint.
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
- `test/tc_tasks_test` — missing cucumber task-feature warnings.
- `test/tc_version` — authoritative `.version` synchronization check.
- `test/tc_weird_filenames` — filename character set enforcement.

Rule: domain unit tests must never reuse these 16 names. The `tc_ut_`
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
Long-running suites carry a `_slow` suffix for batch
prioritisation (`test/tc_ut_tasks_slow`); the suffix is not part
of the mapping.

Note the extensionless names: like every other `tc_*` runner, these
are executable scripts, not `*_test.rb` files.

### Tier 3: Feature and integration tests (`features/*.feature`)

End-to-end command execution and user-facing CLI behaviour lives
in `features/`, run via Cucumber through `test/tc_cucumber_slow`.
`.feature` files live flat directly in `features/`; the only
subdirectories are `step_definitions/` and `support/`.

#### Tier 3A: Template baseline features

Universal CLI baseline checks shipped from
`cache/features/<flag>.feature.erb` to scaffolded projects. These
two names are a reserved vocabulary — domain tests must never use
an unadorned `help.feature` or `version.feature`:

- `features/help.feature` — root CLI options `--help`, `-h`, and
  `-h --help`.
- `features/version.feature` — root CLI options `--version` and
  `-v`.

Because these files are rendered from `.erb` templates, they are
generated files, not verbatim twins. In Wile, rendering either
template with `wile` reproduces the root file byte-for-byte, and
`wile compare` shows ✓ for both at wile `35eaf60`.

#### Tier 3B: Domain subcommand and aspect features

Every feature test for a project-specific CLI subcommand, aspect,
or workflow uses the project prefix:

```
features/<project>_<command_or_aspect>.feature
```

Task features verify a subcommand defined in
`lib/<project>/tasks/<task>.rb`:

- `lib/wile/tasks/compare.rb` → `features/wile_compare.feature`
- `lib/wile/tasks/content.rb` → seven
  `features/wile_content_sample*.feature` files (`sample`,
  `sample_calls`, `sample_constants`, `sample_methods`,
  `sample_operators`, `sample_refinements`, `sample_scopes`), all
  tagged `@wile_content` and titled "Testing wile content task
  with sample_* fixture".
- `lib/wile/tasks/help.rb` → `features/wile_help.feature`
- `lib/wile/tasks/info.rb` → `features/wile_info.feature`
- `lib/wile/tasks/list.rb` → `features/wile_list.feature`
- `lib/wile/tasks/note.rb` → `features/wile_note.feature`
- `lib/wile/tasks/nvim.rb` → `features/wile_nvim.feature`
- `lib/wile/tasks/order.rb` → `features/wile_order.feature`
- `lib/wile/tasks/oscheck.rb` → `features/wile_oscheck.feature`
- `lib/wile/tasks/ruby.rb` → `features/wile_ruby.feature`
- `lib/wile/tasks/tc.rb` → `features/wile_tc.feature`
- `lib/wile/tasks/test.rb` → `features/wile_test.feature`
- `lib/wile/tasks/todo.rb` → `features/wile_todo.feature`

Downstream, the same formula gives `lib/acme_gem/tasks/build.rb`
→ `features/acme_gem_build.feature`. The prefix is what keeps
domain tests apart from Tier 3A: `help.feature` tests the root
flag (`wile --help`), while `wile_help.feature` tests the
subcommand task (`wile help`).

Aspect features test a non-task CLI behaviour under the same
prefix. Two such features exist today:
`features/wile_man.feature`: bare `wile` renders the man page, and
there is no `man` task file — `wile man` itself answers "No tasks
matched" (with the `list` usage block) — and `features/wile_options_dictionary.feature`, which
tests the global flag dictionary with no task behind it. Workflow features, for an integrated workflow across
multiple commands rather than a single task, are named by workflow
concern, for example `features/wile_custom_tasks.feature` or
`features/wile_release_workflow.feature` (neither exists yet).

Scope, as with the other tiers: this convention defines what a
feature file is called when authored. It does not claim every task
has a feature — Wile has 27 tasks in `lib/wile/tasks/` and 22
domain features today — and adopting it does not close the open
per-task Cucumber coverage debt.

#### Inside a feature file

Every `.feature` file begins, on line 1, with a single tag —
usually matching its basename, except the seven
`wile_content_sample*.feature` files, which share `@wile_content` —
followed by a disambiguated Feature title (landed at wile
`32ebd2d`):

- Tier 3A: `Feature: Testing <project> help option` /
  `Feature: Testing <project> version option`
- Tier 3B task: `Feature: Testing <project> <task> task`
- Tier 3B aspect: `Feature: Testing <project> <aspect>` (for
  example `Feature: Testing wile man page`)

The tags are:

- `features/help.feature` → `@help`
- `features/version.feature` → `@version`
- `features/wile_content_sample*.feature` (seven files) → `@wile_content`
- `features/wile_help.feature` → `@wile_help`
- `features/wile_list.feature` → `@wile_list`
- `features/wile_man.feature` → `@wile_man`
- `features/wile_order.feature` → `@wile_order`

Tags are for targeted manual runs (`cucumber -t @wile_list`).
The automated suite does not filter by tag: `test/tc_cucumber_slow`
and `wile test` run the entire feature set.

Every feature defines the same Background, setting the CLI
command path:

```gherkin
  Background:
    * Given command "./bin/<project>"
```

Scenario titles describe the invocation. Use the literal form
when short — `Scenario: list`,
`Scenario: list test`, `Scenario: help test` — and concise
descriptive prose when the literal form is long or awkward:
`Scenario: content with raw option` (for
`content test/local/sample.rb -r`) and
`Scenario: order on ordered file` (for
`order test/tc_comments`). Template flag scenarios are
`--help`, `-h`, `-h --help`, `--version`, and `-v`.

Step definitions and support files follow the same template
split:

- `features/step_definitions/command_steps.rb` — universal CLI
  steps (`Given command`, `Given option`, `When we run command`,
  `Then exit status is`, `Then stdout/stderr ...`), tracked via
  template parity from `cache/features/step_definitions/`.
- `features/step_definitions/<project>_steps.rb` — project-specific
  steps, only if custom steps beyond `command_steps.rb` are
  needed; none exists in Wile today.
- `features/support/env.rb` — requires `open3`, `json`, `digest`,
  and `fileutils`, and sets `RUBYLIB`, tracked via template parity
  from
  `cache/features/support/`. Both shipped files are byte-identical
  to their cache twins, and `wile compare` shows ✓ for both.

#### Feature content: layout, lifecycle, and assertions

Naming says what a feature file is called; this subsection says
what goes inside it. It describes current behaviour at wile
`fc7ab3c`: the tree then held 7 files, 14 scenarios, and 87 step
lines, so adopting it required no file, template, or code change.
The tree has since grown to 24 files, 105 scenarios, and 645
step lines.

Layout: tag on line 1 and `Feature:` on line 2, with no blank
line between them; Background and Scenario headers at 2 spaces;
steps at 4 spaces. Exactly one blank line separates `Feature:`
from Background, Background from the first Scenario, and one
Scenario block from the next, and there is no trailing
whitespace anywhere. A `#` comment for a subtle case goes
directly above its Scenario at 2-space indent, with the blank
line before the comment — that is how the `-h --help` comment in
`help.feature` is placed, and it is the one comment in the tree.

Lifecycle: every scenario runs the same four phases, in this
order — but the guards do not always come first: 28 scenarios
assert stdout before the status guard (the 21
`wile_content_sample*` scenarios, which put
`stdout is fixture` first, and the 7 `wile_order` scenarios,
which do the same), so a crash there reports as a stdout
mismatch first. The intended order is:

```gherkin
  Scenario: <title>
    * Given option "<options>"       # 1. Input setup
    * When we run command            # 2. Execution, via Open3
    * Then exit status is "<status>" # 3. Status guard, fail-fast
    * Then stderr is ""              #    Stderr guard
    * Then stdout includes "..."     # 4. Payload assertion
```

The Given step is omitted only for the bare default invocation,
as in `wile_man.feature`. The stderr guard is `stderr is ""`
for clean runs, or `stderr includes` for expected stderr content
written by design, such as the `# Start:` and `# End:` progress
markers in `wile order`. Today 67 scenarios assert exit status
  `"0"`, 15 assert `"1"`,
and 21 assert `"64"`; this standard governs the structure
of scenarios when authored, and does not require adding failure
scenarios, nor close the negative-testing coverage debt.

Step syntax: every step uses the `* Keyword` form
(`* Given option`, `* When we run command`,
`* Then exit status is`). This is an authoring standard, not a
tooling enforcement: the regexes in `command_steps.rb` make the
keyword optional, so a plain `Given` line would still execute.

Assertions, in `command_steps.rb`, in descending order of
precision:

- Exact output — `stdout is '<string>'` (whole-output equality)
  and `stdout is "<inspect>"` (equality against
  `@stdout.inspect`). The most precise, and the most brittle
  against formatting or whitespace tweaks; unused in Wile today,
  reserved for strict minimal-output commands.
- Exact fixture — `stdout is fixture '<filename>'` (whole-output
  equality against a file in `features/fixtures/`), used by the
  `wile_content_sample*` and `wile_order` scenarios.
- Fixture setup — `Given fixture link "<target>"` (symlinks a file
  from `features/fixtures/` into place before the run).
- Header banner — `header is "## <title> ##"`, which checks the
  first line of stdout exactly. Preferred for help and manpage
  banners without coupling the test to the body.
- Anchored regex — `stdout matches /.../`, for formatted rows,
  dynamic version strings (`/\A\d+\.\d+\.\d+\z/`), and anchored
  section headers (`/^# wile/`).
- Substring — `stdout includes "..."`, a literal check, so it is
  safe for characters that would otherwise be regex
  metacharacters. The standard choice for static text presence.
- Exclusion — `stdout does not match /.../` and
  `stdout does not include "..."`, for filtering behaviour, as
  in `wile list test` excluding `help`.

The step library also provides, currently unused in Wile's
features: stderr `matches` and `does not match`/`include`,
JSON assertions on parsed stdout (`<key> => <value>`,
`<key> maps to true`/`nil`, `<key> is [<items>]`), and
`digest is` (MD5 of stdout plus a newline, for pinning whole
output).

Scenario titles follow the naming rule in *Inside a feature
file* above and are not restated here.

## Test method naming

File naming says what a test file is called. This section says what
the methods inside a `Test::Unit::TestCase` class are called. The
payoff is in runner output: `wile test` runs with
`--verbose=important-only` and reports the failing method, so
`TestUtTasks#test_find_exact` should identify the component, the
method, and the scenario without opening the file. Every test method
is `snake_case` and starts with `def test_`.

### Tier 1 methods

For a single-purpose gate, the method name usually matches the gate
name: `def test_<gate>`. So `test/tc_comments` defines
`def test_comments`, `test/tc_rubocop` defines `def test_rubocop`,
and so on for the 15 gates listed above.

The sole Tier 1 outlier was `test/tc_readme_rocket_check`, which
defined `def test_readme_rocket_test` in
`class TestReadmeRocketTest`. It normalized at wile `fc7ab3c` to
`def test_readme_rocket_check` in `class TestReadmeRocketCheck`
(see *Harmonization* below), so there is no Tier 1 outlier left.
Two gates now break the strict form, so the rule above is the
usual form, not a strict one: `cache/test/tc_dependency_scrapes`
defines six methods (`test_require_lines`, `test_valid_lines`,
and so on), none named `test_dependency_scrapes`; and
`cache/test/tc_cucumber_slow` defines `test_cucumber`, not
`test_cucumber_slow`.

For a multi-facet gate, each method identifies the facet and ends
with the gate name: `def test_<facet_or_target>_<gate>`. The only
such gate today is `test/tc_version`, with `test_lib_version`,
`test_bin_version`, `test_gemspec_version`, and
`test_readme_version`.

### Tier 2 methods

For an instance method under test, the structure is:

```ruby
def test_<method>_<scenario>[_<outcome>]
```

`<method>` is the snake_case method under test, `<scenario>` is the
input, state, or condition, and `[<outcome>]` is the expected
behaviour when it is not evident from the scenario. From
`test/tc_ut_tasks_slow` (testing `Tasks#find`): a single
comprehensive `def test_find`, covering exact, prefix, suffix,
and substring matches plus ambiguous, short, empty, and
unmatched inputs. A method needing only a single comprehensive
test, with no sub-scenarios, is just `def test_<method>` — the
form `test_find` takes. Other methods in the same file follow
the scenario form, for example `test_build_flow` and
`test_install_short_circuit`, and a second class,
`TestUtTasksExtra`, holds the remaining flows
(`test_review_files`, `test_mkdir`, `test_bump_flow`).

For a class or singleton method, prefix with `class_`:

```ruby
def test_class_<method>_<scenario>
```

Examples: `CommandVersion.[]` → `def test_class_brackets`,
`Wile::Test.test!` → `def test_class_test_bang`.

For a refinement or multi-receiver test, prefix with the receiver
class name, downcased:

```ruby
def test_<receiver>_<method>[_<scenario>]
```

From `test/tc_ut_wile_refinements`: `test_array_unique`,
`test_array_display`, `test_array_display_empty`,
`test_enumerable_first_truthy_value`,
`test_enumerable_first_truthy_none`, `test_file_match_bang`,
`test_file_sub_bang`, `test_kernel_system2`, `test_object_as`,
`test_string_camel_case`, `test_string_snake_case`,
`test_string_pascal_case`, `test_string_kebab_case`,
`test_string_namex`, and `test_string_namex_operators`.

When the test's sole purpose is verifying an exception, the form is
`def test_<method>_raises_<exception_or_condition>`, for example
`test_find_raises_argument_error`. A test that asserts an exception
as part of a broader edge-case scenario, such as
`test_file_match_bang`, remains valid and does not need renaming.

### Punctuation and operators

Ruby method names can contain characters that cannot appear in a
test method identifier. The mapping is deterministic — one form per
punctuation, not a choice of synonyms:

- `!` → `_bang`: `sub!` → `test_sub_bang`,
  `match!` → `test_file_match_bang`.
- `=` → `_set`: `title=` → `test_title_set`, or with a scenario,
  `test_title_set_updates_instance`.
- `?` → `_predicate`, parallel to `_bang` and `_set`: `clean?` →
  `test_class_clean_predicate`, and scenarios append after
  `_predicate`, as in `test_installed_predicate_returns_false`.
  `_wut` is retained solely as an internal legacy check inside
  `Coverage` (below), not for authoring new tests. There is no
  outcome-only predicate form: `test_clean_returns_true` is not a
  spelling of `clean?` under this convention.
- Operators, mapped to their standard Ruby technical names:
  `[]` → `brackets`, `[]=` → `brackets_set`, `<<` → `shovel`,
  `<=>` → `spaceship`, `==` → `equals`. So an instance `[]` is
  `test_brackets` and a class `[]` is `test_class_brackets`. The
  class prefix comes first, then the punctuation mapping.

### Style

Method definitions respect the 80-character line limit, which is
already enforced project-wide by `tc_rubocop` — this is not a new
check. Names use clear domain terminology rather than cryptic
shorthand, and each method evaluates a single coherent concept or
scenario, so a failure isolates one scenario. A scenario test may
still assert several inputs for that one scenario, as
`test_find` does.

### Advisory tooling alignment

`test/test_helper.rb` provides `TestModule::Coverage`, an advisory
helper that prints non-failing yellow warnings for methods lacking
a test. It is primarily for downstream projects scaffolding from
the template; neither `tc_ut_tasks_slow` nor `tc_ut_wile_refinements` invokes
it today. Adopting this naming does not make `Coverage` a gate,
and it does not enforce per-lib coverage on Wile itself.

To keep its warnings accurate under this convention, `Coverage`
was enhanced at wile `fc7ab3c` (see *Harmonization* below) in two
ways.
First, `RENAME` gains the operator mapping, with operator
substitutions before the general punctuation rules and `[]=` before
`[]`, so `==` and `[]=` are not mangled by the generic `=` rule:

```ruby
RENAME = lambda do |method|
  "test_#{method}"
    .sub(/\[\]=$/, 'brackets_set')
    .sub(/\[\]$/, 'brackets')
    .sub(/<<$/, 'shovel')
    .sub(/<=>$/, 'spaceship')
    .sub(/==$/, 'equals')
    .sub(/=$/, '_set')
    .sub(/!$/, '_bang')
    .sub(/\?$/, '_predicate')
end
```

Second, `Coverage#test_method` accepts the canonical name, any
scenario-prefixed variant of it (so splitting a method into
`test_find_exact`, `test_find_prefix`, and so on would satisfy the
audit for `find`), and the legacy `_wut` form for a `?` method.
As landed, this is implemented with two new helpers:
`covered?` (canonical check, then the `_wut` legacy check for a
`?` method) and `test_exists?` (exact match, then a
scenario-prefixed match), with the `:reek:ManualDispatch` comment
carried to `test_exists?`.

## Tooling

- **Runner ([[wile test|wile-test]]):** no change needed.
  `Wile::Test#test!` finds every file under `test/` matching
  `/tc_\w+$/`, and `tc_ut_*` matches that pattern, so domain unit
  tests run automatically alongside the gates.
- **`wile tc`:** the mapping in `lib/wile/tasks/tc.rb` is the
  Tier 2 formula above — single-segment `lib/<project>.rb` →
  `test/tc_ut_<project>`, multi-segment
  `lib/<project>/<path>.rb` → `test/tc_ut_<path with / replaced by _>`.
  A correctly named unit test appears in the ranked list; the
  existing behaviour for tests with no ranked-lib counterpart —
  silently dropped, never printed — is unchanged by this convention.
- **`tc_lib_tests`:** `cache/test/tc_lib_tests` expects
  `test/tc_ut_<s>`, where `<s>` is the same joined path the old
  formula produced. It ships in both `cache/test/` and Wile's own
  `test/` since `57c0c77`, and warns instead of failing.

## Scope

Adopting the naming standardizes names for when unit tests land; it
does not enforce per-lib coverage on Wile itself. `tc_lib_tests`
now ships in Wile's own suite too (fail-less since `57c0c77`), and the
cucumber-first testing direction stands. The convention is about
what a unit test is called, not about how many of them Wile must
have.

## Migration

Landed at wile `f01fab1` (version `0.3.261103`), as a single atomic
commit, to avoid a window where the rename, the `wile tc` mapping,
and the `tc_lib_tests` expectation disagree:

1. Renamed Wile's first unit test: `test/tc_wile_tasks_ut` →
   `test/tc_ut_tasks`, class `TestWileTasksUt` → `TestUtTasks`.
2. Updated `lib/wile/tasks/tc.rb` to the Tier 2 mapping.
3. Updated `cache/test/tc_lib_tests` to expect `test/tc_ut_*`.
4. Ran `./bin/wile compare` and `./bin/wile test` as the parity and
   suite check (and bumped the build version, which is why the
   migration commit also carries `0.3.261102` → `0.3.261103`).

Wile's own `test/` now follows the new names: `test/tc_ut_tasks`,
listed by `wile tc` (later renamed `test/tc_ut_tasks_slow` with
the `_slow` suffix for batch prioritisation).

## Harmonization

Landed at wile `fc7ab3c` (version `0.3.261103`, unchanged), as a
single atomic commit, so the template and Wile's own suite never
disagreed and `wile compare` stayed green on the changed files:

1. Updated `TestModule::Coverage` (`RENAME`, plus the new
   `covered?`/`test_exists?` scenario and legacy lookup in
   `test_method`) simultaneously in `test/test_helper.rb` and
   `cache/test/test_helper.rb` — the two files remain identical.
2. Renamed `test_readme_rocket_test` to `test_readme_rocket_check`
   (and `TestReadmeRocketTest` to `TestReadmeRocketCheck`)
   simultaneously in `test/tc_readme_rocket_check` and
   `cache/test/tc_readme_rocket_check`.
3. Verified in a chat-only review at `fc7ab3c` (no per-file
   reports): the diff against the report, byte parity of both twin
   pairs, the `Coverage` behaviour with a probe (scenario-split,
   canonical `_predicate`, legacy `_wut`, and operator names all
   accepted; only a genuinely uncovered method flagged), the
   targeted tests (`tc_readme_rocket_check`,
   `tc_ut_tasks`, `tc_ut_refinement` — now `tc_ut_tasks_slow` and
   `tc_ut_wile_refinements`), RuboCop and Reek on the
   changed files, and `wile compare` (changed twins ✓).

Wile's code now follows the method convention in full. The one
`wile compare` ✗, `features/version.feature`, was already ✗ at
`56fac29` and is unchanged by this commit, not a harmonization
regression.

## Open notes

- The underscore joining is still ambiguous in the same way the old
  mapping was: `lib/a/b_c.rb` and `lib/a/b/c.rb` would both map to
  `test/tc_ut_b_c`. The `tc_ut_` infix separates gates from unit
  tests; it does not disambiguate underscore-joined paths.
- Atomicity is atomic in the Wile repo, not across downstream
  checkouts. A downstream project that already satisfied the old
  `tc_lib_tests` with a `tc_*` name will need to rename that test
  when it syncs the updated template.
- Method naming, open points: `+` and other operators not listed
  in the operator mapping have no mapping yet; one is to be defined
  when such a method is first tested, not improvised per test. The
  scenario-prefix rule in `Coverage` can mask a distinct method in
  principle (a `test_display_empty` alone would also satisfy
  `display`); this is acceptable because `Coverage` is advisory
  only, and today both `test_array_display` and
  `test_array_display_empty` exist. Receiver naming for a
  namespaced refinement target is unspecified; no such case exists
  in Wile today, where refinement targets are core classes.
- Feature naming, formerly open, now CLOSED at wile `32ebd2d`:
  Feature titles are disambiguated. Formerly, `help.feature`
  and `wile_help.feature` both carried "Testing wile help".
  Now all titles are unique and self-describing: Tier 3A
  "Testing wile help option" and "Testing wile version option";
  Tier 3B tasks the seven "Testing wile content task with
  sample_* fixture" titles, "Testing wile help task",
  "Testing wile list task", and "Testing wile order task"; and
  the aspect "Testing wile man page". The landing was a single
  title-only commit touching all 7 feature files and the 2
  template `.erb` files, verified in a chat-only review with no
  per-file reports, with Cucumber still at 14 scenarios and 94
  steps passed.
