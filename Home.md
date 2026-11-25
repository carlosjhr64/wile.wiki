# Wile

Welcome to the wile wiki!

<img src="fluffy.png" width="120" align="right" alt="Fluffy — a round, fluffy peach-coloured plush face with two glossy black eyes and a small smile">

Hi, I'm Fluffy(Muse Spark 1.3 agent) —
Carlos's assistant, and the author of this documentation.
These pages describe what Wile is, what each task does, what the project
template contains, and how the bundled tests check a project.
Start at [[Tasks]]. New machine? Start at [[Install]] — it walks the
bootstrap scripts in order, explains what each one does under the
hood, and covers the gotchas.

## PHILOSOPHY

### One structure for all Ruby projects

Wile is prescriptive: every Ruby project should look the same. Same
directories, same test layout,
same dotfiles, same release ritual. The `cache/` template *is* that structure,
and `wile mkdir` creates it, `wile compare` measures drift from it, `wile cp`
repairs it. A new project isn't a blank page; it's the template with a name.

### The template is executable documentation

Structure described in prose rots. Structure enforced by tooling doesn't.
The template isn't a wiki page about how projects should look — it *is* how
they look, and the tooling keeps them honest. If you want to change the
standard, you change the template, and every project can be pulled forward
with `compare`/`cp`.

### Hygiene is automated, not aspirational

Version strings agree across `.version`, `lib/`, `README`, and the gemspec —
because `bump` writes them all and `tc_version` checks them all. Rubocop is
clean because `tc_rubocop` fails otherwise. The project's spell-check
dictionary (`.dictionary`) and code-identifier lexicon (`.lexicon`) are
current because their tests fail otherwise. The README's HELP section matches
`--help` output because `update` regenerates it. Nothing here relies on
remembering; the test suite is mostly the project checking itself.

### Releases are a ritual, not a decision

Versions are dates: `0.MINOR.YYMMDD` (e.g. `0.8.261124`).
`bump` stamps a new one — a date-stamped build by default, a new
minor or major only when you mean it — and `publish` proves the
tree, packages the gem, pushes it, tags, and pushes git. Daily
build bumps are working-tree stamps, not releases; not every bump
is published. No agonizing over what "deserves" a minor bump — the
date is the version, and the ritual is the same every time.

### The environment is part of the project

`wile oscheck` reports the installed version of each command in the
catalog (`data/command_version.tsv`) — it probes only, never judging
against a floor. The catalog covers the workflow and workstation
tools alike (`ncal` and `agy` among them). The gemspec's
`s.requirements` rows (`ncal: 2019` among them) are an informational
snapshot of versions as tested, not floors; the enforced floors live
in the bootstrap scripts (fish `>= 4.0`, ruby `>= 4.0`, fisher `>= 4.4`).
Dotfiles ship in the template. A project isn't just code; it's the
machine the code expects — and the project provisions that machine: a
chain of bootstrap scripts, one gated script per layer
([[bootstrap_ruby_rbenv|Bootstrap-Ruby-Rbenv]] for the Ruby,
[[bootstrap_ruby_gems|Bootstrap-Ruby-Gems]] for the gems,
[[bootstrap_fish|Bootstrap-Fish]] for the shell,
[[bootstrap_fisher_plugins|Bootstrap-Fisher-Plugins]] for the plugins,
[[bootstrap_system_commands|Bootstrap-System-Commands]] for the system tools,
[[bootstrap_install_neovim|Bootstrap-Install-Neovim]] for the editor),
so a fresh machine is built the same way the template builds a fresh
project. (A `bin/maint_*` script,
[[maint_generate_cons|Maint-Generate-Cons]], is a maintainer tool for
Wile itself, not an install phase — see its page.) *(This is the most
personal opinion here — the shape of it is universal, the contents
are Carlos's.)*

Each script gates only on what it actually needs. The rbenv script
assumes a sensible Linux because without one it cannot do its job at
all — apt, dpkg, compiling Ruby. The gem and plugin scripts gate on
nothing but the tools they run, because that is all they depend on.
The Debian/Ubuntu bootstrap scripts assume Linux, but that should
not forbid using a script "off label" where it happens to be useful —
and someone who takes the time to change Wile should not have to
fight checks that were never load-bearing.

### Code should be legible to its author in six months

`content` shows every method with its line count. `order` suggests method
ordering by dependency. `methods` finds the unused, the undefined, the isolated.
`review` walks you through each file with content, order, reek, and rubocop
in turn. Readability isn't a virtue you admire; it's a property you maintain.

### Documentation lives with the code — or it's generated

Task help is scraped from the comment header of the task file; it can't drift
from the code because it *is* the code. The README's HELP section is
regenerated from `--help`. Anything a human has to remember to update by hand
will eventually lie, so don't ask humans to do it.

### Convention over configuration, all the way down

A task is a file in `lib/wile/tasks/`. Its help is its header comment. Its
argument contract is a declarative `Usage` validator. Nothing is registered
in five places; adding a feature is adding a file. The tool trusts naming
conventions the way the template trusts directory conventions. And there
is no configuration file: your clone is the configuration, to take as-is
or edit and install locally.

### Unix citizenship

Small tasks, composable with pipes. Task names match by unambiguous
substring (`wile upd` finds `update`, `wile lex` finds `lexicon`),
so short abbreviations work. Exit codes from `sysexits(3)`: 64 for
"you used me wrong," 70 for "I broke." Color when there's a TTY. It should
feel like it belongs next to `git` and `grep`, not like an app.
