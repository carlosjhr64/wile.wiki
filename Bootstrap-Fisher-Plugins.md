# bootstrap_fisher_plugins

Phase 4 of the fresh-machine install story: Fisher and the two fish
plugins Wile's workflow runs on. See [[Install]] for the sequence.

## Why it exists

[[bootstrap_fish|Bootstrap-Fish]] installs the shell, but the workflow
needs the plugin layer on top of it: `carlosjhr64/pkg-goto` provides
`goto` (the directory jumper that triggers `fish_greeting`), and
`carlosjhr64/theme-local` provides that greeting — the hook that
sources each project's `.config.fish` on arrival. Fisher is the
plugin manager both are installed with.

## Gates (up front, in this order)

- **Flags only.** `-h`/`--help` and `-v`/`--version` (provided by
  `help_parser`, as in the other Ruby tooling); anything else exits
  64. A recognized flag anywhere wins, so `--help --bogus` exits 0.
  HelpParser runs at load, before the gates below, and with no
  project-root gate, `--help` works from anywhere.
- **`verify_fish!`.** The `fish` in `PATH` must exist and be ≥ 4.0
  (`fish --version` parsed with `\d+\.\d+`, compared as a
  `Gem::Version`). Failure exits 69, naming found vs. required,
  with run-`./bin/bootstrap_fish`-first and re-run. No downloads
  happen before this gate: Fisher and the plugins target the fish 4
  line the whole workflow assumes.
- **`verify_ruby_min_version!`.** The running Ruby must be ≥ 4.0 —
  `pkg-goto`'s matching runs in Ruby. Failure exits 69, naming the
  required version and the found one, with
  run-`./bin/bootstrap_ruby_rbenv`-first and re-run.
- **`verify_curl!`.** `curl` must be in `PATH` — Fisher downloads
  with `curl`. Failure exits 69, naming the install command and
  re-run.

No Linux gate — deliberately. Everything this script runs is
fish-level work that behaves the same anywhere fish runs, so there
is no `verify_linux!` — gates mirror a script's actual
dependencies, not family uniformity. (The scripts that *do* gate
on Linux are [[bootstrap_ruby_rbenv|Bootstrap-Ruby-Rbenv]],
[[bootstrap_fish|Bootstrap-Fish]],
[[bootstrap_system_commands|Bootstrap-System-Commands]], and
[[bootstrap_install_neovim|Bootstrap-Install-Neovim]].)

No project-root guard either. The script operates on `$HOME`'s fish
configuration, not the project tree, so it works from anywhere.

## Exit codes

Exit codes are classified by cause: 64 usage, 69 unavailable
prerequisite (fish missing or too old, Ruby below 4.0, `curl`
missing, Fisher still below 4.4 after its install), 71 a command
failed (a `fish -c` command). Declining a confirm prompt exits 2
(`EX_NO`). See [[Exit Codes|Exit-Codes]] and
[[Wile Sysexits|Wile-Sysexits]].

## What it does

1. **Ensures Fisher ≥ 4.4.** If Fisher is already present at 4.4 or
   newer, it reports the version and moves on — no refresh.
   Otherwise it offers to install or upgrade with the official
   one-liner, confirm first (default No). The one-liner pipes a
   remote script into `source`, so the prompt shows the repo URL,
   `github.com/jorgebucaran/fisher`:

   ```fish
   curl -sL https://raw.githubusercontent.com/jorgebucaran/fisher/main/functions/fisher.fish | source && fisher install jorgebucaran/fisher
   ```

   After installing, it re-verifies Fisher's version — a Fisher
   still below 4.4 exits 69 with the manual-installation pointer.
   The `curl | source && …` chain keeps a failed download from
   masquerading as a successful install.
2. **Installs the plugins**, one `fisher install` each, in this order,
   after one confirm:

   ```console
   fisher install carlosjhr64/pkg-goto
   fisher install carlosjhr64/theme-local
   ```

   Unconditionally — installing an already-installed plugin *is*
   Fisher's update path (see below), so re-running the script brings
   both plugins to latest. Any command failing aborts with the step
   named — no success line after a failure.
3. On success it prints `Fisher plugins setup complete.`

Every `fish -c` call runs with stdin from `/dev/null`: `fisher
install` in a non-interactive `fish -c` blocks reading stdin until
EOF and hangs forever otherwise.

## Fisher has no versioning

- **No version state.** `fish_plugins` records only plugin specs
  (slugs). There is no lockfile and no record of what was fetched.
- **Installs fetch HEAD.** A plugin spec is `owner/repo[@ref]`;
  with no `@ref` the ref defaults to `HEAD`, and Fisher downloads
  the current tip of the default branch, every time.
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
  `theme-local` reports no version anywhere. `@ref` pinning exists,
  but neither plugin's workflow uses it, and pinning would
  contradict the bring-to-latest bootstrap model — not used.

What `wile oscheck` probes afterwards — not probes the script
itself runs. The script re-verifies Fisher only; a successful
plugin install is the plugins' verification, by design. Oscheck
probes the *installed code*, not any Fisher-tracked state (there
is none), and reports the installed version — it compares against
no floor:

- `fish -c 'fisher --version'`
- `carlosjhr64/theme-local` in `~/.config/fish/fish_plugins`
  (the `:fish_plugin` probe)
- `fish -c 'goto --version'`

The script's own `FISHER_MIN_VERSION = '4.4'` still stands as its
hardcoded floor; oscheck does not re-check it.

The expected end state is a `fish_plugins` file containing all
three slugs: `jorgebucaran/fisher`, `carlosjhr64/pkg-goto`, and
`carlosjhr64/theme-local`.
