# Colors

**Status: adopted in full** — written by Fluffy, 2026-10-30, adopted
in full by Carlos and Antigravity, 2026-11-01. Anchored to wile `15dff42` and to the versions in its gemspec *at `15dff42`*: cucumber 12.0.0, rubocop 1.92.0, reek 6.6.0, colorize 1.1.0 (current floors at `5a1c812` are cucumber 12.0.1 and rubocop 1.92.2).
**Adoption note 2026-11-01:** the prescription below is now Wile
policy, not a proposal. The core pieces have landed: the entry-point
gate (`lib/wile.rb:21-23`, tty + `NO_COLOR` + `TERM=dumb`) and the
vocabulary mapping in `500fa9b`, and the native-`diff` swap with
piped-safe ✓/Δ/✗ compare markers in `15dff42`.
**Update 2026-11-02 (verified at wile `5a1c812`):** several defects listed in the `accf3e59` audit sections below have since landed as fixes and are marked `[Landed]` where they occur: the `readme` warnings are yellow, `wile info` headings are blue with plain items, `TestModule::Coverage::COLOR` is all yellow (in `test_helper.rb`, the former `test_module.rb` having been renamed in `310ad44`), `content_def` no longer uses black, `OrderOptimizer` trace lines are gray, the `GemUtils` notice is yellow, the `gemcheck` prompt is yellow with a blue header, and `tc_version`'s warning is yellow via `test_helper.rb`. Read the bullets below as the audit record, not as the current defect list, except where a bullet is not marked `[Landed]`.
One premise from the proposal's discussion is corrected by verification: GNU `diff`
itself ignores `NO_COLOR` (verified on diffutils 3.10:
`--color=auto` on a tty still colors with `NO_COLOR=1`), but Wile
has full control anyway — every `diff` call site branches on
`String.disable_colorization` (`tasks/compare.rb:86` uses
`--color=always`, `tasks/dictionary.rb:28` and `tasks/lexicon.rb:27`
use bare `--color`), so under `NO_COLOR`, piped, or `TERM=dumb`
Wile runs plain `diff`. The open questions at the end of the page
remain open; adopting the proposal does not answer them.
**Follow-up 2026-11-01:** Carlos and Antigravity decided to let
`diff` and `colora` keep their own color schemes as documented
exceptions to the vocabulary, rather than remapping them — the
`--palette` finding stands as a capability, not a direction.
Separately, `colora` is not yet `TERM=dumb` aware; that gap will
be fixed after the Wile review.
Companion to [[Wile Sysexits|Wile-Sysexits]]: exit codes say *what happened*,
colors say *how urgently to look at it*, and neither may be the only carrier
of its meaning.

## The rule the three tools already agree on

Cucumber, RuboCop, and Reek were written independently, on different color
libraries, and they all land on the same rule:

> **Color is a terminal-only presentation layer. It is on when the output
> goes to a human at a terminal, off when it goes anywhere else, and
> overridable in both directions by an explicit flag.**

Each tool implements it the same way — a tty check as the default, plus a
`--[no-]color` flag that beats the default:

- **Cucumber** (`cucumber/formatter/ansicolor.rb:6`): `coloring = false
  unless $stdout.tty?` at load, and `-c, --[no-]color` sets it explicitly
  (`cli/options.rb:126,426`). The help text says it plainly: "Cucumber
  decides based on your platform and the output destination if not
  specified."
- **Reek** (`cli/options.rb:43-46,58,73,152`): `@colored = tty_output?`
  where `tty_output?` is `$stdout.tty?`, `Rainbow.enabled = colored` after
  parsing, and `--[no-]color` overrides it. The comment in the source is the
  whole rationale: "TTY output generally means the output will not undergo
  further processing by a machine, but will be viewed by a human. This means
  features like coloring can be safely enabled by default." The same tty
  check also switches the progress format: dots on a terminal, quiet when
  piped. Color and progress chatter are one decision, not two.
- **RuboCop** (`formatter/colorizable.rb:9-17`, `cli.rb:177-182`,
  `options.rb:296`): a formatter's rainbow is enabled if `--color` was
  passed, disabled if `--no-color` was passed *or the output is not a
  terminal*, and otherwise left to Rainbow's default. `--color` is documented
  as "Force color output on or off."

Verified empirically on this VM, piped through `cat -v`: cucumber's pretty
output is plain piped and green/grey with `--color`; reek's heading is plain
piped and cyan/yellow with `--color`; rubocop's report is plain piped and
yellow with `--color`. Wile's output, piped the same way, is not: see below.

