# Technical Debt — Possible TODOs

Known technical debt in Wile, recorded here as **possible TODOs** — not
commitments, and not decisions. Each item was found in review (full report:
2026-10-18, re-verified against upstream `0db7b62` on 2026-10-20) or in the
install-story work that followed, and is listed so it isn't lost. Carlos
decides what gets picked up; the standing labels say where an item stands:

- **Deferred** — Carlos has seen it and put it off on purpose.
- **Parked** — real, but explicitly separate from the work in progress.
- **Proposal** — a reviewer's suggestion, not yet adopted or rejected.
- **Known residue** — a surviving corner of an otherwise closed fix.

## Correctness and robustness

- **M4 — Deferred.** Unescaped project-name interpolation in `GemUtils`
  shell calls — `lib/wile/autoloads/gem_utils.rb:33` (gem build), `:59`
  (gem install), `:64` (gem list), `:68` (gem push), `:72` (gem
  uninstall). The project name is the directory basename, unconstrained
  for pre-existing directories. Possible fix: `Shellwords.escape` or
  array-form `system`.
- **M6.** `String#namex` builds a Regexp from the unescaped method name —
  `lib/wile/refinement.rb:94-98` (regex at `:97`). `"#[]".namex` raises
  `RegexpError: empty char-class`, crashing `order`/`smell`/`content` on
  `[]`; an unescaped `.` can match wrong lines. Possible fix:
  `Regexp.escape(nme)`.
- **M7.** `compare`'s ERB diff branch doesn't escape the filename —
  `lib/wile/tasks/compare.rb:96-103` (`diff_erb`, `pfile` interpolated
  raw at `:98`), unlike the sibling plain branch, which escapes both
  paths (`:89-90`). Possible fix: `Shellwords.escape(pfile)`.
  See [[wile compare|wile-compare]].
- **L1.** A broken pipe is an internal error: `wile compare | head -5`
  exits 70 with a backtrace. There is no `Errno::EPIPE` rescue in
  `lib/wile.rb`. Possible TODO: rescue `EPIPE` and exit quietly.
- **L4.** `Array#display` crashes on empty arrays
  (`lib/wile/refinement.rb:27`). Latent only because call sites guard
  against empty input today.
- **L9.** `UsageError` construction is fragile —
  `lib/wile/usage.rb:14-21` can mask the real error if
  `Help.scrape_help` hits ENOENT or returns `nil` (a `nil.strip` in the
  error path replaces the original message).

## CLI and usage surface

- **L2.** The `--config=FILE` global option is advertised (see
  [[Tasks]]) but never read anywhere.
- **L3.** `COMPARE_USAGE` wording wrongly implies matchers are required,
  and `wile compare --trace` exits 64 because tasks whitelist their
  options. Possible TODO: fix the wording, and/or let global options
  like `--trace` through the whitelist.
- **L11.** The `dictionary`/`lexicon` confirmation prompts accept only
  an answer containing uppercase `Y` (`include?('Y')`) —
  `lib/wile/tasks/dictionary.rb:32`, `lib/wile/tasks/lexicon.rb:31`.
  Lowercase "yes" is rejected. Possible TODO: accept case-insensitive
  yes, the way most prompts do.

## Code health

- **L7.** `tput cols` in `Array#display` prints `$TERM` errors when
  `TERM` is unset. It degrades gracefully, so this is noise, not a crash.
- **L8.** Reek reported 7 warnings (`compare.rb`, four in `tc.rb`,
  `cache.rb`, `gem_utils.rb`) at review time; line numbers have shifted
  since, so re-run Reek before picking any of these up.
- **L10.** `OrderOptimizer#optimize` mutates the class at runtime via a
  `OrderSwap` include — `lib/wile/autoloads/order_optimizer.rb:37`.
  Works, but it makes the code harder to reason about than a plain
  branch would.
- **Sort `.dictionary`/`.lexicon` in Ruby, not with the system `sort`
  (Carlos, 2026-10-21).** The only system-`sort` sites are the tests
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

## Release and template

- **L5.** Stale gemspec date: `wile.gemspec:8` still reads
  `s.date = '2026-04-18'` (verified 2026-10-20); `wile bump` did not
  refresh it. Possible TODO: have `bump` (or `update`) stamp the date
  alongside the version. See [[wile bump|wile-bump]].
