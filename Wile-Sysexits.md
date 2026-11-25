# Wile exit codes

Wile exits with 0, 1, 2, or 64–78. The codes are BSD `sysexits(3)`,
defined in `lib/wile/sysexits.rb`. A task that needs a specific code
raises a message starting with the code's label — `NOINPUT: ...`,
`DATAERR: ...` — and the dispatcher translates the label to the code.
A message with no label exits 1. Companion to *Exit Codes*
(`Exit-Codes.md`, the exhaustive 0–255 reference).

## 0, 1, 2: success, failed, stopped

**0 — success.** The task did its job. Also: `--help` or `--version`
requested and delivered; quitting an interactive task (`review`'s
`q`); `compare` finding drift — drift is its output, not its failure,
so it stays 0 by design; piping output to `head` (a closed pipe is 0,
the user got what they asked for).

**1 — failed.** The task ran and failed, or an error was raised. This
is Ruby's own convention: a raised exception exits 1, as does
`abort`, and Wile follows it — an unclassified raised error exits 1.
Tests fail, a check is red, a `gem push` fails, a gemspec is invalid
(`gem build failed!`).

**2 — stopped.** The run did not proceed. The user declined
(`EX_NO`: a bootstrap confirm prompt), or the
run was blocked (`EX_STOP`: `wile content` with unresolved calls,
which names them on stderr). Like `reek`, which exits 2 when it finds
smells: a stop, not a failure of something that ran. A calling script
must not proceed as if the step had completed.

## Principles

1. **Sysexits is the spine; coin nothing.** Every Wile failure is a
   sysexits code (64–78), success (0), failure (1), or a stop (2). If
   a failure cannot be classified into 64–78, the taxonomy is wrong,
   not the numbering. There are no Wile-private codes.
2. **Classify by what the caller does next.** A code earns its place
   only if a script — a fish function, a tmux pane script, CI, the
   install sequence — would act differently on it: retry (75), fix the
   arguments (64), fix the data (65), supply the missing file (66),
   install something (69), fix the configuration or project state
   (78), fix permissions (77), report a bug (70).
3. **Wile's vocabulary is 0, 1, 2, and 64–78.** The other ranges
   belong to others: 4–43 is Bundler's registry, 124–127 are the
   shell's, 128+n is how shells report signal deaths, and 200–245 is
   systemd's. Wile never emits those.
4. **Subprocess codes are translated, never passed through.** When
   Wile shells out (`git`, `gem`, a test file, `diff`, `pandoc`), the
   child's raw code is not Wile's code. The child failure is
   classified by its cause, and the child's code, if interesting, goes
   in the message text. A child exiting 126 is 77, 127 is 69, anything
   else is 71.

## The codes

