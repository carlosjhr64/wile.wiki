# Technical Debt — Possible TODOs

Known technical debt in Wile, recorded here as **possible TODOs** — not
commitments, and not decisions. Each item was found in review (full report:
2026-10-18, re-verified against upstream `0db7b62` on 2026-10-20) or in the
install-story work that followed, and is listed so it isn't lost. Items
closed since are marked as such in place (this page was reconciled against
upstream `697a4da` on 2026-10-23, and merged 2026-10-26 from the
Artifacts Library's `OpenIssues.md`, which was then deleted — this page
is now the sole TODO list for Wile). Reconciled again 2026-10-27 against
upstream `2e07926` for the Wile continued 12 rollover: no items newly
closed; three mechanism notes below were updated to the post-restart
state (single-sourcing caveat, helpers-extraction count, bootstrap-flags
residue verification). Reconciled again 2026-10-29 against upstream
`f559a30` for the P0/P1 wiki-fix application (not a rollover
reconciliation): no items newly closed; the sysexits item's mechanism
attribution was corrected, the helpers-extraction item's require/colour
rationale was corrected, and its open colorize finding was narrowed to
the standalone-gems case by the rbenv postamble (see that item).
Reconciled again 2026-10-29 against upstream `f559a30` for the Wile
continued 13 rollover: no items newly closed, and no item's
open/deferred status changed; the pull review of `4e8fd4c..f559a30`
completed the same day (27 per-file reports, 1 bug —
`cache/test/tc_encoding` missing from `wile.gemspec` `s.files` — and 2
open questions, on the `lib/wile.rb` `VERSION` literal and on
`test/tc_tags`; reports downloaded by Carlos and then moved to
recoverable trash at his direction, expiry 2026-11-28). Reconciled again 2026-10-30 against upstream `accf3e59` for the Wile continued 14 rollover: no items newly closed, and no item's open/deferred status changed; the man-page pull review of `c5011ae..accf3e59` completed in Wile continued 13 (8 per-file reports + index, 3 bugs, 1 open question, 2 nits; the Markdown versions are the canonical Library set, the PDFs and the goal copies moved to recoverable trash at Carlos's direction, expiry 2026-11-29). Reconciled again 2026-10-31 against upstream
`ff6dbf1` for the Wile continued 15 rollover: no items newly closed,
and no item's open/deferred status changed; the pull review of
`2fe7379..0ed8db1` completed in Wile continued 14 (11 per-file reports
+ index, 0 bugs, 1 nit, 10 no-issue; reports in the Library prefixed
`wile-pull-0ed8db1-.*`, a format Carlos liked), its motivated
follow-ups pushed as `a1b4dc5` + `fbd6cf4` (README tc_version nit
fixed, wile_list "list test" moved to regex match/not-match, new
does-not-match steps), and further changes pushed before the
rollover as `b57dc6c` + `ff6dbf1` (generalized options dictionary,
WORD pattern now allows hyphens); reports for both ranges are held
pending Carlos's next directive, and the unit/cucumber item's counts
below are updated to the current suite. Reconciled again 2026-11-01 against upstream
`15dff42` for the Wile continued 16 rollover: no items newly closed,
and no item's open/deferred status changed; the pull review of
`500fa9b..15dff42` completed in Wile continued 15 (11 per-file
reports + index, 5 bugs, 0 open questions, 0 nits, 6 no-issue;
reports in the Library prefixed `wile-pull-15dff42-.*`), the
500fa9b colors range having been OK-checked only at Carlos's
direction with no reports; the 15dff42 bugs (both low severity) are
open findings awaiting Carlos/Antigravity, not closed items here —
`bootstrap_system_commands` treats `diff` as an apt package instead
of `diffutils`, and the new colorization gate is dead in the four
`tc_dictionary`/`tc_lexicon` test runners, which never load
`lib/wile.rb` — both resolved in the `310ad44` range, verified
2026-11-01 (see the bootstrap-phases item and the `test_helper`
notes below); the Colors proposal was adopted in full as otherwise
amended and qualified (wiki `8126adc`, anchored to wile `15dff42`,
with `b55de71` recording the exception that `diff` and `colora`
keep their own color schemes, and the gap that `colora` is not yet
`TERM=dumb` aware, to be fixed after the Wile review), and the
Options Dictionary adoption was recorded (wiki `aaebf9d`:
`--detailed`/`--simulate` in place of `--verbose`/`--dry-run`, no
`-o`, WORD allowing hyphens); the unit/cucumber counts below are
unchanged (7 features, 14 scenarios, 94 steps). Reconciled again 2026-11-01 against upstream
`0ab7927` in Wile continued 16, verifying Antigravity's
Technical-Debt-Reconciliation-Report against the code (with
corrections, see below): the two 15dff42 bugs are now closed
(`diff` mapped to `diffutils` in `96c59cd`; the colorization
gate fixed by the `test_helper.rb` adoption in `310ad44`,
verified piped 0 ANSI in failing dictionary/lexicon runs);
the vestigial `ostruct` require is closed (`bedd292` removed
it, `310ad44` renamed the file to `test_helper.rb`, with a
Gemfile residue noted); the `tc_*` count is corrected 11 to
13 (14 in `cache/test/`); `test_module.rb` references are
corrected to `test_helper.rb` and `tc_tags` added to the
`# Also:` sites; the bootstrap-script count is clarified
(six install-phase `bin/bootstrap_*` scripts, plus the
maintainer tool `maint_generate_cons` — renamed 2026-11-02
from `bootstrap_generate_cons`, see
[[maint_generate_cons|Maint-Generate-Cons]]); the
bare-`wile` manpage item is narrowed, not closed, pending
Carlos's word (bare `wile` now shows the manpage, but the
md/roff dual maintenance is undecided); the sysexits item
is deliberately NOT closed here, pending Carlos's explicit
word as before. Reconciled again 2026-11-01 against upstream
`5a1c812` (same day, after the `9a64a56..5a1c812` polish
pulls): the bare-`wile` manpage item is now Closed —
`man/wile.md` is the single source of truth, `man/wile.1`
is generated by `wile update man` via pandoc, the template
mockup `cache/man/project.md.erb` landed in `10b2dd7`,
and pandoc failure now raises (RuntimeError, exit 1) in
`5a1c812` after the warning in `10b2dd7` — and the
`ostruct` item is now fully Closed, its Gemfile/Gemfile.lock
residue purged in `d224598` with no `ostruct` references
left in the tree. Direction recorded the same day (Carlos):
testing will rely heavily on cucumber, not on per-lib unit
tests as the near-term path; foundations come first,
starting tomorrow. Correction (Carlos, 2026-11-01): tmux
is NOT part of that foundation requirement — `.bin/pane`
and `.bin/panes` assume `tmux`, but Wile is perfectly
usable without it (see the tmuxinator item, where the
earlier foundation reading is corrected in place).
The sysexits item is still NOT closed here, pending
Carlos's explicit word as before. Reconciled for the
Wile continued 17 rollover 2026-11-01: no items newly
closed at rollover, and no item's open/deferred status
changed — the closures from continued 16 (manpage,
ostruct) and the cucumber direction and tmux correction
are already in place above; unit/cucumber counts
unchanged (7 features, 14 scenarios, 94 steps); work
starting tomorrow is foundations first, with testing
to rely heavily on cucumber after that. Reconciled for the
Wile continued 18 rollover 2026-11-02 against upstream
`12b4e86`: no items newly closed at rollover, and no item's
open/deferred status changed — the closures from continued 17
(`tc_version` `data/VERSION` and the `tmp/` `.gitignore` caveat,
both closed in place above at wiki `fc7c00a`) are already in
place; continued 17 also renamed `bootstrap_generate_cons`
to `maint_generate_cons`, landed the tmux workstation
groundwork (tmuxinator as a runtime dependency, `.bin/pane` /
`.bin/panes` refactors, Shellwords broadcast fix, exit 64 on
bad flags), added then removed the Zero-Option Exemption page
as Carlos reversed that adoption, and added the Workstation
page. One mechanism update at this rollover, not a closure:
the tmuxinator item's install-home leg is superseded by the
runtime dependency (see that item) — the missing
configuration itself remains open. Unit/cucumber counts
unchanged (7 features, 14 scenarios, 94 steps); lib files
still 58, `tc_*` still 13 in `test/` (14 in `cache/test/`).
Reconciled again 2026-11-13 against upstream `0a27f2d`
(version `0.4.261113`) for the Options Dictionary / wile
review / task-page wiki updates: the install-friction item
is now Closed — `-f` skips the whole verify including
`ready!` since the Nov 11 `verify_build` / `verify_install`
refactor (see that item); the unit-tests item's counts are
updated to the current suite (30 suites, 149 tests, 543
assertions; cucumber 96 scenarios / 584 steps; 59 lib
files); the smell item's numbers are updated (Undefined 16,
Unused 157, plus the Implicit list); the single-sourcing
item notes `data/command_version.tsv` landed as data, not
yet loaded; two new items added — the Responds require gap
and the Git-backed file-selection trade-off. No other item's
open/deferred status changed.
Carlos
decides what gets picked up; the standing labels say where an item stands:

- **Deferred** — Carlos has seen it and put it off on purpose.
- **Parked** — real, but explicitly separate from the work in progress.
- **Proposal** — a reviewer's suggestion, not yet adopted or rejected.
- **Known residue** — a surviving corner of an otherwise closed fix.

## Correctness and robustness

