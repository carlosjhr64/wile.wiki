# Wile sysexits: proposed exit-code definitions for Wile

**Status: adopted in part — settled 2026-11-03** — written by
Fluffy, 2026-10-22, for Carlos to adopt, amend, or reject.
Nothing here describes current behaviour except where a row is
marked *Keep*; today Wile uses 0, 1, 64, and 70 through the
dispatcher, plus the classified bootstrap codes 66, 69, 71, and 78,
the task code 65 (`qc` failure) and 71 (failed `gemcheck` install —
69 only when the `gem` command itself is missing),
plus bootstrap 65 (neovim checksum mismatch), and 78 inside
`help_parser`. **First pieces landed 2026-10-22:** `Wile::Sysexits`
(upstream `f9377a3`) defines the constants table — `EX_OK`, `EX_FAIL`/`EX_NO`
for 1, 64–78 — and the bootstrap scripts (upstream `2983a35` + follow-ups; six install scripts, plus the maintainer script `maint_generate_cons`, which also classifies its exits) now classify their exits by cause — 66, 69, 71, and 78
alongside 0/1/64; see [[Technical Debt|Technical-Debt]]. The dispatcher
conversion landed 2026-10-25 (`c695f10`): `Run#handle_error` maps
`UsageError` → 64, `RuntimeError` → 1 (`EX_FAIL`), and any other
`StandardError` → 70. **Closure 2026-11-03:** the full table — one
exception class per adopted code — was not adopted. `Run#handle_error`
stays at `EX_USAGE` / `EX_FAIL` / `EX_SOFTWARE` (plus `EPIPE` → 0),
and specific codes travel as a prefix on the raised message,
translated by the dispatcher. The table below
stays as the vocabulary reference for those prefixed codes, not as a
dispatcher mapping. **Update 2026-11-21:** the `RuntimeError` branch
now translates a leading sysexit prefix in the message
(`Sysexits.code`, `sysexits.rb:31-33`), falling back to `EX_FAIL` —
tasks raise prefixed messages (`NOINPUT:`, `DATAERR:`, ...) instead
of exiting directly; see *How the pieces fit*. **Update 2026-10-25:** Carlos answered the
four open questions; his decisions are recorded in *Carlos's
decisions* at the end, and the table examples they supersede have
been corrected. Companion to *Exit Codes* (`Exit-Codes.md`, the
exhaustive 0–255 reference), which surveys every definition set
this proposal draws from.

The decision already taken stands: Wile keeps BSD `sysexits.h`, because
`help_parser` uses it. This proposal asked the next question — what would it
mean to use sysexits *fully*, as the whole of Wile's exit-code language,
instead of the small slice the dispatcher uses today? The settled answer
(2026-11-03) is the small slice plus direct exits: the full table was
not adopted.

## Design principles

1. **Sysexits is the spine; coin nothing.** Every Wile failure either is a
   sysexits code (64–78), is success (0), or is an *outcome* (1, below). If a
   failure cannot be classified into 64–78, the taxonomy is wrong, not the
   numbering — fix the classification, don't invent a code. There are no
   Wile-private codes in this proposal. (The two constant *names* for code 1
   in principle 2 are the one coinage — names for the outcome code sysexits
   leaves unnamed, not new codes.)
2. **Outcome is not error.** Following `grep`/`diff`, code 1 means: *the task
   ran correctly and the answer is no.* Tests failed, a check is red, the user
   declined. The program worked; the world didn't cooperate. Code 1 carries
   two constants, one per kind of outcome: `EX_FAIL`, when a check the task
   ran came out failing (tests failed, a check is red), and `EX_NO`, when the
   user answered no at a prompt. Both are the same code — a caller sees 1
   either way — distinguished only at the use site, for the reader of the
   source. The alias set is closed: one name per trigger class in the table,
   and no new alias without a new class. Errors — the task
   could not do its job — get sysexits codes. At proposal time Wile
   conflated the two: every `RuntimeError` exited 1, whether it's "tests failed" (an outcome) or
   "gemspec missing" (an error, proposed 66 below).