- **L6.** Template drift: `cache/test/tc_lib_tests` exists in the
  template but not in Wile's own `test/`, excluded via `.wileignore`
  (`test/tc_lib_tests`). Deliberate today; listed so the divergence is
  a known choice, not an accident. See [[Template Files|Template-Files]].
- **`tmp/` `.gitignore` caveat.** Both `.gitignore` files (repo root and
  `cache/.gitignore`) ignore `tmp` as a whole, so a freshly scaffolded
  project's `tmp/` — including `tmp/README.md` — is lost on clone unless
  force-added, unlike `pkg/`, which is ignored as `pkg/*.gem`.
  Possible fix (verified in a scratch scaffold): `tmp` → `tmp/*` plus
  `!tmp/README.md` in both files. No decision yet.
- **The tmuxinator configuration is missing.** `wile requirements`
  checks `tmuxinator` (expected `3.4`, `command_version.rb:42`) — the
  gem that maintains tmux configurations — but no tmuxinator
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
  [[wile requirements|wile-requirements]]. Companion gap, noted the
  same day: the gem itself is never installed by any bootstrap
  either — its only occurrence in the repo is the probe, and it is
  in neither the `Gemfile` nor `wile.gemspec`, so
  `bootstrap_ruby_gems`' bundle step cannot reach it. Where its
  install belongs (a post-bundle step in the gems phase, or deferred
  until the config lands) is an open decision, recorded on
  [[bootstrap_linux|Bootstrap-Linux]].
- **Gemspec propagation pending.** Upstream `381192b` added `colora`,
  `ostruct`, and `reek` to the Gemfile — they were missing; the
  command-only cases are what the `# Also:` convention exists for (see
  [[wile gemfile|wile-gemfile]]). But `wile.gemspec` doesn't list them
  as runtime dependencies yet: they land on the next `wile update`,
  with versions scraped from the locally installed gems. Marked a
  TODO by Carlos on 2026-10-21.
- **Possibly vestigial `ostruct` require.** `test/test_module.rb` (and
  its `cache/` copy) does `require 'ostruct'`, but nothing in the repo
  references `OpenStruct` (verified 2026-10-21). The Gemfile entry is
  the correct mirror while the require stays — Bundler needs the
  declaration, `ostruct` being a bundled gem in Ruby 4.0 — but the
  require itself may be dead. Possible TODO: drop the require from
  both copies (the generated Gemfile entry then disappears on its
  own), or keep it if a use is coming. Marked a TODO by Carlos on
  2026-10-21.

## Install story and bootstrapping

See [[bootstrap_ruby_rbenv|Bootstrap-Ruby-Rbenv]],
[[bootstrap_ruby_gems|Bootstrap-Ruby-Gems]],
[[bootstrap_fish|Bootstrap-Fish]],
[[bootstrap_fisher_plugins|Bootstrap-Fisher-Plugins]], and
[[bootstrap_linux|Bootstrap-Linux]], and the tracked goal,
"Wile install documentation overhaul". (This section re-verified
against upstream `a1b6e6c` on 2026-10-21.)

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
  itself remains the aspirational [[Wile Sysexits|Wile-Sysexits]]
  (proposed 2026-10-22) — the bootstraps are its first landed
  piece.
- **Known residue (bootstrap flags).** A recognized flag anywhere wins
  first, so `--help --bogus` exits 0 instead of reporting the unknown
  argument. Kept as-is when the bad-usage check (`4ac9c21`) landed.
- **Wording nit (bootstrap packages).** The `REQUIRED_PACKAGES` prompt
  calls all 12 entries "packages required to compile Ruby", but `git`
  is a requirement of the script itself (its clone/pull steps), not of
  compiling Ruby.
