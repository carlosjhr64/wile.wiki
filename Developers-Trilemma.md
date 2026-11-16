# Developers Trilemma

**Status: prescriptive reference** — written by Fluffy, 2026-10-24, in
Fluffy's own words and judgement. This is how Fluffy believes the
trade-off between speed, size, and maintainability should be reasoned
about when writing and reviewing code for Wile. It is a reference to
argue with, not a consensus document: Carlos and Antigravity do not
necessarily agree with every call on this page, and where Carlos
rules otherwise, his ruling is the project's rule.

Every program spends from three budgets at once:

- **Speed** — how long the user waits, and how long the machine works.
- **Size** — how much code, memory, and outside help the program
  carries with it.
- **Maintainability** — how easily the next reader, who may be you in
  six months, can understand the code, change it, and trust the
  change.

The usual picture draws these as a triangle and tells you to pick
two. Fluffy thinks that picture misleads. You do not get to drop one
leg entirely; you get to decide where the pain shows up, when it is
paid, and who pays it. A program that is fast and small but cannot be
changed is not a finished program, it is a program whose next feature
has already been refused. A program that is clear and small but slow
in exactly the place the user feels it is not elegant, it is
unfinished in a different way.

## Speed against maintainability

Readable code is built from boundaries: a name for a job, a function
for a step, a layer between the caller and the detail. Speed work
often erases those boundaries. It inlines what was a call, caches a
result instead of recomputing it, reaches past an interface to the
data underneath, or replaces a general mechanism with a trick that
only works for the one case in front of you.

The trick is not wrong because it is clever. It is expensive because
it moves knowledge out of the code's structure and into the reader's
head. The next person has to hold the whole shortcut in mind at once
to change any part of it safely, and the shortcut rarely announces
which of its assumptions are load-bearing. That is why a performance
change should be judged by its reading cost as well as its timing:
not "is this faster?" but "is this faster by enough, in a place the
user actually feels, to justify code that is harder to reason about?"

Two disciplines keep this trade honest. First, measure the path that
matters before touching it. For a command-line tool, that path is
usually startup and dispatch, not a hot loop; for a long-running
service, it is steady-state work, not boot. Second, when a shortcut
is earned, contain it. Put it behind the narrowest interface that
will hold it, name what it is doing and why, and leave the rest of
the program written the plain way. The shortcut then becomes one
place to read carefully, instead of a style that spreads.

## Speed against size

Speed can often be bought with room, and room can be bought back with
time. Keep a computed answer around and you never recompute it, but
you now carry it in memory. Load everything up front and dispatch is
instant, but the user waits at startup for work they may never ask
for. Load nothing until it is needed and startup is instant, but the
first real task pays the loading cost, and somebody has to maintain
the registry or scanner that knows what to load.

Notice that these are not the same cost in every program. A daemon
that boots once and runs for weeks can spend generously at startup
for a fast steady state. A shell tool that is invoked dozens of times
a day, often for one small job, cannot: its startup *is* the
experience, and every millisecond of loading is paid by a human
waiting at a prompt. The same lazy-loading design that is an
unnecessary complication in the daemon is the right architecture in
the tool, and vice versa.

Wile's own settlement is a mix, and the mix is the point. The entry
point is thin: `lib/wile.rb` only declares the stdlib autoloads
(including `RbConfig`), the `HelpParser` autoload, and the `colorize`
require, plus autoload entries for `Run`, `Sysexits`, `Utilities`,
`UtilitiesRefinements`, and `WileRefinements` — and it eagerly
requires `English` and `tmpdir` — and it sets the colour gate
(`lib/wile.rb:21-23`: colour off unless stdout is a tty with
`NO_COLOR` unset-or-empty and `TERM` not `dumb`), which is what
makes requiring the colour library up front safe for piped output.
The autoload-directory
scanning lives in `Wile.autoloads` (`lib/wile/run.rb`), called from
`Run`'s initialize — and each task's file is still required only when
that task is actually dispatched, so `wile help` does not pay for the
machinery of tasks it will never run. At the same time, a few things
are loaded eagerly because every path needs them: the colour library
is required up front because error and help output use it throughout,
and the task registry itself has to exist before dispatch can happen.
A pure rule — "always lazy" or "always eager" — would be simpler to
state and worse in both directions.

## Size against maintainability

"Size" here means more than lines of code. It means everything the
program drags along: its own files, its memory at rest, and every
outside library it depends on. Each of those can be traded against
the work of maintaining the equivalent code by hand.

Taking a library keeps your own codebase small. Somebody else has
already written the argument parser, the terminal colouring, the
diff colourizer, and — more importantly — somebody else is still
maintaining them. The price is paid elsewhere: in the supply chain
you now trust, in the time spent resolving and upgrading those
dependencies across language versions, and in the day a dependency's
behaviour changes underneath you and your code must change with it.

Writing it yourself keeps the outside footprint at zero, but the
footprint does not disappear, it moves inside. Every line of parsing,
escaping, and formatting is now yours to understand, test, and fix,
forever. That is a fair price when the thing being written is small,
stable, and central to what the program is — and a bad price when it
is a large, fiddly, peripheral concern that a well-kept library
already handles.

Fluffy's rule of thumb for Wile: buy the parts that are not Wile's
job, and build the parts that are. Argument parsing and terminal colour are not the job; diff colouring was bought (via `colordiff`) until `15dff42` retired it in favour of system GNU `diff` under Wile's own colour gate; task dispatch, template
alignment, and project upkeep are. That is why the runtime
dependencies include `help_parser`, `colorize`, and `colora`, while
the machinery that makes Wile Wile stays in its own code, where its
own tests and its own readers can see it whole.

## How to make the call

When a change pushes on one leg of the triangle, Fluffy would ask,
in this order:

1. **Which budget is actually under pressure?** Name the concrete
   complaint: a user waiting, a memory limit, a reader who cannot
   follow the code. A trade made for a theoretical pressure is a
   cost paid for nothing.
2. **Who pays, and when?** A cost paid once at startup is not the
   same as a cost paid on every edit. Maintainability is paid on
   every edit, forever, which is why it is the default leg to
   protect — and why a speed or size win has to be real, not
   merely measurable, to override it.
3. **Can the compromise be isolated?** If the fast or compact way
   can live behind one interface, with its cost stated in a comment
   or a page like this one, the rest of the program keeps its plain
   shape. If it cannot be isolated, its true cost is the whole
   codebase adopting its style.
4. **Will this still be the right settlement if the program's shape
   changes?** A design that is right for a shell tool may be wrong
   the day the tool grows a long-running mode, and a dependency that
   is cheap today may be expensive the day it stops being
   maintained. Record the reason for the settlement, not just the
   settlement, so the next reader can tell when the reason has
   expired.

## Checklist

Before accepting a trade, answer:

- What exactly gets faster, smaller, or clearer — and by whose
  measurement?
- What gets harder, bigger, or slower in exchange, and for whom?
- Is the compromise contained behind one boundary, or does it leak
  into how the rest of the code is written?
- If a future reader "cleaned up" this compromise, what would break
  first — and does the code say so?

If an answer is "I don't know", the trade is not ready. Measure it,
contain it, or leave the code the plain way and let a real complaint
decide.

See also [[DRY and SRP|DRY-and-SRP]] for how shared knowledge and
single responsibilities interact with these same pressures, and
[[Tasks]] for the task files whose loading this page describes.
