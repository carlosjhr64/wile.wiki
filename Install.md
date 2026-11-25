# Install

Installing Wile is installing a *workflow*, not just a gem. Wile is
built for Linux, and its bootstrap scripts need Debian/Ubuntu. It
assumes a project Ruby `>= 4.0` and a handful of system tools.

The recommended way to use Wile is from a local git clone. Project
structure, template conventions, and tasks live directly in the Ruby
source and the `cache/` template, so cloning lets you customize
Wile to fit your workflow and reinstall it locally (`wile install`)
whenever you add or adjust a feature. The clone itself is the
configuration — there is no configuration file to write.

Two Ruby numbers, kept apart: Wile's own project Ruby is `>= 4.0`,
but the system Ruby you run the first bootstrap script with — the
bootstrap Ruby — has a policy floor of 3.3. A system Ruby `>= 4.0`
can run the gem directly; rbenv is the helped path for getting a
Ruby of the right version, not a requirement. Without rbenv you
install Ruby the hard way.

The workflow expects fish `>= 4.0`: the fish script enforces that
floor, exiting 69 below it. Fish itself is not a Wile requirement
— Wile never uses fish; it is offered for users who want fish with
the directory-jump and arrival-hook plugins below, the way the
workflow uses it.

The README's INSTALL block is the short form; this page is the
long form: what each step does, why it is there, and what to do
when it bites.

## The short form

From the README:

```console
$ git clone --depth 1 https://github.com/carlosjhr64/wile.git
$ cd wile
$ ./bin/bootstrap_ruby_rbenv
$ ./bin/bootstrap_ruby_gems
$ ./bin/bootstrap_fish
$ ./bin/bootstrap_fisher_plugins
$ ./bin/bootstrap_system_commands
$ ./bin/bootstrap_install_neovim
```

Once `fish` is installed, start a `fish` shell (or open a terminal
running `fish`), install `wile`, and scaffold your first project:

```console
$ goto wile # takes you to the wile directory
$ wile install
$ cd .. # a reasonable place you might set up a new project
$ RBENV_VERSION=4.0.7 wile mkdir awesome # use the actual .ruby-version set in wile
$ goto awesome
```

There you will see the skeleton of your new Awesome project.

## Why six bootstrap scripts, in this order

The scripts are *not* `wile` tasks. They cannot be: on a fresh
machine there is no project Ruby yet — only whatever bootstrap
Ruby you run the first script with — no project gems, and no
`wile` yet to dispatch them. Each script provisions one layer,
and each layer is the precondition for the next:

| Step | Script | Layer it provisions | Why it must come here |
|---|---|---|---|
| 1 | `bootstrap_ruby_rbenv` | Ruby, via rbenv | No project Ruby or gems exist yet; the script itself is Ruby and runs on the bootstrap Ruby you already have |
| 2 | `bootstrap_ruby_gems` | The project's gems (`help_parser`, etc.) | `bin/wile` and the later Ruby scripts `require` gems that do not exist yet |
| 3 | `bootstrap_fish` | fish `>= 4.0`, rbenv init in fish, optional default shell | The shell the workflow lives in |
| 4 | `bootstrap_fisher_plugins` | Fisher, `pkg-goto`, `theme-local` | The directory-jump + arrival-hook mechanism the workflow depends on |
| 5 | `bootstrap_system_commands` | `diff` (required), `pandoc` (required), `tmux`, `ncal` (optional) | The apt-provided tools Wile, its tasks, and its pane scripts shell out to |
| 6 | `bootstrap_install_neovim` | Neovim, latest stable, into `~/.local` | The editor — and the one install apt cannot do (see below) |
| 7 | `wile install` | The `wile` gem itself, from this clone | Only now does a `wile` command exist to install |

Each script gates only on what it actually needs to do its job
(see [[Home]] — "The environment is part of the project"). That is
why some scripts gate on Linux and some do not: the ones doing
apt/dpkg/chsh work gate on Linux; the gems and fisher scripts never
leave Ruby/fish-land and do not.

Every script is confirm-gated, and every prompt defaults to No.
Nothing runs without your say-so; declining aborts the script
rather than forcing anything. A closed stdin (EOF) declines
cleanly instead of hanging.