3. **Classify by what the caller does next.** A code earns its place only if a
   script (a fish function, a tmux pane script, CI, the install sequence)
   would act differently on it: retry (75), fix the arguments (64), fix the
   data (65), supply the missing file (66), install something (69), fix the
   configuration or project state (78), fix permissions (77), report a bug
   (70). Codes nobody can act on are decoration.
4. **One conversion point.** Internal code raises typed exceptions; only the
   boundary converts exceptions to codes — `Wile::Run#handle_error` for the
   dispatcher, and each bootstrap script's own main. This is the existing
   architecture (`UsageError` → 64) extended, not replaced: one exception
   class per code, named after the constant — proposed, not adopted; the
   settled form keeps three branches, and specific codes travel as a
   prefix on the raised message (see *How the pieces fit*).
5. **Never emit what isn't Wile's to say.** Wile never exits with 2, 3–63,
   79–123, 124–128, 129–192, or 193–255. Those ranges belong to others:
   2 is hopelessly ambiguous (usage in Unix, CRITICAL in Nagios, abnormal
   termination in RuboCop, smells in Reek); 4–43 is Bundler's registry, which
   Wile's users will see from Bundler itself and must not echo with different
   meanings; 124–127 are the shell's; 128+n is how shells *report* signal
   deaths, not a code a process chooses; 200–245 is systemd's. Wile's entire
   vocabulary fits in **0, 1, and 64–78** — and that smallness is the point:
   a caller can hold it in their head.
6. **Subprocess codes are translated, never passed through.** When Wile shells
   out (`git`, `gem`, a test file, `diff`, `pandoc`), the child's raw code is not
   Wile's code — passing it through could emit 126 or 130 with meanings Wile
   doesn't intend. The child failure is classified like any other failure
   (below), and the child's code, if interesting, goes in the message text.

## The proposed definitions