None of the three honors `NO_COLOR` or `TERM=dumb` on its own (checked:
neither Rainbow 3.1.1 nor cucumber's ANSI module reads them). The tty check
does most of that work in practice — a dumb terminal is rarely a pipe — but
it is not a substitute, and this proposal adds both as off-switches (principle
2).

## What each tool colors, and what that teaches

### Cucumber: the verdict *is* the color

The pretty formatter colors each step line by its result, and the parameter
parts bold as well (`formatter/ansicolor.rb`, `ALIASES`):

| Result | Color | Param |
| --- | --- | --- |
| passed | green | green, bold |
| failed, ambiguous | red | red, bold |
| undefined, pending, flaky | yellow | yellow, bold |
| skipped, outline, tag | cyan | cyan, bold |
| comment | grey | — |

Two lessons. First, the mapping is *one concept, one color*: yellow is always
"not yet decided", never also "warning" or "highlight". Second, the scheme is
user-overridable without touching code, via `CUCUMBER_COLORS`
(`passed=white,bold:passed_param=...`). Wile has no equivalent, and does not
need one — but the discipline behind it, that the mapping is a single table
someone could print, is exactly what Wile lacks today.

### RuboCop: severity *is* the color

The default formatters color only two things: the severity code of each
offense, and the summary (`formatter/simple_text_formatter.rb:12-19,78-80,
147-165`):

| Severity | Color |
| --- | --- |
| info | gray |
| refactor, convention | yellow |
| warning | magenta |
| error, fatal | red |

The summary line is green when there are no offenses, red when there are;
the "can be corrected" count is cyan, the autocorrectable count yellow. The
clang formatter adds a third use: the offending source line is printed with
the highlighted area in the severity color, so the eye lands on the exact
span. What RuboCop does *not* color is instructive: file names, cop names,
and messages are plain. Color marks the verdict and the span; the data stays
plain text. A piped rubocop report is fully readable and fully greppable,
because nothing in it depends on an escape sequence.

### Reek: color is sparse, and that is the point

Reek colors almost nothing (`report/heading_formatter.rb`,
`report/progress_formatter.rb`, `report/text_report.rb`):

- The progress dots: `.` green for a clean file, `S` red for a smelly one.
- The heading: file name cyan, warning count yellow.
- The total: green when clean, red when smelly.

The smell list itself — the actual findings, with their documentation links —
is plain text. Reek's restraint is the model for a tool whose output is
meant to be read *and* saved: color the scan's progress and its verdict,
leave the findings alone. Wile's `wile review` already follows this shape
when it shells out to reek and rubocop; Wile's own reports mostly do not.

## The Wile problem: colorize colors always

Wile colors through the `colorize` gem, required unconditionally in
`lib/wile.rb:18`. Colorize's contract is the opposite of the three tools'
rule. Verified against colorize 1.1.0: `String#red` and friends emit ANSI
sequences whether stdout is a terminal or a pipe, whether `NO_COLOR` is set,
and whether `TERM` is `dumb`. The only off-switch is the global flag
`String.disable_colorization = true` (`colorize/class_methods.rb:67-83`),
which nothing in Wile set before `500fa9b`; since then the entry
point sets it (`lib/wile.rb:21-23`, and `test/test_helper.rb:12-14`
for test runners), so the unconditional colour described below is
now gated, not removed — the vocabulary corrections below are the
remaining work, not the gate.

Consequences, all verified at `accf3e59`:

- `wile oscheck | cat` emits `^[[0;32;49m` around every command name.
  A report whose whole purpose is a table of versions cannot be redirected
  to a file, grepped, or pasted into a bug report without escape sequences
  in it.
- `wile info`'s warnings go to stderr colored even when stderr is piped
  (`lib/wile/autoloads/dependencies.rb:93,101`, `info.rb:69,80`).
- The one place Wile *used to* gate on a tty proves the rule was known, not applied: `lib/wile/tasks/dependencies.rb:29` now defines plain `puts_blue(str)`; the tty gating that used to live at that call site moved to the entry point in `500fa9b`.

That single gated helper is the shape of the fix. Everything below is
working out what it should gate, and what color should mean once it does.

## Principles

1. **Color is presentation, never content.** A colored line must read
   correctly with the color stripped: the words, not the hue, carry the
   verdict. `OK` / `Fail`, `Missing`, `Warning`, the `↑` / `↓` in `wile
   order`, the version printed beside each name in `wile oscheck` —
   these survive uncolorized today, and that is why those reports
   are sound.
   Where color *is* the only carrier, that is a defect to fix with a word,
   not with a brighter color (see `wile compare` below).
2. **Terminal only, by default, on the stream being written.** Color a
   stream only when that stream is a terminal. Honor `NO_COLOR` (present
   and non-empty) and `TERM=dumb` as off-switches even on a terminal, and
   provide an explicit override in both directions. Colorize's single
   global flag cannot distinguish stdout from stderr, so the practical
   gate is `$stdout.tty?`: when stdout is piped, stdout color goes off,
   and stderr color goes with it. That is the safe direction — a
   colorless warning on a terminal is a minor loss, a colored report in a
   file is corruption. The stderr-still-a-terminal case is an accepted
   loss, stated here so it is a decision, not an accident.
3. **One gate, one place.** The tty check belongs at the entry point
   (`bin/wile`, and each `bin/bootstrap_*` that colors), setting
   `String.disable_colorization` once — not scattered as a `tty?` argument
   at every call site, as `dependencies.rb:30` does today. A call site
   that needs the gate inline is a sign the entry point missed a path
   (a `tc_*` runner, a `.bin/pane` pane, a test helper), and the fix is
   to route that path through the gate.
4. **One meaning per color, across all of Wile.** A color that means
   "failure" in one task must not mean "public method" in another, or
   "executable" in a third. The table below is the whole vocabulary; a
   use that needs a color outside it needs the table amended first.
5. **Color the verdict or the label, not the data.** Headings, verdict
   words, and status markers may be colored. Names, versions, file lists,
   JSON, and anything a user might parse or copy must stay plain. If a
   user cannot `wile info` into a script, or `wile order dump` into `jq`,
   without stripping escapes, the color is in the wrong place.
6. **Never color output that is captured, written to a file, or inserted
   into another file.** Color belongs on a stream going to eyes, not on
   bytes going to disk. This is the sharpest form of principle 2, and
   Wile has a live case of it (see *Should not be colorized*).
7. **Never color output you do not own.** When Wile shells out to a tool
   that colors unconditionally, Wile's own gate does not protect the
   pipe. The choice of subprocess, or of its flag, is part of Wile's
   color decision, not somebody else's.
8. **Interactive screens are the exception that proves the rule.** A
   tmux pane (`cache/.bin/pane`) and the interactive `wile review` loop
   (which clears the screen and prompts) are always on a terminal by
   construction. Color there needs no gate — but it still needs the
   vocabulary: a pane heading in blue is a label, and a git-log hash in
   magenta is an identifier, and both are fine only because the pane is
   never piped.

## The proposed vocabulary

| Color | Meaning | Wile uses |
| ---: | --- | --- |
| red | failure, error, missing required thing, must-fix | `Fail`, error messages, missing gem/command/file, broken `qc` edges, moved-order check failures, `verify updated changes` |
| green | pass, OK, unchanged, up-to-date, exact match | `OK`, `up-to-date`, identical file in `compare`, exact version in `requirements`, unchanged method in `order` |
| yellow | warning, prompt, needs a decision — not a failure | warnings, `Notice: ... not in PATH`, confirm prompts, install prompts |
| blue | heading, label, identity | section headings (`## ... ##`, `# Content`, `# Reek`), file names in listings, task names in `wile list`, the "newer than floor" leg of `requirements` |
| magenta | a difference that is not a failure | the "older than floor" leg of `requirements`, a type or method that exists but is not the expected kind — *only* in those documented scales, never as a decoration |
| cyan | known / external, as opposed to here | stdlib methods in `wile content`, Kernel/reserved words — the `content` scale only |
| gray / light_black | dimmed secondary matter: informational lines the user may skip | trace lines, the `#` in headings, `wile info`'s description, comments — and, per Carlos's endorsement 2026-10-30, informational lines generally (see *Plain today, should be colorized*) |
| bold | emphasis within a color, never color by itself | file names in headings, task names; and never `black.bold` (see below) |

Two deliberate narrowings. First, magenta is demoted from a general
"interesting" color to a difference marker: most of today's magenta uses
are decoration and should go plain or gray. Second, yellow is the *only*
warning color and the *only* prompt color. Today warnings are red, yellow,
and cyan in different files, and prompts are yellow in one place and blue
in another; a user cannot learn what yellow means from Wile today.

### The documented exceptions

One report uses color as a *scale*, not a verdict, and one as a
binary found-or-missing; both are kept as designed — provided
they are gated and their meanings are stated in the task's help
or output:

- `wile oscheck` (`tasks/oscheck.rb:27-31, :42-44`): green for a
  found command, red for a missing one (shown only with `--all`).
  Two states, two colors, and the version printed beside each name
  survives uncolorized. The old four-state scale — blue for newer
  than a floor, magenta for older — is gone with the floors.
- `wile compare` (`tasks/compare.rb:74-80`, and the comment at :25-27):
  green for identical, blue for a file expected to be customized, red for
  a template file that drifted. Red here is *not* failure — the task exits
  0 by design, drift being informational. The comment already says so;
  the color table above must say so too, or the next reader will "fix"
  the red into an error.

A third scale is kept with a condition: `wile content`'s per-method colors
(`autoloads/content.rb:67-145`) — green for defined here, light_blue for
stdlib, cyan for Kernel/reserved, magenta for an unknown type, red for the
`??` of a missing line count — are syntax-highlighting, the one case where
color *is* data. It is kept on a terminal only, and it needs a legend: a
first-time reader currently has no way to learn the scale except by reading
the source. The legend may be a `--help` line, not a banner on every run.

## In Wile today

### Should be colorized (once gated)

These are correct uses, wrong only in that they color unconditionally.
Gate them; do not redesign them.

- **Verdict words:** `OK` / `Fail` in `dictionary` (`:17,19`), `lexicon`
  (`:17,19`), `gemcheck` (`:92,102`), and `CodeDataFunction.qc` (`:33-34`);
  `up-to-date` / `verify updated changes` in `update` (`:39,44`);
  `Time:` is *not* a verdict (see below) but the `OK` in `test` (`:31,32`)
  is.
- **Errors and missing things, in red:** `Run#handle_runtime_error`
  (`run.rb:91-94`) and `handle_usage_error` (`run.rb:69-74`), the
  backtrace in blue as context (`run.rb:96-103` — message red, trace
  blue is a useful distinction, keep it); `Missing gem:` /
  `Missing command:` (`autoloads/dependencies.rb:139,152`); `Cache`
  copy errors (`cache.rb:28`); `No test/tc_*` / `No tests matched`
  (`tasks/tc.rb:112-117`); `File not found:`
  (`tasks/content.rb:29`); broken `qc` edges
  (`code_data_function.rb:64,71`); `wile order`'s moved names as a
  *check* failure (`order.rb:55`, see the open question).
- **Pass / unchanged, in green:** `check_commands`'s `found:`
  (`utilities.rb:45`), `verify_rbenv!` / `verify_ruby_min_version!` /
  `verify_ruby_project_version!` confirmations (`utilities.rb:144,164,
  197`), `Cache` copy success (`cache.rb:25`), identical files in
  `compare`, unchanged methods in `order` (`order.rb:51`).
- **Headings and labels, in blue:** `review`'s `# Content` /
  `# Order` / `# Reek` / `# Rubocop`
  (`review.rb:132,137,143,149`); `smell`'s `## ... ##` headings
  (`tasks/smell.rb:76,91,101,110,119,124,129`); `list`'s task
  names (`list.rb:72`); file names in `note` / `todo` listings
  (`note.rb:24`, `todo.rb:37`); `content --dump`'s file heading
  (`tasks/content.rb:38`); `test_helper.rb`'s `Reek ...` /
  `Rubocop ...` banners (`:234,239`) — banners for subprocesses
  whose own output is already gated by those tools.
- **Prompts and notices, in yellow:** `Utilities#confirm?`
  (`utilities.rb:86`) and `check_path_notice` (`:33`) are already yellow
  and already right; `gemcheck`'s install prompt (`gemcheck.rb:99`) should
  join them (see below).
- **The two scales above:** `requirements` and `compare`, and `content`'s
  syntax scale with its legend added.
- **The tmux pane** (`cache/.bin/pane`): blue headings and the magenta
  git-log hash / blue remainder (`:52`) are fine as they stand — a pane is
  never piped, per principle 8 — and are the one place where no gate is
  owed.

### Plain today, should be colorized (once gated)

Update 2026-11-02 (verified at `5a1c812`): the review prompt and
file header, the dictionary/lexicon prompts, the gems completion
line, and the info/gemcheck headings in this section have landed
(see P0-15). Update 2026-11-16 (verified at `35eaf60`): `wile tc`'s
headings, the fish and rbenv gray/red lines, and the `tc_encoding`
gray lines have also landed. The items below without a `[Landed]`
mark are the remaining ones: `wile help` / `wile list --list`
plainness (the `--list` machine-parseable question still
undecided), the `order dump` blue headings around JSON, and the
missing release-task confirmations.

Added 2026-10-30 at Carlos's prompting, after he asked whether plain
outputs had been reviewed at all. The audit below is at the same
`accf3e59`. The pattern is narrower than "color everything plain" —
most plain output is data and stays plain (next section) — and the
genuine gaps are prompts, headings, informational lines, and missing
confirmations.

- **Prompts that are plain while `Utilities#confirm?` is yellow. [Landed]**
  `review`'s `Next(Enter) Quit(q) ...` prompt (`tasks/review.rb:123`)
  and the `Update dictionary(Yes/No)?:` / `Update lexicon(Yes/No)?:`
  prompts (`tasks/dictionary.rb:34`, `tasks/lexicon.rb:34`) are plain
  `print`s. A prompt is a prompt: yellow, like `confirm?`
  (`utilities.rb:86`) and like `gemcheck`'s prompt once it is fixed
  above. `review` and these prompts run on a terminal by construction,
  so the gate changes nothing for them; the color is purely about
  consistency.
- **The `review` screen's file header. [Landed]** `puts "#{@i + 1}. #{@file}"`
  (`tasks/review.rb:105`) is plain, while every section heading below
  it (`# Content`, `# Reek`, ...) is blue. The file header is the most
  important heading on that screen; it should be blue bold, like
  `content --dump`'s filename (`tasks/content.rb:38`).
- **`wile info`'s headings, inverted. [Landed]** The section headings
  (`## Files`, `## Executables`, `## Runtime gems`, `## Description`,
  `tasks/info.rb:28,38,58,65,72,79`) are plain text while the items
  under them are colored — the reverse of the vocabulary. The fix is a
  swap, not an addition: headings blue (gated), items plain (see
  *Should not be colorized*). `gemcheck`'s report has the same shape
  in miniature: its header (`Gems missing in current found in other
  versions:`, `tasks/gemcheck.rb:82`) is plain while its prompt and
  `OK` are colored; the header should be blue, the missing names
  themselves staying plain data.
- **Informational lines, in gray.** Gray is the color for lines the
  user may skip, and it is already used well for exactly that:
  `Cache` trace lines (`autoloads/cache.rb:20`, `light_black`),
  wile info's description (tasks/info.rb:41), `list`'s `# ...`
  comment lines (`tasks/list.rb:39`), and `content`'s `#`
  (`autoloads/content.rb:49`). The plain lines that belong in
  that same class, and should gain gray (gated), are:
  `bootstrap_fish`'s `Your current login shell is ...` and
  `Skipping default shell change.` (`bin/bootstrap_fish:48,51`)
  [Landed: both lines now gray] — that script already colors
  success green, warnings yellow, and errors red, so its
  informational lines are the visible gap;
  `bootstrap_ruby_rbenv`'s `Skipping ruby-build update.`
  (`bin/bootstrap_ruby_rbenv:286`) [Landed: now gray] and its
  explanatory heredocs (still plain);
  `gemcheck`'s `Current Ruby version:` line
  (`tasks/gemcheck.rb:80`) [Landed: now gray];
  and `tc_encoding`'s non-ASCII lines
  (`cache/test/tc_encoding:44`) [Landed: now gray] —
  those are informational reports, distinct from the invalid lines
  that already go red into the failure list. Gray must stay dim
  secondary matter, not become the default text color: if every
  informational line is gray, the dimming stops meaning "skippable".
- **`wile help` and `wile list --list`, inconsistent with `wile list`.**
  Plain `wile list` colors the task name blue bold
  (`tasks/list.rb:40`), but `wile list --list` prints
  `+ <task>: <comment>` plain (`:32`), and `wile help` prints the
  scraped help block plain (`tasks/help.rb:22`). If these are human
  displays, the task name should take the same blue bold treatment,
  gated — the gate makes it safe for the README case, since the
  TASKS section is generated from a captured `wile list --list`
  console block (see [[wile list|wile-list]]), and captured output
  is never a terminal. If `--list` is instead meant as
  machine-parseable output, it stays plain and the inconsistency is
  deliberate — that is a decision, not an oversight, and it should be
  recorded as one.
- **`wile tc`'s two lists, unlabelled as well as uncolored.
  [Landed]** `tasks/tc.rb:102,104` now prints blue `# Project:` /
  `# Wile:` headings in the default `display_tc_all` path; only
  the `--raw` path (`:88-94`) stays plain. The lists themselves
  stay plain data under the headings.
- **Bootstrap errors and successes that are plain after the libraries
  load.** `bootstrap_ruby_gems`'s `Ruby gems setup complete ...` (`bin/bootstrap_ruby_gems:44`) is a success and should be green (Landed: it is green),
  like `bootstrap_system_commands`'s `System commands setup OK.`
  (`bin/bootstrap_system_commands:35`). In `bootstrap_ruby_rbenv`,
  several post-load warnings are plain `warn`s — `Aborted. You can
  install it manually ...` (`:204,302,347`), `Error: Could not detect
  a supported shell ...` (`:228`) [Landed: now red],
  `Aborted. Configure your shell manually:` (`:245`),
  `Git pull failed, proceeding anyway...` (`:284`) — where
  neighboring lines in the same script already use `.red` (`:330`),
  `.yellow` (`:342`), and `Utilities#error!` (`:369`). The `Error:`
  lines should be red; the `Aborted` lines are outcomes, not
  errors, and should take the outcome color once the decline
  vocabulary is settled (see the Sysexits `EX_NO` discussion),
  not stay plain by default.
- **A warning in a test file that does not even load colorize.**
  `tc_version`'s `Consider using \`.version\` ...`
  (`cache/test/tc_version:23`) is a plain `warn` [Landed: colour via `test_helper.rb`, warning yellow]. As a warning it is yellow.
- **Missing confirmations, not just missing color.** `bump` writes
  `.version` and prints nothing (`tasks/bump.rb`); `mkdir` is silent
  (`tasks/mkdir.rb`, via `Cache#make`, which copies without the
  per-file green `copy2project` gives `cp`); `build`, `install`,
  and `publish` end with no verdict of their own — only the blue
  command echoes from `system2` (`wile_refinements.rb:57`) and the gem/git
  tools' own output. Every check task ends with a green `OK`; the
  release tasks should end with an equivalent green confirmation
  (word green, version or package name plain, per principle 5).

### Plain today, and rightly so

So that the section above is not read as "color the rest": these plain
outputs must stay plain, and their plainness is a finding, not a gap.

- **`wile gemfile` is a file, not a report.** Its help says it
  "Outputs to STDOUT a Gemfile" (`tasks/gemfile.rb:4`), and its
  output is redirected into a Gemfile. Coloring its `## runtime ##`
  headings would corrupt the file it produces — the exact inverse of
  the `dependencies` headings, which are a human report and are
  already gated blue.
- **Data lists:** `wile ruby` (`tasks/ruby.rb:17`), `wile nvim
  --list` (`tasks/nvim.rb:20`), `order`'s `index` / `isolate` /
  `total` subcommands (`autoloads/code_data_function.rb:15-33`),
  `note` / `todo` matched lines (filename blue, lines plain —
  already right), and `compare`'s diff lines. These are meant to be
  piped, copied, or pasted into source.
- **The `bootstrap_ruby_rbenv` preamble, by necessity.** Its plain
  `warn`s (`bin/bootstrap_ruby_rbenv:14,21,51,66,72,81` — Linux check,
  root-file check, usage, aborted install, failed command, failed
  gem load) run *before* colorize can be required: installing
  colorize is the preamble's own job. Those lines cannot be colored
  with colorize, and that is a design constraint, not an oversight.
  The plain warnings after line 86, where `lib/wile` is loaded, are
  the ones listed above as gaps.
- **Subprocess output Wile does not own.** `gem build`, `gem push`,
  `git`, and the test runners' own output stay as those tools emit
  them; Wile colors only its own echo of the command (`system2`,
  blue) and its own verdict after it.

### Inappropriately colored (color present, meaning wrong)

- **Warnings in cyan [Landed]** — `Readme`'s three warnings
  (`autoloads/readme.rb:47,56,132`): "README does not have VERSION /
  Copyright / an active console output" are warnings, and the vocabulary
  says warnings are yellow. Cyan in Wile means "known/external"
  (`content`) or "refinement" (`test_helper.rb`), so a cyan warning
  teaches the wrong lesson twice: it understates a warning and
  overloads cyan. (Landed: the warnings are now yellow,
  `lib/wile/autoloads/readme.rb:47,56,132`.)
- **Executables in red [Landed]** — `wile info`
  (`tasks/info.rb:65`): executables are listed in red as if they
  were failures, beside files in blue (`:58`). There is no failure
  here; executables should be blue like files, or plain (see
  *Should not*). The same task's project, version, and author in
  magenta (`:28-30`) and gem names in magenta with blue versions
  (`:72,79`) are decoration without a scale: magenta is not doing
  difference work there. Headings blue, items plain, is the
  vocabulary-consistent shape. (Landed: headings blue, items plain.)
- **Visibility in failure colors [Landed]** — `TestModule::Coverage::COLOR` (`test/test_helper.rb` and `cache/test/test_helper.rb`, `TestModule::Coverage::COLOR`: all four visibilities `:yellow`): public methods are reported in
  red, protected in light_red, private in magenta, refinement in cyan.
  This is the worst collision in Wile: the most ordinary visibility
  gets the failure color, so a coverage report *looks* like a failure
  report. Visibility is not a verdict. The `Missing ...` lines
  (`:131`) should be one warning color (yellow) regardless of
  visibility, or plain — the missing test is the news, not the
  visibility.
- **Black text [Landed]** — `content_def` (`autoloads/content.rb:108`): the
  method name is printed `.black.bold`. On a dark terminal, which is
  Wile's home, black text is invisible; on a light terminal it is just
  uncolored text. Either way the color carries nothing. Plain bold is the fix. (Landed: bold only, no black.)
- **Trace and diagnostics in magenta [Landed]** —
  `OrderOptimizer`'s `# Start:` / `# End:` debug lines
  (`autoloads/order_optimizer.rb:27,30`): these are trace output, and
  trace is gray (`cache.rb:20` already does this right with
  `light_black`). Magenta should be reserved for the difference scale.
  (Landed: the trace lines now gray.) The `Dependencies` "trying"
  line is gone, not gray: no `trying` line exists anywhere in
  `lib/`, `bin/`, or `test/` — `os_which` probes the registry via
  `CommandVersion#version` (`autoloads/dependencies.rb:144-152`)
  and then guesses silently.
- **A notice in blue [Landed]** — `GemUtils`'s "Ensure gemspec is
  up-to-date." (`autoloads/gem_utils.rb:35`) is a notice; notices
  are yellow (`utilities.rb:33`). Blue is for headings and labels.
  (Landed: the notice is now yellow.)
- **A prompt in blue [Landed]** — `gemcheck`'s "Would you like to
  install them all?" (`gemcheck.rb:99`): prompts are yellow
  (`Utilities#confirm?`). Two prompt colors means the user cannot
  learn that a prompt is coming by its color. (Landed: the prompt
  is now yellow, with a blue header.)

### Should not be colorized

- **Output captured into a file — the live case.** `Readme#readme_console_insert`
  (`autoloads/readme.rb:77-85`, via `wile update`) runs
  `` `./bin/#{cmd}` `` and inserts the captured stdout into a
  `` ```console `` block in README.md. Any colored task used as a
  console example — `wile list` is the obvious one, with its blue bold
  task names (`tasks/list.rb:40`) — would embed ANSI escapes in the
  README. The tty gate fixes this automatically (captured stdout is a
  pipe, not a terminal), which is exactly why the gate must be at the
  entry point and not at the call site: the task cannot know it is being
  captured. Until the gate lands, no colored task's output belongs in a
  console block, and no colorized string belongs in any file Wile writes
  (`Cache` copies, gemspec, README) — color is for streams, never for
  file contents.
- **Data a user might parse or copy.** `wile info`'s per-item colors
  (above) and `wile order`'s colored method names (`order.rb:51,55`):
  an order report is a proposal the user may copy into source, and an
  info listing is data about the gemspec. Color the headings and the
  verdict; leave the names plain. Already-correct examples to keep:
  `order`'s `index` / `isolate` / `total` subcommands
  (`code_data_function.rb:15-33`) print plain names and numbers, and
  `dependencies`'s name/version lines are plain with only the headings
  gated blue.
- **Machine-readable output mixed with headings.** `CodeDataFunction.dump`
  (`code_data_function.rb:10-12`) prints `'Data:'.blue` and
  `'Index:'.blue` around `JSON.pretty_generate` output. The JSON itself
  is plain — good — but the headings are not, so piping `wile order
  file dump` to `jq` still fails on the first line. A dump is data
  output: headings plain, or the dump goes to a file and the headings
  stay on the terminal. The gate alone does not fix this — a user *can*
  pipe a dump from a terminal session and still get the headings — so
  dump-style subcommands should be plain by construction, not by gate.
- **Test-harness messages.** `flunk '...'.red` in `tc_rubocop` (`:20,23,
  24`), `tc_reek` (`:20,23,24`), and the like, and the blue headings in
  `tc_dictionary` (`:22`) / `tc_lexicon` (`:20`) assertion messages:
  the test harness already reports failure in words and in its exit
  code, and its output is routinely piped to CI logs. Color the runner's
  human summary if anything; do not colorize the assertion string
  itself. The same holds for `tc_tags`'s `'Tags changed.'.blue`
  (`:19`) and `tc_readme_rocket_check`'s yellow rocket lines
  (`:74-75`) as diagnostic `puts` in test output: they are notes for a
  human reading a failure, and they are only harmless once gated.
- **The duration, as opposed to the verdict. [Landed — `Time:` is now plain]** `wile test`'s
  `"Time: ... seconds".blue` (`tasks/test.rb:16`) colors data; the
  `OK` on the next line is the verdict and keeps its green. Likewise
  `smell`'s `# Matching:` line (`smell.rb:38`) is a label for the
  query, not a heading — blue is harmless there, but it is also doing
  no work a plain line would not do.
- **Subprocess output Wile does not gate.** `wile todo` shells to
  `colora` (`tasks/todo.rb:26`), which colours when piped
  (verified: `colora` on a file piped through `cat -v` still emits
  colour sequences); whether `colora`'s un-gated output is an
  intended documented exception or a remaining gap is unresolved.
  The former `colordiff` case is closed: `colordiff` was retired
  in `15dff42`, and `compare` (`tasks/compare.rb:86`),
  `dictionary` (`tasks/dictionary.rb:28`), and `lexicon`
  (`tasks/lexicon.rb:27`) now branch on
  `String.disable_colorization`, running plain `diff` when colour
  is off and `diff --color[=always]` when it is on.
- **The man-page fallback.** `Run#man` (`run.rb:48-55`) prints
  `man/wile.md` plain when stdout is not a terminal. Keep it plain:
  a manual page is documentation, and documentation must never carry
  terminal escapes.

## What the fix looks like (sketch, not a change)

Nothing in this page is a code change — Fluffy reviews and advises, and
code edits come from Carlos or Antigravity — but the proposal is concrete
enough to be implemented without further design:

1. In `bin/wile` (and each coloring `bin/bootstrap_*`), before any task
   runs: `String.disable_colorization = true` unless `$stdout.tty?` and
   `ENV['NO_COLOR']` is unset-or-empty and `ENV['TERM'] != 'dumb'`.
   That single line fixes every unconditional `.red` / `.green` /
   `.blue` in `lib/` at once, including the README console-block case,
   because captured output is never a tty.
2. Add an explicit override in both directions, in the style of the
   three tools (`--color` / `--no-color`), or document that the gate is
   tty-only and `NO_COLOR` is the off-switch. Whether Wile wants a
   global flag through `help_parser`, given that task options are
   per-task today, is an open question below — the gate in (1) is the
   fix, the flag is the polish.
3. Apply the vocabulary corrections in *Inappropriately colored*, the
   plain-output corrections in *Plain today, should be colorized*,
   and the plain-data corrections in *Should not be colorized* — most
   are one-word changes (`.cyan` → `.yellow`, `.red` → `.blue` or
   plain, `.black.bold` → `.bold`, magenta trace → gray, plain info
   line → gray, plain prompt → yellow).
4. Route the subprocess cases: the `diff` sites already branch on the gate (landed in `15dff42`); the `colora` case (`wile todo`) is unresolved; and
   route `tc_*` runners and `.bin/pane` through the same gate where
   they color (they `require 'colorize'` independently today).
5. (Landed in `500fa9b`: the per-call gate is gone; `puts_blue` is unconditional and the entry point gates.)

## Keeping an eye on color

Carlos, 2026-10-30: "We'll keep an eye on our use of color from now
on." That is a standing practice, not a one-off audit, so it belongs in
this page rather than only in a chat log. From now on, every new or
changed output in Wile — a task, a bootstrap step, a `tc_*` runner, a
pane — gets checked against this page before it lands, in reviews as
well as in implementation. The check is short, and it is the same every
time:

1. **Is it gated?** Would this line still be plain if stdout were a
   pipe, a file, or a README console block? If the answer depends on
   the call site remembering to gate, the entry point has missed a
   path.
2. **Is the color in the vocabulary, with its one meaning?** A new
   color, or a familiar color doing a new job, amends the table above
   first — it does not just appear in a task.
3. **Verdict or label, not data?** If the line is a name, a version, a
   file list, JSON, or anything to be parsed or copied, it stays
   plain; only its heading or its verdict word takes color.
4. **Does it survive uncolorized?** Read the line with the escapes
   stripped. If a distinction vanishes with them — a `compare`
   filename's class, a `content` method's kind — add the word, not a
   brighter color.
5. **Is it gray, not invisible?** Informational lines take gray, per
   Carlos's endorsement — but gray is for lines the user may skip. A
   line the user must act on is yellow (prompt, warning) or red
   (failure), never gray, and gray never becomes the default text
   color.
6. **Is it Wile's output to color?** Subprocess output (gem, git,
   colora, reek, rubocop, cucumber) is colored, if at all,
   by that tool's own gate — Wile's gate does not cover it, and
   choosing the subprocess is choosing its color behaviour.
   Native `diff` is not in that list any more: since `colordiff`
   was retired in `15dff42`, Wile branches on its own gate for
   `diff` (plain `diff` when colour is off, `diff --color`
   when it is on), so `diff` colour is Wile's, not `diff`'s.

