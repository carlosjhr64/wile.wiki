# Colors

How Wile uses color, and what each color means. Companion to
[[Wile Sysexits|Wile-Sysexits]]: exit codes say *what happened*,
colors say *how urgently to look at it*, and neither may be the
only carrier of its meaning.

## The rule

Color is a terminal-only presentation layer. It is on when the
output goes to a human at a terminal, off when it goes anywhere
else. The gate sits at the entry point: color is disabled unless
stdout is a terminal, `NO_COLOR` is unset or empty, and `TERM`
is not `dumb`. There is no `--color` flag; the tty gate with
`NO_COLOR` as the off-switch is the mechanism.

## Principles

1. **Color is presentation, never content.** A colored line must
   read correctly with the color stripped: the words, not the hue,
   carry the verdict. `OK` / `Fail`, `Missing`, `Warning`, the
   `↑` / `↓` in `wile order`, the version printed beside each name
   in `wile oscheck` — these survive uncolorized, and that is why
   those reports are sound. Where color is the only carrier, that
   is a defect to fix with a word, not with a brighter color.
2. **Terminal only, by default, on the stream being written.**
   Color a stream only when that stream is a terminal. Honor
   `NO_COLOR` (present and non-empty) and `TERM=dumb` as
   off-switches even on a terminal. The gate is `$stdout.tty?`:
   when stdout is piped, stdout color goes off, and stderr color
   goes with it. That is the safe direction — a colorless warning
   on a terminal is a minor loss, a colored report in a file is
   corruption. The stderr-still-a-terminal case is an accepted
   loss, stated here so it is a decision, not an accident.
3. **One gate, one place.** The tty check belongs at the entry
   point, setting `String.disable_colorization` once — not
   scattered as a `tty?` argument at every call site. A call site
   that needs the gate inline is a sign the entry point missed a
   path (a `tc_*` runner, a `.bin/pane` pane, a test helper), and
   the fix is to route that path through the gate.
4. **One meaning per color, across all of Wile.** A color that
   means "failure" in one task must not mean "public method" in
   another, or "executable" in a third. The table below is the
   whole vocabulary; a use that needs a color outside it needs the
   table amended first.
5. **Color the verdict or the label, not the data.** Headings,
   verdict words, and status markers may be colored. Names,
   versions, file lists, JSON, and anything a user might parse or
   copy must stay plain. If a user cannot `wile info` into a
   script, or `wile order dump` into `jq`, without stripping
   escapes, the color is in the wrong place.
6. **Never color output that is captured, written to a file, or
   inserted into another file.** Color belongs on a stream going
   to eyes, not on bytes going to disk. This is the sharpest form
   of principle 2.
7. **Never color output you do not own.** When Wile shells out to
   a tool that colors unconditionally, Wile's own gate does not
   protect the pipe. The choice of subprocess, or of its flag, is
   part of Wile's color decision, not somebody else's.
8. **Interactive screens are the exception that proves the rule.**
   A tmux pane (`.bin/pane`) and the interactive `wile review`
   loop (which clears the screen and prompts) are always on a
   terminal by construction. Color there needs no gate — but it
   still needs the vocabulary: a pane heading in blue is a label,
   and a git-log hash in magenta is an identifier, and both are
   fine only because the pane is never piped.

## The vocabulary

| Color | Meaning | Wile uses |
| ---: | --- | --- |
| red | failure, error, missing required thing, must-fix | `Fail`, error messages, missing gem/command/file, broken `qc` edges, moved-order check failures, `verify updated changes` |
| green | pass, OK, unchanged, up-to-date, exact match | `OK`, `up-to-date`, identical file in `compare`, exact version in `oscheck`, unchanged method in `order` |
| yellow | warning, prompt, needs a decision — not a failure | warnings, `Notice: ... not in PATH`, confirm prompts, install prompts |
| blue | heading, label, identity | section headings (`## ... ##`, `# Content`, `# Reek`), file names in listings, task names in `wile list` |
| magenta | a difference that is not a failure | a type or method that exists but is not the expected kind — *only* in those documented scales, never as a decoration |
| cyan | known / external, as opposed to here | Kernel methods and reserved words (`wile content`); Object methods (`wile methods`) |
| light_blue | confirmed to exist | methods confirmed by the `Responds` check — the `content` scale only |
| gray / light_black | dimmed secondary matter: informational lines the user may skip | trace lines, the `#` in headings, `wile info`'s description, comments, informational lines generally |
| bold | emphasis within a color, never color by itself | file names in headings, task names; and never `black.bold` |

