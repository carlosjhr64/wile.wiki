# Install

Installing Wile is installing a *workflow*, not just a gem. Wile is
not published to RubyGems, it runs only on Linux, and it assumes
a project Ruby `>= 4.0` and a handful of system tools. The fish
`>= 4.0` floor lives only in the bootstrap scripts
(`FISH_MIN_VERSION`, `bin/bootstrap_fish:28`), which exit 69 below
it — fish is not a Wile requirement, and fish 3.7.0 is accepted on
this VM. The clone itself is the configuration — project structure,
template conventions, and environment expectations are hardcoded
into the Ruby source and the `cache/` template — so you clone it,
provision the machine it expects, customize the clone if you want
to, and install it locally from that clone.

Two Ruby numbers, kept apart: Wile's own project Ruby is `>= 4.0`,
but the system Ruby you run the first bootstrap script with —
the bootstrap Ruby — has a policy floor of 3.3, distinct from
the gemspec floors (`help_parser ~> 9.0`, `colorize ~> 1.1`). The
rbenv script enforces no version gate, so a sub-3.3 bootstrap
Ruby gets no warning from it; README's framing is "less than 4,
just try it and see" (Carlos's own system Ruby is 3.1, below
the floor). Settled 2026-11-17: a gem runs on any Ruby of the
correct version, so a system Ruby >= 4.0 can run the gem
directly; rbenv is workflow (`.ruby-version` switching), not a
requirement. The bootstrap installs Ruby via rbenv as the
helped path; without it the user installs Ruby the hard way.
The two rbenv gates in the bootstrap scripts stand as written
until the scripts are next touched. The sequence below is the
documented rbenv-first path.

Current as of wile `05aa1c8` (2026-11-21), version `0.7.261121`.
The README's INSTALL block is the short form; this page is the
long form: what each step does, why it is there, and what to do
when it bites.

## The short form

From the README:

```console
$ git clone https://github.com/carlosjhr64/wile.git
$ cd wile
$ ./bin/bootstrap_ruby_rbenv
$ ./bin/bootstrap_ruby_gems
$ ./bin/bootstrap_fish
$ ./bin/bootstrap_fisher_plugins
$ ./bin/bootstrap_system_commands
$ ./bin/bootstrap_install_neovim
```

Then, in fish:

```console
$ fish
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
leave Ruby/fish-land and do not. Do not read a missing Linux gate
as an oversight, and do not propose one where the work does not
need it.

Every script is confirm-gated, and every prompt defaults to No.
Nothing runs without your say-so; declining aborts rather than
forcing anything. A closed stdin (EOF) declines cleanly instead of
hanging. Exit codes are classified by cause — see
[[Exit Codes|Exit-Codes]] and [[Wile Sysexits|Wile-Sysexits]]:

| Code | Meaning in a bootstrap script |
|---|---|
| `0` | Verified completion — not just "no error" |
| `1` (`EX_NO`) | You declined a prompt |
| `64` | Bad usage (unknown argument) |
| `65` | Checksum mismatch — the neovim phase only (`EX_DATAERR`) |
| `66` | Missing project files (run from the wrong directory) |
| `69` | A prerequisite is unavailable |
| `71` | A child command failed (apt, `git clone`, a download, `chsh`) |
| `78` | Configuration state — e.g. restart your shell and re-run |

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
`~/.rbenv/versions/4.0.7/lib/ruby/gems/4.0.0/gems/wile-0.7.261121/`,
where the `4.0.0` segment is Ruby 4.0's gem API directory, not a
different Ruby version.

The practical consequences:

- Inside the `wile` clone, `.ruby-version` (currently `4.0.7`)
  selects the right Ruby automatically, once rbenv shims are on
  your PATH.
- Outside it, pin the invocation explicitly, as the README does:
  `RBENV_VERSION=4.0.7 wile mkdir awesome` — using the actual
  `.ruby-version` in the clone, not a remembered number. This is
  a per-invocation pin, not a change to the global Ruby.
- A system Ruby of the same version does *not* count. The gems
  script checks that `RbConfig.ruby` sits under the resolved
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

The README's install flow says `cd wile` for everyone else; in
Carlos's environment that step is a `goto wile`. After
`wile install`, the same rule applies to the project you just
created: `goto awesome`, not `cd awesome`, is what gives the new
project its environment.

### 3. `wile install` installs from this clone, with guards

`wile install` (`lib/wile/tasks/install.rb`) is not `gem install
wile`. It builds the gem from the current clone
(`gem build <project>.gemspec`), uninstalls that exact version if
it is already installed (`gem uninstall <project> --version
<version> --executables`), installs the freshly built gem with
`gem install --no-document --local`, and deletes the `.gem`
package. Only the *current* version is uninstalled; other
installed versions stay. See [[wile install|wile-install]].

It has two guards worth knowing before you run it:

- **Clean tree.** `Git.clean!` fails if `git status --porcelain`
  is non-empty, and `GemUtils#clean!` fails if a leftover `.gem`
  file sits in the directory. Both are skippable with
  `wile install -f` — but see the lockfile note in the gotchas
  below before reaching for `-f`.