A review finding that is only "this line is the wrong color" is
incomplete without saying which row of the vocabulary it should be,
and a finding that is only "this line is uncolored" is incomplete
without saying whether it is a prompt, a heading, an informational
line, or data that must stay plain. That is what "keeping an eye on
it" means in practice.

## Open questions for Carlos

1. **A global `--color` / `--no-color` flag, or tty + `NO_COLOR` only?**
   The three tools all offer the flag, but Wile's option parsing is
   per-task. Is a global flag worth the plumbing, or is the tty gate
   with `NO_COLOR` as the off-switch sufficient for Wile's use?
2. **`wile order`'s moved names: red or yellow?** Red is defensible when
   `order` is used as a check (it exits `EX_FAIL` when not ordered), and
   wrong when the report is used as a proposal to apply. Yellow
   ("suggestion, not failure") fits the proposal use and breaks the
   check use. Which use is primary?
3. **`wile info`: headings colored, items plain?** That is this page's
   recommendation, but it removes color a reader may enjoy. Is `info`
   a human report (keep the colors, gated) or data about the gemspec
   (plain items)?
4. **Magenta: keep the narrow difference meaning, or retire it?** The
   vocabulary above keeps magenta for two scales only. The alternative
   is to drop magenta entirely and use yellow for "older than floor"
   and plain text for `content`'s unknown types — one fewer color to
   learn, at the cost of conflating "differs" with "warns".
5. **The `compare` uncolorized gap.** With color stripped, a `compare`
   listing no longer distinguishes an expected customization (blue)
   from template drift (red) — the diff lines that follow each file
   carry it, but the filename line itself does not. Should the
   filename line gain a word (`(expected)` / `(template)`) so the
   report survives uncolorized, per principle 1, or is the following
   diff sufficient?
6. **`wile content`'s legend.** A `--help` line, a one-line legend on
   first use, or nothing — is the scale discoverable enough from the
   task's help text as it stands?