- **M4 — Closed (`559164d`, 2026-11-05).** Unescaped project-name interpolation in `GemUtils`
  shell calls — `lib/wile/autoloads/gem_utils.rb:51` (gem build),
  `:62` (gem push), `:67` (gem install), `:72` (gem list), `:77`
  (gem uninstall). The project name is the directory basename,
  unconstrained for pre-existing directories. Possible fix:
  `Shellwords.escape` or array-form `system`.
  Closure: `274e69d` escapes the project name with `.sw` (`Shellwords.escape`) in `build!`, `install`, `installed?`, `push!`, and `uninstall`, and adds `weird_filename!` validation on the names in `installed?`, `push!`, and `uninstall`; `b2c97ae` applies the same `.sw` hardening to `Dependencies` and `CommandVersion`. Verified in Fluffy's pull review of `175da55..559164d` (full suite green in a sandbox copy: 18 suites, cucumber 23 scenarios / 145 steps, rubocop/reek clean).
- **M6 — Closed (`f36a9e3`, 2026-11-03).** `String#namex`
  builds a Regexp from the unescaped method name —
  `lib/wile/wile_refinements.rb:99-112`. `"#[]".namex` raises
  `RegexpError: empty char-class`, crashing `order`/`methods`/`content`
  on `[]`; an unescaped `.` can match wrong lines. Possible fix:
  `Regexp.escape(nme)`.
  Bracket part Closed (`db82f0f`, 2026-11-03): `#[]` now maps to
  `/\[\s*\]/` and `#[]=` to `/\[\s*\]=/`, so the `RegexpError` crashes
  are fixed, covered by `test/tc_ut_wile_refinements`. Remainder Closed
  (`f36a9e3`, 2026-11-03): wordless names (`==`, `+`, `<=>`) map to an
  escaped literal with no word boundaries, `!`/`?`/`=` endings escape
  the prefix and bracket the suffix, and all other names escape within
  `\b` — so `'a.b'.namex` no longer matches `'aXb'`, and operators
  match themselves. Covered by `test_string_namex_operators` and
  `test_kernel_system2` in `test/tc_ut_wile_refinements`; full suite green
  (15 suites, cucumber 14 scenarios / 94 steps, rubocop/reek clean).
- **M7 — Closed (`559164d`, 2026-11-05).** `compare`'s ERB diff
  branch doesn't escape the filename —
  `lib/wile/tasks/compare.rb:103-110` (`diff_erb`, `pfile.sw` at
  `:105`), unlike the sibling plain branch, which escapes both
  paths (`:98`). Possible fix: `Shellwords.escape(pfile)`.
  See [[wile compare|wile-compare]].
  Closure: `a2f579e` escapes the filename with `pfile.sw` in `Tasks#diff_erb`. Verified in Fluffy's pull review of `175da55..559164d` (suite green in a sandbox copy). `cmp` and `out` in the same popen string remain unescaped, but both come from internal code, not user input.
- **Shellwords review — validate the input before running, not
  escape-and-run — Closed (`559164d`, 2026-11-06).** Shell escaping itself is fine, but it is not
  the guard: if the input string is not a filename (or not the
  expected input at all — a malicious string), the command must
  not be run on it at all, escaped or not. Escaping makes a
  string safe *as a shell word*; it does not check that it is
  what we think it is, and it does not cover option injection —
  verified 2026-10-26, `Shellwords.escape("-leading")` returns
  `"-leading"` unchanged, and none of the escaped sites use a
  `--` separator, so a leading-dash string is still parsed as an
  option by `egrep`/`diff`/`reek`/`rubocop`. Possible TODO:
  review every shell-call site and add validation *before* the
  call — e.g. a real file in the project tree, matching the
  allowed filename pattern (`tc_weird_filenames`), not starting
  with `-` — and refuse invalid input instead of escaping it
  and proceeding. Sites in scope: the escaped calls
  (`note.rb:18`, `todo.rb:31`, `review.rb:39`, `compare.rb:25,
  :98, :105`, `gem_utils.rb:64`), the unescaped ERB branch (M7
  above), and the unescaped `GemUtils` project-name calls (M4
  above, project name unconstrained for pre-existing
  directories). Distinct from M4/M7's escape fixes: this is
  validation-first, not just escaping. From Carlos's local TODO
  list, 2026-10-26; principle confirmed by Carlos the same day.
  Closure: `weird_filename!` (`lib/wile/utilities_refinements.rb`, `7aa0f1b`–`171d76d`) validates before the shell call at every enumerated site: `note.rb` and `todo.rb` validate `Project.rbfiles` before the `egrep` calls; `review.rb` validates `@files` once in `Review#initialize`, before any of the `content`/`order`/`reek`/`rubocop` shell calls (user-supplied file arguments are validated on the way in); `compare.rb` validates `p2c.keys` before the diff branches, M7's ERB branch included; `GemUtils#installed?`, `#push!`, and `#uninstall` validate the project/package names. Covered by `test/tc_ut_utilities_refinements` (4 tests, 12 assertions). Residual, recorded not hidden: `GemUtils#build!` and `#install` escape only (no validation), and `#uninstall` does not validate `version` — but metacharacters are escaped at every site, `install`'s package path is `./`-prefixed so it cannot be parsed as an option, and the only remaining leading-dash cases require the user's own project name or `.version` content and can only make `gem` fail loudly, not execute anything; the filename vector from the project tree — the threat this item was written for — is validated everywhere. Verified site by site by Fluffy against `559164d`, including a sweep of the other shell-call sites: `Dependencies`/`CommandVersion` names are constrained by their scrape patterns and escaped, `CommandVersion` probes are fixed table entries, and the remaining sites are array-form, constant, or internal.
- **L1 — Closed (`559164d`, 2026-11-05).** A broken pipe is an internal error: `wile compare | head -5`
  exits 70 with a backtrace. There is no `Errno::EPIPE` rescue in
  `lib/wile.rb`. Possible TODO: rescue `EPIPE` and exit quietly.
  Closure: `9a4c76a` rescues `Errno::EPIPE` in `Run#handle_error` (`lib/wile/run.rb`) and exits `EX_OK` with no backtrace. Verified live by contrast in Fluffy's pull review of `175da55..559164d`: `wile compare | head -1` exited 70 with a backtrace before the pull and exits 0 after it.
- **L4 — Closed (`db82f0f`, 2026-11-03).** `Array#display` crashes on empty arrays
  (`lib/wile/wile_refinements.rb:12-13`). Latent only because call
  sites guard against empty input today.
  Closure: `return if empty?` added to `Array#display`, so `[].display`
  returns `nil` with the io untouched, covered by
  `test_array_display_empty` in `test/tc_ut_wile_refinements`.
- **L9 — Closed (`56fac29`, 2026-11-03).** `UsageError`
  construction is fragile —
  `lib/wile/usage.rb:8-16` can mask the real error if
  `Help.scrape_help` (`lib/wile/help.rb:22-30`) hits ENOENT — its
  bare `File.open` raises inside `UsageError.new`, replacing the
  original message. (The `nil.strip` form previously cited here
  does not occur: `Help[]` returns `nil`, not `""`, when no help
  block is scraped, and `Help.usage` falls back to `"wile #{task}"`
  when nothing was scraped.)
  Closure: `UsageError` hardened in `9c82a6f` (nil messages guarded, unformatted messages pass through untouched, bare `raise UsageError` in a rescue inherits the active message via `$ERROR_INFO`) and `Help` hardened in `1a7751d`/`cf5cd02` (`task_file` raises descriptive `ArgumentError` instead of raw ENOENT, `Help[]` returns `nil` on a missing block) and `56fac29` (`Help.usage` falls back to `"wile #{task}"` for headerless tasks, fixing the `wile list` crash). The residual path — a non-task key raising `ArgumentError` inside `UsageError.new` — is accepted by Carlos's ruling (2026-11-03, in chat): a non-task key is a programmer bug, and surfacing it as a Software error (exit 70) naming the bad key is correct behaviour, not masking to be fixed.
- **`Responds#ok?` is false for unloaded stdlib namespaces — Closed by design (Carlos, 2026-11-21).**
  `Responds::METHOD_CALL` was widened to allow `::` chains (`e597408`),
  and loaded namespaces now resolve (`Gem::Version.new`,
  `File::Stat#size`, `Process::Status#exitstatus` all true), but
  `ok?('Net::HTTP#get')` and `ok?('URI::Generic#request_uri')` are
  still false: the pristine child process (`ruby -n -e SCRIPT` in
  `responds.rb`) never requires those libraries, so
  `Object.const_defined?("Net::HTTP")` is false there. The
  `## Undefined ##` list in `wile methods` (16 entries at `0a27f2d`)
  is dominated by such unloaded-stdlib calls (`FileUtils.*`,
  `Find.*`, `ERB.new`, `JSON.pretty_generate`, `Prism.parse_file`,
  `Shellwords.escape`, and the two `CodeDataFunction` reflection
  calls, which are deferred with the parked methods work). The new
  `test/tc_ut_responds` (3 tests / 10 assertions) covers only loaded
  namespaces, so the gap has no pin. Possible fix shapes: a require
  strategy for the child process, or treating an unresolvable
  namespace as unknown rather than false — Carlos/Antigravity's
  design call. Carried as the only open Nit in Fluffy's pull
  reviews of `cda21f7..f69a562` (2026-11-09) through
  `f3d1de4..0a27f2d` (2026-11-13).
  Closure (Carlos, 2026-11-21, in chat): accepted as the
  lightweight nature of the tool, not foolproof — two
  classes defining a method with the same name cannot be
  told apart by a `*#name` call. The semantic stands:
  `## Undefined ##` means 'not defined in this project';
  stdlib calls are listed and marked ☰ as Standard Library,
  including `each` behind the
  `Wile::WileRefinements::Enumerable` refinement namespace,
  which the pristine child process cannot see. `## Undefined ##`
  is 16 at `05aa1c8`, all non-ducks, listed by design.

## CLI and usage surface

