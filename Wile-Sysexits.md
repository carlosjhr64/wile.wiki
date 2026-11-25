# Wile exit codes

Wile exits with 0, 1, 2, or 64–78. The codes are BSD `sysexits(3)`,
defined in `lib/wile/sysexits.rb`. A failure that needs a specific
code is raised as a message starting with the code's label —
`NOINPUT: ...`, `DATAERR: ...` — and the dispatcher translates the
label to the code. A message with no label exits 1. Companion to
*Exit Codes* ([[Exit Codes|Exit-Codes]], the exhaustive 0–255
reference).

## 0, 1, 2: success, failed, stopped

**0 — success.** The task did its job. A report's findings are its
output, not its failure, so a report that finds something wrong
still exits 0. So does a closed output pipe: the reader got what it
asked for.

**1 — failed.** The task ran and failed, or an error was raised.
This is Ruby's own convention: a raised exception exits 1, as does
`abort`, and Wile follows it — an unclassified raised error exits 1.

**2 — stopped.** The run did not proceed, or it asks the caller to
stop. The user declined (`EX_NO`), so the action did not proceed.
Or the run completed and exits 2 as a signal to the caller
(`EX_STOP`): pause for inspection rather than proceeding as if the
step had completed. Like `reek`, which exits 2 when it finds
smells: a stop, not a failure of something that ran.

## Principles

1. **Sysexits is the spine; coin nothing.** Every Wile failure is a
   sysexits code (64–78), success (0), failure (1), or a stop (2). If
   a failure cannot be classified into 64–78, the taxonomy is wrong,
   not the numbering. There are no Wile-private codes.
2. **Classify by what the caller does next.** A code earns its place
   only if a caller — a shell function, a CI step, an install
   sequence — would act differently on it: retry (75), fix the
   arguments (64), fix the data (65), supply the missing file (66),
   install something (69), fix the configuration or project state
   (78), fix permissions (77), report a bug (70).
3. **Wile's vocabulary is 0, 1, 2, and 64–78.** The other ranges
   belong to others: 4–43 is Bundler's registry, 124–127 are the
   shell's, 128+n is how shells report signal deaths, and 200–245 is
   systemd's. Wile never emits those.
4. **Subprocess codes are translated, never passed through.** When
   Wile shells out, the child's raw code is not Wile's code. The
   child failure is classified by its cause, and the child's code, if
   interesting, goes in the message text. A child exiting 126 is 77,
   127 is 69, anything else is 71.

## The codes

| Code | Constant | Meaning |
| ---: | :--- | :--- |
| 0 | `EX_OK` | Success: the task did its job. |
| 1 | `EX_FAIL` | The task ran and failed, or an error was raised. |
| 2 | `EX_NO`, `EX_STOP` | Stopped: the user declined (`EX_NO`), so the action did not proceed; or the run completed and asks the caller to stop (`EX_STOP`). |
| 64 | `EX_USAGE` | The command was used incorrectly: wrong arguments, bad flag, bad syntax. Fix the invocation, not the project. |
| 65 | `EX_DATAERR` | User-authored data exists but its contents are wrong. Fix the data. |
| 66 | `EX_NOINPUT` | A required input file does not exist or is not readable. Supply the file, or run from the right place. |
| 67 | `EX_NOUSER` | Not used by Wile; reserved — do not use. |
| 68 | `EX_NOHOST` | Not used by Wile; reserved — do not use. A remote being unreachable is 75 (transient) or 69 (the needed thing is not there), never 68. |
| 69 | `EX_UNAVAILABLE` | Something Wile needs is not there: a required command, gem, or service is missing or below its required version. Install it, then retry. |
| 70 | `EX_SOFTWARE` | An internal error: a bug in Wile. Reaching 70 should be reportable as a defect, with the backtrace Wile prints. |
| 71 | `EX_OSERR` | The operating system refused: a subprocess could not be spawned, or a system call failed beneath Wile. |
| 72 | `EX_OSFILE` | Wile's *own* files are broken: the installed template is missing or corrupt. Reinstall Wile. The mirror of 66: project files → 66, Wile's files → 72. |
| 73 | `EX_CANTCREAT` | An output file cannot be created. |
| 74 | `EX_IOERR` | An I/O error after files were successfully opened: a read or write fails mid-operation. A closed output pipe is 0, not 74. |
| 75 | `EX_TEMPFAIL` | Temporary failure — retrying unchanged may succeed. The message should say so. The only code where "just run it again" is the correct caller response. |
| 76 | `EX_PROTOCOL` | A remote system replied with something impossible. |
| 77 | `EX_NOPERM` | Permission denied: the operation is understood, the files exist, and the OS says no. Fix permissions or credentials — retrying unchanged will not help (contrast 75). |
| 78 | `EX_CONFIG` | The project is in a wrong state: not bad data (65), not a missing file (66) — present, well-formed, and wrong. Fix the state. |

## How it works

The dispatcher (`Run#handle_error`) has four branches: a closed
pipe exits 0; a `UsageError` exits 64; a `RuntimeError` is translated
from its message label, or exits 1 with no label; any other error
exits 70 with a backtrace. If Wile is interrupted, the shell reports
130; Wile neither emits nor documents 128+n codes as its own.

A script that branches on the specific code should expect 64–78 as
well as 1 and 2, not just 1. Checking zero vs. non-zero is unaffected.
