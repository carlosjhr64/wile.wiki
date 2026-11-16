# bootstrap_install_neovim

The last bootstrap phase: Neovim, installed or upgraded in
`~/.local` from the official GitHub releases — the one command
in the install story that does not come from apt.

**Status: landed** — upstream `bfa284c` (2026-10-23), with the
SHA256 digest check added in `7036337` the same day. It takes
the README INSTALL line after
[[bootstrap_system_commands|Bootstrap-System-Commands]].
Carlos's first run upgraded his workstation's `nvim` to the
latest release (v0.12.6).

## Why it exists

`nvim` is the editor the workflow assumes — the `wile nvim`
task exec's it with the project's files, and `.bin/pane` runs
it too — and it is the one command whose version genuinely
worries: pre-1.0, with breaking changes between releases.
`wile oscheck` probes the installed version (`nvim --version`,
`data/command_version.tsv:155`) and enforces no floor, and apt
ships neovim far older than the latest stable: Debian 12 ships
neovim 0.7.2 and Ubuntu 24.04 ships 0.9.5, so an apt install
would leave the user far behind the latest release.

It is therefore its own script, split out of
[[bootstrap_system_commands|Bootstrap-System-Commands]] by
Carlos's ruling (2026-10-23): the `nvim` install is not an
`apt-get` install, and keeping the system-commands script
apt-only keeps it simple. This script's whole job is the one
upstream install.

**This iteration's version policy (Carlos, 2026-10-23):**
install the **latest stable** prebuilt release from
[neovim/neovim releases](https://github.com/neovim/neovim/releases)
— no pinned version, no floor-with-upgrade policy, no
single-sourcing; those return when the deferred
[[Technical Debt|Technical-Debt]] single-sourcing work is
taken up after a full code review.

## The landed script

- **Form:** a Ruby script in the family idiom (HelpParser CLI,
  unknown arguments exit 64, confirm prompt defaults to No).
  No sudo anywhere — the family's rule is that sudo is used only with `apt-get`; this install lands entirely in the user's home. As family-wide, a recognized flag anywhere wins, so `--help --bogus` exits 0 — the known bootstrap-flags residue, kept as-is.
- **Gates, all exit 69:** Linux (the release binary is a Linux
  build), `x86_64` (this iteration is x86_64-only — upstream
  also publishes an arm64 tarball, and the gate's message says
  exactly what was detected), and the utilities it needs,
  `curl` and `tar`.
- **One API fetch learns everything.** `fetch_latest_release!`
  reads `api.github.com/repos/neovim/neovim/releases/latest`
  once and takes both the latest version (the release's
  `tag_name`) and the tarball's SHA256 (the asset's `digest`
  field) from that single response. Unparseable or incomplete
  data aborts 69 — fail-closed: there is no path where a
  missing digest silently skips the checksum below.
- **Freshness check.** The current version is probed from
  `~/.local/bin/nvim` first, falling back to `which nvim` — so
  a stale system nvim elsewhere in `PATH` cannot fool the
  check, and a current one is honestly reported. Already at
  (or past) the latest: `nvim found: v… (latest: v…)` and no
  prompt. Otherwise the prompt names the action —
  `Install nvim v…` or `Upgrade nvim (v… -> v…)` — and
  declining aborts with `EX_NO` (1), nothing created.
- **Download, verify, then — and only then — replace.** The
  tarball downloads to a temp dir; `verify_checksum!` compares
  its SHA256 against the API digest before anything is
  touched. A mismatch aborts with `EX_DATAERR` (65), expected
  and actual printed — before the old install's runtime dirs
  are wiped, so a bad download leaves a working older nvim
  fully intact. Only a verified archive reaches extraction.
- **Extraction replaces the runtime wholesale.** The old
  `~/.local/lib/nvim` and `~/.local/share/nvim/runtime` are
  removed (`CLEAN_DIRS`) and the tarball is unpacked into
  `~/.local` with `--strip-components=1`, so no stale runtime
  files from the previous version survive to mismatch the new
  binary. Download and extraction failures exit 71.
- **End verification** re-probes the installed version against
  the latest (a shortfall exits 69), prints
  `nvim installed: … (v…)`, and warns if `~/.local/bin` is not
  in `PATH` — the one thing the script cannot do for the
  user's shell.

Exit codes: 64 usage, 69 a gate, unfetchable or invalid
release data, or the end check short of the latest; 65
checksum mismatch; 71 download or extraction failed; 1
declined; 0 success. See [[Exit Codes|Exit-Codes]].

## The checksum

Neovim's releases publish **no checksum file** — there is no
`shasum.txt` or per-asset `.sha256sum` among the v0.12.6
assets. The digest the script checks against is the one
GitHub's API computes and exposes per asset, learned in the
same fetch as the version. That makes the check an
**integrity** check — it catches corruption, truncated
downloads, and wrong-asset mixups — not authenticity against
a compromised GitHub; but the script already trusts GitHub
for the version answer and the binary itself, so no new trust
is assumed, and `curl -f` over TLS alone does not catch a
cleanly-closed-but-short transfer.

Elsewhere in the family this gap does not arise: apt,
ruby-build, and bundler each verify their own downloads, and
Fisher's `curl | source` has no published checksum to check
against. The Neovim tarball was the family's one direct
download of an executable with a verification source
available — now used.

## Review

Fluffy reviewed both commits and verified by execution: the
full sandbox matrix (fresh install, already-latest with no
prompt, upgrade with stale-runtime cleanup, decline → 1 with
nothing created, download failure → 71 with the old install
untouched, fetch failure → 69, missing `curl` → 69,
non-x86_64 → 69, `PATH` notice) and, for the digest check,
a digest mismatch aborting at 65 with the old v0.11.0 install
and its runtime markers intact. Live end-to-end runs against
the real GitHub installed a working NVIM v0.12.6, printing
`SHA256 verified: 474430d5…` — the digest independently
confirmed against a manually hashed download. Syntax,
rubocop, and reek clean; `tc_version` passes. One slip in
the landing commit — `.lexicon` not regenerated for the new
script's vocabulary — was fixed in the digest commit
(`.lexicon` +40; set verified identical).