- **The bootstrap phases are mid-flight.** The per-layer sequence is
  settled, and README's INSTALL block shows it:
  `bootstrap_ruby_rbenv` (done) → `bootstrap_ruby_gems` (done —
  landed `a1b6e6c`, 2026-10-21) →
  `bootstrap_fish` (done) → `bootstrap_fisher_plugins` (done —
  landed `6e608b8`, 2026-10-21) →
  `bootstrap_linux` (**planned** — spec drafted 2026-10-21 on
  [[bootstrap_linux|Bootstrap-Linux]]: the system tools no earlier
  phase installs — `tmux`, `ncal`, `nvim`, `colordiff`; it takes
  README's `# TODO more bootstraping to be determined` slot) →
  `wile install`.
- **`bootstrap_ruby_gems` review residue (2026-10-21).** One
  possible TODO remains from the landing review, detailed on
  [[bootstrap_ruby_gems|Bootstrap-Ruby-Gems]]: no end verification
  that the installed gems actually load (`help_parser` above all).
  The second finding — `--version` reading `.version` without the
  project-root gate guarding it — was closed in `3591e3f`.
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
- **Single-source the version floors (Carlos, 2026-10-21).** The
  expected-version truth currently lives in
  `CommandVersion::COMMAND_VERSION` (`command_version.rb` — it
  drives `wile requirements` and, via the OS-requirements scrape,
  the generated gemspec), but the bootstrap scripts hardcode
  their own copies: `fish` ≥ 4.0 exists in the table,
  `bin/bootstrap_fish:25`, and `bin/bootstrap_fisher_plugins:23`;
  `ruby` ≥ 4.0 in the table and `bootstrap_fisher_plugins:24`;
  `jorgebucaran/fisher` was ≥ **4.4** in the table vs. **4.4.8**
  in the script — the disagreement that motivated this TODO,
  quick-fixed in `c6fc1bf`. The TODO is to make the next drift
  impossible. Candidate mechanisms, not yet decided:
  - **Read the table.** `bootstrap_fish` and
    `bootstrap_fisher_plugins` already `require_relative
    '../lib/wile'`, so their floors could come from
    `COMMAND_VERSION` directly (a small `expected(name)`
    accessor would keep it tidy). The other two scripts can't —
    and don't need to: `bootstrap_ruby_gems` loads no lib by
    design and hardcodes nothing (equality against
    `.ruby-version`), and the bash `bootstrap_ruby_rbenv` gates
    on `.ruby-version` too, its one `>= 4.0` being prose.
  - **A self-check test.** Wile's house idiom — "`tc_version`
    already fails when version strings disagree across files" —
    extends naturally: a `tc_` that fails when a bootstrap
    script's floor disagrees with the table. Catches every
    present and future copy, including prose, without coupling
    the scripts to the lib.
  The `.ruby-version` file is the working exemplar of the idea:
  one file, read by rbenv, the Gemfile (`ruby file:`), and the
  gates alike.
- **The final `wile install` still has friction.** The sequence above
  now ends in a plain `wile install`, but the step itself gates on
  `Git.clean!` and `GemUtils#ready!` (gemspec touched within
  5 minutes), so a slow review/customize pass on a fresh clone trips
  it — today `-f` is the workaround. Possible TODO: revisit those
  gates for the fresh-clone path. (The `Gemfile:2` exact
  `ruby '4.0.7'` pin, once listed here as a blocker, was removed in
  `6cb0684` in favour of `ruby file: '.ruby-version'`.) See
  [[wile install|wile-install]].
- **Gemspec file list stale — `gem build` broken until regenerated.**
  `6cb0684` renamed the template `cache/Gemfile.erb` →
  `cache/Gemfile`, but `wile.gemspec` still lists `cache/Gemfile.erb`,
  and RubyGems validates the file list: `gem build` fails with
  `["cache/Gemfile.erb"] are not files`. The list is generated from
  `git ls-files` by the next `wile update`, which repairs it (and
  picks up the pending DESCRIPTION and colora/ostruct/reek
  propagation in the same pass) — but until that update runs,
  `wile install` cannot build the gem. Verified 2026-10-21.
- **`wile requirements` doesn't tell a fresh user what to do —
  Proposal.** Possible TODOs: add an install hint to each
  `COMMAND_VERSION` entry and show it for missing/red rows; and/or
  split the table into required vs nice-to-have — today it mixes real
  dependencies with workstation inventory. The truly vestigial rows
  (they appear only in the check table and are never invoked) are
  `GET`, `ripper-tags`, `stree`, `todo.sh`, and `xdg-open`.
  (`tmuxinator` was on this list until 2026-10-21; it has a purpose —
  see "The tmuxinator configuration is missing" above.) See
  [[wile requirements|wile-requirements]].

## Parked, separate from the bootstrap work

- **gemcheck's rbenv-root assumption.** `lib/wile/tasks/gemcheck.rb:13`
  (`GEMCHECK_PREFIX`) requires the rbenv root directory to be *named*
  `.rbenv`. Possible fix: use the resolved root
  (`` `rbenv root`.strip ``) instead, keeping a fail-loud guard if the
  result isn't a real versions directory. A full suggested replacement
  was written up in review; Carlos confirmed this is a separate issue
  from the bootstrap script. See [[wile gemcheck|wile-gemcheck]].