Magenta is deliberately narrow: a difference marker, not a
general "interesting" color. Yellow is the *only* warning color
and the *only* prompt color.

## The documented exceptions

One report uses color as a *scale*, not a verdict, one as a
binary found-or-missing, and a third keeps a per-method scale;
all are kept as designed — provided they are gated and their
meanings are stated in the task's help or output:

- `wile oscheck`: green for a found command, red for a missing
  one (shown only with `--all`). Two states, two colors, and the
  version printed beside each name survives uncolorized.
- `wile compare`: green for identical, blue for a file expected
  to be customized, red for a template file that drifted — with
  the markers `✓` / `Δ` / `✗` on the filename line, so the
  distinction survives uncolorized. Red here is *not* failure —
  the task exits 0 by design, drift being informational.
- `wile content`'s per-method scale — green for defined here,
  light blue for confirmed, cyan for Kernel/reserved, magenta for
  an unknown type, red for unresolvable, gray for skipped — is
  syntax-highlighting, the one case where color *is* data. It is
  kept on a terminal only; the legend is in
  [[wile content|wile-content]], not in the task's help.

`diff` and `colora` keep their own color schemes as documented
exceptions to the vocabulary, rather than being remapped to it.

## What stays plain

- **File output.** `wile gemfile` writes a Gemfile; coloring its
  headings would corrupt the file it produces. The tty gate fixes
  this automatically (captured stdout is a pipe, not a terminal),
  which is why the gate must be at the entry point and not at the
  call site: the task cannot know it is being captured.
- **Data lists.** `wile ruby`, `wile nvim --list`, `order`'s
  `index` / `isolate` / `total` subcommands, `note` / `todo`
  matched lines, and `compare`'s diff lines are meant to be piped,
  copied, or pasted into source.
- **Dumps, plain by construction.** `wile order dump` prints blue
  `'Data:'` / `'Index:'` headings around plain JSON — the gate
  alone does not fix this, since a user can pipe a dump from a
  terminal session and still get the headings, and `jq` fails on
  the first line. A dump is data output: headings plain, or the
  dump goes to a file and the headings stay on the terminal.
- **Test-harness messages.** Assertion strings and diagnostic
  `puts` in test output are routinely piped to logs; the harness
  already reports failure in words and in its exit code. Color the
  runner's human summary if anything, not the assertion string.
- **Subprocess output Wile does not own.** `gem build`, `gem push`,
  `git`, and the test runners' own output stay as those tools emit
  them; Wile colors only its own echo of the command and its own
  verdict after it.
- **The man-page fallback.** When stdout is not a terminal, the
  man page prints plain. Documentation must never carry terminal
  escapes.

## Checking new output

Every new or changed output in Wile — a task, a bootstrap step,
a `tc_*` runner, a pane — gets checked against this page before
it lands, in reviews as well as in implementation. The check is
short, and it is the same every time:

1. **Is it gated?** Would this line still be plain if stdout were
   a pipe, a file, or a README console block? If the answer
   depends on the call site remembering to gate, the entry point
   has missed a path.
2. **Is the color in the vocabulary, with its one meaning?** A new
   color, or a familiar color doing a new job, amends the table
   above first — it does not just appear in a task.
3. **Verdict or label, not data?** If the line is a name, a
   version, a file list, JSON, or anything to be parsed or copied,
   it stays plain; only its heading or its verdict word takes
   color.
4. **Does it survive uncolorized?** Read the line with the escapes
   stripped. If a distinction vanishes with them — a `compare`
   filename's class, a `content` method's kind — add the word, not
   a brighter color.
5. **Is it gray, not invisible?** Informational lines take gray —
   but gray is for lines the user may skip. A line the user must
   act on is yellow (prompt, warning) or red (failure), never
   gray, and gray never becomes the default text color.
6. **Is it Wile's output to color?** Subprocess output (gem, git,
   colora, reek, rubocop, cucumber) is colored, if at all, by that
   tool's own gate — Wile's gate does not cover it, and choosing
   the subprocess is choosing its color behaviour. Native `diff`
   is not in that list any more: Wile branches on its own gate
   for `diff` (plain `diff` when colour is off, `diff --color`
   when it is on), so `diff` colour is Wile's, not `diff`'s.

A review finding that is only "this line is the wrong color" is
incomplete without saying which row of the vocabulary it should
be, and a finding that is only "this line is uncolored" is
incomplete without saying whether it is a prompt, a heading, an
informational line, or data that must stay plain.