| Code | Constant | Wile meaning | Example triggers in Wile | Today |
| ---: | :--- | :--- | :--- | :--- |
| 0 | `EX_OK` | Success. Also: `--help` / `--version` requested and delivered; user quits an interactive task (`review`'s `q`); `compare` finds drift — drift is informational, exit stays 0 **by design**. | Every task completing; `help_parser`'s `HelpException` / `VersionException`. | Keep |
| 1 | `EX_FAIL`, `EX_NO` | The task ran correctly; the outcome is failure (`EX_FAIL`) or *no* (`EX_NO`). Not an error. | `EX_FAIL`: tests fail (`wile test`); `content` reports red findings; `dictionary` / `lexicon` checks fail. `oscheck` is *not* a gate: without `--all` it is a pure report, always 0 (see Carlos's decisions, 1). `EX_NO`: user declines a bootstrap confirm prompt (a caller in the install sequence must not proceed as if the step succeeded, so decline is 1, never 0) — ratified, see Carlos's decisions, 2. | Keep, narrowed — today 1 also swallows most errors below |
| 64 | `EX_USAGE` | The command was used incorrectly: wrong arguments, bad flag, bad syntax. The caller should fix the invocation, not the project. | Unknown task name; any `Usage` validator failure; unknown arguments to a bootstrap script; `publish` given a malformed version string. | Keep (`UsageError`, `help_parser` agrees) |
| 65 | `EX_DATAERR` | User-authored data exists but its contents are wrong. Fix the data. | A project data file that won't parse or fails validation (e.g. malformed entries for `order`). An invalid gemspec is *not* 65 — see Carlos's decisions, 4: it collapses to `EX_FAIL` via `gem build failed!` (a missing gemspec is still 66 in this proposal). | Landed for `qc` failure and the neovim checksum mismatch; other data-error cases still surface as 1 |
| 66 | `EX_NOINPUT` | A required input file does not exist or is not readable. Supply the file, or run from the right place. | Bootstrap run outside a project root (the `ROOT_FILES` check: `.version`, `.ruby-version`, `Gemfile`) — landed in the bootstraps, which exit 66 there; a guarded task run outside a project root (all 20 guarded tasks raise `NOINPUT: Missing root files: ...`); `content` / `order` / `cp` naming a file that doesn't exist; `compare` / `cp` match that finds no files. (A missing gemspec is *not* 66: `GemUtils#ready!` raises `'missing gemspec!'` with no prefix, so it exits 1.) | Landed in bootstraps and in all 20 guarded tasks, which raise `NOINPUT:` and exit 66 |
| 67 | `EX_NOUSER` | **Not adopted.** Wile has no addressee or user-account concept; sysexits is mail-born and this code doesn't transplant. Reserved — do not use. | — | — |
| 68 | `EX_NOHOST` | **Not adopted.** Wile names no hosts. A remote being unreachable is 75 (transient) or 69 (the needed thing isn't there), never 68. Reserved — do not use. | — | — |
| 69 | `EX_UNAVAILABLE` | Something Wile needs is not there: a required command, gem, or service is missing or below its required version. Install it, then retry. | Bootstrap gate: `rbenv` not found; fish < 4.0 for `bootstrap_fisher_plugins`; a `COMMAND_VERSION` row missing entirely when a task actually needs that command; `gemcheck` finding a required gem uninstalled, and a failed `gemcheck` install exits 71 (`EX_OSERR`) for a failed install — 69 only when the `gem` command itself is missing. This is the install story's most important code: 69 means *the environment is incomplete*, which is exactly what the bootstraps exist to fix. | Landed in bootstraps and `gemcheck` |
| 70 | `EX_SOFTWARE` | An internal error: a bug in Wile (or in `help_parser`'s own machinery). Reaching 70 should be reportable as a defect, with the backtrace Wile already prints. | Any unclassified `StandardError` (today's catch-all — keep it as exactly that); the invalid-validator `StandardError` in `lib/wile/usage.rb`, which is definitionally a bug in the task, not in the user's invocation; `help_parser`'s `SoftwareError` / `NoMatch`. | Keep |
| 71 | `EX_OSERR` | The operating system refused: a subprocess could not be spawned or a system call failed beneath Wile. | `system('git', …)` / `system('gem', …)` infrastructure failures in `Git` / `GemUtils`, as distinct from the tool running and reporting its own failure (classify that by its cause). | Landed in bootstraps: child-command failures exit 71 via `Wile::Utilities#error!` |
| 72 | `EX_OSFILE` | Wile's *own* files are broken: the installed template (`cache/`) is missing or corrupt, a library file cannot be read. Reinstall Wile. The mirror of 66: **project files → 66, Wile's files → 72.** | `Cache` failing to read the template; a scaffold run with a damaged `cache/`. | New — today 1 or 70 |
| 73 | `EX_CANTCREAT` | An output file cannot be created. | `mkdir` cannot create the project directory; `update` / `cp` cannot write their target; the `.gem` package file cannot be written (being unable to *write the package* is 73; an invalid gemspec is not 65 — see Carlos's decisions, 4). | New — today 1 |
| 74 | `EX_IOERR` | An I/O error after files were successfully opened: a read or write fails mid-operation. Exception: a closed output pipe (`Errno::EPIPE`, e.g. piping to `head`) is 0, following Thor — the user got what they asked for. | Disk error during `update`; failed read mid-`compare`. | New — today 1 or 70 |
| 75 | `EX_TEMPFAIL` | Temporary failure — retrying unchanged may succeed. The message should say so. | `git push` failing on the network; an `apt` lock held during a bootstrap. The only code where "just run it again" is the correct caller response. (`gem push` failures, including network 5xx, are *not* 75 — see Carlos's decisions, 3: they stay `EX_FAIL`.) | New — today 1 |
| 76 | `EX_PROTOCOL` | A remote system replied with something impossible. Adopted for completeness; expected to be near-never used. If it starts appearing, something upstream is deeply wrong. | A git remote or the rubygems API returning unparseable protocol output. | New (rare) |
| 77 | `EX_NOPERM` | Permission denied: the operation is understood, the files exist, and the OS says no. Fix permissions or credentials — retrying unchanged will not help (contrast 75). | Cannot write the gem install directory during `install`; a project file that exists but is not writable for `update`; a required command that exists but is not executable (Wile says 77 rather than borrowing the shell's 126). (`gem push` rejected on ownership is *not* 77 — see Carlos's decisions, 3: it stays `EX_FAIL`.) | New — today 1 |
| 78 | `EX_CONFIG` | The project (or Wile's configuration of `help_parser`) is in a wrong state: not bad data (65), not a missing file (66) — present, well-formed, and wrong. Fix the state. | `help_parser`'s `HelpError`: the help text itself is defective (keep — already 78). Running Ruby ≠ `.ruby-version` in a bootstrap gate (Bundler exits 18 for this in its own flow; inside Wile's scripts it should be 78). Gemspec not *ready* for `install` / `publish` (`GemUtils#ready!`: not touched recently). Git tree dirty where the task requires clean (`Git.clean!`). (A version already published, discovered via a failed `gem push`, is *not* 78 — see Carlos's decisions, 3: it stays `EX_FAIL`.) | Keep and expand |

## How the pieces fit

**The dispatcher.** `Run#handle_error` stays at three branches (plus
`EPIPE` → 0): `UsageError` → 64, `RuntimeError` → the code translated
from its message, and any other `StandardError` → 70 (`EX_SOFTWARE`)
— verified at wile `05aa1c8` (`run.rb:77-95`). The `RuntimeError`
branch (`handle_runtime_error`, `run.rb:91-95`) exits
`Sysexits.code(msg)` (`sysexits.rb:31-33`): a leading `PREFIX:` in
the message (e.g. `NOINPUT:`, `DATAERR:`) maps through `EX_CODES` to
its code, and a message with no prefix falls back to `EX_FAIL` (1).
There is no exception-class table: tasks that need a specific code
raise a prefixed message instead of exiting directly (see the table
above), and tasks exiting 1 directly, as `content`, `dictionary`,
and `lexicon` already do, stay outcome exits. Nothing else in Wile
calls `exit` with a number it chose itself, and no task shells out
and forwards a child's code (principle 6).

**Check tasks are outcome tasks.** `test`, `content`, `dictionary`, `lexicon`
speak 0/1 only: 0 pass, 1 (`EX_FAIL`) fail — unless they
cannot run at all, which is an error (66 for a missing file, 69 for a missing
command, 70 for a bug). `compare` is the deliberate exception that proves the
rule: drift is its *output*, not its failure, so it exits 0 — a decision
already on record. `oscheck` is a second such exception, for now:
without `--all` it is a pure report, always 0, like `compare`
(see Carlos's decisions, 1).
`review`'s findings are presented interactively and the
user decides; quitting is 0.

**Bootstraps stop saying 1 for everything.** Before the landing, the Ruby bootstraps routed nearly every gate failure through `abort`, which is always 1 — "rbenv
missing," "wrong directory," and "you said no" are indistinguishable to the
install sequence driving them. Under this proposal each bootstrap gains a
small classified-exit helper in place of bare `abort`: wrong root / missing
project file → 66, missing prerequisite → 69, Ruby version mismatch → 78,
subprocess failure → 71 (or 75 when it's a lock or a network flake), unknown
argument → 64 (already true), user declines → 1 (`EX_NO`). The Ruby bootstrap
(`bootstrap_ruby_rbenv`) follows the same table — its preamble still
hand-rolls numeric exits (66, 69, 71, 1), so this is a renumbering, not a
restructuring.

**Signals stay the shell's business.** If Wile is interrupted, the shell
reports 130; Wile neither emits nor documents 128+n codes as its own. If a
child of Wile dies by signal, Wile classifies it 70 and names the signal in
the message — mirroring 128+n would make callers believe Wile itself was
killed.

## Migration path (settled 2026-11-03)

1. Add the exception classes and the `handle_error` table; unclassified errors
   still land on 70, so behaviour changes only where a raise is reclassified.
   **Dropped:** no exception-class table; `handle_error` stays three
   branches (plus `EPIPE` → 0).
2. Reclassify the `raise`s in the autoloads (`Git`, `GemUtils`, `Info`,
   `Cache`) — this is where most of today's misleading 1s come from.
   **Dropped:** same reason; specific codes exit directly where they
   already do, not via reclassified raises.
3. Make the outcome tasks' 1s explicit and intentional rather than incidental
   `RuntimeError`s. **Done in substance:** the check tasks exit 1
   directly as outcomes, and the dispatcher maps an unprefixed
   `RuntimeError` → 1 (a prefixed message translates to its code).
4. Give the bootstrap scripts the classified-exit helper (done for the six install scripts and for `maint_generate_cons`) and renumber
   their gates per the table above. **Done.**
5. Pin it down: `tc_` tests that run tasks as subprocesses and assert the
   codes, and a wiki page (this document, adopted) so the codes are public
   API. **Done in part:** this page stands as the settled vocabulary
   reference; the code-asserting test suite is not part of the recorded
   closure. Compatibility note for `History.txt`: anything checking zero vs.
   non-zero is unaffected; anything checking specifically for 1 will now see
   the classified codes — which is the point of the change.

## Carlos's decisions on the open questions (2026-10-25)

Carlos answered all four questions in his `Response.md` (shared in chat, not
kept in the repo). The proposal's leanings in questions 1, 3, and 4 were
*not* adopted; question 2 was ratified as proposed.

1. **`requirements` stays a pure report — for now.** Always `EX_OK` (0).
   Rationale: `CommandVersion` has drifted from "requirements for `wile`
   itself" into a global catalog of known system commands, probes, and
   minimum versions across *all* projects Wile manages — `GET` is in the
   table because `markita` requires it, not because `wile` does, and
   workstation tools like `todo.sh`, `tmuxinator`, and fish plugins are
   tracked there too. Gating on the whole table would fail `wile` on a
   machine that doesn't work on `markita`, even though `wile` has everything
   it needs. Project-scoped gating (e.g. only commands in the current
   project's gemspec requirements, via an optional `--check` flag) is an
   interesting future enhancement, but Carlos is not ready to split or
   redesign the catalog now. So `requirements` stays a developer
   workstation report, leaving decisions on drift to the user — identical
   to `compare`. The "for now" is part of the decision: this is not a
   permanent rejection of gating, only a deferral until the catalog is
   split.
2. **Decline = 1 (`EX_NO`), ratified.** Rationale, per principle 2
   ("Outcome is not error"): exiting 0 on a decline would be disastrous,
   because a calling script would proceed as if the step had completed,
   while sysexits error codes (64–78) do not apply because declining is
   not a bug or OS error. Distinguishing `EX_NO` from `EX_FAIL` in source
   (both are 1) gives readers clarity while cleanly halting caller
   pipelines. Already adopted across the bootstrap scripts and
   interactive prompts (e.g. `wile gemcheck`).
3. **`gem push` failures stay `EX_FAIL` (1) — not 77, 78, or 75.**
   Rationale: in `GemUtils#push!`, `gem push` runs via `system2`, which
   streams the command's output to the user's terminal in real time, so
   the user already sees RubyGems' exact error — 403 (ownership), 401,
   409 (version already exists), or 503 (network). The `gem` CLI returns
   1 for almost all failures and emits no distinct codes by cause, so
   capturing and regex-parsing its output to guess between 75, 77, and
   78 would be fragile, and capturing I/O risks interfering with
   interactive two-factor (OTP) or WebAuthn browser authentication.
   Per principle 5 ("Never emit what isn't Wile's to say"), Wile should
   not second-guess child-process internals: the task ran, the push
   outcome failed, the user read the explanation, and `EX_FAIL` is clean
   and honest.
4. **Invalid gemspec contents: N/A — keep `EX_FAIL` (1) via `gem build
   failed!`.** Rationale: Wile tasks do not invoke Bundler and never
   encounter Bundler's exit code 14 (`Bundler::GemspecError`). The
   gemspec is auto-generated by `wile update` (`Wile::Gemspec`); the only
   place that evaluates it is `GemUtils#build!`, via `system2 "gem build
   #{gemspec}"`. Invalid syntax or metadata makes `gem build` stream its
   error to the console and exit non-zero, so `build!` raises `'gem build
   failed!'`, which collapses naturally into `EX_FAIL`. There is no reason
   to introduce speculative code translation for an error condition Wile
   does not parse directly.
