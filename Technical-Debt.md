# Technical Debt — Possible TODOs

Known technical debt in Wile, recorded here as **possible TODOs** — not
commitments, and not decisions. Each item was found in review (full report:
2026-10-18, re-verified against upstream `0db7b62` on 2026-10-20) or in the
install-story work that followed, and is listed so it isn't lost. Items
closed since are marked as such in place (this page was reconciled against
upstream `697a4da` on 2026-10-23). Carlos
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
- **L8 — Closed (2026-10-22).** The 7 reek warnings reported at review
  time were suppressed in `fdd506c`, and `test/tc_reek` (upstream
  `7e906da`, template twin `cache/test/tc_reek` in `5e3dd73`) now runs
  reek over tracked `.rb` files as part of `wile test`. The `.rb`-only
  scope is deliberate (Carlos, 2026-10-22): reek 6.6.0 recognizes only
  `.rb` files, and the refactoring it would demand on the extensionless
  files isn't worth it.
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

- **L5 — Closed (2026-10-22).** The gemspec date, stale at
  `2026-04-18` when this was filed, is stamped by the gemspec
  generator (`gemspec.rb` writes `s.date` from the project info);
  Carlos's `wile update` pass in `63a9757` brought `wile.gemspec:8`
  to `2026-10-22`, current with the release it ships in. See
  [[wile bump|wile-bump]].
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
  [[bootstrap_system_commands|Bootstrap-System-Commands]].
- **Gemspec propagation — landed (2026-10-22).** Upstream `381192b`
  added `colora`, `ostruct`, and `reek` to the Gemfile via the
  `# Also:` convention (see [[wile gemfile|wile-gemfile]]); Carlos's
  `wile update` in `63a9757` propagated them into `wile.gemspec` as
  runtime dependencies, with versions scraped from the locally
  installed gems. Closed.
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
[[bootstrap_system_commands|Bootstrap-System-Commands]], and the tracked goal,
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
- **Wording nit (bootstrap packages) — Closed (2026-10-22).** Carlos
  ruled to broaden the wording and keep the single list (it is
  dissonant to read that one needs `git` to compile Ruby): `bff6984`
  changed the missing-packages line to "Missing required packages: …",
  and `697a4da` broadened the no-dpkg fallback Notice the same way.
- **The bootstrap phases are mid-flight.** The per-layer sequence is
  settled, and README's INSTALL block shows it:
  `bootstrap_ruby_rbenv` (done) → `bootstrap_ruby_gems` (done —
  landed `a1b6e6c`, 2026-10-21) →
  `bootstrap_fish` (done) → `bootstrap_fisher_plugins` (done —
  landed `6e608b8`, 2026-10-21) →
  `bootstrap_system_commands` (done — landed `6d225ba`,
  2026-10-23, [[bootstrap_system_commands|Bootstrap-System-Commands]]:
  the apt system commands no earlier phase installs —
  `colordiff` required, `tmux`/`ncal` optional; it took README's
  `# TODO more bootstraping to be determined` slot; `nvim` was
  split out by ruling) →
  `bootstrap_install_neovim` (done — landed `bfa284c`,
  2026-10-23, [[bootstrap_install_neovim|Bootstrap-Install-Neovim]]:
  latest stable Neovim release into `~/.local`, SHA256 digest
  check added in `7036337`) →
  `wile install`.