Declining a prompt usually exits 2 (`EX_NO`): the run stops
because you said no. There are three other shapes. The first
script's opening prompt — offering to install the two gems the
scripts themselves need (`help_parser`, `colorize`) into the
bootstrap Ruby — exits 1 on a decline. A decline that only skips
an optional step lets the script finish, exit 0. And a decline
that leaves a prerequisite missing ends with that prerequisite's
code, 69. A failure exits by its cause — a missing prerequisite
is 69, a failed child command is 71, a checksum mismatch is 65,
a restart-and-rerun is 78 — and an unclassified error exits 1.
See [[Exit Codes|Exit-Codes]] and [[Wile Sysexits|Wile-Sysexits]]
for the full vocabulary.

## Under the hood: the three mechanisms to understand

### 1. rbenv picks the Ruby; the Ruby picks the gem home

rbenv lives in `~/.rbenv`. It installs Rubies under
`~/.rbenv/versions/<version>/` and puts shims on your PATH that
resolve `ruby`, `gem`, `bundle`, and (once installed) `wile` to the
*currently selected* Ruby. Selection, in order, is:

1. `RBENV_VERSION` in the environment, if set;
2. the nearest `.ruby-version` walking up from the current
   directory;
3. the global version in `~/.rbenv/version`.

That is why the same `wile` command can work in one directory and
be "command not found" in another: outside a directory with its
own `.ruby-version`, you get the global Ruby, and the `wile` gem
is not installed there. Gems are installed per Ruby version, not
shared across Rubies — after `wile install`, wile lives under
something like
`~/.rbenv/versions/4.0.7/lib/ruby/gems/4.0.0/gems/wile-0.8.261124/`,
where the `4.0.0` segment is Ruby 4.0's gem API directory, not a
different Ruby version.

The practical consequences:

- Inside the `wile` clone, `.ruby-version` (e.g. `4.0.7`)
  selects the right Ruby automatically, once rbenv shims are on
  your PATH.
- Outside it, pin the invocation explicitly, as the README does:
  `RBENV_VERSION=4.0.7 wile mkdir awesome` — using the actual
  `.ruby-version` in the clone, not a remembered number. This is
  a per-invocation pin, not a change to the global Ruby.
- A system Ruby of the same version does *not* count. The gems
  script checks that the running Ruby sits under the resolved
  rbenv root's `versions/<expected>/` directory, because gems
  are cached per rbenv version and a run under the wrong Ruby
  builds a cache nothing will ever use.

No manual `rbenv rehash` is needed after `wile install`. rbenv
ships a gem-rehash plugin whose `Gem.post_install` hook runs
`rehash` whenever an installed gem has executables — which wile
does — so the `wile` shim appears automatically.

### 2. `goto`, not `cd`, applies a project's environment

Wile projects carry a two-line `.config.fish`:

```fish
set -gx fish_user_paths bin .bin
set -gx RUBYLIB lib
```

That puts the project's `bin/` and `.bin/` on the path and its
`lib/` on `RUBYLIB` — which is why bare `wile` resolves inside a
fresh clone with no install step at all. But nothing applies that
file on a plain directory change. Fish runs `fish_greeting` only
at shell startup; `carlosjhr64/theme-local` defines that greeting
to source `./.config.fish` on arrival, and `carlosjhr64/pkg-goto`
provides the `goto` command that calls it explicitly after
landing. See [[goto]].

So the workflow treats `goto` as the way into a project:

- `goto wile` lands you in the clone *with* its environment:
  bare `wile`, `bin/`, and `RUBYLIB=lib` all work.
- Plain `cd wile` lands you there *without* it: bare `wile` may
  fail, and `./bin/wile` needs `RUBYLIB=lib` set some other way
  (`ruby -Ilib bin/wile …` is the explicit form).

The README's sequence says `cd wile` at the clone step; once the
plugins are installed, `goto wile` is the form that also applies
the clone's environment. After `wile install`, the same rule
applies to the project you just created: `goto awesome`, not
`cd awesome`, is what gives the new project its environment.

### 3. `wile install` installs from this clone, with guards

`wile install` is not `gem install wile`. It builds the gem from
the current clone (`gem build <project>.gemspec`), uninstalls
that exact version if it is already installed (`gem uninstall
<project> --version <version> --executables`), installs the
freshly built gem with `gem install --no-document --local`, and
deletes the `.gem` package. Only the *current* version is
uninstalled; other installed versions stay. See
[[wile install|wile-install]].

It has two guards worth knowing before you run it:

