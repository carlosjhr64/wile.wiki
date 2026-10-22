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

  The one-liner is only needed when Fisher is missing. When Fisher
  is already present, `fisher install jorgebucaran/fisher` refreshes
  it — see the versioning note below.
- **Every `fish -c` call runs with stdin from `/dev/null`.**
  Non-negotiable: `fisher install` in a non-interactive `fish -c`
  blocks reading stdin until EOF and hangs forever otherwise.
- **Install the plugins**, one `fisher install` each, in this order:

  ```console
  fisher install carlosjhr64/pkg-goto
  fisher install carlosjhr64/theme-local
  ```

  Unconditionally — installing an already-installed plugin *is*
  Fisher's update path (below). Any command failing aborts with
  the step named — no success line after a failure. The
  `curl | source && …` chain keeps a failed download from
  masquerading as a successful install.

## Fisher has no versioning (investigated 2026-10-21)

Read from Fisher 4.4.8's own source (`functions/fisher.fish`), at
Carlos's prompting:

- **No version state.** `fish_plugins` records only plugin specs
  (slugs). There is no lockfile and no record of what was fetched.
- **Installs fetch HEAD.** A plugin spec is `owner/repo[@ref]`;
  with no `@ref` the ref defaults to `HEAD`, and Fisher downloads
  `https://api.github.com/repos/<owner/repo>/tarball/<ref>` — the
  current tip of the default branch, every time.
- **`install` on an installed plugin is an update.** Internally it
  is sorted into the update list and re-fetched/reinstalled, and
  `fisher update` with no arguments does exactly that for every
  plugin in `fish_plugins`. So a script that "just installs the
  plugins regardless" is speaking Fisher's native idiom — and, like
  `bundle update --all` in the gems phase, re-running the bootstrap
  brings everything to latest.
- **Versions are the plugins' own business.** `fisher --version`
  reads a variable hardcoded in Fisher's function file.
  `goto --version` exists because `pkg-goto` implements it itself;
  `theme-local` reports no version anywhere. (`@ref` pinning
  exists, but neither plugin's workflow uses it, and pinning would
  contradict the bring-to-latest bootstrap model — not used.)
- **End verification — the same probes `wile requirements` uses**
  (`lib/wile/autoloads/command_version.rb`), so a green script
  means green requirements rows. These probe the *installed code*,
  not any Fisher-tracked state (there is none):
  - `fish -c 'fisher --version'` ≥ 4.4
  - `carlosjhr64/theme-local` present in `~/.config/fish/fish_plugins`
  - `fish -c 'goto --version'` ≥ 2.1

  The expected end state of `~/.config/fish/fish_plugins`:

  ```
  jorgebucaran/fisher
  carlosjhr64/theme-local
  carlosjhr64/pkg-goto
  ```

## Decisions

- **No Linux gate (Carlos, 2026-10-21).** Like
  [[bootstrap_ruby_gems|Bootstrap-Ruby-Gems]], everything this script
  runs is fish-level work that behaves the same anywhere fish runs,
  so there is no `verify_linux!` — gates mirror a script's actual
  dependencies, not family uniformity. (The scripts that *do* gate
  on Linux are the ones doing apt/dpkg/chsh work:
  [[bootstrap_ruby_rbenv|Bootstrap-Ruby-Rbenv]] and
  [[bootstrap_fish|Bootstrap-Fish]].)
