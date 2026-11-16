# Options Dictionary

**Status: prescriptive proposal, adopted in part** — written by Fluffy,
2026-10-30, for Carlos to adopt, amend, or reject. Nothing here describes
current behaviour except where a row is marked *Today* or *Adopted*.
**Adopted 2026-10-31 at wile `ff6dbf1` (version `0.2.261031`):**
`--detailed` and `--simulate` entered `bin/wile`'s HELP block as
allow-list entries; the proposed `--verbose` and `--dry-run` spellings
were superseded (see *Adopted at ff6dbf1*); the proposed `-o` short
for `--output` was rejected; the `WORD` pattern became `/^[\w-]+$/`;
and the option descriptions were generalized across `bin/wile`, README, and `man/`. **Re-verified 2026-11-02 at wile `12b4e86` (version `0.3.261102`):** `bin/wile`'s HELP block is unchanged since `ff6dbf1`, every task's `Set` still yields the same eight live flags and eight Reserved flags as tabulated below, and the `review --check` / `--batch` / `--only` refactor, `--silent`, and `--color` remain open as recorded in *Decisions at ff6dbf1*. **Landed in part 2026-11-04 at wile `175da55` (version `0.3.261104`):** `--only=CSV` entered `bin/wile`'s HELP block (see *The HELP block, as landed at 175da55*), and `wile review` moved from `--check=CSV` to `--only=CSV` — so the `--only` half of decision 2 is landed and `--check` is now strictly boolean everywhere, but the `--batch` half is not: there is still no `--batch` flag, and review's auto mode still rides on `--only` (see *The `check` correction* and [[wile review|wile-review]]). **Landed 2026-11-12 at wile `f3d1de4` (version `0.4.261112`):** `--batch` entered `bin/wile`'s HELP block as a live flag, accepted by the `test` task for parallel execution; `--all` had already become live at `ec65c81`, accepted by `gemcheck` and `review`; and `wile review`'s auto mode moved from `--only` to `--all` (`50d623b`). Decision 2's split is now complete in substance: `--only` selects, `--all` runs non-interactively — though `--batch` itself serves the `test` task, not `review` (see *The `check` correction* and *Decisions at ff6dbf1*). **Restructured 2026-11-06 at wile `eb8f0f7` (version `0.3.261106`):** the HELP block gained a `Reserved flags for custom tasks` section, and `--config`, `--detailed`, `--output`, and `--simulate` moved into it (see *Today's dictionary*). **Re-verified 2026-11-13 at wile `0a27f2d` (version `0.4.261113`):** `bin/wile`'s HELP block carries sixty long names — fourteen live flags and forty-four Reserved — and every task's `Set` was re-read to confirm the counts. That re-read also corrected the earlier counts: the table below had missed `format` (accepted by `list` since `80fce5b`) and `quiet` (accepted by `test` since `fde4b70`), both live before the `175da55` verification, so the live count at `175da55` was eleven, not nine. The rest of the proposal — notably `--silent` and `--color` — remains as written below, with the ff6dbf1 decisions recorded in *Decisions at ff6dbf1*.
Anchored originally to wile `2fe7379` (the commit that unified the
option descriptions across `bin/wile`, README, and `man/`).
**Revised 2026-10-31:** at Carlos's direction, the page first adopted
green-list, gray-list, and red-list terminology, then the same day
superseded it with allow-list and deny-list (see the terminology note
below): [[Colors]] defines green as pass and red as failure, not
allow and deny, so allow-list/deny-list is the more specific meaning.
The dictionary contents and open questions are unchanged by either
revision, except for the ff6dbf1 adoption recorded here.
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
allow-list that no task accepts yet. An allow-list entry does **not**
mean the flag is being used — that is exactly what Reserved records
(Carlos, 2026-10-31: HELP is just an allow-list). Allow and deny are the verbs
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
`wile --help` as "flags I can use with any task" will be misled forty-four times
over (see *Today's dictionary*), and a future task author who picks a new
flag without checking this page will collide with a short letter that
already means something else — inside Wile, outside Wile, or both.

### Today's dictionary

At `0a27f2d`, `bin/wile`, in order, with the descriptions as written
there (the `ff6dbf1` and `175da55` blocks below are history):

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
  WORD      /\\A[\\w-]+\\z/
  CSV       /\\A[\\w-]+(,[\\w-]+)*\\z/
  FILE      /\\A(\\/?[\\w.][\\w.-]*)+\\/?\\z/
  ATTRS     /\\A[a-zA-Z]+(,[a-zA-Z]+)*\\z/
  MODE      /\\A[0-7]{3,4}\\z/
  INTEGER   /\\A\\d+\\z/
  DECIMAL   /\\A\\d+(\\.\\d+)?\\z/
  PATTERN   /\\A\\S+\\z/
  USER      /\\A([a-zA-Z_])[\\w-]*\\z/
  WHEN      /\\A(always|auto|never)\\z/
  URL       /\\A([a-zA-Z]+:\\/\\/\\S+|[\\w.-]+@\\S+)\\z/
```

Help and version come first, out of alphabetical order, because
`help_parser` treats them specially (`VSN = %w[v version]`,
`HLP = %w[h help]` in its constants). The rest are alphabetical by long
name. That ordering is a rule to keep: a new flag slots in alphabetically
by its long name, and help/version never move.

Only fourteen long names are actually accepted by any task today
(verified by reading every task's `*_USAGE` `Set` at `0a27f2d`):

| Long name | Accepted by | Wile meaning today |
| --- | --- | --- |
| `all` | `gemcheck`, `oscheck`, `review` | Apply to all targets (`gemcheck --all` searches every rbenv Ruby; `review --all` auto-advances) |
| `batch` | `test` | Run in non-interactive batch mode (`test --batch` runs suites in parallel worker threads) |
| `check` | `dictionary`, `lexicon` | Boolean check-only (see the `check` note below) |
| `dump` | `content` | Dump the AST (`content --dump`) |
| `force` | `build`, `install`, `update`, `cp` | Bypass the clean-git gate / overwrite |
| `format` | `list` | Output format (`list --format=dictionary`, `--format=name`) |
| `list` | `list`, `nvim` | Print the list instead of doing the thing |
| `name` | `smell` | Filter by list name (`--name=undefined`) |
| `only` | `review` | Select only specified items (`--only=CSV`, see below) |
| `quiet` | `test` | Fault-only output (`test --quiet`) |
| `raw` | `content`, `tc` | Simple, unformatted output |
| `strict` | `review` | Strict checks mode |
| `trace` | `cp` | Trace the cache copy (`Cache.new(trace:)`) |
| `yes` | `dictionary`, `lexicon` | Assume yes to confirmation prompts |

The other forty-four appear in no task's `Set` and are read
by no code in `lib/`. They are a Reserved pool, listed in the
Reserved section of the HELP block above: `config`, `detailed`,
`output`, and `simulate` (moved there at `eb8f0f7`) plus forty
further flags for custom tasks (`archive`, `backup`, `clean`,
`color`, `context`, `count`, `delete`, `dereference`, `diff`,
`directory`, `encoding`, `exclude`, `follow`, `git`, `header`,
`icase`, `include`, `interactive`, `interval`, `jobs`, `limit`,
`linenumber`, `logfile`, `maxdepth`, `mode`, `nocache`,
`parents`, `port`, `preserve`, `readable`, `recursive`,
`remote`, `reverse`, `sort`, `status`, `sync`, `tag`, `target`,
`timeout`, `user`). They are Reserved in the same sense as
before: on the global allow-list, parseable, but not accepted
by any task yet — which, per Carlos 2026-10-31, is what an
allow-list entry means. It does not mean they are being used.
`config` is explicitly reserved on that understanding (it was
already in the block before `fec56d9` added the other five);
`detailed` and `simulate` joined the pool at `ff6dbf1` (see
*Adopted at ff6dbf1*). This page keeps all forty-four in the
dictionary, labelled *Reserved* throughout, so the pool and
the live set are never again confused. HELP itself carries no
per-flag "(Reserved)" marking — the Reserved flags live under
their own section heading instead — by the ff6dbf1 decision
on open question 1 (see *Decisions at ff6dbf1*); this page is
the reserve record.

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
`2fe7379`), plus `bundle`/`gem`. (Survey-time versions, as run on this VM for the original proposal; patch-level changes since do not change the collision table.) This is a survey of the tools a Wile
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
Wile is the deliberate exception for two of them: at `ff6dbf1` it
uses `--detailed` instead of `--verbose` and `--simulate` instead
of `--dry-run`, for `help_parser` reasons recorded in
*Adopted at ff6dbf1* — so a Wile user guessing the outside spelling
gets `Unrecognized`, not the flag.

Short letters are not a consensus layer. They are a scarce, contested
resource, and the same letter routinely means different things — often
in tools that sit next to each other in one workflow. The survey's
collision table is the evidence; it is also the reason Wile must not
pick shorts by analogy to a single tool:

| Letter | What it means out there (examples) | Wile's assignment | Verdict |
| ---: | --- | --- | --- |
| `-v` | **verbose** in `cp`, `rm`, `mkdir`, `tar`, `curl`, `rsync`, `chmod`, `ln`, `git add`, `git status`, `cucumber`, `wget`; **version** in `git` (global), `diff`, `reek`, `rubocop`, and `help_parser` | `--version` | The worst collision in the table. Keep `-v` = version — `help_parser` and the git-global precedent fix it — and *never* give a detailed-output flag the `-v` short. The proposal's `--verbose` was superseded at `ff6dbf1` by `--detailed` (see *Adopted at ff6dbf1*), which is likewise long-only. |
| `-h` | **help** in `git`, `reek`, `rubocop`, `cucumber`; **human-readable** in `ls`, `du`, `df`, `rsync`; **no-filename** in `grep`; **dereference** in `tar`; **human-numeric-sort** in `sort` | `--help` | Safe at the top level because `help_parser` fixes it, and GNU guarantees `--help` even where `-h` is taken. Inside a task, never reuse `-h` for human-readable. |
| `-f` | **force** in `cp`, `mv`, `rm`, `ln`, `git add`; **file** in `grep`, `tar`, `sed`; **format** in `rubocop`, `reek`, `cucumber`; **fail** in `curl`; **filter** in `rsync` | `--force` | The most overloaded letter surveyed. Wile's choice matches the destructive-operation family (`cp`/`mv`/`rm`), which is the right family for Wile's force (bypass a gate, overwrite). Consequence, stated as a rule: Wile may never use `-f` for file or format. |
| `-c` | **config** in `rubocop`, `reek`, `man` (`--config-file`), `git -c name=value`; **check** in `sort` (`--check`) and Wile; **catman** in `man` | `--check` | The reason `--config` has no short in Wile. RuboCop and Reek — the two tools `wile review` shells out to — both use `-c` for config, so a Wile user typing `-c` for config would be *right* by those tools and wrong by Wile. Keep `-c` = check, keep `--config` long-only, forever. |
| `-r` | **recursive** in `cp`, `rm`, `grep`, `diff`, `rsync`; **reverse** in `ls`, `sort`; **append** in `tar`; **require** in `cucumber`; **relative** in `ln` | `--raw` | A Wile coinage with no outside precedent: no surveyed tool uses `-r` for raw. It is kept (see below) but contained — and it forbids `-r` for recursive in Wile, which must be `-R` if it ever arrives. |
| `-a` | **all** in `ls`, `du`, `df`, `git add`; **archive** in `cp`, `rsync`; **autocorrect** in `rubocop`; **append** in `tar`/`wget` | `--all` | Matches the `ls`/`du` family, which is the right family for "apply to all targets". Consequence: Wile may never use `-a` for archive mode; that would be long-only `--archive` if ever needed. |
| `-l` | **list** in `reek` (list detectors) and Wile; **long format** in `ls`; **link** in `cp`; **files-with-matches** in `grep`; **lint** in `rubocop` | `--list` | Acceptable, but note the `ls -l` trap: a user who expects long format from `-l` will get list mode. The long name `--list` carries the meaning; the short is a convenience, not the definition. |
| `-t` | **list** in `tar`; **todo** in `reek`; **tags** in `cucumber`; **times** in `rsync`; **separator** in `sort`; **sort-by-time** in `ls`; **type** in `df` | `--trace` | No consensus at all. Trace is a Wile-specific diagnostic flag, and `-t` is its short by Wile's choice, not by tradition. Do not read anything universal into it. |
| `-d` | **debug** in `man`, `rubocop`; **dry-run** in `cucumber`; **directory** in `ls`; **dump** in Wile | `--dump` | Wile-specific again. Cucumber's `-d` = dry-run is the live trap for a Wile user who also runs features: in Wile, `-d` dumps internal structure or data, it does not preview anything. |
| `-s` | **silent** in `sed`/`grep` families; **stdin** in `rubocop`; **single-line** in `reek`; **summarize** in `du`; **strict** in Wile | `--strict` | Wile-specific. No outside tool surveyed uses `-s` for strict. |
| `-q` | **quiet** in `grep`, `head`, `tail`, `rsync`, `chmod`, `cucumber`, `wget`; **silent** as its synonym in `sed`, `grep`, `head`, `tail` | `--quiet` (Reserved) | The *strongest* short consensus in the survey. GNU's table adds the rule that every `--quiet` should accept `--silent` as a synonym — an open question for Wile (see below), not a proposal yet, because `help_parser` would need two keys for one meaning. |
| `-y` | **yes** in `apt-get` (`-y` / `--yes`, `--assume-yes`) and the package-manager family; **side-by-side** in `diff`; **fuzzy** in `rsync` | `--yes` (Reserved) | Matches the confirmation family, which is exactly Wile's use (answer the `dictionary` / `lexicon` / `gemcheck` prompts). The `diff -y` collision is irrelevant in Wile, which has no side-by-side mode — but it is why `-y` must never be reused for one. |
| `-n` | **dry-run** in `rsync`, `git add`; **line-number** in `grep`; **numeric-sort** in `sort`; **no-clobber** in `mv`; **no-dereference** in `ln` | *(free)* | Free in Wile, and deliberately left free: `-n` is the natural short for a dry-run flag in the rsync/git family, but it is also line-number and no-clobber elsewhere. At `ff6dbf1` Wile's dry-run spelling became `--simulate`, long-only, and `-n` was not promoted (see *Adopted at ff6dbf1*), to avoid those collisions. |
| `-o` | **output** in `sort`, `curl`, `cucumber`, `wget` (`-O` for document); **owner** in `rsync`; **long-without-group** in `ls` | *(free; rejected for Wile)* | The output family is the dominant `-o` meaning, and GNU recommends `-o` / `--output` — but in `help_parser`, short options are strictly boolean (`parsea.rb`: every character after a single `-` becomes an independent boolean flag, so `-o file` sets `o: true` and treats `file` as positional). A valued flag therefore cannot take a short in Wile. The proposal's `-o --output=FILE` was rejected at `ff6dbf1`; `--output` stays long-only. |
| `-i` | **interactive** in `cp`, `mv`, `rm`, `ln`, `git add`; **include** in `curl`; **ignore-case** in `grep`/`diff` | *(free)* | Not proposed. Wile already prompts by default where it prompts at all, so an explicit `--interactive` would currently mean nothing; see *Deliberately not added*. |
| `-R` | **recursive** in `cp`, `rm` (alongside `-r`) | *(free)* | The only safe short for recursive in Wile, *because* `-r` is raw. Reserve candidate only, not in the HELP block (see below). |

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
   split below was the live violation; since `175da55` it is fixed
   for `check` itself, and is not a precedent to copy.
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
   `--config=FILE`, `--format=WORD`, `--output=FILE`, `--only=CSV` — with `=`, never
   with a space. This is `help_parser`'s syntax (`parsea.rb`: a long
   argument containing `=` splits into key and value; without `=`
   it is boolean `true` and the next word is a positional argument).
   Verified: `wile smell --name undefined` fails usage ("Please match
   usage"), while `--name=undefined` is the form the task expects.
   GNU tools accept both `--opt value` and `--opt=value`; Wile
   accepts only the second, and that divergence must be documented
   in task help, not discovered by trial. The `Types:` block
   (`WORD`, `CSV`, `FILE`, `ATTRS`, `MODE`, `INTEGER`, `DECIMAL`,
   `PATTERN`, `USER`, `WHEN`, `URL`) is part of each valued flag's
   definition, not decoration: `--name` takes a `WORD`, `--output`
   takes a `FILE`, `--only` takes a `CSV`, and a value that fails
   its pattern is a usage error. At `ff6dbf1`, `WORD` is
   `/^[\w-]+$/`, so kebab-case values
   (`--format=json-pretty`, `--name=foo-bar`) parse; before that
   it was `/^\w+$/` and they did not. At `175da55`, `CSV` is
   `/^[\w-]+(,[\w-]+)*$/`. And valued flags are
   long-only by parser necessity, not just by choice: in
   `help_parser`, short options never consume a following
   argument (see the `-o` row in the collision table), so a
   short-valued flag cannot be spelled in Wile at all.
6. **Boolean flags are boolean; valued flags are valued; do not mix.**
   A flag is one or the other, in every task that accepts it. Since
   `175da55` there is no exception left: `check` is boolean
   everywhere (see below), and the valued selection that `review`
   used to take through `check` now has its own valued flag,
   `--only`. In particular, a boolean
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

These fourteen are already in use and already right, with the `check`
correction now landed (see below):

- `-h --help` — Show help summary. Global, via `help_parser`. Never
  reused.
- `-v --version` — Show version number. Global, via `help_parser`.
  Never reused for verbose.
- `-a --all` — Apply to all targets. `gemcheck`, `oscheck`, and
  `review`, since `ec65c81` (`oscheck` since its rename landed).
  Matches `ls`/`du`/`git add`. `gemcheck --all`
  searches every installed rbenv Ruby instead of just the
  previous one; `review --all` auto-advances through passing
  files and drives review's auto mode (see *The `check`
  correction*). It must never become archive mode.
- `--batch` — Run in non-interactive batch mode. `test` only,
  since `f3d1de4`. Runs the test suites in parallel worker
  threads instead of one at a time. Long-only; it has no short,
  and none is proposed.
- `-c --check` — Run in check-only mode. Used by `dictionary` and
  `lexicon` as pure check-only (report the diff, exit 1 on mismatch,
  never prompt). Since `175da55` it is no longer used by `review`
  at all — that was the `check` correction (see below), landed in
  part. The generalized description landed at `ff6dbf1`.
- `-d --dump` — Dump internal structure or data. `content` only.
  Wile-specific short, kept because `content --dump` is established
  and because `-d` for debug/dry-run is not a Wile meaning.
- `-f --force` — Force execution without safety checks. `build`,
  `install`, `update`, `cp`. The flagship short: four tasks, one
  meaning, matching the `cp`/`mv`/`rm` family.
- `--format=WORD` — Output format. `list` only
  (`list --format=dictionary`, `--format=name`). Long-only,
  because `-f` is force (see the table). The earlier editions
  of this page listed it as Reserved; that was wrong — `list`
  has accepted it since `80fce5b`.
- `-l --list` — List items. `list` (the `+ task: comment`
  lines) and `nvim` (print files instead of spawning the editor).
  One meaning, loosely: "print the list instead of doing the thing".
- `--name=WORD` — Filter or match by name. `smell` only
  (`--name=list-name`, filtering the undefined/unused/independent/
  isolate/shared/reused lists). Long-only, because `-n` is dry-run,
  line-number, and no-clobber elsewhere (see the table).
- `--only=CSV` — Select only specified items. `review` only, since
  `175da55` (`wile review --only=content,rubocop`). Long-only, like
  every valued flag in Wile (a short cannot take a value in
  `help_parser`). Its type is `CSV /^[\w-]+(,[\w-]+)*$/`, parsed by
  `HelpParser.csv(:only)` into an Array of strings (or `nil` when
  omitted); a value with spaces, like `--only="reek, rubocop"`,
  fails that pattern and exits 64, the strip in the csv macro does
  not rescue it. In `review` it selects a subset of
  `AVAILABLE_CHECKS` (`content`, `order`, `reek`, `rubocop`),
  validated with "Unknown checks:" otherwise. Since `50d623b`
  it no longer switches review to auto mode — `--all` does that
  now (see [[wile review|wile-review]]). `--batch` has since
  landed as a live flag, but for the `test` task's parallel
  execution, not for review.
- `-q --quiet` — Suppress non-essential output. `test` only
  (`test --quiet`, fault-only output). The strongest short
  consensus in the survey. The earlier editions of this page
  listed it as Reserved; that was wrong — `test` has accepted
  it since `fde4b70`. The `--silent` synonym (open question 3)
  was deferred until a task adopted `--quiet`; `test` has now
  done so, so the question is live again — it is not decided
  here.
- `-r --raw` — Raw / unformatted output. `content` and `tc`. A Wile
  coinage, kept but contained: "raw" here means *simple* output (the
  task's own wording is "simple output"), not byte-raw output, and
  it must never be extended to mean recursive or reverse.
- `-s --strict` — Enable strict mode. `review` only. Wile-specific,
  kept because `review --strict` (which passes `--config
  .reek-strict.yml` / `.rubocop-strict.yml` to the tools) is
  established. No outside consensus is claimed for it.
- `-t --trace` — Trace execution. `cp` only (`Cache` trace lines).
  Wile-specific, kept. If Wile ever gains a `--debug` flag, it must
  be long-only: `-d` is dump.
- `-y --yes` — Assume yes to confirmation prompts. `dictionary`
  and `lexicon`, since `6ef46bd` (`unless options.yes?` skips
  the update prompt). The package-manager spelling, and the
  natural counterpart to Wile's existing prompts. The prompts
  now honor it, so `--yes` is a real bypass and not a second,
  parallel way to say yes.

### Keep, as Reserved

These forty-four are in `bin/wile` today and in no task's `Set`.
Four of them are the original pool — `config`, `detailed`,
`output`, `simulate` — kept in the dictionary as the proposal
kept them (Carlos added five of them in `fec56d9` as the pool,
and dropping them a day later would undo that decision without
a reason). The other forty are the custom-task pool added at
`eb8f0f7`, listed in *Today's dictionary* above. All forty-four
are recorded honestly as Reserved, meaning "parseable, not yet
usable anywhere" (and, per Carlos 2026-10-31, being on the
allow-list does not mean being used):

- `--config=FILE` — Configuration file path. Reserved. Long-only,
  because `-c` is check (see the table). Note the trap inside Wile
  itself: `review --strict` already passes `--config` *to reek and
  rubocop* as a subprocess flag; a future Wile-level `--config`
  must not be confused with those subprocess configs, and its
  description will need to say which config it is.
- `--detailed` — Display detailed output. Reserved. Adopted at
  `ff6dbf1` in place of the proposal's `--verbose` (see
  *Adopted at ff6dbf1*). Long-only, never `-v` (`-v` is version).
  The general "more detail" flag, distinct from `--trace`
  (execution tracing for `cp`): detailed is more of the same
  output, trace is tracing.
- `--output=FILE` — Write output to file. Reserved. Long-only:
  the proposal's `-o` short was rejected at `ff6dbf1` because
  `help_parser` shorts are boolean-only (see the collision
  table). The long name is the GNU recommendation and the
  curl/sort/cucumber spelling, and it is the right name for
  "write this report to a file instead of stdout" wherever Wile
  eventually needs it (a `gemfile` output, an `order` dump, a
  `list` capture).
- `--simulate` — Simulate execution without making changes.
  Reserved. Adopted at `ff6dbf1` in place of the proposal's
  `--dry-run` (see *Adopted at ff6dbf1*). Long-only, never `-n`
  (see the collision table). Distinct from `--check`: check
  reports pass/fail, simulate shows the would-be actions. The
  natural tasks are `cp` (show the copies), `update` (show the
  README/gemspec diff without writing), and `build` / `install`
  (show the commands).

The forty custom-task flags (`archive` through `user`, as listed
in *Today's dictionary*) carry their descriptions in `bin/wile`
itself and need no prose here: they are names a custom task may
claim, with the short-letter rules of the collision table
applying to any short they take (`-R` for recursive, `-i` for
interactive, `-p` for parents — the three shorts in the pool —
are already assigned by it, and the rest are long-only). A
custom task that opts in to one of them moves it from Reserved
to live, and this page's tables gain a row at that point, as
`all`, `batch`, `format`, `quiet`, and `yes` gained theirs.

### Adopted at ff6dbf1

Adopted 2026-10-31 (Carlos & Antigravity, wile `b57dc6c` +
`ff6dbf1`), superseding the original proposal's `--dry-run`,
`--verbose`, and `-o` lines. The proposal's reasoning — long names
converge, shorts are contested, one flag one meaning — was fully
adopted; the spellings changed where `help_parser` forced them to.
Tested against `help_parser`'s engine (`parsea.rb`, `parseh.rb`,
`options.rb`, `constants.rb`), four constraints drove the
deviations:

- **`-o` rejected: shorts are strictly boolean.** In
  `HelpParser.parsea`, every character following a single dash
  is an independent boolean flag (`a.chars[1..].each { |c|
  hsh[c] = true }`). Short options never consume subsequent
  arguments or take values, so `-o file` sets `o: true` and
  treats `file` as positional, and `-o=file` is a duplicate-key
  error. All valued flags in Wile remain strictly long-only
  with `=` (`--config=FILE`, `--format=WORD`, `--name=WORD`,
  `--output=FILE`). The proposal's assumption that `-o FILE`
  would work does not hold in `help_parser`.
- **`--detailed` instead of `--verbose`: `$VERBOSE` impact.**
  In `HelpParser::Options` (`options.rb:39`):
  `$VERBOSE = true if @hash['verbose'] == true`. `help_parser`
  couples `--verbose` directly to Ruby's global `$VERBOSE`,
  which is Ruby VM warning mode (`ruby -w`) — flooding stderr
  with warnings on loose gem syntax, circular requires, and
  uninitialized instance variables. `--detailed` gives tasks a
  granular-detail flag without that flood. Long-only, never `-v`.
- **`--simulate` instead of `--dry-run`: `\w+` name rule.**
  In `help_parser/constants.rb`, option specifications are
  validated with `\w+` (`LONG = /^--(?<k>\w+)(=(?<t>[A-Z]+))?...$/`);
  Ruby `\w` is `[a-zA-Z0-9_]`, so it rejects hyphens. A
  `--dry-run` spec fails validation (`Unrecognized option spec:
  --dry-run`, exit 78). Rather than snake_case (`--dry_run`)
  or a mashed word (`--dryrun`), `--simulate` was adopted:
  standard Unix terminology, clean, long-only, matching `\w+`.
  Hyphen support in flag names is noted for Carlos's upcoming
  review of `help_parser`. `--simulate` is long-only, never
  `-n`, avoiding `-n`'s line-number / no-clobber collisions.
- **Generalized descriptions.** The proposal's task-tied
  descriptions (`Dump internal structure or AST` for `content`,
  `bypassing safety gates` for `build`, `Strict checks mode`
  for `review`) were rewritten to their most general meaning
  across any current or future task — the wording now in
  *Today's dictionary* above.

Both new flags entered `bin/wile` as allow-list entries at
`ff6dbf1`. That is what an allow-list entry means: parseable,
not yet usable — no task's `Set` includes `detailed` or
`simulate` yet, so they are Reserved until a task opts in, in
the same sense as the other six (now eight) Reserved flags.
The original proposal lines are preserved in this page's
history only: `--dry-run` and `--verbose` are superseded
spellings, and `-o` is a rejected short, not a pending one.

### Deliberately not added

So that the Reserved pool is not read as "everything common goes in":

- `--recursive` / `-R` — Not in the HELP block. The long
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

`check` was the one live flag whose dictionary meaning did not match
its uses. That split is now landed in part, at wile `175da55`:

- `dictionary` / `lexicon`: `--check` is boolean check-only. Report
  the diff, exit 1 on mismatch, never prompt. The dictionary
  description ("Check-only mode") describes this use exactly.
- `review`, before `175da55`: `--check` was polymorphic. Bare
  `--check` set auto mode (`@auto = true`, the review runs without
  the interactive prompt loop); `--check=CSV` additionally
  restricted the checks to a subset (`content,order,reek,rubocop`,
  validated against that list, "Unknown checks:" otherwise). That
  was not check-only mode in the dictionary/lexicon sense — the
  review still *ran* the checks, it just ran them
  non-interactively — and it was the only valued-or-boolean flag
  in Wile, against principle 6.
- `review`, since `175da55`: `--check` is gone from review's `Set`
  (`Set['all', 'strict', 'only']` at `0a27f2d`), so `wile review --check` is a
  `UsageError`, exit 64. Selection moved to its own valued flag,
  `--only=CSV` (see *Keep, as live*), and `--check` is now
  strictly boolean check-only across all tasks, as decision 2
  required. The other half has landed in substance, though not
  in the letter: `--batch` exists as a live flag since `f3d1de4`,
  accepted by the `test` task for parallel execution — but
  review's non-interactive execution is driven by `--all`, not
  by `--batch`. Since `50d623b`, `--only` only selects the
  checks; `@auto` follows `options.all?`, so `wile review --all`
  runs without the prompt loop and `--only` alone does not. The
  split decision 2 required — selection separate from
  non-interactive execution — is therefore complete; the
  specific prescription that review itself would take `--batch`
  was not the mechanism that landed.

## The HELP block, as adopted at ff6dbf1

`bin/wile`'s Options block at `ff6dbf1` (help and version first,
then alphabetical by long name; new or changed lines against
`2fe7379` are the `--detailed`, `--simulate`, generalized
description, and `WORD` lines):

```
Options:
  -h --help	Show help summary
  -v --version	Show version number
  -a --all	Apply to all targets
  -c --check	Run in check-only mode
  --config=FILE	Configuration file path
  --detailed	Display detailed output
  -d --dump	Dump internal structure or data
  -f --force	Force execution without safety checks
  --format=WORD	Output format
  -l --list	List items
  --name=WORD	Filter or match by name
  --output=FILE	Write output to file
  -q --quiet	Suppress non-essential output
  -r --raw	Raw / unformatted output
  --simulate	Simulate execution without making changes
  -s --strict	Enable strict mode
  -t --trace	Trace execution
  -y --yes	Assume yes to confirmation prompts
Types:
  WORD /^[\w-]+$/
  FILE /^(\/?[\w.][\w.-]*)+\/?$/
```

Notes on the block as adopted:

- `--detailed` and `--simulate` are long-only by design, and their
  proposal shorts (`-v`, `-n`) are *not* available: `-v` is version,
  and `-n` is deliberately left free. A user typing `-n` for
  simulate gets `Unrecognized` (it is in no HELP line), and a
  user typing `-v` gets the version number — both honest
  failures, not silent misreadings, because the long name is the
  documented form. A user typing the superseded spellings
  `--verbose` or `--dry-run` likewise gets `Unrecognized`.
- `--config`, `--format`, `--name`, and `--output` stay long-only
  for the reasons in the collision table (`-c` is check, `-f`
  is force, `-n` is contested, and `help_parser` shorts cannot
  take values at all). No future edit should give them shorts
  without amending the table first.
- The `Types:` block changed in one place: `WORD` is now
  `/^[\w-]+$/` (see principle 5). If `--detailed` or
  `--simulate` ever took a value, that would be a new valued
  flag and would need a type — but as adopted they are boolean,
  like the rest of the block except the four valued flags.
- Adoption was a synchronized edit, like `2fe7379`: `bin/wile`,
  `man/wile.md`, `man/wile.1`, and README's console block (which
  is generated from `wile --help` by `wile update README`, so it
  follows from the `bin/wile` change rather than being edited by
  hand). A HELP-block change that lands in only one of those
  places is an incomplete adoption, by the same standard as the
  man-page round.

## The HELP block, as landed at 175da55

`bin/wile`'s Options block at `175da55` (version `0.3.261104`) is
the `ff6dbf1` block above, plus two lines: `--only=CSV` between
`--name` and `--output` (alphabetical by long name, as the ordering
rule requires), and `CSV` in `Types:` between `WORD` and `FILE`:

```
Options:
  -h --help	Show help summary
  -v --version	Show version number
  -a --all	Apply to all targets
  -c --check	Run in check-only mode
  --config=FILE	Configuration file path
  --detailed	Display detailed output
  -d --dump	Dump internal structure or data
  -f --force	Force execution without safety checks
  --format=WORD	Output format
  -l --list	List items
  --name=WORD	Filter or match by name
  --only=CSV	Select only specified items
  --output=FILE	Write output to file
  -q --quiet	Suppress non-essential output
  -r --raw	Raw / unformatted output
  --simulate	Simulate execution without making changes
  -s --strict	Enable strict mode
  -t --trace	Trace execution
  -y --yes	Assume yes to confirmation prompts
Types:
  WORD /^[\w-]+$/
  CSV /^[\w-]+(,[\w-]+)*$/
  FILE /^(\/?[\w.][\w.-]*)+\/?$/
```

That makes five valued flags (`config`, `format`, `name`, `only`,
`output`), all long-only, and nine live flags in total (see
*Today's dictionary*). The nine-live count repeats the error
corrected in the header: `format` and `quiet` were already
accepted by `list` and `test` at `175da55`, so the live count
then was eleven, not nine. The landing was likewise synchronized:
`bin/wile`, `man/wile.md`, `man/wile.1`, README's console block,
and the `.lexicon` (`only`, `csv`, `AVAILABLE_CHECKS`, and the
`responce` → `response` correction) all moved in the same pull,
`80fce5b..175da55`.

## The HELP block, as restructured at 0a27f2d

`bin/wile`'s HELP block at `0a27f2d` (version `0.4.261113`) is
the block reproduced in full in *Today's dictionary* above. It
differs from the `175da55` block in these ways:

- `--batch` joined the Options block at `f3d1de4`, between
  `--all` and `--check` (alphabetical by long name, as the
  ordering rule requires).
- `--config`, `--detailed`, `--output`, and `--simulate` left
  the Options block at `eb8f0f7` for a new `Reserved flags for
  custom tasks` section, which also added forty further flags
  for custom tasks (see *Today's dictionary*).
- `--git` left the Options block at `f3d1de4` for the Reserved
  section (the `ruby` task's `--git` flag was removed the same
  day, `d29252c`).
- The `Types:` block grew from three types (`WORD`, `CSV`,
  `FILE`) to eleven (`ATTRS`, `MODE`, `INTEGER`, `DECIMAL`,
  `PATTERN`, `USER`, `WHEN`, `URL` added), and the patterns
  moved from `^...$` anchors to `\A...\z`.

The landing was likewise synchronized: `bin/wile`, `man/wile.md`,
`man/wile.1`, README's console block, and the `.lexicon` all
moved in the same pulls (`559164d..0a27f2d`), and the
`options_dictionary.rb` data file carries the same sixty long
names as the HELP block (verified live: `wile --simulate`,
`--config=x`, `--detailed`, `--output=x`, `--format=json`,
`--quiet`, and `--yes` all print their dictionary entry and
exit 0, so the Reserved section is parsed as part of the
allow-list, not skipped as a comment).

## Keeping an eye on options

Carlos, 2026-10-30, on color: "We'll keep an eye on our use of color
from now on." The same standing practice applies here, by the same
logic: a flag is a promise to every future user who guesses it, so
every new or changed option in Wile — a task flag, a bootstrap
flag, a `tc_*` runner flag — gets checked against this page before
it lands, in reviews as well as in implementation. The check is
short, and it is the same every time:

1. **Is the long name the consensus spelling?** If Linux already
   has a name for this idea (`--quiet`, `--force`, `--output`),
   Wile uses that spelling, not a synonym — unless `help_parser`
   forces a different one, as it did for `--detailed` (not
   `--verbose`, which sets `$VERBOSE`) and `--simulate` (not
   `--dry-run`, which fails the `\w+` spec rule). A new name
   needs a reason written down, not just a preference.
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
   in this page. HELP itself stays clean by the ff6dbf1 decision
   (see *Decisions at ff6dbf1*): this page, not the HELP text,
   is the reserve record. An allow-list entry is not a claim
   that the flag is used.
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
whether it is allow-list, deny-list, or Reserved, and what its short-letter collision
check found. That is what "keeping an eye on it" means in practice.

## Decisions at ff6dbf1

Carlos & Antigravity's push report for `b57dc6c` + `ff6dbf1`
(2026-10-31) resolved the proposal's six open questions as
follows. The original questions are preserved here as the
decisions, so the page no longer asks what has been answered:

1. **Mark Reserved flags in HELP, or keep HELP clean?
   Decided: keep HELP clean.** The HELP text in `bin/wile`
   is the parser's global allow-list. Adding "(Reserved)"
   clutters user-facing help and causes churn whenever a task
   adopts a flag. The wiki tracks reserve status. (Carlos's
   further clarification, 2026-10-31: HELP is just an
   allow-list; an allow-list entry does not mean the flag is
   being used.)
2. **`check`: broaden, or split review's flag? Decided:
   split, later.** `-c --check` remains strictly boolean
   check-only across all tasks. `wile review` is not broken
   functionally today, but is semantically using the wrong
   flag; it will be refactored later to use `--batch` for
   non-interactive execution and `--only=WORD` for selecting
   linters. **Partially landed 2026-11-04 at wile `175da55`:**
   the selection half landed as `--only=CSV` (not `WORD` —
   the type is the comma-separated pattern, parsed by
   `HelpParser.csv(:only)`), review's `Set` is now
   `['strict', 'only']`, and `review --check` is a `UsageError`;
   the `--batch` half has not landed, and review's auto mode
   still rides on `--only`. **Landed in substance 2026-11-12
   at wile `f3d1de4`:** `--batch` is a live flag, accepted by
   the `test` task; review's auto mode moved to `--all` at
   `50d623b`, so `--only` now only selects and review's `Set`
   is `['all', 'strict', 'only']`. The split this decision
   required is complete; review itself does not take `--batch`
   — its non-interactive execution is `--all`.
3. **`--silent` with `--quiet`: deferred.** Avoids premature
   plumbing in `help_parser` before any task adopts `--quiet`.
4. **Promote `-n` for simulation? Decided: no.** Keep
   `--simulate` long-only, avoiding `-n` collisions with
   line-numbering and numeric sorting in standard Unix tools.
5. **Do new flags need a task before entering HELP?
   Decided: no.** Both `--detailed` and `--simulate`
   entered `bin/wile` now, as allow-list entries — HELP is a
   pool, not a live list, and being in the pool does not mean
   being used (see decision 1).
6. **`--color` / `--no-color`: both, when it lands.** When
   global color switching lands, it will be added to `bin/wile`
   as long-only, with semantics governed by [[Colors]].

Still open after ff6dbf1: the `--silent` decision when the
first task adopts `--quiet` (decision 3) — `test` has now
adopted `--quiet`, so the question is live again; and the actual
landing of `--color` / `--no-color` (decision 6). Decision 2
is closed in substance (see above).

## Sources and anchors

- Wile at `2fe7379` (original proposal anchor), at
  `ff6dbf1` (adoption anchor), at `175da55` (`--only`
  anchor), at `eb8f0f7` (Reserved-section anchor), at
  `ec65c81` (`--all` live), at `f3d1de4` (`--batch` live),
  at `50d623b` (review auto on `--all`), and at `0a27f2d`
  (re-verification anchor): `bin/wile` (HELP block), every
  task's `*_USAGE` `Set` in `lib/wile/tasks/`,
  `lib/wile/autoloads/options_dictionary.rb` (the sixty
  long names, verified against the HELP block),
  `lib/wile/usage.rb` (the `Set` allow-list check), and
  `help_parser` 9.0.240926 (`parsea.rb` for bundling, `=`
  values, and `--` handling; `constants.rb` for `VSN`/`HLP`
  and the `\w+` spec rule; `options.rb:39` for the
  `$VERBOSE` coupling; `macros.rb:28` for `csv`, split on
  `,` with `:strip`).
- POSIX.1-2024, Utility Conventions, sections 12.1–12.2 (short-option
  mechanics, bundling, `--`).
- GNU Coding Standards, Standards for Command Line Interfaces and
  Table of Long Options (long twins, `--verbose` uniformity,
  `-o` / `--output`, `--help` / `--version`).
- Tool `--help` output on this VM, versions as listed in *How the
  survey was done* — in particular GNU coreutils 9.4, grep 3.11,
  diffutils 3.10, tar 1.35, git 2.43, curl 8.5, rubocop 1.92,
  reek 6.6, and cucumber as in the `2fe7379` gemspec.