- **Clean tree.** The install refuses unless `git status` is
  clean and no leftover `.gem` file sits in the directory.
  Both are skippable with `wile install -f` — but see the
  lockfile note in the gotchas below before reaching for `-f`.
- **Fresh gemspec.** The install requires the gemspec to have
  been touched within the last 5 minutes. `-f` skips this one
  too, along with the clean-tree checks — so if you install
  with `-f`, you install exactly what is there, gemspec age
  unchecked. Without `-f`, if you hit it, run
  `wile update gemspec` (which regenerates the gemspec,
  refreshing its mtime) and install promptly — that is the
  guard working as intended, making sure you install what the
  gemspec currently says.

## Step by step

Each script's own page has the full detail — gates, phases, and
exit codes. The summaries below say what each step provisions
and the one or two things that catch people out.

### 1. `bootstrap_ruby_rbenv` — the Ruby

See [[bootstrap_ruby_rbenv|Bootstrap-Ruby-Rbenv]]. Provisions
Ruby itself, via rbenv: build dependencies, rbenv, the
ruby-build plugin, and the Ruby named in `.ruby-version`. It
must run from a project root, and it may take two runs with a
shell restart between them — that still counts as the one phase.
Its preamble and postamble offer to install the two gems the
scripts themselves need (`help_parser`, `colorize`), first into
the bootstrap Ruby, then into the new target Ruby.

### 2. `bootstrap_ruby_gems` — the gems

See [[bootstrap_ruby_gems|Bootstrap-Ruby-Gems]]. After its gates
(project root, rbenv present and initialized, the running Ruby
exactly matching `.ruby-version` under the rbenv root), one
confirm prompt upgrades bundler, runs `bundle update --all`,
rehashes, and verifies the gems load. One catch: the script
itself needs `colorize` at load, so on a Ruby whose gem home
lacks it, it dies with a LoadError before its gates run. In the
documented sequence the rbenv postamble installs `colorize`
into the target Ruby — but only if you accept its prompt.

### 3. `bootstrap_fish` — the shell

See [[bootstrap_fish|Bootstrap-Fish]]. Ensures fish `>= 4.0`
(checking the apt candidate first, so it never installs a fish
that still fails the floor), appends the rbenv init line to
`~/.config/fish/config.fish`, and offers fish as the default
shell. It deliberately does not install fisher or the plugins —
that is the next phase.

### 4. `bootstrap_fisher_plugins` — the plugins

See [[bootstrap_fisher_plugins|Bootstrap-Fisher-Plugins]].
Installs Fisher, then `carlosjhr64/pkg-goto` and
`carlosjhr64/theme-local`. If Fisher is already `>= 4.4` the
script reports it and moves on; otherwise it runs the official
install one-liner and re-verifies at `>= 4.4`. Mind the names:
the repo is **pkg-goto** — `carlosjhr64/goto` 404s. The expected
end state of `~/.config/fish/fish_plugins` is
`jorgebucaran/fisher`, `carlosjhr64/theme-local`, and
`carlosjhr64/pkg-goto`.

### 5. `bootstrap_system_commands` — the apt tools

See [[bootstrap_system_commands|Bootstrap-System-Commands]].
Installs the commands Wile and the template actually invoke:
`diff` and `pandoc` (required), `tmux` and `ncal` (optional) —
presence-only, no version floors, one `sudo apt-get update`
and one targeted install of just the missing set. A Linux gate
is correct here: this script's install work *is* apt work on a
Debian-family Linux. For users on other Linux systems the
command list is the *what*; translating it to their package
manager is theirs.

### 6. `bootstrap_install_neovim` — the editor

See [[bootstrap_install_neovim|Bootstrap-Install-Neovim]].
Installs the latest stable prebuilt Neovim release from
upstream into `~/.local` — no pinned version, no sudo. It is
split out because it is not an apt install, and apt cannot
reach the latest stable (Debian 12 ships neovim 0.7.2, Ubuntu
24.04 ships 0.9.5). The tarball is checksum-verified before
anything is touched, so a mismatch leaves a working older
nvim intact; extraction replaces the runtime dirs wholesale.
End verification warns if `~/.local/bin` is not on your PATH.

### 7. `wile install`, then your first project

The rest is the tail of the short form above: start a fish
shell, `goto wile`, `wile install`, then scaffold your first
project from outside the clone with the Ruby pinned to the
clone's `.ruby-version`. `wile mkdir` scaffolds the new project
from the `cache/` template — same directories, same test layout,
same dotfiles — so the new project arrives with its own
`.config.fish`, `.greeting`, and `.ruby-version`, ready for the
same `goto`-arrival mechanism.