- **L2 — Closed (2026-11-17).** The `--config=FILE` global
  option is advertised (see [[Tasks]]) but never read anywhere.
  Settled 2026-11-17: keep as Reserved. It can't be dropped
  because `options_dictionary.rb` defines it
  (`options_dictionary.rb:58`, FILE, rubocop/reek/man); bare
  `wile --config=X` is reported via `Run#dispatch_no_task`;
  no task accepts it.
- **L3 — Closed (`559164d`, 2026-11-05).** `COMPARE_USAGE` wording wrongly implies matchers are required,
  and `wile compare --trace` exits 64 because tasks whitelist their
  options. Possible TODO: fix the wording, and/or let global options
  like `--trace` through the whitelist.
  Closure: `bdf5f43` rewords `COMPARE_USAGE` to "Optionally takes one or more file matchers." The second leg stands as designed: `wile compare --trace` still exits 64, verified live at `559164d`, because `--trace` is on the global allow-list but not in compare's per-task allow-list, and a listed-but-not-allowed flag exits 64 by design (see the Options Dictionary page).
- **L11 — Closed (`559164d`, 2026-11-05).** The `dictionary`/`lexicon` confirmation prompts accepted only
  an answer containing uppercase `Y` (`include?('Y')`) —
  `lib/wile/tasks/dictionary.rb:35`, `lib/wile/tasks/lexicon.rb:35`.
  Lowercase "yes" was rejected. Possible TODO: accept case-insensitive
  yes, the way most prompts do.
  Closure: `b436037` matches `/^[Yy]/` on the confirmation prompts in `Tasks#dictionary_ok?` and `Tasks#lexicon_ok?`; `2710977` applied the same case-insensitive, nil-safe pattern to the `gemcheck` install prompt. Verified in Fluffy's pull review of `175da55..559164d` (suite green in a sandbox copy).