- **Fresh gemspec.** `GemUtils#ready!` requires the gemspec to
  have been touched within the last 5 minutes, and `-f` does
  *not* skip this one. If you hit it, run `wile update gemspec`
  (which regenerates the gemspec, refreshing its mtime) and
  install promptly — that is the guard working as intended,
  making sure you install what the gemspec currently says.

## Step by step, and what each step actually does

### 1. `bootstrap_ruby_rbenv` — the Ruby

See [[bootstrap_ruby_rbenv|Bootstrap-Ruby-Rbenv]] for the full
page. In short, a preamble, four phases, and a postamble:

- **Preamble.** If `help_parser` or `colorize` is missing from
  the running bootstrap Ruby, it offers a confirm-gated
  `gem install --user-install` of the missing ones (declining
  exits 1, an install failure exits 71, a load failure after
  installing exits 69).
1. **Build dependencies.** Checks each of the 12 packages needed
   to compile Ruby (`autoconf`, `build-essential`, `git`, `patch`,
   `rustc`, `libffi-dev`, `libgmp-dev`, `libncurses-dev`,
   `libreadline-dev`, `libssl-dev`, `libyaml-dev`, `zlib1g-dev`)
   and installs only the missing ones with
   `sudo apt-get install` (confirm first). Without apt, it prints
   the generic parts list and asks you to proceed on your word.
   This is the one place in the chain where `git` is the script's
   own requirement, not Ruby's — it clones rbenv and ruby-build
   below.
2. **rbenv.** If rbenv is already on PATH, it reports "rbenv
   found" and returns at once — no clone, no config. Otherwise
   it clones `rbenv/rbenv` into `~/.rbenv` if needed, detects
   your shell from the parent process (falling back to
   `$SHELL`), and runs `rbenv init <shell>`, which writes the
   config itself.
3. **ruby-build.** Clones or refreshes
   `$(rbenv root)/plugins/ruby-build` — the plugin that knows how
   to build each Ruby version. A failed `git pull` here just
   prints "proceeding anyway…" and continues.
4. **The Ruby itself.** Reads the version from `.ruby-version`
   and runs `rbenv install` + `rehash` if it is missing, then
   verifies `` ruby -e 'print RUBY_VERSION' `` equals that
   version.
- **Postamble.** After the phases, it checks `help_parser` and
  `colorize` in the just-installed target Ruby and, if any are
  missing, offers a confirm-gated `gem install` into that Ruby
  (declining exits 1, an install failure exits 71), with
  `rbenv rehash` after a successful install. This is what
  closes the clean-gem-home gap for the documented sequence —
  but only if you accept its prompt (see the gems step below).

It must run from a project root: `.version` and `.ruby-version`
must both exist and be non-empty, or it exits 66 — and that
applies to `--help` too, by design.

### 2. `bootstrap_ruby_gems` — the gems

See [[bootstrap_ruby_gems|Bootstrap-Ruby-Gems]]. After its gates
(project root: `.version`, `.ruby-version`, and `Gemfile` all
present; rbenv present and initialized; running
Ruby exactly matching `.ruby-version` under the rbenv root),
one confirm prompt runs:

1. `gem update bundler` — an *upgrade*, not an install: Ruby
   4.0.7 already ships bundler as a default gem.
2. `bundle update --all` — not `install`: a fresh clone has no
   lockfile commitments to honour, so everything resolves to the
   newest the Gemfile allows. This is the one phase that
   downloads gems; `wile install` later installs with
   `--local` and fetches nothing, so it cannot fill this gap.
3. `rbenv rehash` — so the new gem executables get shims.
4. `verify_gems!` — runs the resolved Ruby with
   `-rbundler/setup -rhelp_parser` as a child, proving the gems
   the next phases need actually load. A failure here exits 69
   instead of printing "setup complete".

