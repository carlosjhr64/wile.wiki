# bootstrap_install_neovim

The last bootstrap phase: Neovim, installed or upgraded in
`~/.local` from the official GitHub releases — the one command
in the install story that does not come from apt. See [[Install]]
for the sequence.

## Why it exists

`nvim` is the editor the workflow assumes — the `wile nvim`
task exec's it with the project's files, and `.bin/pane` runs
it too — and it is the one command whose version genuinely
worries: pre-1.0, with breaking changes between releases.
`wile oscheck` probes the installed version (`nvim --version`)
and enforces no floor, and apt ships neovim far older than the
latest stable, so an apt install would leave the user far
behind the latest release.

It is therefore its own script, split out of
[[bootstrap_system_commands|Bootstrap-System-Commands]]: the
`nvim` install is not an `apt-get` install, and keeping the
system-commands script apt-only keeps it simple. This script's
whole job is the one upstream install.

Version policy: install the **latest stable** prebuilt release
from [neovim/neovim releases](https://github.com/neovim/neovim/releases)
— no pinned version.

## Gates (up front, in this order)

- **Flags only.** `-h`/`--help` and `-v`/`--version` (provided by
  `help_parser`, as in the other Ruby tooling); anything else exits
  64. A recognized flag anywhere wins, so `--help --bogus` exits 0.
  HelpParser runs at load, before the gates below, and with no
  project-root gate, `--help` works from anywhere.
- **Linux-only.** `verify_linux!`: `uname -s != Linux` exits 69
  (`EX_UNAVAILABLE`), naming the detected OS. The release binary
  is a Linux build.
- **`x86_64`-only.** `verify_arch!`: `uname -m` must be `x86_64`,
  else it exits 69, naming what was detected.
- **Utilities.** `verify_utilities!`: `curl` and `tar` must be in
  `PATH`, else it exits 69, naming the missing ones.

No sudo anywhere: the install lands entirely in the user's home.

## Exit codes

Exit codes are classified by cause: 64 usage, 69 a gate,
unfetchable or invalid release data, or the end check short of
the latest; 65 checksum mismatch; 71 download or extraction
failed. Declining the install prompt exits 2 (`EX_NO`). See
[[Exit Codes|Exit-Codes]] and [[Wile Sysexits|Wile-Sysexits]].

## What it does

1. **Fetches the latest release.** One call to
   `api.github.com/repos/neovim/neovim/releases/latest` learns
   both the latest version (the release's `tag_name`) and the
   tarball's SHA256 (the asset's `digest` field). Unparseable or
   incomplete data aborts 69 — fail-closed: there is no path
   where a missing digest silently skips the checksum below.
2. **Checks freshness.** The current version is probed from
   `~/.local/bin/nvim` first, falling back to `which nvim` — so
   a stale system nvim elsewhere in `PATH` cannot fool the
   check, and a current one is honestly reported. Already at
   (or past) the latest: `nvim found: v… (latest: v…)` and no
   prompt. Otherwise the prompt names the action —
   `Install nvim v…` or `Upgrade nvim (v… -> v…)` — and
   declining aborts with exit 2, nothing created.
3. **Downloads, verifies, then — and only then — replaces.**
   The tarball downloads to a temp dir; the SHA256 is compared
   against the API digest before anything is touched. A mismatch
   aborts with exit 65, expected and actual printed — before the
   old install's runtime dirs are wiped, so a bad download leaves
   a working older nvim fully intact. Only a verified archive
   reaches extraction.
4. **Extraction replaces the runtime wholesale.** The old
   `~/.local/lib/nvim` and `~/.local/share/nvim/runtime` are
   removed and the tarball is unpacked into `~/.local` with
   `--strip-components=1`, so no stale runtime files from the
   previous version survive to mismatch the new binary.
   Download and extraction failures exit 71.
5. **End verification** re-probes the installed version against
   the latest (a shortfall exits 69), prints
   `nvim installed: … (v…)`, and warns if `~/.local/bin` is not
   in `PATH` — the one thing the script cannot do for the
   user's shell.

## The checksum

Neovim's releases publish **no checksum file** — there is no
`shasum.txt` or per-asset `.sha256sum`. The digest the script
checks against is the one GitHub's API computes and exposes per
asset, learned in the same fetch as the version. That makes the
check an **integrity** check — it catches corruption, truncated
downloads, and wrong-asset mixups — not authenticity against
a compromised GitHub; but the script already trusts GitHub
for the version answer and the binary itself, so no new trust
is assumed, and `curl -f` over TLS alone does not catch a
cleanly-closed-but-short transfer.

Elsewhere in the family this gap does not arise: apt,
ruby-build, and bundler each verify their own downloads, and
Fisher's `curl | source` has no published checksum to check
against. The Neovim tarball is the family's one direct download
of an executable with a verification source available.
