# Colors in Other Tools

How three tools Wile shells out to — Cucumber, RuboCop, and Reek —
handle color. They were written independently, on different color
libraries, and they all land on the same rule. See [[Colors]] for
how Wile applies the lesson.

Checked against cucumber 12.0.1, rubocop 1.92.2, reek 6.6.0, and
rainbow 3.1.1.

## The rule they agree on

> **Color is a terminal-only presentation layer. It is on when the
> output goes to a human at a terminal, off when it goes anywhere
> else, and overridable in both directions by an explicit flag.**

Each tool implements it the same way — a tty check as the default,
plus a `--[no-]color` flag that beats the default:

- **Cucumber** (`cucumber/formatter/ansicolor.rb`): `coloring =
  false unless $stdout.tty?` at load, and `-c, --[no-]color`
  sets it explicitly. The help text says it plainly: "Cucumber
  decides based on your platform and the output destination if not
  specified."
- **Reek** (`cli/options.rb`): `@colored = tty_output?` where
  `tty_output?` is `$stdout.tty?`, `Rainbow.enabled = colored`
  after parsing, and `--[no-]color` overrides it. The comment in
  the source is the whole rationale: "TTY output generally means
  the output will not undergo further processing by a machine, but
  will be viewed by a human. This means features like coloring can
  be safely enabled by default." The same tty check also switches
  the progress format: dots on a terminal, quiet when piped. Color
  and progress chatter are one decision, not two.
- **RuboCop** (`formatter/colorizable.rb`, `cli.rb`,
  `options.rb`): a formatter's rainbow is enabled if `--color`
  was passed, disabled if `--no-color` was passed *or the output
  is not a terminal*, and otherwise left to Rainbow's default.
  `--color` is documented as "Force color output on or off."

Verified empirically, piped through `cat -v`: cucumber's pretty
output is plain piped and green/grey with `--color`; reek's
heading is plain piped and cyan/yellow with `--color`; rubocop's
report is plain piped and yellow with `--color`.

None of the three honors `NO_COLOR` on its own. Rainbow — the
library behind reek's and rubocop's color — does switch color off
when `TERM=dumb`; cucumber's ANSI module does not. The tty check
does most of that work in practice — a dumb terminal is rarely a
pipe — but it is not a substitute.

## What each tool colors, and what that teaches

### Cucumber: the verdict *is* the color

The pretty formatter colors each step line by its result, and the
parameter parts bold as well (`formatter/ansicolor.rb`, `ALIASES`):

| Result | Color | Param |
| --- | --- | --- |
| passed | green | green, bold |
| failed, ambiguous | red | red, bold |
| undefined, pending, flaky | yellow | yellow, bold |
| skipped, outline, tag | cyan | cyan, bold |
| comment | grey | — |

Two lessons. First, the mapping is *one concept, one color*:
yellow is always "not yet decided", never also "warning" or
"highlight". Second, the scheme is user-overridable without
touching code, via `CUCUMBER_COLORS`
(`passed=white,bold:passed_param=...`). The discipline behind it
— that the mapping is a single table someone could print — is
the lesson.

### RuboCop: severity *is* the color

The default formatters color only two things: the severity code
of each offense, and the summary
(`formatter/simple_text_formatter.rb`):

| Severity | Color |
| --- | --- |
| info | gray |
| refactor, convention | yellow |
| warning | magenta |
| error, fatal | red |

The summary line is green when there are no offenses, red when
there are; the correctable count is yellow. The clang formatter
adds the offending source line with carets under the exact span —
printed plain, with the path in cyan and the severity code
colored. What RuboCop does *not* color is instructive: file
names, cop names, and messages are plain. Color marks the verdict
and the span; the data stays plain text. A piped rubocop report
is fully readable and fully greppable, because nothing in it
depends on an escape sequence.

### Reek: color is sparse, and that is the point

Reek colors almost nothing (`report/heading_formatter.rb`,
`report/progress_formatter.rb`, `report/text_report.rb`):

- The progress dots: `.` green for a clean file, `S` red for a
  smelly one.
- The heading: file name cyan, warning count yellow.
- The total: green when clean, red when smelly.

The smell list itself — the actual findings, with their
documentation links — is plain text. Reek's restraint is the
model for a tool whose output is meant to be read *and* saved:
color the scan's progress and its verdict, leave the findings
alone.
