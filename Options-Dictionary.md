# Options Dictionary

**Status: prescriptive proposal** — written by Fluffy, 2026-10-30, for Carlos to
adopt, amend, or reject. Nothing here describes current behaviour except where
a row is marked *Today*; today `bin/wile`'s HELP block already is the parser's
allow-list (see *What the Dictionary is* below), but its entries are not all
in use, and three of its long names have meanings outside Wile that pull
against Wile's short letters. Anchored to wile `2fe7379` (the commit that
unified the option descriptions across `bin/wile`, README, and `man/`).
**Revised 2026-10-31:** at Carlos's direction, the page first adopted
green-list, gray-list, and red-list terminology, then the same day
superseded it with allow-list and deny-list (see the terminology note
below): [[Colors]] defines green as pass and red as failure, not
allow and deny, so allow-list/deny-list is the more specific meaning.
The dictionary contents and open questions are unchanged by either
revision.
Companion to [[Wile Sysexits|Wile-Sysexits]] and [[Colors]]: exit codes say
*what happened*, colors say *how urgently to look at it*, and options say
*how to ask* — and, like the other two, this vocabulary is small on purpose.

**Not to be confused with [[wile dictionary|wile-dictionary]].** That page is
about the `wile dictionary` *task*, which checks project words against the
`.dictionary` word list. This page is about the *options* dictionary: the
`Options:` block in `bin/wile`'s HELP text. Same word, different dictionary.
The in-repo term for this block is already "options dictionary" — the commit
that added `-a`, `--format`, `--output`, `-q`, and `-y` to it is titled
"Expand and sort options dictionary in bin/wile" (`fec56d9`) — so this page
keeps that name rather than coining a new one.

**Terminology, adopted 2026-10-31:** this page uses allow-list,
deny-list, and Reserved. An **allow-list** entry is permitted: an
option the parser recognizes (the global allow-list, `bin/wile`'s
HELP block) or an option a task accepts (that task's allow-list, its
`*_USAGE` `Set`). A **deny-list** entry is forbidden: a short-letter
pairing that must never be used for that long name (for example, `-f`
for format, `-c` for config, `-r` for recursive, `-v` for verbose).
**Reserved** is a status, not a list: an option on the global
allow-list that no task accepts yet. Allow and deny are the verbs
themselves, so they need no other vocabulary to be understood — which
is why they supersede the green-list/gray-list/red-list wording this
page briefly used the same day. [[Colors]] defines green as pass and
red as failure, not allow and deny (and red in `compare` is drift
with exit 0, not failure at all), so the color terms would have been
a metaphor stretched over a permission, not the permission itself.

## What the Dictionary is

`bin/wile`'s HELP text is not just documentation. It is the specification
that `help_parser` parses, and it is therefore an allow-list with a
deny-list behind it, all verified at `2fe7379`:

1. **Parse allow-list (`bin/wile`).** An option
   not listed there does not parse at all. Verified: `wile list
   --verbose` prints `Unrecognized: verbose` and exits 64, because
   `--verbose` is not in the block — even though `--verbose` is
   arguably the most common long flag in Linux (see below). Adding a
   flag to `bin/wile` is what makes it *parseable*; it puts the flag
   on the global allow-list as Reserved, it does not make it *available*.