Clean-gem-home caveat: `lib/wile.rb` requires `colorize` at
load, so this script run standalone on a Ruby whose gem home
lacks `colorize` dies with a LoadError before its gates run.
In the documented sequence the rbenv postamble installs
`colorize` into the target Ruby — but only if you accept its
prompt. Decline that prompt (exit 1) and this LoadError is
what you will meet next.

No Linux gate, deliberately: everything here is Ruby-land work
that behaves the same anywhere an rbenv Ruby runs.

### 3. `bootstrap_fish` — the shell

See [[bootstrap_fish|Bootstrap-Fish]]. Gates: Linux, then rbenv
present at `~/.rbenv/bin/rbenv` (the exact path the generated
config line will point at — probing `which rbenv` would let it
write an init line for an rbenv that is not there). Then:

1. **Ensures fish `>= 4.0`.** If the installed fish qualifies,
   it reports it and moves on. Otherwise it checks the apt
   candidate *first*: if the distro archive's candidate is too
   old, it skips the apt attempt entirely rather than installing
   a fish that still fails the requirement (see gotchas).
2. **Configures rbenv in fish.** Appends
   `status --is-interactive; and ~/.rbenv/bin/rbenv init - --no-rehash fish | source`
   to `~/.config/fish/config.fish` (confirm first; idempotent —
   if the file already mentions `rbenv init`, it skips).
3. **Offers fish as the default shell.** `chsh -s <fish>`
   (declining just skips the step; a failed `chsh` exits 71).

This script deliberately does *not* install fisher or the
plugins — that is the next phase. It was renamed from
`bootstrap_fish_and_plugins` when the phases were split, one
script per layer.

### 4. `bootstrap_fisher_plugins` — the plugins