- **Bare `wile` should give its manpage — an actual beefy
  manpage — Closed (2026-11-01, `9a64a56..5a1c812`).** Today bare `wile` (and `wile help` with no args)
  prints only the `help` and `list` usage blocks: `Run` falls
  back to `help`, which defaults to `%i[help list]`, exiting 0
  with no description, task list, options, or examples.
  `wile --help` is just the `bin/wile` heredoc (one usage line,
  global options, WORD/FILE types); `wile list --list` is 27
  tasks, one terse line each, scraped from task headers; `wile
  help <task>` is that task's header block, uneven across
  tasks (`smell` gets a full classification list, `bump` a
  single usage line). There is no man page in the repo — no
  `man/` directory, no `.1` file, nothing in the gemspec.
  Possible TODO, format undecided: a real Unix man page
  (`wile.1`, viewable via `man wile`) and/or bare `wile`
  printing the manual to stdout (like `git` with no args).
  Wrinkles: RubyGems does not put gem man pages on `MANPATH`
  automatically, especially under rbenv, so `man wile` after
  `wile install` may not find it without user `MANPATH`
  configuration; bare-`wile` printing needs a paging decision
  (plain stdout like `--help` today, or through `less`/`man`).
  Source-of-truth question, also undecided: generated from
  task headers (`Help.scrape_help` already does this — single
  source, always in sync, but headers are terse, so making
  them beefy is a 27-file header-writing job that would also
  improve `wile help <task>` and `wile list`), generated from
  the wiki (`Tasks.md` plus 27 `wile-*.md` pages, ~1,500 lines
  already written, but the wiki is a separate repo not in the
  gem build, and is stale in places), or hand-written in the
  repo (simplest to write, drifts from both unless owned).
  Content for "beefy": NAME/DESCRIPTION (README summary:
  prescriptive dispatcher, living template, no config file),
  SYNOPSIS, global options, all 27 tasks grouped (project
  maintenance, code analysis, template, etc.) with usage and
  a paragraph each, EXAMPLES (fish/`goto`/`wile install` flow,
  `wile mkdir`, `wile test`), FILES (`.version`,
  `.ruby-version`, `cache/`, `.wileignore`, `.gemignore`),
  EXIT CODES (sysexits table, already on the Install page),
  and ENVIRONMENT (`RUBYLIB`, the `RBENV_VERSION` pin,
  fish/`goto`). Note: the global options list includes
  `--config=FILE`, advertised but never read (L2 above) — a
  beefy manpage would either document a dead option or force
  that decision. From Carlos's local TODO list, 2026-10-26.
  Update (2026-11-01, `0ab7927`): the core of this item has
  landed. Bare `wile` now runs `Run#man`: on a tty it execs
  `man -l man/wile.1`, otherwise it prints `man/wile.md`
  (`551d6bd`, options updated `2fe7379`/`b57dc6c`), and
  `man/wile.md` now lists `--config`/`--dump`/`--name`, so
  the earlier omission question is resolved.
  Closed (2026-11-01, `9a64a56..5a1c812`, reviewed
  chat-only, no reports): the source-of-truth question is
  now settled — `man/wile.md` is the single source, and
  `man/wile.1` is generated from it by `Wile::Manpage`
  via `wile update man` (`238f69c`, pandoc required at
  2.17); the template mockup `cache/man/project.md.erb`
  landed in `10b2dd7`, with `man/` added to compare's
  `EXPECTED_CHANGES`; pandoc failure first warned in
  `10b2dd7`, then raised as a RuntimeError (exit 1) in
  `5a1c812`, closing Fluffy's note that a failing pandoc
  still printed "up-to-date". The dead `--config`
  option itself stays open as L2 above, and wiring a
  manpage into a scaffolded CLI (no man dispatch in the
  template's `bin`/`lib`) remains a documentation topic,
  not part of this item.
- **Git-backed file selection: untracked `.rb` files are invisible
  — Settled 2026-11-17.** Since `f3d1de4` (`0765741`, `d29252c`,
  `99da33b`, `c48ff82`), `Project.rbfiles`, `Project.find`,
  `Project.files`, and `Project.pfiles` all read `Git.files`, and
  the `ruby` task's `--git` flag and the `dependencies` /
  `gemfile` `git` token are gone: `wile ruby`, `wile dependencies`,
  `wile gemfile`, `wile gemspec`, `wile methods`, and `wile nvim`
  all see only git-tracked files. A new `.rb` file is invisible
  to every one of those tasks until it is `git add`ed (verified
  live: an untracked `lib/untracked_probe.rb` does not appear in
  `wile ruby`). The standardization itself is intended — it
  replaced three different file-selection mechanisms with one —
  but the trade-off (a just-created file silently missing from
  the project's own tooling) is settled: the project is
  completely defined by what's in git; anything else, like
  `tmp`, is external — except `tmp/README.md`, tracked in git,
  so part of the project. Keep git-only. `tc_encoding`
  deliberately goes the other way (`Find.find`,
  so untracked files are also encoding-checked). From Fluffy's
  pull review of `ec65c81..f3d1de4` (2026-11-12).
- **`wile gemcheck` decline exits 1, not 2 (`EX_NO`) — Open (found
  2026-11-25).** `lib/wile/tasks/gemcheck.rb:118-119` raises plain
  `'Aborted.'` when the user declines the install prompt, so the
  dispatcher maps it to `EX_FAIL` and exits 1. Every bootstrap
  confirm prompt declines with `EX_NO` (2) instead
  (`error!(EX_NO, 'Aborted.')`), and `Wile-Sysexits.md` documents a
  decline as 2. Possible fix: raise `'NO: Aborted.'` so the decline
  exits 2. Found in the 2026-11-25 wiki review of
  `Wile-Sysexits.md`; the page was corrected the same day
  (wiki `201e3bb`) to state that a `gemcheck` decline still exits 1.
- **`wile publish` example version is stale — Open (found
  2026-11-26).** `wile-publish.md`'s console example shows
  `$ wile publish 0.7.261121`, but `publish` verifies the
  argument equals the current version
  (`Info#verify_version!`), so the literal command fails
  today (current version `0.8.261124`). Update the example
  to the release version when the `0.8.*` bump lands; the
  Wiki will then refer to `0.8`. Found in the 2026-11-26
  review of the wiki nits.

## Code health

- **L7 — Closed (`559164d`, 2026-11-05).** `tput cols` in `Array#display` prints `$TERM` errors when
  `TERM` is unset. It degrades gracefully, so this is noise, not a crash.
  Closure: `7ee372a` redirects `tput cols` stderr to `/dev/null` in `Array#display`, covered by the new `test_array_display_with_unset_term` in `test/tc_ut_wile_refinements`. Verified in Fluffy's pull review of `175da55..559164d`: the pre-pull sandbox run showed the `tput` error on stderr, the post-pull run does not.
- **L8 — Closed (2026-10-22).** The 7 reek warnings reported at review
  time were suppressed in `fdd506c`, and `test/tc_reek` (upstream
  `7e906da`, template twin `cache/test/tc_reek` in `5e3dd73`) now runs
  reek over tracked `.rb` files as part of `wile test`. The `.rb`-only
  scope is deliberate (Carlos, 2026-10-22): reek 6.6.0 recognizes only
  `.rb` files, and the refactoring it would demand on the extensionless
  files isn't worth it.
- **L10 — Closed (2026-11-07, `3ea2085`/`cb60986`).**
  `OrderOptimizer#optimize` mutated the class at runtime via a
  `OrderSwap` include — `lib/wile/autoloads/order_optimizer.rb:24`.
  Works, but it makes the code harder to reason about than a plain
  branch would.
  Closed: `OrderSwap` is gone (removed in `3ea2085`/`cb60986`);
  `optimize` (`order_optimizer.rb:24-31`) now dispatches with
  `method(@sort).call`, and no runtime include remains.
- **Review `wile methods` for usefulness — needs beta testing.**
  `methods` (`lib/wile/tasks/methods.rb`, `lib/wile/autoloads/methods.rb`)
  is a standalone exploration tool, not in the review pipeline
  (`wile review` runs content, order, reek, rubocop, not methods)
  and no test gates on it, and it analyzes only `lib/` (not
  `bin/`, `test/`, or `features/`). Runs against Wile itself at `05aa1c8`
  (2026-11-21): **Unused** is 117 methods, mostly false positives
  — every `Tasks#` method, `GemUtils#` methods, and
  `CodeData` callbacks are called via dynamic dispatch (`Run`
  task dispatch, `method(key).call(md)`, `send(check)`) that
  name-based AST analysis cannot see, and methods used only
  from `bin/`/tests are invisible; **Undefined** (16 entries)
  is mostly real external/stdlib calls (`FileUtils.cp`,
  `Find.find`, `Shellwords.escape`, `ERB.new`,
  `JSON.pretty_generate`, `Prism::Translation::Parser.parse_file`)
  plus refinements it misses (`File.match!`, `File.sub!`,
  `Refinement#each`/`map`/`split`); **Isolate** repeats the
  unused false positives; **Shared** is the most plausible list
  (`initialize` methods, `Git.*`, `Project.rbfiles`,
  `CodeStats.method_stats`); **Reused** is just common method
  names in multiple unrelated classes (`files`, `find`, `generate`, `dependencies`, `clean?`/`clean!`), which is not a smell by itself. There are now seven lists: **Implicit** (default constructors, added `54b2b45`) joined the six, and **Independent** (methods with no dependencies) is not assessed above; the keep/fix/drop question covers it too. (Counts as run 2026-10-26 were Unused 100+, Undefined 22; updated 2026-11-21 — Unused 117, Undefined 16.) It also inherits the `CodeContent` chain
  limit (`tc_long_chains`): chains beyond a bare send or
  `Const.method` collapse, so dependencies are lost and
  unused/independent/isolate misclassify. Open question,
  deferred to beta testing: does any list actually find
  something in real refactoring use, or is the signal too
  buried in false positives to keep — keep as-is as a manual
  lead, fix the caller-blindness, or drop it (reek/rubocop
  already cover code smells in review and `wile test`, and
  `CodeData` itself, used by content/order, survives either
  way)? From Carlos's local TODO list, 2026-10-26.
- **Sort `.dictionary`/`.lexicon` in Ruby, not with the system `sort`
  — Closed (2026-10-24).** The only system-`sort` sites are the tests
  that generate both files — `test/tc_dictionary:15`
  (`SORT = 'sort -u'`, the last stage of its word pipeline) and
  `test/tc_lexicon:12` (`sort -u` inline) — plus their template
  copies `cache/test/tc_dictionary:15` and `cache/test/tc_lexicon:12`.
  The `dictionary`/`lexicon` tasks just run those tests and copy
  `tmp/` over the dotfiles, so the tests are the whole fix. System
  `sort` collation is locale-dependent: under a POSIX/C locale the
  generated order differs from the order on Carlos's machine, so the
  same content diffs and `tc_lexicon` fails on any machine whose
  locale differs from the one that generated the file (verified
  2026-10-21 on a LANG-less VM — order-only diff, identical word
  set, and it fails the same way on parent commits). Sorting in
  Ruby (collect the words, `sort`/`uniq` there) is deterministic on
  every machine. Expect a one-time reorder of both files on the
  first run after the change — Ruby's bytewise order won't match
  the current locale-generated order, though the word sets stay
  identical.
  Closed: dictionary half landed `dc4a231`, rewritten in pure Ruby
  in `f572ee5` (word set verified identical, 1185 words); the POSIX
  encoding blocker that review introduced was closed in `3f8b522`
  (`Encoding.default_external = Encoding::UTF_8` in both twins);
  lexicon half landed `5919594` (twin byte-identical, `ruby-parse`
  via `IO.popen` array form, Ruby `sort`/`uniq`, `.lexicon`
  reordered with set identical). Verified passing under POSIX,
  `LC_ALL=C`, and `C.utf8`. Open observation, not a blocker:
  `tc_lexicon` now silences `ruby-parse` errors
  (`err: File::NULL`), so a broken file surfaces only as a lexicon
  diff.
- **Write the unit tests and cucumber tests — per-lib unit tests
  and per-task cucumber scenarios still incomplete.** The 36 `tc_*`
  files in `test/` (189 tests, 679 assertions at `05aa1c8`) are no
  longer all project-wide and thematic: the Nov 6–13 pulls added
  per-component unit suites (`tc_ut_git`, `tc_ut_info`,
  `tc_ut_project`, `tc_ut_cache`, `tc_ut_dependencies`,
  `tc_ut_gemspec_slow`, `tc_ut_responds`, `tc_ut_methods_slow`,
  `tc_ut_usage`, `tc_ut_command_version`, `tc_ut_readme`,
  `tc_ut_gem_utils`, `tc_ut_tasks_slow`) that assert Wile class
  behavior directly, and the
  suite is green in a clean-clone sandbox. The older thematic files
  remain: `tc_comments`,
  `tc_dictionary`/`tc_lexicon` (generated word lists match the
  committed dotfiles), `tc_encoding`, `tc_long_chains` (warn-only),
  `tc_readme_rocket_check` (README console examples' outputs
  match actual runs — the closest to functional, but only for
  examples already in the README), `tc_reek`/`tc_rubocop` (lint),
  `tc_ruby_syntax`, `tc_tags` (0 assertions),
  `tc_version` (version consistency),
  `tc_weird_filenames`, `tc_cucumber_slow` (runs the cucumber
  suite and flunks if rotten). Cucumber is 24 features, 105
  scenarios / 645 steps total (at `05aa1c8`): help (3), version
  (2), compare (4), content_sample (7) plus six content_sample
  splits (3 each), wile_help (2), wile_info (3), wile_list (7),
  wile_man (1), wile_note (4), wile_nvim (5), wile_oscheck (4),
  wile_options_dictionary (6), wile_order (13), wile_ruby (5),
  wile_tc (8), wile_test (7), wile_todo (4). Scenarios now exist
  for many tasks that had
  none — but still none for `bump`, `dependencies`, `gemcheck`,
  `methods`, `dictionary`, `lexicon`, `gemfile`, `build`,
  `install`, `update`, `publish`, and others, and the
  JSON/digest/`stderr matches` steps remain unexercised.
  Some of the gaps below are now closed (`Dependencies`
  scraping is asserted by `tc_ut_dependencies` /
  `tc_dependency_scrapes`), but nothing yet asserts, for
  example, that `bump` increments a version correctly, that
  `CodeData` reports the right dependencies for a fixture, or
  that `Methods` classifies a known method correctly — so the
  functional bugs from the original review (`File.sub!` wiping
  files on no-match, `wile publish` crashing because `pkg/`
  was never created, unescaped project-name interpolation)
  would still sail through the parts of the suite that cover
  them. Two symptoms already in
  the code: `test/test_helper.rb` (formerly `test_module.rb`,
  renamed in `310ad44`) provides a `Coverage` helper
  that prints "Missing …" for every class method without a
  corresponding `test_<method>`, but no `tc_*` file calls it
  and it only prints, never flunks; and `tc_lib_tests` — the
  test demanding a dedicated `test/tc_*` file for every
  `lib/**/*.rb` — now ships in Wile's own `test/` too
  (`905de8b` removed the `.wileignore` exclusion; fail-less
  since `57c0c77`), so Wile's 61 lib files (at `05aa1c8`) with
  no dedicated test per lib file only print warnings. Possible TODO, two halves: unit tests for the remaining `lib/` files (the per-component suites above cover the tested ones; the rest still need `tc_*` naming to be auto-run by `wile test`, which finds `test/tc_\w+`, and sandbox fixtures, since most Wile classes are coupled to the current directory, git, and shell commands), and cucumber scenarios per task (`bump`, `dependencies`, `gemcheck`, `methods`, `dictionary`, `lexicon`, etc.) with stdout/exit assertions using the existing step definitions.
  From Carlos's local TODO list,
  2026-10-26.
  Direction (Carlos, 2026-11-01): testing will rely heavily
  on cucumber. The per-lib unit-test half of this item is
  not the near-term path; foundations come first, and
  cucumber scenarios per task are the
  testing work to resume after that. This direction does
  not close the item, does not cancel the unit-test half,
  and does not change `tc_lib_tests`, which now ships in
  Wile's own suite (fail-less) until per-lib tests ever land.
  Update (2026-11-21, wile `05aa1c8`): the `smell` task is
  renamed `methods`, and there is still no
  `features/wile_methods.feature` — `tc_tasks_test` prints
  `Missing: features/wile_methods.feature` without failing.
  Future TODO, informational only: add cucumber scenarios
  for `wile methods` (the seven lists, a match pattern,
  `--name`). One wrinkle: the output moves whenever the
  analyzer improves, so scenarios should use
  includes-checks rather than an exact-output fixture.

## Release and template

- **L5 — Closed (2026-10-22).** The gemspec date, stale at
  `2026-04-18` when this was filed, is stamped by the gemspec
  generator (`gemspec.rb` writes `s.date` from the project info);
  Carlos's `wile update` pass in `63a9757` brought `wile.gemspec:8`
  to `2026-10-22`, current with the release it ships in (later
  `wile update` passes have since moved it to `2026-11-15` at
  `35eaf60`; the stamping mechanism, not the date, is the closed
  point). See
  [[wile bump|wile-bump]].
- **L6 — Closed (2026-11-16, `905de8b` / `57c0c77`).** Template drift:
  `cache/test/tc_lib_tests` used to exist in the template but not in
  Wile's own `test/`, excluded via `.wileignore`
  (`test/tc_lib_tests`). The exclusion is gone — both `.wileignore`
  files now exclude only `examples` — and the file ships in Wile's
  own `test/` too, fail-less. See [[Template Files|Template-Files]].
- **`tmp/` `.gitignore` caveat — Closed (2026-11-02, `12b4e86`).** Both `.gitignore` files (repo root and
  `cache/.gitignore`) ignore `tmp` as a whole. `tmp/README.md` itself
  is force-added upstream (`0268ffa`), so it does survive
  clone/scaffold — tracked files are cloned regardless of ignore —
  but any other `tmp/` content is ignored wholesale, unlike `pkg/`,
  which is ignored as `pkg/*.gem`. The `tmp/` ENOENT nit that
  originally motivated this is withdrawn: the tracked README
  guarantees the directory.
  Fix landed as suggested: `tmp` → `tmp/*` plus
  `!tmp/README.md` in both files (`12b4e86`); `git check-ignore`
  confirms `tmp/README.md` is no longer ignored while other
  `tmp/*` content still is.
- **The tmuxinator configuration is missing — Closed
  (2026-11-19).** `wile oscheck`
  probes `tmuxinator` (`data/command_version.tsv:238`) — the gem
  that maintains tmux configurations — but no tmuxinator
  configuration exists anywhere in the repo or the `cache/` template.
  What ships is only the consumer side: `.bin/pane` gives each of the
  11 panes a role and `.bin/panes` broadcasts to them, both presuming
  a session with that layout already exists. Possible TODO: ship a
  tmuxinator config (presumably in `cache/`, so scaffolded projects
  inherit it) that builds the 11-pane session — or document that the
  session is maintained outside projects, on the user's machine.
  Noted by Carlos 2026-10-21. This also corrects an earlier review
  classification: `tmuxinator` is **not** a vestigial requirements row;
  the check has a purpose, and the missing config is the debt. See
  [[wile oscheck|wile-oscheck]]. Update 2026-11-02:
  the companion install gap is closed in code — tmuxinator is
  now a runtime dependency in the `Gemfile` and `wile.gemspec`
  (`e31ffa1`, `~> 3.4, >= 3.4.2`), so it arrives with the gem,
  and Carlos ruled the same day that this does not break the
  install (a nice-to-have ready for whenever the user uses
  tmux; see [[Workstation]]). The old fork — (a) a post-bundle
  `gem install tmuxinator` in `bootstrap_ruby_gems`, or (b)
  waiting until the config lands — is superseded by that
  dependency; what remains open is the configuration itself,
  not the gem's install home. Recorded on
  [[bootstrap_system_commands|Bootstrap-System-Commands]].
  Correction (Carlos, 2026-11-01, correcting Fluffy's
  foundation reading in wiki `cfb0aaa`): `.bin/pane` and
  `.bin/panes` do assume `tmux` — they call `tmux
  display-message`, `list-panes`, and `send-keys` — but
  Wile is perfectly usable without it. Nothing in Wile
  itself invokes `tmux`; it is only an optional command
  in `bootstrap_system_commands` and a requirements probe
  (Carlos's ruling, 2026-10-23, restated here). So the
  missing config is a gap for tmux users, not foundation
  debt blocking Wile use, and not a reason to promote
  `tmux` out of its optional tier. This correction does
  not close the item and does not decide the install-home
  question, which stays Deferred on option (b) until the
  config lands. Note 2026-11-02: the install-home leg is
  superseded by the runtime dependency above; the config
  leg remains open, and the item is not closed.
  Settled 2026-11-17: lightly document tmuxinator (it has its
  own documentation) and provide a sample configuration
  implementing `pane` and `panes`, in the wiki. The sample is
  the reference project in [[Workstation]] (name: project,
  11 panes zero..ten) — Carlos already gave it, in the wiki —
  instead of a config in the project git, which will not ship
  one. Confirmed 2026-11-19; config leg closed, item closed.
- **Gemspec propagation — landed (2026-10-22).** Upstream `381192b`
  added `colora`, `ostruct`, and `reek` to the Gemfile via the
  `# Also:` convention (see [[wile gemfile|wile-gemfile]]); Carlos's
  `wile update` in `63a9757` propagated them into `wile.gemspec` as runtime dependencies, with versions scraped from the locally installed gems. Closed. (Note: the `ostruct` leg of this propagation was later undone by the `d224598` purge; see the ostruct item.)
- **Replace `# Also:` + `# require` with `# wile: require` — decided
  (Carlos, 2026-10-24), Closed (`559164d`, 2026-11-05).**
  `Dependencies::DEPENDENCY_SCRAPES`
  (`lib/wile/autoloads/dependencies.rb`) matches `require` anywhere
  in a line, so a bare commented-out `# require '...'` currently
  counts as a dependency on purpose — but reads like disabled code.
  New semantics: a real `require` counts, `# wile: require '...'`
  counts (for gems used externally via `system`/backticks rather
  than Ruby-required), and a bare `# require` counts for nothing.
  Change: split the require scrape into a special-form scrape plus
  a real-require scrape restricted to non-comment code, and convert
  the existing sites, dropping their `# Also:` lines —
  `lib/wile/tasks/review.rb`, `test/tc_reek`, `tc_rubocop`,
  `tc_cucumber_slow`, `tc_tags`, `test_helper.rb` (formerly
  `test_module.rb`, renamed in `310ad44`) and their
  `cache/test/` twins, plus `.bin/pane` and its cache twin
  — keeping twins
  byte-identical. Do not keep bare `# require` counting for
  backward compatibility, or the confusion stays. Verification:
  `wile dependencies` must be identical before and after —
  baseline captured 2026-10-24 in a clean tree at `5919594` (runtime and development: colora 1.0.250401, colorize 1.1.0, cucumber 12.0.0, help_parser 9.0.240926, ostruct 0.6.3, parser 3.3.12, reek 6.6.0, rubocop 1.92.1, test-unit 3.7.8) Note (2026-11-02): that baseline predates the `ostruct` purge in `d224598` (which also added `ripper-tags`); re-capture the baseline at the current tree before verifying identity, since `wile dependencies` can no longer list ostruct. — and a bare
  `# require 'something'` in a scratch file must add nothing.
  Note (2026-11-02, Carlos): the conversion is coming soon,
  but until then code how it currently works — so the new
  `# Also:` + `# require 'tmuxinator'` site in `lib/wile.rb`
  (added with the tmuxinator dependency) stays in the current
  form for now and joins the conversion list above as one more
  site to convert, rather than being rewritten to
  `# wile: require` ahead of the change.
  Closure: `19ab630` converted the existing sites (including the `tmuxinator` site in `lib/wile.rb`) and `b60dd64` implemented the scraper: `# wile: require` counts, real `require`/`autoload` count only on non-comment code, and a bare `# require` counts for nothing. Verification as specified: `wile dependencies` output is identical before and after the conversion — checked in Fluffy's pull review of `175da55..559164d` by comparing sandbox runs at `175da55` and at `b60dd64` (after the conversion, before `.irbrc` scraping). Note: the same pull's `191f1c7` separately added `.irbrc` to scraping, so `wile dependencies` at `559164d` additionally reports `irbtools` (and a phantom `irbtools/configure` — see the pull report); that is a new scraping consequence, not a change to this conversion.
- **Possibly vestigial `ostruct` require — Closed (2026-10-28,
  `bedd292`; file renamed in `310ad44`).** `test/test_module.rb`
  (and its `cache/` copy) did `require 'ostruct'`, but nothing in
  the repo referenced `OpenStruct` (verified 2026-10-21).
  `bedd292` removed the require from both twins, and `310ad44`
  renamed them to `test/test_helper.rb` (and the `cache/` twin).
  Residue now purged, verified 2026-11-01: `d224598`
  (`9a64a56`) regenerated `Gemfile` (`ostruct` removed,
  `ripper-tags` added) and `bundle update` cleaned
  `Gemfile.lock`; a grep at `9a64a56` finds no `ostruct`
  references anywhere in the tree. Item fully closed.
  Marked a TODO by Carlos on 2026-10-21.
- **`tc_version` checks `data/VERSION`, which `wile bump` does not
  maintain — Closed (2026-11-02, `06a51fc`).** `test/tc_version:31-32` (byte-identical in the
  `cache/` twin) asserts `data/VERSION` equals `.version` — but
  only if the file exists, so in Wile itself, which has no `data/`
  directory, it passes vacuously. `wile bump`
  (`lib/wile/tasks/bump.rb`) writes `.version` and substitutes
  the version triple only in `[project_rb, readme, gemspec]`;
  `data/VERSION` is not in the list, and appears nowhere else in
  the repo — no code reads it, the template does not create it,
  and its only history is the initial commit. The `.version`
  migration (`2df9059`, `461dc22`, `64c2983`) reworked both
  twins around `.version` as authoritative but left this check
  in place. The trap: any scaffolded project that *does* have a
  `data/VERSION` fails `wile test` after every `wile bump`.
  Closed by dropping the check from both twins (`06a51fc`),
  consistent with `.version` as the single authoritative
  source; the other fork (make bump maintain `data/VERSION`
  if present) was not taken. From Carlos's local TODO list, 2026-10-26.
- **Requires in `.irbrc` are missed — Closed (2026-11-05,
  `191f1c7`) — `irbtools` is missing from the requirement list.**
  `.irbrc` (root and `cache/` twin,
  byte-identical) requires `colorize` and `irbtools/configure`,
  with the `irbtools` require outside the `begin`/`rescue` block,
  so a missing `irbtools` makes `irb` in the project fail rather
  than degrading gracefully. But `wile dependencies` / `gemfile`
  / `gemspec` all flow from `Dependencies`, which scrapes only
  `Project.rbfiles` (`project.rb:30-33`): files ending `.rb`, or
  executable files with a `#!...ruby` shebang. `.irbrc` is
  neither — extensionless, non-executable, no shebang — so it is
  never scraped. The scrape pattern itself would work
  (`\brequire\s*'([-\w/]+)'` captures `irbtools/configure`);
  it is the file selection that drops it. `colorize` masks the
  gap (required all over the `.rb` files, so it lands in the
  gemspec anyway); `irbtools` is required only in `.irbrc`,
  nowhere else in the repo, so it is absent from the gemspec,
  the `Gemfile.lock`, and the installed gems. Possible TODO:
  scrape `.irbrc` explicitly in `Dependencies` — it is already a
  known template file (`compare.rb:31` special-cases it in
  `EXPECTED_CHANGES`), and it is the only Ruby dotfile in the
  template, so no general dotfile widening is needed. If scraped,
  it would land in the *dev* set (`.gemignore` excludes all dot
  files except `.version`, and `Dependencies` puts
  gemignore-matching files in `dev`), which fits: `irbtools` is
  a developer's interactive-shell dependency, and would then
  show up in `wile gemfile`'s development section. Workarounds
  to avoid: a manual gemspec/Gemfile entry would be overwritten
  by the next `wile update gemspec` / `wile gemfile`, and a
  `# wile: require` in a `.rb` file would misdescribe it — that
  special comment (item above) is for gems used externally via
  `system`/backticks, while `irbtools` is genuinely
  Ruby-required, just from a file the scraper never reads.
  Distinct from the `# wile: require` item above. From Carlos's
  local TODO list, 2026-10-26.
  Closed: `191f1c7` scrapes `.irbrc` explicitly in `Dependencies`
  (`dependencies.rb:51,55`), so `irbtools` lands in the Gemfile
  (`Gemfile:14`) and `Gemfile.lock` (`:118, :245`).

## Install story and bootstrapping

See [[bootstrap_ruby_rbenv|Bootstrap-Ruby-Rbenv]],
[[bootstrap_ruby_gems|Bootstrap-Ruby-Gems]],
[[bootstrap_fish|Bootstrap-Fish]],
[[bootstrap_fisher_plugins|Bootstrap-Fisher-Plugins]], and
[[bootstrap_system_commands|Bootstrap-System-Commands]], and the tracked goal,
"Wile install documentation overhaul". (This section re-verified
against upstream `a1b6e6c` on 2026-10-21; individual items carry
later verifications.)

- **Exit codes on the bootstrap scripts — implemented**
  (2026-10-22, upstream `2983a35`). The four bootstrap scripts now
  classify their exits by cause, using the `sysexits.h` definitions
  Wile keeps: **64** usage, **66** missing project files (wrong
  root), **69** a prerequisite unavailable (non-Linux, or
  rbenv/fish/fisher/curl missing or too old), **71** a child command
  failed (apt, `git clone`, `rbenv install`, `gem`/`bundle`,
  `fish -c`, `chsh`), **78** wrong configuration state (Ruby ≠
  `.ruby-version`, unsupported shell, rbenv configured but the
  shell not yet restarted). The gap this item was opened for is
  closed: `bootstrap_ruby_rbenv`'s "restart and re-run" ending —
  previously exit **0** on an incomplete bootstrap — now exits
  **78**, reserving 0 for a verified completion. Declining a
  prompt exits **1** — with one deliberate exception: declining
  `bootstrap_fish`'s apt install falls through to the
  manual-instructions report and exits **69** with it
  (`42b1609`). Verified by execution the same day (each code
  exercised at its gate). Reference:
  [[Exit Codes|Exit-Codes]]; extending sysexits across `wile`
  itself has since landed (see the next item) — the bootstraps
  were its first landed piece.
  Count note: four install-phase scripts then; six since the
  2026-10-27 restart (see the helpers item's update below).
- **Sysexits across `wile` itself — Closed (2026-11-03, landed
  `c695f10`, completed `26a2942`).** `Run#handle_error` now
  uses `EX_USAGE`/`EX_FAIL`/`EX_SOFTWARE` only; the more specific
  codes travel as a prefix on the raised message, translated by
  `Sysexits.code` in `run.rb:91-95` — `EX_DATAERR` for QC failure
  (QC raises `'DATAERR: Quality check failed.'`,
  `lib/wile/autoloads/code_data_function.rb:32`) and `EX_OSERR` (71,
  not 69) for a failed gem install
  (`lib/wile/tasks/gemcheck.rb:110-115`; 69 only when the `gem`
  command itself is missing). Carlos
  answered the open questions the same day (wiki
  `Wile-Sysexits.md`, `13a1361`): `requirements` stays a pure
  report, always 0, for now; decline = `EX_NO` ratified;
  `gem push` failures stay `EX_FAIL`; invalid gemspec stays
  `EX_FAIL` via `gem build failed!`. Accepted residues: bash
  `bootstrap_ruby_rbenv` still uses numeric literals with sysexits
  comments, and the pre-commit template still exits 0/1. See
  [[Wile Sysexits|Wile-Sysexits]].
  Closure (2026-11-03, verified against wile `db82f0f`): no numeric
  exit literals remain in `lib/` — `Run#handle_error` uses
  `EX_USAGE`/`EX_FAIL`/`EX_SOFTWARE`, with the specific codes
  travelling as raise-prefixes (the `DATAERR:` / gemcheck sites
  above), and `26a2942` closed
  the last gap by rescuing `ScriptError` to `EX_SOFTWARE` (70)
  instead of an uncaught exit 1, a mapping Carlos settled the
  same day. The accepted residues above stay as accepted, not
  as blockers, and the `requirements` pure-report ruling stands.
- **Known residue (bootstrap flags).** A recognized flag anywhere wins
  first, so `--help --bogus` exits 0 instead of reporting the unknown
  argument. Kept as-is when the bad-usage check (`4ac9c21`) landed.
  Verified 2026-10-27: still 0 on all six Ruby scripts
  (`--help --bogus` prints help/usage and exits 0, HelpParser scripts
  and the Ruby rbenv script alike). Verified again 2026-11-01:
  still 0 on all seven Ruby bootstrap scripts, including
  `bootstrap_generate_cons` (renamed 2026-11-02 to
  `maint_generate_cons`).
- **Wording nit (bootstrap packages) — Closed (2026-10-22).** Carlos
  ruled to broaden the wording and keep the single list (it is
  dissonant to read that one needs `git` to compile Ruby): `bff6984`
  changed the missing-packages line to "Missing required packages: …",
  and `697a4da` broadened the no-dpkg fallback Notice the same way.
- **The bootstrap phases are complete.** The per-layer sequence is
  settled, README's INSTALL block shows it, and the full flow is
  documented on [[Install]] (wiki `5983fd0`, 2026-10-25):
  `bootstrap_ruby_rbenv` (done) → `bootstrap_ruby_gems` (done —
  landed `a1b6e6c`, 2026-10-21) →
  `bootstrap_fish` (done) → `bootstrap_fisher_plugins` (done —
  landed `6e608b8`, 2026-10-21) →
  `bootstrap_system_commands` (done — landed `6d225ba`,
  2026-10-23, [[bootstrap_system_commands|Bootstrap-System-Commands]]:
  the apt system commands no earlier phase installs —
  `diff` required (retired `colordiff` in `15dff42`; the
  `diffutils` finding from that range is now closed:
  `96c59cd` maps `diff` to `diffutils` for apt, verified
  2026-11-01), `tmux`/`ncal` optional; it took README's
  `# TODO more bootstraping to be determined` slot; `nvim` was
  split out by ruling) →
  `bootstrap_install_neovim` (done — landed `bfa284c`,
  2026-10-23, [[bootstrap_install_neovim|Bootstrap-Install-Neovim]]:
  latest stable Neovim release into `~/.local`, SHA256 digest
  check added in `7036337`) →
  `wile install`.
  Note, 2026-11-01: a seventh `bin/bootstrap_*` script,
  `bootstrap_generate_cons` (created as `bin/generate_cons` in `0a08dc3`, renamed in `a030e61`), is NOT an install phase — it regenerates `test/cons.gz` for Wile itself (see
  [[maint_generate_cons|Maint-Generate-Cons]]). Renamed
  2026-11-02 to `bin/maint_generate_cons` (`6a35e55`), so
  since that rename the six install phases are all of the
  `bin/bootstrap_*` scripts.
- **`bootstrap_system_commands` review — all six findings dispositioned
  (Carlos, 2026-10-23), script landed `6d225ba`.** (a) `nvim` absent
  by design — it belongs in its own script (landed `bfa284c`, digest
  check `7036337`); the apt script is correctly scoped to
  `diff` REQUIRED (colordiff retired in `15dff42`), `tmux`/`ncal`
  OPTIONAL. (b) `tmux` optional
  ruled (nothing in Wile itself invokes it; `ncal` optional on the
  same pane-only logic). (c) Presence-only checks, no version floors
  — probe-against-floors deferred into the single-sourcing item
  below. (d) No project-root guard — ruled not needed. (e) Utilities
  gate ordering — confirmed and fixed (`623dcca` + `196e6c9`,
  cosmetic residue in `a461e94`): commands are checked first, an
  all-present system never consults `apt-get`/`sudo`. (f) Declining
  a required install exits 69 — ruled correct, classification by end
  state. Full detail on
  [[bootstrap_system_commands|Bootstrap-System-Commands]].
- **Fish bootstrap nits — Closed (2026-10-22, `17d5c42`).** The
  blank-line append became `file.puts unless File.empty?(config_file)`
  with `'# RbEnv'` and the init line written together, and declining
  the rbenv-config edit now prints the manual init line, the config
  path, and a re-run instruction before aborting `EX_NO` (1).
  Details on [[bootstrap_fish|Bootstrap-Fish]].
- **`bootstrap_ruby_gems` review residue — end verification landed
  (2026-10-22).** The landing review's open finding closed in
  `e47fd7e`: `verify_gems!` now runs the resolved Ruby with
  `-rbundler/setup -rhelp_parser` as a child at the end of the
  install (after `rbenv rehash`), failing with 69 if the gems don't
  load. The second finding — `--version` reading `.version` without
  the project-root gate guarding it — was closed earlier in
  `3591e3f`. The nit is fixed: `c514e4b` added `err: File::NULL`
  to the child call (`bin/bootstrap_ruby_gems:48`), silencing
  Bundler's ~20-line `GemNotFound` backtrace on the 69 path.
  [[bootstrap_ruby_gems|Bootstrap-Ruby-Gems]].
- **`bootstrap_fisher_plugins` review — findings closed
  (2026-10-21); one doc drift found and ruled on (2026-10-22).**
  The stdin-redirect finding was fixed in
  `6b966ea` (one line: `in: File::NULL` on the `run_fish!`
  system call; the held-open-stdin stall, 12.6 s before, is gone
  at 7.15 s). The `FISHER_MIN_VERSION` 4.4.8-vs-4.4 disagreement
  was fixed in `c6fc1bf`; its structural form is the
  single-sourcing TODO below. A third finding — no end
  verification for the plugins — was closed as by-design:
  Fisher has no standard plugin versioning, so the successful
  install is the verification. Details on
  [[bootstrap_fisher_plugins|Bootstrap-Fisher-Plugins]].
  Separately (2026-10-22): the fisher page claimed a project-root
  guard the landed script never had. Carlos ruled docs-follow-code:
  the guard was dropped as unnecessary — the script operates on
  `$HOME`'s fish configuration, not the project tree — and the page
  now says so.
- **Single-source the version floors — Closed (2026-11-17).** Update
  (2026-11-16, against `35eaf60`): the data half landed —
  `CommandVersion` now reads `data/command_version.tsv`
  (`command_version.rb:11-19`, `85a91d8`/`259122b`), probe-only
  with 281 entries, and the in-code `COMMAND_VERSION` constant
  is gone (0 references). The floors half is still open: the
  bootstrap scripts hardcode their own floors (fish ≥ 4.0 in
  `bin/bootstrap_fish:28` and `bin/bootstrap_fisher_plugins:27`,
  ruby ≥ 4.0 and fisher ≥ 4.4 in `bin/bootstrap_fisher_plugins`),
  and the Ruby floor is now a file, `.ruby-version-floor`, read
  by `Gemspec#ruby_floor` (`gemspec.rb:135-149`) — not a live
  probe. `tc_version` still checks the running Ruby, not the
  floor (`test/tc_version:64`).
  Settled 2026-11-17: bootstrap floors stay hardcoded
  (`FISH_MIN_VERSION`, `RUBY_MIN_VERSION`,
  `FISHER_MIN_VERSION`; fish 4.0 duplicated across both
  scripts), no single-sourcing. The TSV is a probe-only
  inventory of the most common Linux commands, no floor
  column, no minimums; gemspec versions are as-tested,
  informational only. Table-only rows stay; the merge task
  loses its prune step. `wile oscheck --all` keeps exit 1.
  (The fisher 4.4-vs-4.4.8 disagreement that motivated this
  TODO was quick-fixed in `c6fc1bf`.) Carlos's distillation
  (2026-10-22): there are two candidate mechanisms and **no
  reason to do both** —
  - **Ask `Wile::CommandVersion`.** An accessor the scripts call
    for their floors. Grounding caveat, updated 2026-10-27: the scripts
    now require `lib/wile` (since `fb6134d`/`00fff62`; the 2026-10-27
    restart dropped the separate utilities pre-load, but the
    `lib/wile` require stands), yet `lib/wile.rb` does not autoload
    `CommandVersion` (verified 2026-10-27 — it loads only via the
    `Wile.autoloads` scan in `Run#initialize`), so a script or
    test still needs a direct
    `require_relative '../lib/wile/autoloads/command_version'`.
  - **A drift test.** A new `test/tc_command_versions` (or an
    extended `test/tc_version`) that fails when a script's floor
    disagrees with the table. Note `cache/test/tc_version` is a
    byte-identical twin — a test change can't touch only `test/`.
  A third shape Carlos developed afterwards: a `wile` task
  maintains `data/requirement.tsv` as a *generated* artifact from
  the `wile dependencies` scrape, `COMMAND_VERSION` is populated
  from the TSV, and a policy defines how far below the
  installed/tested version a floor may sit (fish 4.0 needs a pin
  exception — a feature floor below the tested version). The task
  must *merge into* the existing TSV, not regenerate it (the
  scrape only finds commands referenced in Ruby files), and the
  TSV needs a probe column, including `:fish_plugin` and `:man`
  probe kinds. The data half of that shape landed differently:
  `data/command_version.tsv` was synthesized from the Nov 12
  version-probe survey (281 entries, every entry resolved to a
  probe string, `:man`, or `:fish_plugin`, with no TODOs left),
  and the migration (`85a91d8`/`259122b`) made `CommandVersion`
  read it directly, with no `COMMAND_VERSION` left to populate.
  The `.ruby-version` file is the working exemplar of the idea:
  one file, read by rbenv and the gates alike.
  Two further verified findings from Antigravity's 2026-10-22
  proposals (its hybrid of the two mechanisms above was rejected —
  no reason to do both): `tc_version` checks README's Ruby line
  against the running Ruby, not the floor, and the bash rbenv
  script echoes the `rbenv >= 1.3` floor — both additional drift
  channels under any option.
- **Empty `.ruby-version-floor` yields a malformed requirement —
  Closed (2026-11-24).** `ruby_floor` (`gemspec.rb:56-63`) now
  validates the file against `RUBY_FLOOR` (`gemspec.rb:8`) and raises
  `DATAERR: Invalid .ruby-version-floor: ...` on an empty or malformed
  value, pinned by `test_ruby_floor_invalid`
  (`test/tc_ut_gemspec_slow:76`). The file's presence shows intent,
  so it errors rather than proceeding with an unintended version
  (Carlos, 2026-11-24). An empty floor
  file read as floor `""`, and `Gemspec#ruby_requirement`
  (`gemspec.rb:135-149`) then wrote `s.required_ruby_version =
  '~> '`, malformed. Live at `35eaf60`; `.ruby-version-floor` is
  otherwise mentioned only in `Ruby-Gem-Architecture.md:219-232`.
  Re-verified 2026-11-21 at `05aa1c8`: still occurring then —
  emptying the file and running `wile update gemspec` wrote
  `s.required_ruby_version = '~> '`, and `test_ruby_version_floor`
  (`test/tc_version:79`) failed on the empty string.
- **Extract the bootstrap scripts' common helpers into a shared
  module — Closed (2026-10-26).** Landed as `lib/wile/utilities.rb`
  (`Wile::Utilities`, autoloaded from `lib/wile.rb`) in upstream
  `fb6134d` "Bootstrap script use Wile::Utilities", with the
  bare-run fix in `00fff62` "bootstrap bug fixes and nits"
  (all five scripts `require_relative '../lib/wile/utilities'`
  before `require_relative '../lib/wile'`, so the autoloads never
  fire for them; the `verify_ruby_project_version!` re-run hint
  restored, and the fisher fish-version message reformatted).
  All five Ruby scripts now `include Wile::Utilities` and drop
  their local copies, keeping only script-specific methods.
  The colour wrinkle is settled in favour of requiring colorize
  (via `lib/wile.rb`) — which leaves one open review finding,
  pending Carlos's word, not a new item here: on a truly fresh
  Ruby, `bootstrap_ruby_gems` fails at load on the missing
  `colorize` gem, the very gem its `bundle update --all` is
  supposed to install. Bash `bootstrap_ruby_rbenv` stays out of
  scope, as the item said. The five Ruby bootstrap scripts
  duplicate, verbatim:
  `confirm?` (identical 7-line body in all five:
  `bootstrap_ruby_gems:136`, `bootstrap_fish:209`,
  `bootstrap_fisher_plugins:161`, `bootstrap_system_commands:130`,
  `bootstrap_install_neovim:196`), `error!` (identical 3 lines in
  all five), `which` + `paths` (verbatim in four — fish, fisher,
  system commands, neovim; gems uses backtick `` `which` ``
  instead), and `verify_linux!` (verbatim in fish, system
  commands, neovim; gems deliberately has none). Possible TODO:
  extract `confirm?`, `error!`, `which`/`paths`,
  `verify_linux!`, and a generalized `version_ok?(version, min)`
  (fisher's form) into a shared module, required directly like
  `Wile::Sysexits` (`lib/wile/sysexits.rb`, already included by
  all five scripts) — a direct `require_relative` into
  `lib/wile/autoloads/`, since autoloads register only in
  `Run#initialize` — and consider reusing `confirm?` in wile
  tasks, which would also close L11 above (`dictionary.rb:35`,
  `lexicon.rb:35` then accepted only uppercase `Y` — L11 is closed
  by `b436037`). Design wrinkles to
  settle first: the gems script's own prompts are plain
  `puts`/`print`, while the other four colour their own
  messages with `.yellow`/`.red` — not, as this note once
  said, because gems does not load `colorize`: at `f559a30`
  gems loads it via `lib/wile.rb`'s `require 'colorize'`, and
  `Wile::Utilities#error!` warns red for every script. A
  shared helper either drops the colour or requires it. Out of scope: `bootstrap_ruby_rbenv`, which
  cannot share Ruby methods, and the non-identical gates —
  `verify_rbenv!` (fish checks only the executable path, gems
  also checks PATH) and `verify_ruby_version!` (exact
  `.ruby-version` vs. a `>=` floor). Distinct from the
  single-sourcing item above: that is floors/constants, this is
  methods. From Carlos's local TODO list, 2026-10-26.
  Update (2026-10-27): the utilities pre-load described above was
  dropped again (`3da0e6a`–`2e07926` — five of the six Ruby
  scripts now require only `lib/wile`; `bootstrap_ruby_rbenv`
  additionally requires its preamble gems dynamically,
  `require gem_name`, before `require_relative '../lib/wile'`);
  the bare-run safety now comes from
  `lib/wile.rb`'s absolute autoload paths (`905c9cd`), and
  `bootstrap_ruby_rbenv` is itself Ruby now (`a9f2442`) and also
  includes `Wile::Utilities`, so the count is six scripts, not
  five. The closure itself (helpers extracted) is unchanged.
  Update (2026-10-29, `f559a30`): the rbenv postamble
  (`bin/bootstrap_ruby_rbenv` postamble: checks `help_parser` /
  `colorize` in the target rbenv Ruby and prompts to install
  them, decline 1, install failure 71) closes the documented
  rbenv-first sequence for the open colorize finding above —
  the finding now covers only running `bootstrap_ruby_gems`
  standalone on a fresh Ruby, or declining the postamble
  prompt. The item itself is not closed on this basis: the
  finding remains pending Carlos's word, not a new item here.
- **The final `wile install` still has friction.** The INSTALL TODO
  itself closed 2026-10-25 (`ac4e912` + `61a9a6a`: the README tail,
  and the `RBENV_VERSION` per-invocation pin for outside-the-clone
  runs — see [[Install]]), but the step itself gates on `Git.clean!`
  and `GemUtils#ready!` (gemspec touched within 5 minutes), so a
  slow review/customize pass on a fresh clone trips it — today `-f`
  bypasses only the clean gates (`install.rb:18`, `build.rb:19`);
  `ready!` (`install.rb:19`, `build.rb:20`) runs unconditionally even
  with `-f`, so a slow pass that trips `ready!` has no flag
  workaround. Possible TODO: revisit those gates for the
  fresh-clone path. (The `Gemfile:2` exact
  `ruby '4.0.7'` pin, once listed here as a blocker, was removed in
  `6cb0684` in favour of `ruby file: '.ruby-version'`.) See
  [[wile install|wile-install]].
  Closed (2026-11-13, `0a27f2d`): `-f` now skips the whole verify —
  `verify_build` / `verify_install` (`build.rb:25-29` /
  `install.rb:26-30`, called only `unless options.force?`,
  `build.rb:18` / `install.rb:19`) run `git.clean!`, `gmu.clean!`,
  and `gmu.ready!` in sequence, so a slow pass that trips `ready!`
  has a flag workaround after all. The bypass is now broader than
  the item asked for (it skips the clean gates too, not just
  `ready!`), which is the shape the Nov 11 `verify_build` /
  `verify_install` refactor landed; the fresh-clone friction the
  item described is gone either way. Verified against `0a27f2d`
  by Fluffy (code read; the short-circuit paths are pinned by
  `test_build_short_circuit` / `test_install_short_circuit`).
- **Gemspec file list stale — fixed (2026-10-22).** `6cb0684`
  renamed the template `cache/Gemfile.erb` → `cache/Gemfile` while
  the gemspec still listed the old name, and `gem build` failed on
  the stale entry. Carlos's `wile update` in `63a9757` regenerated
  the list (and in the same pass: the agreed DESCRIPTION, the
  colora/ostruct/reek propagation, and a `.gemignore` entry keeping
  the bootstrap scripts out of the built gem). Verified the same
  day: `gem build` succeeds and the gem carries `cache/Gemfile`.
- **The probe registry vs. `wile oscheck` — Noted, deferred
  (Carlos, 2026-10-22).** The probe registry
  (`data/command_version.tsv`, 281 rows) is not just Wile's
  requirements list: its own doc calls it a version-probe registry
  ("This module knows how to get the version of a command"), and it
  serves every project Wile helps maintain — Carlos added `GET`
  (probe `GET -v`, `data/command_version.tsv:2`) while working on
  a project that uses it. So registry membership ≠ Wile requirement,
  and `wile oscheck` iterating the *whole* registry is a
  semantic drift accumulated as Wile evolved across many projects.
  No registry/requirements-split design work for now. The related
  proposal stands separately: add an install hint to each entry and
  show it for missing/red rows, so the report tells a fresh user
  what to do. See [[wile oscheck|wile-oscheck]].
- **The `agy` row is scrape-only — Closed (2026-11-06, `b8f8d63`).**
  Since `63a9757` the gemspec declares an `agy: 1.4` requirement,
  scraped from `.bin/pane`'s `system('agy -c')` — but there is no
  `COMMAND_VERSION` entry for it, so `wile requirements` never
  checks it. Add a registry row, or leave it scrape-only;
  undecided. (The TSV design in the single-sourcing item above
  would absorb this.)
  Closed: the registry row now exists:
  `data/command_version.tsv:5` reads `agy agy --version` (row
  added `b8f8d63`, carried into the TSV by the migration), so
  `wile oscheck` probes it, and the gemspec now says `agy: 1.5`
  (`wile.gemspec:167`).
- **VM-only: fish stuck at 3.7.0.** Restoring fish 4.x on this VM is
  blocked by the egress proxy (403 for the PPA host; do not retry or
  circumvent). Decision settled (Carlos, 2026-11-17): accept 3.7.0
  here. Fluffy verified on this VM that Fisher 4.4.8, pkg-goto 2.1.1
  and theme-local all work on fish 3.7.0 (`fisher list` / `--version`,
  `goto --version`, `goto wile` landing in the wile dir with the
  greeting printed). Fish is not a Wile requirement in any case: Wile
  never uses it. Ruby shims in `/usr/local/bin`
  vanish on VM replacements — re-link:
  `for s in ~/.rbenv/shims/*; do ln -sf "$s" "/usr/local/bin/$(basename $s)"; done`.
  This is a VM environment note, not a Wile code debt.
- **Add a `wile` task to update neovim — Closed (2026-11-17).** Today only
  `bin/bootstrap_install_neovim` upgrades neovim (latest stable
  into `~/.local`, with the SHA256 digest check); `wile nvim`
  only opens matching files (or lists them with `--list`), and
  no `wile` task updates the editor. Possible TODO: add such a
  task. Decided (Carlos, 2026-10-26): `bootstrap_install_neovim`
  is kept as-is — it works as an upgrader as it stands — and the
  details of how the `wile` command will do it are to be worked
  out later, including the form (a new task, e.g. `wile neovim`,
  vs. a flag on `wile nvim`) and the implementation (wrapping
  the bootstrap script, sharing its logic from `lib/`, or a
  separate implementation). Note for that later design: the
  bootstrap scripts are excluded from the packaged gem
  (`.gemignore`), so a task that merely shelled out to the script
  would work in the clone but not for an installed `wile` user.
  From Carlos's local TODO list, 2026-10-26.
  Settled 2026-11-17: it will not ship with Wile — it falls
  out of its focused scope. It would make a nice custom task,
  something the user writes themselves in `.tasks/`.
- **Which bootstrap scripts are also upgrade scripts? — Answered
  2026-10-26, recorded from Carlos's local list.** Re-running is
  safe for all six install-phase scripts (the maintainer
  script `maint_generate_cons`, formerly a seventh
  `bin/bootstrap_*` script, is not
  an install/upgrade script and is excluded from this count),
  but safe to re-run is not the same as
  upgrading. The pattern: scripts that compare against latest /
  newest upgrade; scripts that compare against a floor or a pin
  only ensure.
  - Upgraders: `bootstrap_ruby_gems` (prompt: "Update bundler and
    run 'bundle update --all'" — newest the Gemfile allows;
    dirties the tracked `Gemfile.lock`); `bootstrap_fisher_plugins`
    for the plugins (unconditional `fisher install`, which in
    Fisher *is* update to HEAD); `bootstrap_install_neovim`
    (fetches `releases/latest` every run, prompts "Upgrade nvim
    (v… -> v…)" when older).
  - Ensure-only: `bootstrap_fish` (if fish is already `>= 4.0`,
    `ensure_fish!` returns — no apt upgrade attempted);
    `bootstrap_system_commands` (all present goes straight to
    success; otherwise only the missing set is installed, present
    commands left alone — no upgrade sweep);
    `bootstrap_fisher_plugins` for Fisher itself (if Fisher is
    already `>= 4.4`, `ensure_fisher!` returns — upgraded only up
    to the floor, not to Fisher's latest).
  - Partial: `bootstrap_ruby_rbenv` (upgrades *to the project's
    pin*, not to latest: build deps install only the missing
    ones, rbenv itself is never re-cloned if it exists,
    `ruby-build` offers a `git pull` for new definitions, and a
    moved `.ruby-version` installs that version; an already
    installed version just prints "already installed").

## Parked, separate from the bootstrap work

- **gemcheck's rbenv-root assumption — Closed (`559164d`, 2026-11-06).** `lib/wile/tasks/gemcheck.rb:13`
  (`GEMCHECK_PREFIX`) requires the rbenv root directory to be *named*
  `.rbenv`. Possible fix: use the resolved root
  (`` `rbenv root`.strip ``) instead, keeping a fail-loud guard if the
  result isn't a real versions directory. A full suggested replacement
  was written up in review; Carlos confirmed this is a separate issue
  from the bootstrap script. See [[wile gemcheck|wile-gemcheck]].
  Closure: `2710977` removed `GEMCHECK_PREFIX` and resolves the root with `` `rbenv root 2>/dev/null`.strip ``, using `File.join(root, 'versions')` as the prefix with a fail-loud guard (`File.directory?(prefix) && gemcmd.start_with?(prefix)`, else raise `Unexpected gem command`). `gemcheck_inventory` builds its gem paths from the resolved prefix, so nothing assumes the root is named `.rbenv` anymore; `.lexicon` dropped `GEMCHECK_PREFIX` too. Verified by Fluffy's double-check of the `175da55..559164d` pull (code read at `559164d`).
