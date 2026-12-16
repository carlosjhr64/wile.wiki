# Options Dictionary

`bin/wile`'s HELP text is the options dictionary: the `Options:`
block in the HELP text, and the `Types:` block after it. Companion
to [[Wile Sysexits|Wile-Sysexits]] and [[Colors]]: exit codes say
*what happened*, colors say *how urgently to look at it*, and options
say *how to ask* — and, like the other two, this vocabulary is small
on purpose.

**Not to be confused with [[wile dictionary|wile-dictionary]].** That
page is about the `wile dictionary` *task*, which checks project
words against the `.dictionary` word list. This page is about the
*options* dictionary: the `Options:` block in `bin/wile`'s HELP text.
Same word, different dictionary. The in-repo term for this block is
already "options dictionary", so this page keeps that name rather
than coining a new one.

**Terminology:** this page uses allow-list, deny-list, and Reserved.
An **allow-list** entry is permitted: an option the parser recognizes
(the global allow-list, `bin/wile`'s HELP block) or an option a task
accepts (that task's allow-list, its `*_USAGE` `Set`). A **deny-list**
entry is forbidden: a short-letter pairing that must never be used
for that long name (for example, `-f` for format, `-c` for config,
`-r` for recursive, `-v` for verbose). **Reserved** is a status, not
a list: an option on the global allow-list that no task accepts yet.
An allow-list entry does **not** mean the flag is being used — that
is exactly what Reserved records. Allow and deny are the verbs
themselves, so they need no other vocabulary to be understood.
[[Colors]] defines green as pass and red as failure, not allow and
deny, so color terms would have been a metaphor stretched over a
permission, not the permission itself.

## What the Dictionary is

`bin/wile`'s HELP text is not just documentation. It is the
specification that `help_parser` parses, and it is therefore an
allow-list with a deny-list behind it:

1. **Parse allow-list (`bin/wile`).** An option not listed there
   does not parse at all. `wile list --verbose` prints
   `Unrecognized: verbose` and exits 64, because `--verbose` is
   not in the block — even though `--verbose` is arguably the most
   common long flag in Linux
   (see [[Options in Other Tools|Options-in-Other-Tools]]).
   Adding a flag to `bin/wile` is what makes it *parseable*; it puts
   the flag on the global allow-list as Reserved, it does not make
   it *available*.
2. **Per-task allow-list (each task's `*_USAGE` `Set`).** A task
   accepts only the options in its own `Set`. A flag that parses
   globally but is not in the task's `Set` is a usage error.
   `wile list --quiet` prints the `list` task's help block as a
   `UsageError` and exits 64, because `list`'s `Set` is only
   `['format']` — even though `--quiet` is in `bin/wile`. When a
   task opts in to a Reserved flag, that flag joins that task's
   allow-list. So `wile --help` lists the global allow-list, and
   `wile help <task>` lists what that task actually accepts. The
   HELP block is the parseable pool; the task header is the
   availability.

That distinction is the whole reason this page exists. A reader who
treats `wile --help` as "flags I can use with any task" will be
misled forty-four times over (see *The dictionary*), and a future
task author who picks a new flag without checking this page will
collide with a short letter that already means something else —
inside Wile, outside Wile, or both.

## The dictionary

`bin/wile`'s HELP block, in order, with the descriptions as written
there:

```
Options:
  -h --help	Show help summary
  -v --version	Show version number
  -a --all	Apply to all targets
  --batch	Run in non-interactive batch mode
  -c --check	Run in check-only mode
  -d --dump	Dump internal structure or data
  -f --force	Force execution without safety checks
  --format=WORD	Output format
  -l --list	List items
  --name=WORD	Filter or match by name
  --only=CSV	Select only specified items
  -q --quiet	Suppress non-essential output
  -r --raw	Raw / unformatted output
  -s --strict	Enable strict mode
  -t --trace	Trace execution
  -y --yes	Assume yes to confirmation prompts

Reserved flags for custom tasks:

  --archive	Archive mode; preserve file attributes and permissions
  --backup	Make backup before removal or overwrite
  --clean	Remove build artifacts and temporary files
  --color=WHEN	Control colored output (always, auto, never)
  --config=FILE	Configuration file path
  --context=INTEGER	Number of lines of context to display
  --count	Print count of matching items instead of contents
  --delete	Delete extraneous or target files
  --dereference	Follow symbolic links
  --detailed	Display detailed output
  --diff	Show differences between files or states
  --directory=FILE	Change to directory before operating
  --encoding=WORD	Character encoding to use
  --exclude=PATTERN	Exclude files or paths matching pattern
  --follow	Output appended data as file grows
  --git	Operate on git-tracked files
  --header	Display or include header line
  --icase	Ignore case distinctions in patterns or text
  --include=PATTERN	Include only files or paths matching pattern
  -i --interactive	Prompt before overwrite or action
  --interval=DECIMAL	Time to wait between repetitions
  --jobs=INTEGER	Number of concurrent jobs or tasks
  --limit=INTEGER	Limit the number of results or records
  --linenumber	Print line number with output lines
  --logfile=FILE	Path to log file
  --maxdepth=INTEGER	Descend at most INTEGER directory levels
  --mode=MODE	File permission mode (octal or symbolic)
  --nocache	Bypass cache and fetch fresh data
  --output=FILE	Write output to file
  -p --parents	Create intermediate parent directories as needed
  --port=INTEGER	Port number to connect or listen to
  --preserve=ATTRS	Preserve specified file attributes
  --readable	Print human readable output
  -R --recursive	Operate recursively on directories
  --remote=URL	Remote repository or server address
  --reverse	Reverse sorting order of results
  --simulate	Simulate execution without making changes
  --sort=WORD	Sort output by specified key or field
  --status	Display operational status or summary
  --sync	Synchronize data to storage before exiting
  --tag=WORD	Tag name or label to apply or filter by
  --target=FILE	Target file, directory, or architecture
  --timeout=DECIMAL	Maximum time to wait before timing out
  --user=USER	Run as or filter by user

Types:
  WORD      /\A[\w-]+\z/
  CSV       /\A[\w-]+(,[\w-]+)*\z/
  FILE      /\A(\/?[\w.][\w.-]*)+\/?\z/
  ATTRS     /\A[a-zA-Z]+(,[a-zA-Z]+)*\z/
  MODE      /\A[0-7]{3,4}\z/
  INTEGER   /\A\d+\z/
  DECIMAL   /\A\d+(\.\d+)?\z/
  PATTERN   /\A\S+\z/
  USER      /\A([a-zA-Z_])[\w-]*\z/
  WHEN      /\A(always|auto|never)\z/
  URL       /\A([a-zA-Z]+:\/\/\S+|[\w.-]+@\S+)\z/
```

Help and version come first, out of alphabetical order, because
`help_parser` treats them specially (`VSN = %w[v version]`,
`HLP = %w[h help]` in its constants). The rest are alphabetical by long
name. That ordering is a rule to keep: a new flag slots in alphabetically
by its long name, and help/version never move.

Only fourteen long names are actually accepted by any task today
(verified by reading every task's `*_USAGE` `Set`):

| Long name | Accepted by | Wile meaning today |
| --- | --- | --- |
| `all` | `gemcheck`, `oscheck`, `review` | Apply to all targets (`gemcheck --all` searches every rbenv Ruby; `review --all` auto-advances) |
| `batch` | `test` | Run in non-interactive batch mode (`test --batch` runs suites in parallel worker threads) |
| `check` | `dictionary`, `lexicon` | Boolean check-only |
| `dump` | `content`, `gemfile` | Dump internal structure or data (`content --dump` prints the AST; `gemfile --dump` prints the generated Gemfile instead of writing it) |
| `force` | `build`, `install`, `update`, `cp` | Bypass the clean-git gate / overwrite |
| `format` | `list` | Output format (`list --format=dictionary`, `--format=name`) |
| `list` | `nvim`, `test` | Print the list instead of doing the thing |
| `name` | `methods` | Filter by list name (`--name=undefined`) |
| `only` | `review` | Select only specified items (`--only=CSV`) |
| `quiet` | `test` | Fault-only output (`test --quiet`) |
| `raw` | `content`, `tc` | Simple, unformatted output |
| `strict` | `review` | Strict checks mode |
| `trace` | `cp` | Trace the cache copy (`Cache.new(trace:)`) |
| `yes` | `dictionary`, `lexicon` | Assume yes to confirmation prompts |

The other forty-four appear in no built-in task's `Set` and are read
by no code in `lib/`. They are a Reserved pool, listed in the
Reserved section of the HELP block above: `config`, `detailed`,
`output`, and `simulate` plus forty further flags for custom
tasks (`archive`, `backup`, `clean`, `color`, `context`,
`count`, `delete`, `dereference`, `diff`, `directory`,
`encoding`, `exclude`, `follow`, `git`, `header`, `icase`,
`include`, `interactive`, `interval`, `jobs`, `limit`,
`linenumber`, `logfile`, `maxdepth`, `mode`, `nocache`,
`parents`, `port`, `preserve`, `readable`, `recursive`,
`remote`, `reverse`, `sort`, `status`, `sync`, `tag`, `target`,
`timeout`, `user`). They are Reserved in the same sense as
before: on the global allow-list, parseable, but not accepted
by any task yet — which is what an allow-list entry means. It
does not mean they are being used. HELP itself carries no
per-flag "(Reserved)" marking — the Reserved flags live under
their own section heading instead — and this page is the
reserve record. A HELP-block change is a synchronized edit:
`bin/wile`, `man/wile.md`, `man/wile.1`, and README's console
block (which is generated from `wile --help` by `wile update
README`, so it follows from the `bin/wile` change rather than
being edited by hand). A HELP-block change that lands in only
one of those places is an incomplete adoption.

## Principles

1. **The long name is canonical; the short is a mnemonic alias.**
   Documentation, scripts, and task help should prefer the long name
   (`--force`, not `-f`), because the long name is the part that
   survives across tools. A short is justified only when the long
   name's initial (or a well-known letter, like `-q` for quiet) is
   free *and* means the same thing in the tools Wile users already
   type. If either condition fails, the flag is long-only.
2. **One flag, one meaning, everywhere in Wile.** A flag that means
   one thing in `content` and another in `review` is a bug in the
   dictionary, not a local convenience. This is the same discipline
   as the Colors vocabulary (one meaning per color) and the Sysexits
   vocabulary (one code per cause), applied to names.
3. **Short letters are scarce; spend them only on frequent flags.**
   Wile has 26 letters and a growing task list. A flag used by one
   task, rarely, does not earn a short — it earns a long name and a
   place in the reserve pool. A short is earned by frequency across
   tasks (like `force`, used by four) or by an outside consensus so
   strong that *not* having the short surprises the user (like `-q`
   for quiet, `-o` for output).
4. **Never reuse a contested short for a different long.** Once `-f`
   is force, it is never file or format in Wile, in any task, for any
   reason. Once `-c` is check, it is never config. Once `-r` is raw,
   it is never recursive or reverse. The collision table in
   [[Options in Other Tools|Options-in-Other-Tools]] is the
   deny-list; a new flag whose natural short is taken gets a
   different short or, preferably, no short at all.
5. **Valued flags take `=`, and their type is part of the definition.**
   In Wile, valued long flags are written `--name=WORD`,
   `--config=FILE`, `--format=WORD`, `--output=FILE`, `--only=CSV`
   — with `=`, never with a space. This is `help_parser`'s syntax: a long
   argument containing `=` splits into key and value; without `=`
   it is boolean `true` and the next word is a positional argument.
   `wile methods --name undefined` fails usage ("Please match
   usage"), while `--name=undefined` is the form the task expects.
   GNU tools accept both `--opt value` and `--opt=value`; Wile
   accepts only the second, and that divergence must be documented
   in task help, not discovered by trial. The `Types:` block
   (`WORD`, `CSV`, `FILE`, `ATTRS`, `MODE`, `INTEGER`, `DECIMAL`,
   `PATTERN`, `USER`, `WHEN`, `URL`) is part of each valued flag's
   definition, not decoration: `--name` takes a `WORD`, `--output`
   takes a `FILE`, `--only` takes a `CSV`, and a value that fails
   its pattern is a usage error. `WORD` is `/^[\w-]+$/`, so
   kebab-case values (`--format=json-pretty`, `--name=foo-bar`)
   parse. And valued flags are long-only by parser necessity, not
   just by choice: in `help_parser`, short options never consume a
   following argument, so a short-valued flag cannot be spelled in
   Wile at all.
6. **Boolean flags are boolean; valued flags are valued; do not mix.**
   A flag is one or the other, in every task that accepts it. There
   is no exception left: `check` is boolean everywhere, and the
   valued selection that `review` used to take through `check` now
   has its own valued flag, `--only`. In particular, a boolean
   flag never gains an optional `=value` in one task while staying
   boolean in another.
7. **The HELP block is the global allow-list; the task `Set` is
   the availability.** Adding a flag to `bin/wile` puts it on the
   global allow-list as Reserved: parseable everywhere, usable nowhere
   until a task opts in, at which point it joins that task's
   allow-list. Removing a flag from `bin/wile` makes it unparseable
   everywhere, even for a task whose `Set` still names it. Both edits
   are therefore dictionary edits and belong in this page, not silent
   one-line changes to `bin/wile`.
8. **Syntax shared with the outside world is shared exactly.**
   Bundled shorts, `--` ending option parsing, and `-` as a
   non-option argument all work in Wile because `help_parser`
   implements them (short bundles split into single letters, `--`
   and a lone `-` stop option parsing). Wile should not invent a
   second syntax for valued flags, negation (`--no-...` except where
   a tool already defines it, like reek/rubocop's `--[no-]color`),
   or abbreviation (GNU allows unique long abbreviations;
   `help_parser` does not, and Wile should not promise what its
   parser does not do).

## The live flags

- `-h --help` — Show help summary. Global, via `help_parser`. Never
  reused.
- `-v --version` — Show version number. Global, via `help_parser`.
  Never reused for verbose. The `-v` collision is the worst in the
  survey: verbose in `cp`, `rm`, `tar`, `curl`, and cucumber,
  version in `git` (global), `diff`, `reek`, and `rubocop`.
  `help_parser` and the git-global precedent fix `-v` = version
  here.
- `-a --all` — Apply to all targets. `gemcheck`, `oscheck`, and
  `review`. `gemcheck --all` searches every installed rbenv Ruby
  instead of just the previous one; `review --all` auto-advances
  through passing files and drives review's auto mode. It matches
  the `ls`/`du`/`git add` family, which is the right family for
  "apply to all targets". It must never become archive mode.
- `--batch` — Run in non-interactive batch mode. `test` only. Runs
  the test suites in parallel worker threads instead of one at a
  time. Long-only; it has no short, and none is proposed.
- `-c --check` — Run in check-only mode. Used by `dictionary` and
  `lexicon` as pure check-only (report the diff, exit 1 on mismatch,
  never prompt). `review` no longer takes it at all — `wile review
  --check` is a `UsageError`, exit 64. Selection moved to its own
  valued flag, `--only`, and non-interactive execution moved to
  `--all`, so `check` is now strictly boolean check-only across all
  tasks. The `-c` collision is why `--config` has no short:
  rubocop and reek — the two tools `wile review` shells out to —
  both use `-c` for config, so a Wile user typing `-c` for config
  would be *right* by those tools and wrong by Wile. Keep `-c` =
  check, keep `--config` long-only, forever.
- `-d --dump` — Dump internal structure or data. `content` and
  `gemfile`. Wile-specific short, kept because `content --dump` is
  established and because `-d` for debug/dry-run is not a Wile
  meaning. Cucumber's `-d` = dry-run is the live trap for a Wile
  user who also runs features: in Wile, `-d` dumps internal
  structure or data, it does not preview anything.
- `-f --force` — Force execution without safety checks. `build`,
  `install`, `update`, `cp`. The flagship short: four tasks, one
  meaning, matching the `cp`/`mv`/`rm` family. The most overloaded
  letter surveyed. Wile may never use `-f` for file or format.
- `--format=WORD` — Output format. `list` only
  (`list --format=dictionary`, `--format=name`). Long-only,
  because `-f` is force. `--format` is `-f` in rubocop, reek, and
  cucumber — all three tools Wile shells out to or alongside —
  and Wile cannot follow them.
- `-l --list` — List items. `test` (print the test files instead of
  running them) and `nvim` (print files instead of spawning the
  editor). One meaning, loosely: "print the list instead of doing
  the thing".
  Note the `ls -l` trap: a user who expects long format from `-l`
  will get list mode. The long name `--list` carries the meaning;
  the short is a convenience, not the definition.
- `--name=WORD` — Filter or match by name. `methods` only
  (`--name=list-name`, filtering the undefined/unused/independent/
  isolate/shared/reused lists). Long-only, because `-n` is dry-run,
  line-number, and no-clobber elsewhere.
- `--only=CSV` — Select only specified items. `review` only
  (`wile review --only=content,rubocop`). Long-only, like every
  valued flag in Wile (a short cannot take a value in
  `help_parser`). Its type is `CSV /^[\w-]+(,[\w-]+)*$/`, parsed by
  `HelpParser.csv(:only)` into an Array of strings (or `nil` when
  omitted); a value with spaces, like `--only="reek, rubocop"`,
  fails that pattern and exits 64, the strip in the csv macro does
  not rescue it. In `review` it selects a subset of
  `AVAILABLE_CHECKS` (`content`, `order`, `reek`, `rubocop`),
  validated with "Unknown checks:" otherwise. It no longer switches
  review to auto mode — `--all` does that now
  (see [[wile review|wile-review]]).
- `-q --quiet` — Suppress non-essential output. `test` only
  (`test --quiet`, fault-only output). The strongest short
  consensus in the survey. The `--silent` synonym is an open
  question (see *Decisions*).
- `-r --raw` — Raw / unformatted output. `content` and `tc`. A Wile
  coinage with no outside precedent: no surveyed tool uses `-r` for
  raw. It is kept but contained — "raw" here means *simple* output
  (the task's own wording is "simple output"), not byte-raw output,
  and it must never be extended to mean recursive or reverse. That
  forbids `-r` for recursive in Wile, which must be `-R` if it ever
  arrives.
- `-s --strict` — Enable strict mode. `review` only. Wile-specific,
  kept because `review --strict` (which passes `--config
  .reek-strict.yml` / `.rubocop-strict.yml` to the tools) is
  established. No outside consensus is claimed for it.
- `-t --trace` — Trace execution. `cp` only (`Cache` trace lines).
  Wile-specific, kept. No consensus at all for `-t` out there. If
  Wile ever gains a `--debug` flag, it must be long-only: `-d` is
  dump.
- `-y --yes` — Assume yes to confirmation prompts. `dictionary`
  and `lexicon` (the update prompt is skipped when `--yes` is
  given). The package-manager spelling, and the natural counterpart
  to Wile's existing prompts. The `diff -y` collision (side-by-side)
  is irrelevant in Wile, which has no side-by-side mode — but it is
  why `-y` must never be reused for one.

## Reserved

These forty-four are in `bin/wile` today and in no built-in task's
`Set`.
All forty-four are recorded honestly as Reserved, meaning
"parseable, not yet usable anywhere" (and being on the allow-list
does not mean being used). Four of them are the named pool —
`config`, `detailed`, `output`, `simulate`:

- `--config=FILE` — Configuration file path. Reserved. Long-only,
  because `-c` is check (see `--check` above). Note the trap inside
  Wile itself: `review --strict` already passes `--config` *to reek
  and rubocop* as a subprocess flag; a future Wile-level `--config`
  must not be confused with those subprocess configs, and its
  description will need to say which config it is.
- `--detailed` — Display detailed output. Reserved. Long-only, never
  `-v` (`-v` is version). `--verbose` would set `$VERBOSE` in
  `help_parser` (`$VERBOSE = true` when the `verbose` key is true),
  which is Ruby VM warning mode (`ruby -w`) — flooding stderr with
  warnings on loose gem syntax, circular requires, and
  uninitialized instance variables. `--detailed` gives tasks a
  granular-detail flag without that flood. The general "more detail"
  flag, distinct from `--trace` (execution tracing for `cp`):
  detailed is more of the same output, trace is tracing.
- `--output=FILE` — Write output to file. Reserved. Long-only: in
  `help_parser`, short options are strictly boolean — every
  character after a single `-` becomes an independent boolean flag,
  so `-o file` sets `o: true` and treats `file` as positional, and
  `-o=file` is a duplicate-key error. A valued flag therefore cannot
  take a short in Wile. The long name is the GNU recommendation and
  the curl/sort/cucumber spelling, and it is the right name for
  "write this report to a file instead of stdout" wherever Wile
  eventually needs it (a `gemfile` output, an `order` dump, a
  `list` capture).
- `--simulate` — Simulate execution without making changes.
  Reserved. Long-only, never `-n` (`-n` is dry-run, line-number,
  and no-clobber elsewhere). `--dry-run` fails `help_parser`'s
  option-spec rule: specs are validated with `\w+`, and Ruby `\w`
  is `[a-zA-Z0-9_]`, so it rejects hyphens (`Unrecognized option
  spec: --dry-run`, exit 78). `--simulate` is standard Unix
  terminology, clean, long-only. Distinct from `--check`: check
  reports pass/fail, simulate shows the would-be actions. The
  natural tasks are `cp` (show the copies), `update` (show the
  README/gemspec diff without writing), and `build` / `install`
  (show the commands).

The forty custom-task flags (`archive` through `user`, as listed
in *The dictionary*) carry their descriptions in `bin/wile`
itself and need no prose here: they are names a custom task may
claim, with the short-letter rules of the survey applying to any
short they take (`-R` for recursive, `-i` for interactive, `-p`
for parents — the three shorts in the pool — are already assigned
by it, and the rest are long-only). A custom task that opts in to
one of them moves it from Reserved to live, and this page's tables
gain a row at that point, as `all`, `batch`, `format`, `quiet`,
and `yes` gained theirs.

## Deliberately not added

So that the Reserved pool is not read as "everything common goes in":

- `--recursive` / `-R` — In the HELP block as Reserved, accepted by
  no task. The long name is consensus (`cp`, `rm`, `grep`, `diff`,
  `rsync`), and `-R` is the only safe short (because `-r` is raw),
  but no Wile task needs an optional-recursion flag: Wile's file
  walks (`Project.rbfiles`, `Cache` copies, `compare`) are recursive
  by design, not by option. Recorded here as the reserve entry to
  reach for *if* a task ever gains a non-recursive mode — with `-R`,
  never `-r`.
- `--interactive` / `-i` — In the HELP block as Reserved, accepted by
  no task. The `cp`/`mv`/`rm`/`ln` consensus (`-i` = prompt before
  overwrite) does not fit Wile, whose prompts are already the
  default where they exist; an `--interactive` flag that changed
  nothing would be decoration. If Wile ever gains a non-interactive
  default, `--interactive` (with `-i`) is the name to use — until
  then, `--yes` is the confirmation flag, and it points the other
  way.
- `--silent` as a synonym for `--quiet` — Not added yet. GNU's
  table says every `--quiet` should accept `--silent`, and
  `sed`/`grep`/`head`/`tail` do. But in `help_parser`, a synonym
  is a second key a task must check (`options.quiet?` *or*
  `options.silent?`), which is plumbing cost for a synonym no Wile
  task needs today. See *Decisions*.
- `--color` / `--no-color` — `--color=WHEN` is in the HELP block as
  Reserved; `--no-color` is not in the block at all. Color switching
  belongs to the Colors page. If a global `--color` / `--no-color`
  flag lands, it belongs in this dictionary as a live flag,
  long-only (no short: `-c` is check). Until then, color has no live
  flag in Wile, and this page does not pre-decide that question.
- `--force` synonyms, `--yes` synonyms (`--assume-yes` from
  apt-get), `--check` synonyms — Not added. One spelling per
  meaning, per principle 2. Apt's `--assume-yes` is recorded only
  so a future author does not add it as a second way to say yes.
- Single-letter flags for task-specific concepts (`-b` for bump
  type, `-g` for git, and the like) — Not added. Task-specific
  selectors are positional arguments in Wile (`wile bump major`,
  `wile update gemspec`, `wile order file dump`), not flags, and
  the dictionary should stay a vocabulary of *cross-task* modifiers,
  not a second argument list.

## Decisions

1. **HELP stays clean.** The HELP text in `bin/wile` is the parser's
   global allow-list. Adding "(Reserved)" clutters user-facing help
   and causes churn whenever a task adopts a flag. The wiki tracks
   reserve status. HELP is just an allow-list; an allow-list entry
   does not mean the flag is being used.
2. **`check` is split.** `-c --check` remains strictly boolean
   check-only across all tasks. `review` selects with `--only=CSV`
   and runs non-interactively with `--all`; it does not take
   `--check`.
3. **`--silent`: open.** Deferred until a task adopts `--quiet`, to
   avoid premature plumbing in `help_parser` before any task needs
   the synonym. `test` has now adopted `--quiet`, so the question
   is live again — it is not decided here.
4. **No `-n` for simulation.** Keep `--simulate` long-only, avoiding
   `-n` collisions with line-numbering and numeric sorting in
   standard Unix tools.
5. **No task needed before HELP.** A flag may enter `bin/wile` as
   an allow-list entry before any task accepts it — HELP is a pool,
   not a live list, and being in the pool does not mean being used.
6. **`--color` / `--no-color`: both, when it lands.** When global
   color switching lands, it will be added to `bin/wile` as
   long-only, with semantics governed by [[Colors]]. Still open.

## Keeping an eye on options

The same standing practice as for color: a flag is a promise to
every future user who guesses it, so every new or changed option
in Wile — a task flag, a bootstrap flag, a `tc_*` runner flag —
gets checked against this page before it lands, in reviews as
well as in implementation. The check is short, and it is the same
every time:

1. **Is the long name the consensus spelling?** If Linux already
   has a name for this idea (`--quiet`, `--force`, `--output`),
   Wile uses that spelling, not a synonym — unless `help_parser`
   forces a different one, as it did for `--detailed` (not
   `--verbose`, which sets `$VERBOSE`) and `--simulate` (not
   `--dry-run`, which fails the `\w+` spec rule). A new name
   needs a reason written down, not just a preference.
2. **Is the short earned, and is it free for this meaning?**
   Check [[Options in Other Tools|Options-in-Other-Tools]], not
   just the current HELP block: a short that means something else
   in `cp`, `git`, rubocop, reek, or cucumber is not free, even if
   it is free in Wile today.
3. **One flag, one meaning, one value-type?** If the flag already
   exists in Wile, the new use takes its existing meaning and
   type (boolean or valued, `WORD` or `FILE`). If it needs a
   different meaning or type, it needs a different name — see
   `check`.
4. **Allow, deny, or Reserved?** If no task opts in yet, the flag
   is Reserved in this page. HELP itself stays clean by decision 1:
   this page, not the HELP text, is the reserve record. An
   allow-list entry is not a claim that the flag is used.
5. **Does the task help say so?** `wile help <task>` is where a
   user learns a flag is available for *that* task. A flag that
   lands in `bin/wile` without landing in any task's `Set` and
   header block is not yet a feature, and a flag in a task's
   `Set` without a header line is not yet documented.
6. **Is it Wile's flag to define?** Subprocess flags (reek's
   `--config`, rubocop's `--format`, cucumber's `--dry-run`) are
   those tools' flags, not Wile's, even when Wile passes them
   through (as `review --strict` does for `--config`). Wile's
   dictionary does not redefine them, and a Wile flag with the
   same name must not be confused with them — which is one
   reason Wile's own dry-run spelling is `--simulate`, not
   cucumber's `--dry-run`.

A review finding that is only "this flag is new" is incomplete
without saying which row of the dictionary it is (or should be),
whether it is allow-list, deny-list, or Reserved, and what its
short-letter collision check found. That is what "keeping an eye
on it" means in practice.

## Sources

- `bin/wile` (HELP block), every task's `*_USAGE` `Set` in
  `lib/wile/tasks/`, `lib/wile/autoloads/options_dictionary.rb`
  (the sixty long names, verified against the HELP block),
  `lib/wile/usage.rb` (the `Set` allow-list check), and
  `help_parser` 10.0.261206 (short bundling, `=` values, and `--`
  handling; the `\w+` spec rule; the `$VERBOSE` coupling; the
  `csv` macro, split on `,` with `:strip`).
- [[Options in Other Tools|Options-in-Other-Tools]] for the
  standards (POSIX.1-2024, GNU Coding Standards) and the
  surveyed tools' `--help` output behind the collision table.
