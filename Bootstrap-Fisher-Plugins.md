# bootstrap_fisher_plugins

Phase 4 of the fresh-machine install story: Fisher and the two fish
plugins Wile's workflow runs on.

**Status: planned — this script does not exist yet.** README's INSTALL
block lists it with a `# TODO`. This page records the agreed design
(2026-10-21) so the implementation has a spec to be reviewed against.

## Why it exists

[[bootstrap_fish|Bootstrap-Fish]] installs the shell, but the workflow
needs the plugin layer on top of it: `carlosjhr64/pkg-goto` provides
`goto` (the directory jumper that triggers `fish_greeting`), and
`carlosjhr64/theme-local` provides that greeting — the hook that
sources each project's `.config/fish` on arrival. Fisher is the
plugin manager both are installed with.

## The agreed design

- **Names matter.** The plugins are `carlosjhr64/pkg-goto` and
  `carlosjhr64/theme-local`. (Not `pkg-got`, not `goto` — the repo is
  **pkg-goto**; `carlosjhr64/goto` 404s.)
- **Form:** a Ruby script like its siblings, driving fish through
  `fish -c '…'`. Its position in the sequence guarantees Ruby, the
  gems (`help_parser`), and fish are already present.
- **Gate — the correct fish, up front.** The `fish` in `PATH` must
  exist and be **≥ 4.0**, reusing `bootstrap_fish`'s pattern
  (`fish --version` parsed with `\d+\.\d+`, compared as a
  `Gem::Version`). Failure aborts in the established shape — found
  vs. required, run `./bin/bootstrap_fish` first, then re-run. No
  downloads happen before this gate: Fisher and the plugins target
  the fish 4 line the whole workflow assumes.
- **Project-root and argument handling** follow the family: a root
  guard before argument parsing (and `.version` must be in the
  guard from day one — `--version` reads it; that was the
  `bootstrap_ruby_gems` `3591e3f` fix), unknown arguments exit 64.
- **Install Fisher** with the official one-liner, confirm-gated
  (it pipes a remote script into `source` — the prompt shows the
  URL, default No):

  ```fish
  curl -sL https://raw.githubusercontent.com/jorgebucaran/fisher/main/functions/fisher.fish | source && fisher install jorgebucaran/fisher
  ```

  If Fisher is already present (`fisher --version` answers), print
  the version and skip the download.
- **Every `fish -c` call runs with stdin from `/dev/null`.**
  Non-negotiable: `fisher install` in a non-interactive `fish -c`
  blocks reading stdin until EOF and hangs forever otherwise.
- **Install the plugins**, one `fisher install` each, in this order:

  ```console
  fisher install carlosjhr64/pkg-goto
  fisher install carlosjhr64/theme-local
  ```

  Any command failing aborts with the step named — no success line
  after a failure. The `curl | source && …` chain keeps a failed
  download from masquerading as a successful install.
- **End verification — the same probes `wile requirements` uses**
  (`lib/wile/autoloads/command_version.rb`), so a green script
  means green requirements rows:
  - `fish -c 'fisher --version'` ≥ 4.4
  - `carlosjhr64/theme-local` present in `~/.config/fish/fish_plugins`
  - `fish -c 'goto --version'` ≥ 2.1

  The expected end state of `~/.config/fish/fish_plugins`:

  ```
  jorgebucaran/fisher
  carlosjhr64/theme-local
  carlosjhr64/pkg-goto
  ```

## Open question

- **A Linux gate?** Undecided. For: this is workstation provisioning
  inside a Linux-only sequence, and its direct predecessor
  [[bootstrap_fish|Bootstrap-Fish]] gates on Linux. Against: like
  [[bootstrap_ruby_gems|Bootstrap-Ruby-Gems]], everything it runs is
  fish-level work that behaves the same anywhere fish runs. (The
  `bootstrap_ruby_gems` precedent — gates mirror actual dependencies
  — is the argument against; sequence consistency is the argument
  for.)