- **`bootstrap_ruby_gems` review residue — end verification landed
  (2026-10-22).** The landing review's open finding closed in
  `e47fd7e`: `verify_gems!` now runs the resolved Ruby with
  `-rbundler/setup -rhelp_parser` as a child at the end of the
  install (after `rbenv rehash`), failing with 69 if the gems don't
  load. The second finding — `--version` reading `.version` without
  the project-root gate guarding it — was closed earlier in
  `3591e3f`. One nit survives, take-or-leave: on the 69 path the
  child prints Bundler's ~20-line `GemNotFound` backtrace to stderr;
  `err: File::NULL` on the child call would silence it. Details on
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
- **Single-source the version floors — Deferred (Carlos,
  2026-10-22), best done after a full code review.** The
  expected-version truth lives in
  `CommandVersion::COMMAND_VERSION` (`command_version.rb` — it
  drives `wile requirements` and, via the OS-requirements scrape,
  the generated gemspec), but the bootstrap scripts hardcode their
  own copies: fish ≥ 4.0 in `bin/bootstrap_fish` and
  `bin/bootstrap_fisher_plugins`, ruby ≥ 4.0 and fisher ≥ 4.4 in
  `bin/bootstrap_fisher_plugins`. (The fisher 4.4-vs-4.4.8
  disagreement that motivated this TODO was quick-fixed in
  `c6fc1bf`.) Carlos's distillation (2026-10-22): there are two
  candidate mechanisms and **no reason to do both** —
  - **Ask `Wile::CommandVersion`.** An accessor the scripts call
    for their floors. Grounding caveat, verified: the scripts no
    longer require `lib/wile` at all (since `7377d25` they read
    `.version` directly for `--version`), and requiring it would
    only *register* the autoloads anyway
    (`Wile.autoloads` runs in `Run#initialize`), so a script or
    test needs a direct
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
  probe kinds. Separately: the generated gemspec's
  `required_ruby_version '>= 4.0'` (`wile.gemspec`, from
  `gemspec.rb`) comes from a live probe — a drift channel of its
  own, not a hardcoded copy.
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
- **Gemspec file list stale — fixed (2026-10-22).** `6cb0684`
  renamed the template `cache/Gemfile.erb` → `cache/Gemfile` while
  the gemspec still listed the old name, and `gem build` failed on
  the stale entry. Carlos's `wile update` in `63a9757` regenerated
  the list (and in the same pass: the agreed DESCRIPTION, the
  colora/ostruct/reek propagation, and a `.gemignore` entry keeping
  the bootstrap scripts out of the built gem). Verified the same
  day: `gem build` succeeds and the gem carries `cache/Gemfile`.
- **The probe registry vs. `wile requirements` — Noted, deferred
  (Carlos, 2026-10-22).** `COMMAND_VERSION` is not just Wile's
  requirements list: its own doc calls it a version-probe registry
  ("This module knows how to get the version of a command"), and it
  serves every project Wile helps maintain — Carlos added `GET`
  (probe `'GET -v 2>&1'`, `command_version.rb:20`) while working on
  a project that uses it. So registry membership ≠ Wile requirement,
  and `wile requirements` iterating the *whole* registry is a
  semantic drift accumulated as Wile evolved across many projects.
  No registry/requirements-split design work for now. The related
  proposal stands separately: add an install hint to each entry and
  show it for missing/red rows, so the report tells a fresh user
  what to do. See [[wile requirements|wile-requirements]].
- **The `agy` row is scrape-only.** Since `63a9757` the gemspec
  declares an `agy: 1.4` requirement, scraped from `.bin/pane`'s
  `system('agy -c')` — but there is no `COMMAND_VERSION` entry for
  it, so `wile requirements` never checks it. Add a registry row,
  or leave it scrape-only; undecided. (The TSV design in the
  single-sourcing item above would absorb this.)

## Parked, separate from the bootstrap work

- **gemcheck's rbenv-root assumption.** `lib/wile/tasks/gemcheck.rb:13`
  (`GEMCHECK_PREFIX`) requires the rbenv root directory to be *named*
  `.rbenv`. Possible fix: use the resolved root
  (`` `rbenv root`.strip ``) instead, keeping a fail-loud guard if the
  result isn't a real versions directory. A full suggested replacement
  was written up in review; Carlos confirmed this is a separate issue
  from the bootstrap script. See [[wile gemcheck|wile-gemcheck]].