| Code | Constant | Wile meaning | When Wile exits this way |
| ---: | :--- | :--- | :--- |
| 0 | `EX_OK` | Success. | Every task completing; `--help` / `--version` delivered; quitting an interactive task; `compare` finding drift, by design; a closed output pipe. |
| 1 | `EX_FAIL` | The task ran and failed, or an error was raised. | Tests fail (`wile test`); `dictionary` / `lexicon` checks fail; `oscheck --all` with a command missing; `gem push` fails — the gem CLI's own error is already on the terminal; an invalid gemspec (`gem build failed!`); any unclassified raised error. |
| 2 | `EX_NO`, `EX_STOP` | The run did not proceed: the user declined (`EX_NO`), or the run was blocked (`EX_STOP`). | `EX_NO`: the user declines a bootstrap confirm prompt. `EX_STOP`: `wile content` with unresolved calls, named on stderr. A `gemcheck` decline still exits 1: it raises plain `'Aborted.'` with no prefix. |
| 64 | `EX_USAGE` | The command was used incorrectly: wrong arguments, bad flag, bad syntax. The caller should fix the invocation, not the project. | Unknown task name; any `Usage` validator failure; unknown arguments to a bootstrap script; `publish` given a malformed version string. |
| 65 | `EX_DATAERR` | User-authored data exists but its contents are wrong. Fix the data. | A `qc` failure; an invalid `.ruby-version-floor`; a neovim checksum mismatch. An invalid gemspec is *not* 65 — it exits 1 (see 1). |
| 66 | `EX_NOINPUT` | A required input file does not exist or is not readable. Supply the file, or run from the right place. | A guarded task run outside a project root (`NOINPUT: Missing root files: ...`); a bootstrap run outside a project root; `content` / `order` / `cp` naming a file that doesn't exist; a `compare` / `cp` match that finds no files. A missing gemspec is *not* 66: `GemUtils#ready!` raises `'missing gemspec!'` with no prefix, so it exits 1. |
| 67 | `EX_NOUSER` | Wile never emits this. Wile has no addressee or user-account concept. Reserved — do not use. | — |
| 68 | `EX_NOHOST` | Wile never emits this. Wile names no hosts. A remote being unreachable is 75 (transient) or 69 (the needed thing isn't there), never 68. Reserved — do not use. | — |
| 69 | `EX_UNAVAILABLE` | Something Wile needs is not there: a required command, gem, or service is missing or below its required version. Install it, then retry. | A bootstrap gate: `rbenv` not found, fish below 4.0; `gemcheck` finding a required gem uninstalled; a child command exiting 127. This is the install story's most important code: 69 means *the environment is incomplete*, which is exactly what the bootstraps exist to fix. |
| 70 | `EX_SOFTWARE` | An internal error: a bug in Wile. Reaching 70 should be reportable as a defect, with the backtrace Wile prints. | Any unclassified `StandardError`; the invalid-validator error in `lib/wile/usage.rb`, which is a bug in the task, not in the user's invocation; a child dying by signal, with the signal named in the message. |
| 71 | `EX_OSERR` | The operating system refused: a subprocess could not be spawned or a system call failed beneath Wile. | `system('git', …)` / `system('gem', …)` infrastructure failures; child-command failures in the bootstraps (`fish -c`, `apt-get`); a child exiting with any code other than 126 or 127. |
| 72 | `EX_OSFILE` | Wile's *own* files are broken: the installed template (`cache/`) is missing or corrupt. Reinstall Wile. The mirror of 66: **project files → 66, Wile's files → 72.** | Defined; no task raises this code at present. |
| 73 | `EX_CANTCREAT` | An output file cannot be created. | `mkdir` cannot create the project directory; `update` / `cp` cannot write their target; the `.gem` package file cannot be written. Defined; no task raises this code at present. |
| 74 | `EX_IOERR` | An I/O error after files were successfully opened: a read or write fails mid-operation. | Disk error during `update`; failed read mid-`compare`. A closed output pipe is 0, not 74. Defined; no task raises this code at present. |
| 75 | `EX_TEMPFAIL` | Temporary failure — retrying unchanged may succeed. The message should say so. | `git push` failing on the network; an `apt` lock held during a bootstrap. The only code where "just run it again" is the correct caller response. `gem push` failures are *not* 75 — they stay 1 (see 1). Defined; no task raises this code at present. |
| 76 | `EX_PROTOCOL` | A remote system replied with something impossible. | A git remote or the RubyGems API returning unparseable protocol output. Defined; no task raises this code at present. |
| 77 | `EX_NOPERM` | Permission denied: the operation is understood, the files exist, and the OS says no. Fix permissions or credentials — retrying unchanged will not help (contrast 75). | Cannot write the gem install directory during `install`; a project file that exists but is not writable for `update`; a required command that exists but is not executable (a child exiting 126). A `gem push` rejected on ownership is *not* 77 — it stays 1 (see 1). |
| 78 | `EX_CONFIG` | The project (or Wile's configuration of `help_parser`) is in a wrong state: not bad data (65), not a missing file (66) — present, well-formed, and wrong. Fix the state. | `help_parser`'s `HelpError`: the help text itself is defective. Running a Ruby other than `.ruby-version` in a bootstrap gate. A gemspec not *ready* for `install` / `publish` (`GemUtils#ready!`). A git tree dirty where the task requires clean. A version already published is *not* 78 — it stays 1 (see 1). |

## How it works

The dispatcher (`Run#handle_error`) has four branches: a closed
pipe exits 0; a `UsageError` exits 64; a `RuntimeError` is translated
from its message label, or exits 1 with no label; any other error
exits 70 with a backtrace. Tasks never call `exit` with a number of
their own, and never forward a child's code. The bootstrap scripts
classify their exits the same way. If Wile is interrupted, the shell
reports 130; Wile neither emits nor documents 128+n codes as its own.

A script that branches on the specific code should expect 64–78 as
well as 1 and 2, not just 1. Checking zero vs. non-zero is unaffected.