See [[bootstrap_fisher_plugins|Bootstrap-Fisher-Plugins]].
Gates, in order: fish on PATH `>= 4.0`, Ruby `>= 4.0`
(`pkg-goto`'s directory matching is an embedded Ruby script),
and `curl` (Fisher downloads with it). Then, confirm-gated:

1. **Fisher**, with the official one-liner (only when missing;
   when present, `fisher install jorgebucaran/fisher` refreshes
   it), re-verified afterwards at `>= 4.4`.
2. **The plugins**, unconditionally, in this order:

   ```console
   $ fisher install carlosjhr64/pkg-goto
   $ fisher install carlosjhr64/theme-local
   ```

Mind the names: the repo is **pkg-goto** — `carlosjhr64/goto`
404s. The expected end state of `~/.config/fish/fish_plugins`
is `jorgebucaran/fisher`, `carlosjhr64/theme-local`, and
`carlosjhr64/pkg-goto`.

No project-root guard, deliberately: this script operates on
`$HOME`'s fish configuration, not the project tree, so it works
from anywhere. No Linux gate either, for the same reason as the
gems script — it is all fish-level work.

### 5. `bootstrap_system_commands` — the apt tools

See [[bootstrap_system_commands|Bootstrap-System-Commands]].
It installs only what Wile and the template actually invoke,
checking presence per command and installing only the missing
set with one `sudo apt-get update` and one targeted
`sudo apt-get install -y`:

| Command | Tier | Why |
|---|---|---|
| `diff` | **required** | `wile dictionary`, `wile lexicon`, `wile compare`, and the template's `tc_dictionary`/`tc_lexicon` shell out to it (GNU diff, installed as the `diffutils` package) |
| `pandoc` | **required** | `wile update` generates the man page from markdown through it (see `lib/wile/autoloads/manpage.rb`) |
| `tmux` | optional | Only `.bin/pane` / `.bin/panes` presume it; nothing in Wile itself invokes it |
| `ncal` | optional | Only the calendar pane in `.bin/pane` uses it |

Presence-only, no version floors — `wile oscheck` probes the
installed version and compares it against no floor. For the
apt four,
presence plus a current distro is a reasonable stand-in
meanwhile; the one command whose version genuinely matters is
`nvim`, and it is not here. No project-root guard: it installs
system commands and never touches the project tree. A Linux
gate is correct here — this script's install work *is* apt work
on a Debian-family Linux. For users on other Linux systems the
table above is the *what*; translating it to their package
manager is theirs.

The base system is assumed, not installed: `bash`, `cat`, `grep`, `man`, `sort`, and friends are what any sensible Linux already has. (`diff` used to sit in this list; since `15dff42` it is a required command of this phase, installed as `diffutils` if missing.) If one is genuinely missing,
[[wile oscheck|wile-oscheck]] shows it and the
distro's base install is the fix, not this script.

### 6. `bootstrap_install_neovim` — the editor

See [[bootstrap_install_neovim|Bootstrap-Install-Neovim]].
`nvim` is split out of the system-commands script by design: it
is not an apt install, and apt cannot reach the latest stable
anyway (Debian 12 ships neovim 0.7.2, Ubuntu 24.04 ships 0.9.5;
the current latest-stable line is v0.12.6). This script installs the **latest stable**
prebuilt release from the upstream Neovim GitHub releases into
`~/.local` — no pinned version, no floor-with-upgrade policy
this iteration — with no sudo anywhere (the family's rule is
that sudo is used only with `apt-get`).

Gates, all exit 69: Linux (the release binary is a Linux
build), `x86_64` only, and `curl` + `tar`. One API fetch reads
both the latest version and the tarball's SHA256 digest; the
tarball downloads to a temp dir and is checksum-verified
*before* anything is touched — a mismatch exits 65 and leaves
a working older nvim fully intact. Only a verified archive
reaches extraction, which replaces `~/.local/lib/nvim` and
`~/.local/share/nvim/runtime` wholesale so no stale runtime
files survive to mismatch the new binary. End verification
re-probes the installed version against the latest, and warns
if `~/.local/bin` is not in your PATH — the one thing the
script cannot do for your shell.

### 7. `wile install`, then your first project

Once the six phases are done, you are in fish, in the clone,
with its environment applied:

```console
$ fish
$ goto wile
$ wile install
```

Then, from a reasonable place to put a new project, pin the
Ruby for the one command run outside the clone, and `goto`
into the new project so *its* environment applies:

```console
$ cd ..
$ RBENV_VERSION=4.0.7 wile mkdir awesome
$ goto awesome
```

`wile mkdir` scaffolds the new project from the `cache/`
template — same directories, same test layout, same dotfiles —
so the new project arrives with its own `.config.fish`,
`.greeting`, and `.ruby-version`, ready for the same
`goto`-arrival mechanism.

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
from anywhere (and `--help --bogus` exits 0 too — the known
flags residue, kept as-is). The later, HOME-level scripts
(fisher plugins, system commands, neovim) do not have this
guard and work from anywhere.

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
ending; declining the rbenv init edit aborts with exit 1 but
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
probes it under the same key, `carlosjhr64/pkg-goto`. Fisher itself has no versioning and no lockfile:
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
re-run `wile install`. `wile install -f` skips the clean-tree
and leftover-`.gem` checks, but it does *not* skip the
fresh-gemspec check — if you reach for `-f` expecting it to
fix everything, it will not fix that one (see "fresh gemspec"
above). A leftover `.gem` file in the directory is the other
common dirty-tree cause; `wile install` deletes its own `.gem`
on success, so a leftover means a previous run failed
mid-install — remove it or use `-f`.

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

- Missing on `diff`, `pandoc`, `fish`, `fisher`, `pkg-goto`,
  `theme-local`, `nvim`, `tmux`, `ncal`, `rbenv`, `git` — act
  on it; those are the install story above.
- Missing on `GET`, `ripper-tags`, `stree`, `todo.sh`, `xdg-open`
  — costs you nothing unless you personally use the tool; no
  Wile code ever runs them. Do not chase probe rows green
  for their own sake.
- A command that exists but whose probe fails to parse a
  version reports missing (`-`) even though it is installed —
  check the probe before reinstalling anything.
- Green from a bootstrap script is not identical to a row in
  `wile oscheck`: the system-commands script checks presence
  only, not versions, so a present-but-old `tmux` passes the
  script while oscheck just reports the old version. That split
  is deferred, not a contradiction.

The one row whose workflow was missing, `tmuxinator`, is closed
(wiki `652cb46`, 2026-11-19): the gem itself is a runtime dependency
of wile (`tmuxinator '~> 3.4', '>= 3.4.2'`, Gemfile.lock 3.4.2), and
the configuration is the wiki-only reference project in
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
above — has the gates, exit codes, and review history in
full. And if a bootstrap script's behaviour contradicts this
page, the script is the source of truth; this page is
Fluffy's summary of it, current as of the commit above.