## Gotchas, and how to resolve them

### "It says to restart my shell and re-run" (exit 78)

Not a failure — an incomplete bootstrap, honestly reported.
The rbenv phase writes your shell's rbenv init and then exits
78 telling you to restart and re-run, because the current
shell's shims are not initialized yet. Resolution: open a new
shell (or re-login) and run the same script again. It skips
the steps already done. The same shape appears at the end of
the rbenv script if `ruby -e 'print RUBY_VERSION'` does not
match `.ruby-version`: your shell has not initialized rbenv
shims — add the init line, restart, re-run.

### "rbenv not found" / "Expected rbenv Ruby …" (exits 69 / 78)

The gems script's two most common aborts, and both mean the
same thing: the Ruby running the script is not the rbenv Ruby
the clone expects. Check, in order:

1. Is `~/.rbenv/bin/rbenv` executable, and is `rbenv` on your
   PATH (i.e. did the rbenv phase's init line actually land in
   your shell config, and have you restarted since)?
2. Does `ruby -v` match `.ruby-version`, and does
   `which ruby` sit under `~/.rbenv/versions/<expected>/`?
   A system Ruby of the same version fails this probe on
   purpose (see "rbenv picks the Ruby" above).
3. Re-run `./bin/bootstrap_ruby_rbenv` first, restart your
   shell, then re-run `./bin/bootstrap_ruby_gems`.

### `--help` exits 66 — the rbenv script only

By design, not a bug — for the rbenv script. It checks the
project root *before* parsing arguments, so `--help` from
outside a Wile project exits 66 (`EX_NOINPUT`) with "run this
from a Wile project's root directory." `cd` (or `goto`) into
the clone first.

The gems script is the exception: its HelpParser runs at load,
before the root gate, so `bootstrap_ruby_gems --help` exits 0
from anywhere (and `--help --bogus` exits 0 too). The later,
HOME-level scripts (fisher plugins, system commands, neovim)
do not have this guard and work from anywhere.

### Prompts default to No, and EOF declines

Every confirm prompt is `[y/N]`: pressing Enter, or running
with stdin closed, declines. If a script seems to "do nothing,"
check whether you answered No — or whether you ran it
non-interactively, in which case every prompt declined. Answer
`y`/`yes` explicitly. Do not run the whole bootstrap under
`sudo`: the scripts install into *your* home (`~/.rbenv`,
`~/.config/fish`, `~/.local`) and use `sudo` themselves only
for the `apt-get` steps inside them.

### Fish is too old, and apt will not fix it

On stock Debian 12 / Ubuntu 24.04 archives, the apt candidate
for fish is 3.x, below the `>= 4.0` floor. The fish script
checks the candidate first and skips the apt attempt entirely
— running a long `apt-get update` to install a fish that still
fails would be worse than useless. It then exits 69 with
manual instructions: install a current fish following
https://fishshell.com/ and re-run. That 69 is the script
telling you the distro path is a dead end here, not the script
failing to try.

Declining the fish install, or declining the rbenv-config edit,
has different shapes, and both are deliberate: declining the
apt fish install falls through to the same 69-with-instructions
ending; declining the rbenv init edit aborts with exit 2 but
prints the exact init line, the config path, and "re-run
afterwards" first, so you can do it by hand. Declining `chsh`
just skips the default-shell change — but note that a
successful `chsh` still needs a re-login to take effect.

### Fisher hangs, or plugins land at the wrong names

If you run `fisher install` yourself in a non-interactive
`fish -c`, it blocks reading stdin until EOF — Fisher's
install branch does `isatty || read`. The fisher-plugins
script runs every `fish -c` call with stdin from `/dev/null`
for exactly this reason; if a manual fisher run seems hung,
that is almost certainly why.

Two name traps: the plugin repo is `carlosjhr64/pkg-goto`,
not `carlosjhr64/goto` (that 404s), and `wile oscheck`
probes it under the same key, `carlosjhr64/pkg-goto`.
Fisher itself has no versioning and no lockfile:
`fish_plugins` records only slugs, and installing an
already-installed plugin *is* Fisher's update path — it
re-fetches HEAD every time. So re-running the fisher phase
brings the plugins to latest by design, and a "drift" between
runs is not a bug to fix by pinning.

