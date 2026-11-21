# bootstrap_fisher_plugins

Phase 4 of the fresh-machine install story: Fisher and the two fish
plugins Wile's workflow runs on.

**Status: landed** — upstream `6e608b8` (2026-10-21; the earlier
`c8d2da1` commit contained only the README change — the script file
itself was added in the follow-up). Current as of `05aa1c8` (2026-11-21). This
page began as the agreed design spec and now records the landed
script and its review.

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
- **No project-root guard — dropped as unnecessary.** The spec
  originally called for one (family consistency with
  `bootstrap_ruby_gems`), but the landed script needs none: it
  operates on `$HOME`'s fish configuration, not the project tree,
  and `--version` reads the version from the script-relative
  `.version` file (since upstream `7377d25`), so it works from
  anywhere.
  Unknown arguments still exit 64. As family-wide, a recognized flag anywhere wins, so `--help --bogus` exits 0 — the known bootstrap-flags residue, kept as-is.
- **Install Fisher** with the official one-liner, confirm-gated
  (it pipes a remote script into `source` — the prompt shows the
  repo URL, `github.com/jorgebucaran/fisher`, default No):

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
- **What `wile oscheck` probes afterwards**
  (`data/command_version.tsv`) — not probes the script itself
  runs. The script re-verifies Fisher only (see "The landed
  script"); a successful plugin install is the plugins'
  verification, by design (see "Possible TODOs"). Oscheck then
  probes the *installed code*, not any Fisher-tracked state
  (there is none), and reports the installed version — it
  compares against no floor:
  - `fish -c 'fisher --version'` (TSV row 109)
  - `carlosjhr64/theme-local` in `~/.config/fish/fish_plugins`
    (TSV row 26, the `:fish_plugin` probe)
  - `fish -c 'goto --version'` (TSV row 25)

  The script's own `FISHER_MIN_VERSION = '4.4'`
  (`bin/bootstrap_fisher_plugins:29`) still stands as its
  hardcoded floor; oscheck does not re-check it.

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

## The landed script

Gates in order: `verify_fish!` (PATH fish ≥ 4.0, the spec's abort
shape — verified on fish 3.7 and on a dead fish shim), then two
gates the implementation added on its own, both mirroring real
dependencies of this layer: `verify_ruby_min_version!` (Ruby ≥ 4.0 —
`pkg-goto`'s matching is an embedded Ruby script) and
`verify_curl!` (Fisher downloads with `curl`). Fisher is
confirm-gated (install or upgrade), plugins are installed
unconditionally after one confirm, failures abort naming the
`fish -c` command, and Fisher's version is re-verified after its
install. Verified end-to-end in a sandbox HOME (fish gate passed
via a version shim delegating to the real fish): Fisher
bootstrapped, both plugins fetched and installed, probes answer
`fisher 4.4.8` / `goto 2.1.1`. Rubocop and Reek clean.

Exit codes are classified by cause since 2026-10-22 (upstream
`2983a35`): the three gates exit 69 (`EX_UNAVAILABLE`), a failed
`fish -c` command exits 71 (`EX_OSERR`), and declining a confirm
exits 1. See [[Exit Codes|Exit-Codes]].

## Possible TODOs (review findings, 2026-10-21)

- **No stdin redirect on the `fish -c` calls — fixed in
  `6b966ea`.** `run_fish!` used plain `system('fish', '-c', cmd)`,
  but Fisher's install/update branch does
  `isatty || read --null --array stdin` — with stdin an open pipe,
  each install blocks until EOF (the spec's /dev/null
  requirement). Reproduced before the fix: the happy path took
  7.5 s with stdin closing immediately vs. 12.6 s with stdin held
  open 6 s — the first install waited for EOF. The fix was the
  one line specified: `system('fish', '-c', cmd, in: File::NULL)`.
  Verified after: the held-open-stdin run completes in 7.15 s
  with all three plugins installed; gates, decline, and failure
  paths unchanged.
- **`FISHER_MIN_VERSION` was `4.4.8`; requirements expects `4.4`
  — disagreement fixed in `c6fc1bf`.** The script was stricter
  than `wile requirements` (`command_version.rb`): a Fisher
  4.4.0–4.4.7 that requirements paints green got an upgrade
  demand. `c6fc1bf` applied the quick fix — constant and help
  text aligned to `4.4`, and the `fisher_version` capture regex
  relaxed to major.minor, the floor's own granularity. Verified:
  fisher 4.4.0 is now accepted, 4.3.9 still prompts an upgrade.
  The structural TODO is closed 2026-11-17 by ruling (bootstrap floors
  stay hardcoded): **single-source the version floors** was settled
  against, so the scripts and the oscheck table
  (`data/command_version.tsv`) are not single-sourced — see
  [[Technical Debt|Technical-Debt]] for the duplication map and the
  candidate mechanisms.
- **No end verification for the plugins — closed, by design
  (Carlos, 2026-10-21).** Fisher has no standard version control
  for plugins, so there is no general verification layer to add:
  **the successful install is the verification** (Fisher's exit
  status fails loudly on fetch errors, and the slugs land in
  `fish_plugins` as part of the install itself). A probe is only
  possible where a plugin happens to offer one — a
  `<command> --version` the author chose to implement (as
  `pkg-goto`'s `goto --version`), or a `.version` file to read —
  which is why `wile oscheck`'s own probes are a per-plugin
  patchwork rather than a standard. Nothing to add here.