2. **Per-task allow-list (each task's `*_USAGE` `Set`).** A task accepts
   only the options in its own `Set`. A flag that parses globally but is
   not in the task's `Set` is a usage error. Verified: `wile list --quiet`
   prints the `list` task's help block as a `UsageError` and exits 64,
   because `list`'s `Set` is only `['list']` — even though `--quiet` is
   in `bin/wile`. When a task opts in to a Reserved flag, that flag
   joins that task's allow-list. So `wile --help` lists the global
   allow-list, and `wile help <task>` lists what
   that task actually accepts. The HELP block is the parseable pool;
   the task header is the availability.

That distinction is the whole reason this page exists. A reader who treats
`wile --help` as "flags I can use with any task" will be misled six times
over (see *Today's dictionary*), and a future task author who picks a new
flag without checking this page will collide with a short letter that
already means something else — inside Wile, outside Wile, or both.

### Today's dictionary

At `2fe7379`, `bin/wile:13-28`, in order, with the descriptions as written
there:

```
-h --help	Show help summary
-v --version	Show version number
-a --all	Apply to all targets
-c --check	Check-only mode
--config=FILE	Configuration file path
-d --dump	Dump internal structure or AST
-f --force	Force execution, bypassing safety gates
--format=WORD	Output format
-l --list	List mode for items
--name=WORD	Filter or specify item by name
--output=FILE	Write output to file
-q --quiet	Suppress non-essential output
-r --raw	Raw / unformatted output
-s --strict	Strict checks mode
-t --trace	Trace execution
-y --yes	Assume yes to confirmation prompts
Types:
  WORD /^\w+$/
  FILE /^(\/?[\w.][\w.-]*)+\/?$/
```

Help and version come first, out of alphabetical order, because
`help_parser` treats them specially (`VSN = %w[v version]`,
`HLP = %w[h help]` in its constants). The rest are alphabetical by long
name. That ordering is a rule to keep: a new flag slots in alphabetically
by its long name, and help/version never move.

Only eight long names are actually accepted by any task today
(verified by reading every task's `*_USAGE` `Set`):

| Long name | Accepted by | Wile meaning today |
| --- | --- | --- |
| `check` | `dictionary`, `lexicon`, `review` | See the `check` note below — not one meaning |
| `dump` | `content` | Dump the AST (`content --dump`) |
| `force` | `build`, `install`, `update`, `cp` | Bypass the clean-git gate / overwrite |
| `list` | `list`, `nvim` | Print the list instead of doing the thing |
| `name` | `smell` | Filter by list name (`--name=undefined`) |
| `raw` | `content` | Simple, unformatted output |
| `strict` | `review` | Strict checks mode |
| `trace` | `cp` | Trace the cache copy (`Cache.new(trace:)`) |

The other six — `all`, `config`, `format`, `output`, `quiet`, `yes` —
appear in no task's `Set` and are read by no code in `lib/`. They are a
Reserved pool, not live flags. `config` is explicitly reserved on that
understanding (it was already in the block before `fec56d9` added the
other five). This page keeps all six in the proposed dictionary, but
labels them *Reserved* throughout, so the pool and the live set are never
again confused. Whether the HELP text itself should say "Reserved" is
open question 1 below — the proposal deliberately does not rewrite
Carlos's `2fe7379` descriptions here, it only records the status.

## How the survey was done

The survey has two halves, and they answer different questions.

**The standards half** asks what the *names* should be. POSIX.1-2024,
Utility Conventions (sections 12.1–12.2), defines the short-option
mechanics: one alphanumeric character after a single `-`, bundleable
(`-la` is `-l -a`), a value attached or separate (`-ofoo` is `-o foo`),
and `--` ending option parsing. POSIX has no long options at all. The GNU
Coding Standards add the long layer on top: every short should have a
long twin, the long spelling of a common idea should be the *same*
spelling in every program ("users should be able to expect the `verbose`
option of any GNU program which has one, to be spelled precisely
`--verbose`"), output files go through `-o` / `--output`, and every
program supports `--help` and `--version`. GNU's Table of Long Options
is the closest thing Linux has to a dictionary, and it is explicitly
incomplete — it records usage, it does not legislate it.

**The `--help` half** asks what the letters actually mean in practice.
Checked on this VM, from the tools' own `--help` / `-h` output:
GNU coreutils 9.4 (`ls`, `cp`, `mv`, `rm`, `mkdir`, `cat`, `sort`, `head`,
`tail`, `du`, `df`, `chmod`, `chown`, `ln`), grep 3.11, diffutils 3.10,
tar 1.35, git 2.43 (global options and `add` / `status` subcommands),
curl 8.5, rsync, `sed`, `wget`, `man`, and Wile's own toolchain —
rubocop 1.92, reek 6.6, cucumber (all via the gemspec versions in
`2fe7379`), plus `bundle`/`gem`. This is a survey of the tools a Wile
user actually types, not a census of Linux. Where a letter's meaning
varies, the page says so and names the tools; where a long name is
stable, the page says that too. The survey's one-line result is in the
next section, and it drives every principle after it.

## The finding: long names converge, short letters do not

Long names are the consensus layer. `--help`, `--version`, `--verbose`,
`--quiet`, `--force`, `--output`, `--format`, `--config`, `--all`,
`--dry-run`, and `--recursive` mean the same thing everywhere they
appear, with at most the kind of local variation a reader expects
(`--output` writes a file, `--format` picks a rendering, `--force`
overrides a guard). A user who guesses the long name guesses right.

Short letters are not a consensus layer. They are a scarce, contested
resource, and the same letter routinely means different things — often
in tools that sit next to each other in one workflow. The survey's
collision table is the evidence; it is also the reason Wile must not
pick shorts by analogy to a single tool:

| Letter | What it means out there (examples) | Wile's assignment | Verdict |
| ---: | --- | --- | --- |
| `-v` | **verbose** in `cp`, `rm`, `mkdir`, `tar`, `curl`, `rsync`, `chmod`, `ln`, `git add`, `git status`, `cucumber`, `wget`; **version** in `git` (global), `diff`, `reek`, `rubocop`, and `help_parser` | `--version` | The worst collision in the table. Keep `-v` = version — `help_parser` and the git-global precedent fix it — and *never* give `--verbose` the `-v` short (see the proposed additions). |
| `-h` | **help** in `git`, `reek`, `rubocop`, `cucumber`; **human-readable** in `ls`, `du`, `df`, `rsync`; **no-filename** in `grep`; **dereference** in `tar`; **human-numeric-sort** in `sort` | `--help` | Safe at the top level because `help_parser` fixes it, and GNU guarantees `--help` even where `-h` is taken. Inside a task, never reuse `-h` for human-readable. |
| `-f` | **force** in `cp`, `mv`, `rm`, `ln`, `git add`; **file** in `grep`, `tar`, `sed`; **format** in `rubocop`, `reek`, `cucumber`; **fail** in `curl`; **filter** in `rsync` | `--force` | The most overloaded letter surveyed. Wile's choice matches the destructive-operation family (`cp`/`mv`/`rm`), which is the right family for Wile's force (bypass a gate, overwrite). Consequence, stated as a rule: Wile may never use `-f` for file or format. |
| `-c` | **config** in `rubocop`, `reek`, `man` (`--config-file`), `git -c name=value`; **check** in `sort` (`--check`) and Wile; **catman** in `man` | `--check` | The reason `--config` has no short in Wile. RuboCop and Reek — the two tools `wile review` shells out to — both use `-c` for config, so a Wile user typing `-c` for config would be *right* by those tools and wrong by Wile. Keep `-c` = check, keep `--config` long-only, forever. |
| `-r` | **recursive** in `cp`, `rm`, `grep`, `diff`, `rsync`; **reverse** in `ls`, `sort`; **append** in `tar`; **require** in `cucumber`; **relative** in `ln` | `--raw` | A Wile coinage with no outside precedent: no surveyed tool uses `-r` for raw. It is kept (see below) but contained — and it forbids `-r` for recursive in Wile, which must be `-R` if it ever arrives. |
| `-a` | **all** in `ls`, `du`, `df`, `git add`; **archive** in `cp`, `rsync`; **autocorrect** in `rubocop`; **append** in `tar`/`wget` | `--all` | Matches the `ls`/`du` family, which is the right family for "apply to all targets". Consequence: Wile may never use `-a` for archive mode; that would be long-only `--archive` if ever needed. |
| `-l` | **list** in `reek` (list detectors) and Wile; **long format** in `ls`; **link** in `cp`; **files-with-matches** in `grep`; **lint** in `rubocop` | `--list` | Acceptable, but note the `ls -l` trap: a user who expects long format from `-l` will get list mode. The long name `--list` carries the meaning; the short is a convenience, not the definition. |
| `-t` | **list** in `tar`; **todo** in `reek`; **tags** in `cucumber`; **times** in `rsync`; **separator** in `sort`; **sort-by-time** in `ls`; **type** in `df` | `--trace` | No consensus at all. Trace is a Wile-specific diagnostic flag, and `-t` is its short by Wile's choice, not by tradition. Do not read anything universal into it. |
| `-d` | **debug** in `man`, `rubocop`; **dry-run** in `cucumber`; **directory** in `ls`; **dump** in Wile | `--dump` | Wile-specific again. Cucumber's `-d` = dry-run is the live trap for a Wile user who also runs features: in Wile, `-d` dumps an AST, it does not preview anything. |
| `-s` | **silent** in `sed`/`grep` families; **stdin** in `rubocop`; **single-line** in `reek`; **summarize** in `du`; **strict** in Wile | `--strict` | Wile-specific. No outside tool surveyed uses `-s` for strict. |
| `-q` | **quiet** in `grep`, `head`, `tail`, `rsync`, `chmod`, `cucumber`, `wget`; **silent** as its synonym in `sed`, `grep`, `head`, `tail` | `--quiet` (Reserved) | The *strongest* short consensus in the survey. GNU's table adds the rule that every `--quiet` should accept `--silent` as a synonym — an open question for Wile (see below), not a proposal yet, because `help_parser` would need two keys for one meaning. |
| `-y` | **yes** in `apt-get` (`-y` / `--yes`, `--assume-yes`) and the package-manager family; **side-by-side** in `diff`; **fuzzy** in `rsync` | `--yes` (Reserved) | Matches the confirmation family, which is exactly Wile's use (answer the `dictionary` / `lexicon` / `gemcheck` prompts). The `diff -y` collision is irrelevant in Wile, which has no side-by-side mode — but it is why `-y` must never be reused for one. |
| `-n` | **dry-run** in `rsync`, `git add`; **line-number** in `grep`; **numeric-sort** in `sort`; **no-clobber** in `mv`; **no-dereference** in `ln` | *(free)* | Free in Wile, and deliberately left free (see the proposed additions): `-n` is the natural short for `--dry-run` in the rsync/git family, but it is also line-number and no-clobber elsewhere, so the proposal takes the long name first and reserves the short. |
| `-o` | **output** in `sort`, `curl`, `cucumber`, `wget` (`-O` for document); **owner** in `rsync`; **long-without-group** in `ls` | *(free; proposed)* | The output family is the dominant `-o` meaning, and it is GNU's own recommendation (`-o` / `--output`). This is the one short the proposal actually adds (see below). |
| `-i` | **interactive** in `cp`, `mv`, `rm`, `ln`, `git add`; **include** in `curl`; **ignore-case** in `grep`/`diff` | *(free)* | Not proposed. Wile already prompts by default where it prompts at all, so an explicit `--interactive` would currently mean nothing; see *Deliberately not added*. |
| `-R` | **recursive** in `cp`, `rm` (alongside `-r`) | *(free)* | The only safe short for recursive in Wile, *because* `-r` is raw. Reserve candidate only, not in the proposed HELP block (see below). |

Two further collisions are long-only, and therefore safe, but worth
recording because a future author might try to shorten them:

- `--format` is `-f` in rubocop, reek, and cucumber — all three tools
  Wile shells out to or alongside. Wile cannot follow them: `-f` is
  force here. `--format` stays long-only, like `--config` stays
  long-only because `-c` is check. The pattern is general (principle 4).
- `--version` is long-only in cucumber (`-v` there is verbose, and
  `--version` has no short) and in `bundle` (`--verbose` is `-V`,
  verbose-version). Wile's `-v` = version is the *other* resolution of
  the same collision, and it is fixed by `help_parser`, not by choice.
  Either resolution is defensible; mixing them — `-v` for verbose in
  one Wile task and version globally — would not be.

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
   vocabulary (one code per cause), applied to names. The `check`
   split below is the live violation to fix, not a precedent to copy.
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
   it is never recursive or reverse. The collision table above is the
   deny-list; a new flag whose natural short is taken gets a
   different short or, preferably, no short at all.
5. **Valued flags take `=`, and their type is part of the definition.**
   In Wile, valued long flags are written `--name=WORD`,
   `--config=FILE`, `--format=WORD`, `--output=FILE` — with `=`, never
   with a space. This is `help_parser`'s syntax (`parsea.rb`: a long
   argument containing `=` splits into key and value; without `=`
   it is boolean `true` and the next word is a positional argument).
   Verified: `wile smell --name undefined` fails usage ("Please match
   usage"), while `--name=undefined` is the form the task expects.
   GNU tools accept both `--opt value` and `--opt=value`; Wile
   accepts only the second, and that divergence must be documented
   in task help, not discovered by trial. The `Types:` block
   (`WORD`, `FILE`) is part of each valued flag's definition, not
   decoration: `--name` takes a `WORD`, `--output` takes a `FILE`,
   and a value that fails its pattern is a usage error.
6. **Boolean flags are boolean; valued flags are valued; do not mix.**
   A flag is one or the other, in every task that accepts it. The
   one exception today is `check` (below), and it is an exception to
   be resolved, not a pattern to extend. In particular, a boolean
   flag never gains an optional `=value` in one task while staying
   boolean in another.
7. **The HELP block is the global allow-list; the task `Set` is
   the availability.** Adding a flag to `bin/wile` puts it on the
   global allow-list as Reserved: parseable everywhere, usable nowhere
   until a task opts in, at which point it joins that task's
   allow-list. Removing a flag from `bin/wile` makes it unparseable
   everywhere, even for a task whose `Set` still names it. Both edits
   are therefore dictionary edits and belong in this page's changelog
   (see *Keeping an eye on options*), not silent one-line changes to
   `bin/wile`.
8. **Syntax shared with the outside world is shared exactly.**
   Bundled shorts, `--` ending option parsing, and `-` as a
   non-option argument all work in Wile because `help_parser`
   implements them (`parsea.rb`: short bundles split into single
   letters, `--` and a lone `-` stop option parsing). Wile should not
   invent a second syntax for valued flags, negation (`--no-...`
   except where a tool already defines it, like reek/rubocop's
   `--[no-]color`), or abbreviation (GNU allows unique long
   abbreviations; `help_parser` does not, and Wile should not
   promise what its parser does not do).

## The proposed dictionary

### Keep, as live

These eight are already in use and already right, with one correction
noted under `check`:

- `-h --help` — Show help summary. Global, via `help_parser`. Never
  reused.
- `-v --version` — Show version number. Global, via `help_parser`.
  Never reused for verbose.
- `-c --check` — Check-only mode, *with the correction in the next
  section*. Used by `dictionary` and `lexicon` as pure check-only
  (report the diff, exit 1 on mismatch, never prompt) and by `review`
  as something else (see below).
- `-d --dump` — Dump internal structure or AST. `content` only.
  Wile-specific short, kept because `content --dump` is established
  and because `-d` for debug/dry-run is not a Wile meaning.
- `-f --force` — Force execution, bypassing safety gates. `build`,
  `install`, `update`, `cp`. The flagship short: four tasks, one
  meaning, matching the `cp`/`mv`/`rm` family.
- `-l --list` — List mode for items. `list` (the `+ task: comment`
  lines) and `nvim` (print files instead of spawning the editor).
  One meaning, loosely: "print the list instead of doing the thing".
- `--name=WORD` — Filter or specify item by name. `smell` only
  (`--name=list-name`, filtering the undefined/unused/independent/
  isolate/shared/reused lists). Long-only, because `-n` is dry-run,
  line-number, and no-clobber elsewhere (see the table).
- `-r --raw` — Raw / unformatted output. `content` only. A Wile
  coinage, kept but contained: "raw" here means *simple* output (the
  task's own wording is "simple output"), not byte-raw output, and
  it must never be extended to mean recursive or reverse.
- `-s --strict` — Strict checks mode. `review` only. Wile-specific,
  kept because `review --strict` (which passes `--config
  .reek-strict.yml` / `.rubocop-strict.yml` to the tools) is
  established. No outside consensus is claimed for it.
- `-t --trace` — Trace execution. `cp` only (`Cache` trace lines).
  Wile-specific, kept. If Wile ever gains a `--debug` flag, it must
  be long-only: `-d` is dump.

### Keep, as Reserved

These six are in `bin/wile` today and in no task's `Set`. The proposal
keeps them in the dictionary — Carlos added five of them in `fec56d9`
as the pool, and dropping them a day later would undo that decision
without a reason — but records them honestly as Reserved, meaning
"parseable, not yet usable anywhere":

- `-a --all` — Apply to all targets. Reserved. Matches `ls`/`du`/`git
  add`. The future use is obvious (a task that today takes a match
  and could take all), and `-a` must never become archive mode.
- `--config=FILE` — Configuration file path. Reserved. Long-only,
  because `-c` is check (see the table). Note the trap inside Wile
  itself: `review --strict` already passes `--config` *to reek and
  rubocop* as a subprocess flag; a future Wile-level `--config`
  must not be confused with those subprocess configs, and its
  description will need to say which config it is.
- `--format=WORD` — Output format. Reserved. Long-only, because `-f`
  is force, even though rubocop, reek, and cucumber all use `-f`
  for format. The most likely first use is a `content` / `order`
  dump format, or a `list` format — but until a task opts in, it is
  a name waiting for a meaning, not a meaning waiting for a task.
- `-o --output=FILE` — Write output to file. Reserved *today*,
  proposed to gain the `-o` short below. Even without the short,
  the long name is the GNU recommendation and the curl/sort/
  cucumber spelling, and it is the right name for "write this
  report to a file instead of stdout" wherever Wile eventually
  needs it (a `gemfile` output, an `order` dump, a `list` capture).
- `-q --quiet` — Suppress non-essential output. Reserved. The
  strongest short consensus in the survey; the first task to need
  "less output" should take it as-is, with the `silent` question
  (below) decided at the same time.
- `-y --yes` — Assume yes to confirmation prompts. Reserved. The
  package-manager spelling, and the natural counterpart to Wile's
  existing prompts (`dictionary` / `lexicon`'s `Update ... (Yes/No)?`
  — which today only accepts an uppercase `Y` — and `gemcheck`'s
  install prompt). The first task to adopt `--yes` should also
  fix those prompts to accept it, so `--yes` is a real bypass and
  not a second, parallel way to say yes.

### Add to the HELP block

Three additions, all as *Reserved* entries in the same sense as the
six above — parseable now, usable when a task opts in — except for
`-o`, which is a short added to an existing entry:

- `--dry-run` (long-only, no short yet) — Show what would happen
  without changing anything. The consensus long name: rsync
  `--dry-run`, `git add --dry-run`, svn `--dry-run`, cucumber
  `--dry-run` (there `-d`, which Wile cannot use). Distinct from
  `--check`: check reports pass/fail, dry-run shows the would-be
  actions. The natural tasks are `cp` (show the copies), `update`
  (show the README/gemspec diff without writing), and `build` /
  `install` (show the commands). The short `-n` is reserved for it
  in the wiki only — rsync and `git add` both use `-n` for dry-run
  — but it is *not* put in the HELP block yet, because `-n` is also
  line-number and no-clobber elsewhere, and a long-only dry-run
  cannot be misread. If dry-run becomes a frequent Wile flag, `-n`
  is the short to add, and this page should record that promotion
  when it happens.
- `--verbose` (long-only, *never* `-v`) — Show more detailed output.
  The missing pair to `--quiet`, and the most glaring absence in
  today's dictionary: every tool Wile shells out to has a verbose
  mode, and Wile has `--trace` (a diagnostic trace for `cp`) but no
  general "more detail" flag. Verbose and trace are different:
  verbose is more of the same output, trace is execution tracing.
  The long-only rule is absolute here: `-v` is version in Wile,
  by `help_parser` and by the git-global precedent, and cucumber
  shows the alternative resolution (there `-v` is verbose and
  `--version` is long-only) — Wile has chosen the other one, and
  must not now choose both. If a task needs verbose output
  urgently, it takes `--verbose`; it does not take `-v`.
- `-o` added to `--output` — `-o --output=FILE`. The one short
  addition, because the outside consensus is unusually clean
  (sort, curl, cucumber) and GNU itself recommends `-o` /
  `--output`, and because `-o` is free in Wile with no competing
  Wile meaning. Adding it now, while `--output` is still Reserved,
  costs nothing and prevents a future author from spending `-o`
  on something else (owner, in rsync, is the only competing
  meaning, and Wile has no owner concept).

### Deliberately not added

So that the Reserved pool is not read as "everything common goes in":

- `--recursive` / `-R` — Not in the proposed HELP block. The long
  name is consensus (`cp`, `rm`, `grep`, `diff`, `rsync`), and `-R`
  is the only safe short (because `-r` is raw), but no Wile task
  needs an optional-recursion flag: Wile's file walks (`Project.rbfiles`,
  `Cache` copies, `compare`) are recursive by design, not by option.
  Recorded here as the reserve entry to reach for *if* a task ever
  gains a non-recursive mode — with `-R`, never `-r`.
- `--interactive` / `-i` — Not added. The `cp`/`mv`/`rm`/`ln`
  consensus (`-i` = prompt before overwrite) does not fit Wile,
  whose prompts are already the default where they exist; an
  `--interactive` flag that changed nothing would be decoration.
  If Wile ever gains a non-interactive default, `--interactive`
  (with `-i`) is the name to use — until then, `--yes` is the
  confirmation flag, and it points the other way.
- `--silent` as a synonym for `--quiet` — Not added yet. GNU's
  table says every `--quiet` should accept `--silent`, and
  `sed`/`grep`/`head`/`tail` do. But in `help_parser`, a synonym
  is a second key a task must check (`options.quiet?` *or*
  `options.silent?`), which is plumbing cost for a synonym no Wile
  task needs today. Decided when the first task adopts `--quiet`
  (open question 3), not before.
- `--color` / `--no-color` — Not added here, because it belongs to
  the Colors page. If Carlos adopts Colors open question 1 (a
  global `--color` / `--no-color` flag), that flag belongs in this
  dictionary, long-only (no short: `-c` is check), and this page
  should gain it then. Until then, color has no flag in Wile, and
  this page does not pre-decide that question.
- `--force` synonyms, `--yes` synonyms (`--assume-yes` from
  apt-get), `--check` synonyms — Not added. One spelling per
  meaning, per principle 2. Apt's `--assume-yes` is recorded only
  so a future author does not add it as a second way to say yes.
- Single-letter flags for task-specific concepts (`-b` for bump
  type, `-g` for git, and the like) — Not added. Task-specific
  selectors are positional arguments in Wile (`wile bump major`,
  `wile dependencies git`, `wile order file dump`), not flags, and
  the dictionary should stay a vocabulary of *cross-task* modifiers,
  not a second argument list.

### The `check` correction

`check` is the one live flag whose dictionary meaning does not match
its uses, and it should be fixed as part of adopting this page:

- `dictionary` / `lexicon`: `--check` is boolean check-only. Report
  the diff, exit 1 on mismatch, never prompt. The dictionary
  description ("Check-only mode") describes this use exactly.
- `review`: `--check` is polymorphic. Bare `--check` sets auto mode
  (`@auto = true`, the review runs without the interactive prompt
  loop); `--check=CSV` additionally restricts the checks to a
  subset (`content,order,reek,rubocop`, validated against that
  list, "Unknown checks:" otherwise). That is not check-only mode
  in the dictionary/lexicon sense — the review still *runs* the
  checks, it just runs them non-interactively — and it is the
  only valued-or-boolean flag in Wile, against principle 6.

Two fixes are on the table, and this page does not choose between
them (open question 2): either broaden the dictionary description
to "Check mode (task-defined)" and document review's two forms in
`wile help review`, or split review's flag into `--checks=CSV`
(valued, subset) plus a separate auto flag, leaving `--check`
boolean everywhere. What is not acceptable is leaving the
dictionary description as "Check-only mode" while `review --check`
means something else — that is exactly the one-flag-two-meanings
failure principle 2 exists to prevent.

## The proposed HELP block

If the additions above are adopted, `bin/wile`'s Options block
becomes (help and version first, then alphabetical by long name;
new or changed lines are the `--dry-run`, `-o`, and `--verbose`
lines):

```
Options:
  -h --help	Show help summary
  -v --version	Show version number
  -a --all	Apply to all targets
  -c --check	Check-only mode
  --config=FILE	Configuration file path
  --dry-run	Show what would happen without changing anything
  -d --dump	Dump internal structure or AST
  -f --force	Force execution, bypassing safety gates
  --format=WORD	Output format
  -l --list	List mode for items
  --name=WORD	Filter or specify item by name
  -o --output=FILE	Write output to file
  -q --quiet	Suppress non-essential output
  -r --raw	Raw / unformatted output
  -s --strict	Strict checks mode
  -t --trace	Trace execution
  --verbose	Show more detailed output
  -y --yes	Assume yes to confirmation prompts
```

Notes on the block as proposed:

- `--dry-run` and `--verbose` are long-only by design, and their
  shorts (`-n`, `-v`) are *not* available: `-v` is version, and
  `-n` is reserved in this page only. A user typing `-n` or `-v`
  for either of them gets `Unrecognized` (for `-n`, which is in
  no HELP line) or the version number (for `-v`) — both honest
  failures, not silent misreadings, because the long name is the
  documented form.
- `--config`, `--format`, and `--name` stay long-only for the
  reasons in the collision table (`-c` is check, `-f` is force,
  `-n` is contested). No future edit should give them shorts
  without amending the table first.
- The `Types:` block is unchanged: `WORD` for `--format` and
  `--name`, `FILE` for `--config` and `--output`. If `--dry-run`
  or `--verbose` ever took a value, that would be a new valued
  flag and would need a type — but as proposed they are boolean,
  like the rest of the block except the four valued flags.
- Adoption is a synchronized edit, like `2fe7379`: `bin/wile`,
  `man/wile.md`, `man/wile.1`, and README's console block (which
  is generated from `wile --help` by `wile update README`, so it
  follows from the `bin/wile` change rather than being edited by
  hand). A HELP-block change that lands in only one of those
  places is an incomplete adoption, by the same standard as the
  man-page round.

## Keeping an eye on options

Carlos, 2026-10-30, on color: "We'll keep an eye on our use of color
from now on." The same standing practice applies here, by the same
logic: a flag is a promise to every future user who guesses it, so
every new or changed option in Wile — a task flag, a bootstrap
flag, a `tc_*` runner flag — gets checked against this page before
it lands, in reviews as well as in implementation. The check is
short, and it is the same every time:

1. **Is the long name the consensus spelling?** If Linux already
   has a name for this idea (`--verbose`, `--quiet`, `--force`,
   `--output`, `--dry-run`), Wile uses that spelling, not a
   synonym. A new name needs a reason written down, not just a
   preference.
2. **Is the short earned, and is it free for this meaning?**
   Check the collision table, not just the current HELP block: a
   short that means something else in `cp`, `git`, rubocop, reek,
   or cucumber is not free, even if it is free in Wile today.
3. **One flag, one meaning, one value-type?** If the flag already
   exists in Wile, the new use takes its existing meaning and
   type (boolean or valued, `WORD` or `FILE`). If it needs a
   different meaning or type, it needs a different name — see
   `check`.
4. **Allow, deny, or Reserved?** If no task opts in yet, the flag is Reserved
   in this page and, per open question 1, marked as such wherever
   users will see it. A Reserved flag in the HELP block without
   that marking is a finding, not a placeholder.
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
   same name must not be confused with them.

A review finding that is only "this flag is new" is incomplete
without saying which row of the dictionary it is (or should be),
whether it is allow-list, deny-list, or Reserved, and what its short-letter collision
check found. That is what "keeping an eye on it" means in practice.

## Open questions for Carlos

1. **Mark Reserved flags in HELP, or keep HELP clean?** Today's
   HELP block lists six flags no task accepts, and a user who
   tries one gets a usage error (exit 64). Options: (a) add
   "(Reserved)" to those descriptions in `bin/wile` (and, by the
   `2fe7379` sync rule, in `man/` and README), so HELP is honest
   about availability; or (b) keep HELP as the clean pool and
   treat `wile help <task>` as the availability truth, with this
   page as the reserve record. This page leans (a) — a HELP block
   that lists Reserved flags without saying so is a trap, not a
   pool — but (b) is defensible if the tasks overhaul (where the
   deferred task findings live) is about to make several of them
   live anyway, making the marking temporary churn.
2. **`check`: broaden the description, or split review's flag?**
   Either "Check mode (task-defined)" as the dictionary
   description, with review's bare and `=CSV` forms documented
   in `wile help review`; or `--checks=CSV` for review's subset
   plus a separate auto flag, leaving `--check` boolean
   everywhere. The split is cleaner by principle 6; the broadening
   is cheaper and preserves `review --check=CSV` as typed today.
   Which cost is worth paying?
3. **`--silent` with `--quiet`, now or when quiet lands?** GNU's
   table says every `--quiet` should accept `--silent`. Adopt
   the synonym now (two keys, tasks check both), or decide it
   when the first task adopts `--quiet` and the plumbing cost
   becomes real? The page's leaning is "when quiet lands" — a
   synonym for a flag nobody uses yet is the purest form of
   decoration — but the GNU rule is stated here so the decision
   is explicit either way.
4. **Promote `-n` for `--dry-run` now, or keep it long-only?**
   The rsync/`git add` precedent for `-n` is real, but so are
   `-n`'s other meanings (line-number, no-clobber, numeric).
   Long-only dry-run cannot be misread; `-n` dry-run can be,
   by a user coming from `grep`. Is Wile's dry-run going to be
   frequent enough to earn the short, or is long-only the right
   permanent state for it?
5. **Does `--verbose` need a task before it enters HELP?** The
   proposal puts `--verbose` and `--dry-run` in HELP as Reserved,
   like the six already there. The alternative is stricter:
   a flag enters HELP only when a task opts in, and until then
   it lives in this page only. That rule would also require
   removing the six Reserved flags from HELP — which is why
   question 1 and this question are really one question about
   what HELP *is*: a pool, or a live list? The page's answer is
   "pool, honestly marked", but it is Carlos's call, and it
   should be one call, not five separate ones.
6. **`--color` / `--no-color`: this dictionary, or Colors only?**
   If Colors question 1 is adopted, does the flag live here as
   well (this page gains a row, long-only, no short) or does
   Colors remain its home and this page merely cross-references
   it? The proposal's view is that a global flag belongs in the
   global dictionary once it exists — a dictionary that omits a
   global flag is incomplete — but the flag itself is Colors'
   decision, not this page's.

## Sources and anchors

- Wile at `2fe7379`: `bin/wile` (HELP block), every task's
  `*_USAGE` `Set` in `lib/wile/tasks/`, `lib/wile/usage.rb`
  (the `Set` allow-list check), and `help_parser` 9.0.240926
  (`parsea.rb` for bundling, `=` values, and `--` handling;
  `constants.rb` for `VSN`/`HLP`).
- POSIX.1-2024, Utility Conventions, sections 12.1–12.2 (short-option
  mechanics, bundling, `--`).
- GNU Coding Standards, Standards for Command Line Interfaces and
  Table of Long Options (long twins, `--verbose` uniformity,
  `-o` / `--output`, `--help` / `--version`).
- Tool `--help` output on this VM, versions as listed in *How the
  survey was done* — in particular GNU coreutils 9.4, grep 3.11,
  diffutils 3.10, tar 1.35, git 2.43, curl 8.5, rubocop 1.92,
  reek 6.6, and cucumber as in the `2fe7379` gemspec.