### `wile install` fails on a dirty tree

Almost always the gems phase, one step back: `bundle update
--all` updates `Gemfile.lock`, and `Gemfile.lock` is tracked,
so the tree is dirty after a version moves. That is accepted
in the clone-is-the-configuration model — the updated lockfile
is yours to commit. So: `git status --porcelain`, commit the
lockfile change (and anything else you intend to keep), and
re-run `wile install`. `wile install -f` skips all three
guards — clean tree, leftover `.gem`, and the fresh-gemspec
check — so it installs what is there as-is. If you reach for
`-f` expecting it to fix a stale gemspec, it will not; run
`wile update gemspec` first. A leftover `.gem` file in the
directory is the other common dirty-tree cause; `wile install`
deletes its own `.gem` on success, so a leftover means a
previous run failed mid-install — remove it or use `-f`.

### `wile oscheck` shows missing rows — which ones matter?

`wile oscheck` is a probe-only report: by default it lists the
commands it finds, green with their installed versions, and
exits 0. With `--all` it also lists the missing ones, red with
`-`, and exits 1 if any are missing. It reports installed
versions only — there are no floors and no newer/older signal,
so a row is either found or missing. It iterates the whole
`data/command_version.tsv` probe list, which serves every
project Wile helps maintain, not just Wile's own requirements.
So:

- Missing on `diff`, `pandoc`, `fish`, `jorgebucaran/fisher`,
  `carlosjhr64/pkg-goto`, `carlosjhr64/theme-local`, `nvim`,
  `tmux`, `ncal`, `rbenv`, `git`, `ripper-tags` — act
  on it; those are the install story above, and the test suite
  runs `ripper-tags`.
- Missing on `GET`, `stree`, `todo.sh`, `xdg-open`
  — costs you nothing unless you personally use the tool; no
  Wile code ever runs them. Do not chase probe rows green
  for their own sake.
- A command that exists but whose probe fails to parse a
  version reports missing (`-`) even though it is installed —
  check the probe before reinstalling anything.
- Green from a bootstrap script is not identical to a row in
  `wile oscheck`: the system-commands script checks presence
  only, not versions, so a present-but-old `tmux` passes the
  script while oscheck just reports the old version.

The `tmuxinator` row has no install step of its own:
the gem itself is a runtime dependency of wile, and the
configuration is the wiki-only reference project in
[[Workstation]] — a sample, not a config shipped in project git.
Do not "fix" it by hand-installing the gem and expecting a workflow
to appear; the sample is the workflow.

### `~/.local/bin` is not on PATH after the neovim phase

The neovim script warns about this instead of failing: it
installs into `~/.local/bin` but cannot edit your shell for
you. Add `~/.local/bin` to your PATH (in fish, via
`fish_user_paths` or your `config.fish`) and re-check with
`nvim --version`. Similarly, a checksum mismatch (exit 65)
during the neovim download is safe to just re-run: the old
install is untouched, because verification happens before
extraction and before the old runtime dirs are wiped.

### "It worked in `wile`, but not outside it"

The outside-the-clone problem, in one line: directories
without their own `.ruby-version` get the global Ruby, where
the `wile` gem is not installed. That is not a missing
bootstrap script — the six scripts are complete — it is the
install-instructions problem the README's tail solves with
the per-invocation pin (`RBENV_VERSION=4.0.7 wile mkdir
awesome`) and the `goto` flow. If `wile` is "command not
found" outside the clone, check `RBENV_VERSION` and
`which wile` before reinstalling anything: you are almost
certainly on the wrong Ruby, not missing a gem.

## What "done" looks like

A finished install, in order:

1. All six bootstrap scripts exit 0 (the rbenv one may take
   two runs, with a shell restart between them — that still
   counts as the one phase).
2. `wile oscheck` shows the workflow rows found and green, with
   probe-list-only rows understood as noise; `wile oscheck --all`
   exits 1 while any row is missing.
3. `fish`, then `goto wile`, then `wile install` succeed, and
   `wile --help` works from the clone.
4. Outside the clone, `RBENV_VERSION=<.ruby-version> wile
   mkdir awesome` followed by `goto awesome` gives you a new
   project skeleton with its own environment applied.

If you get stuck at a step, the step's own page — linked
above — has the full detail. And if a bootstrap script's
behaviour contradicts this page, the script is the source of
truth.
