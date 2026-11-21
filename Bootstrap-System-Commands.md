# bootstrap_system_commands

Phase 5 of the fresh-machine install story: the system commands
Wile's workflow shells out to that no earlier phase installs —
the apt-provided tools, installed with `apt-get`.

**Status: landed** — upstream `6d225ba` (2026-10-23, with the
0.0.261023 version bump). This page began as the design spec
drafted 2026-10-21 under the working name `bin/bootstrap_linux`
(page: `Bootstrap-Linux.md`); Carlos renamed the script
`bin/bootstrap_system_commands` on 2026-10-23 — the siblings are
named for what they provision, and "system commands" is
`wile oscheck`'s own vocabulary. The page was renamed and
rewritten the same day to record the landed script and its
review. The script takes the reserved slot in README's INSTALL
block, between `./bin/bootstrap_fisher_plugins` and `./bin/bootstrap_install_neovim`.

## Why it exists

With [[bootstrap_ruby_rbenv|Bootstrap-Ruby-Rbenv]] (Ruby),
[[bootstrap_ruby_gems|Bootstrap-Ruby-Gems]] (gems),
[[bootstrap_fish|Bootstrap-Fish]] (the shell), and
[[bootstrap_fisher_plugins|Bootstrap-Fisher-Plugins]] (the plugins)
landed, four system commands that Wile, its tasks, or the template's pane scripts actually invoke were still covered by no phase:

| Command | Tier | Invoked by | `wile oscheck` probes |
|---|---|---|---|
| `diff` | **required** | dictionary, lexicon, compare | `diff --version` |
| `pandoc` | **required** | `wile update` (manpage generation) | `pandoc -v` |
| `tmux` | optional | `.bin/pane`, `.bin/panes` | `tmux -V` |
| `ncal` | optional | `.bin/pane` (the calendar pane) | man-page year (`:man`) |

(`wile oscheck` probes the installed version of each command
from `data/command_version.tsv` and reports it; it compares
against no floor. The gemspec still carries informational
`s.requirements` rows such as `diff: 3.8` and `ncal: 2019`,
which nothing enforces. Note `ncal`'s probe is the `:man` kind
— it reads the year off the man page, so there is no
`ncal --version` number to compare.)

The tiers are Carlos's ruling (2026-10-23). `diff` is required because Wile's own tasks and tests shell out to it (native GNU diff since `15dff42`, replacing `colordiff`); `pandoc` is required since `9a64a56` because `wile update` generates the man page through it.
`tmux` is just optional: nothing in Wile itself invokes it —
only the `.bin/pane` workflow presumes it — and `ncal` is
optional on the same pane-only logic. A missing optional command
earns a notice, not a failure.

## The landed script

- **Form:** a Ruby script in the family idiom (HelpParser CLI,
  unknown arguments exit 64, confirm prompt defaults to No,
  `which`-based presence checks). Its position in the sequence
  guarantees Ruby and `help_parser` are already present. It is
  phase 5, not the last phase —
  [[bootstrap_install_neovim|Bootstrap-Install-Neovim]] follows
  it — and the rbenv script it follows is Ruby, not bash. As family-wide, a recognized flag anywhere wins, so `--help --bogus` exits 0 — the known bootstrap-flags residue, kept as-is.
- **A Linux gate is correct here** — the mirror image of the
  no-Linux-gate decisions for the gems and fisher phases. This
  script's install work is apt work on a Debian-family Linux, so
  it gates on Linux. For users on other Linux systems the table
  above is the *what*; translating it to their package manager
  is theirs (Wile supports the methods its author's system
  runs — `apt-get`).
- **No project-root guard — ruled unnecessary (Carlos,
  2026-10-23).** The original spec asked for one from day one;
  the landed script has none, and needs none: it installs system
  commands and never touches the project tree. A script gates
  only on what it needs to do its job — the same disposition as
  the fisher plugins script.
- **Install only what's missing.** Presence is checked per
  command; if any are missing, one confirm prompt names them,
  then a single `sudo apt-get update` and one targeted
  `sudo apt-get install -y` of the missing set (command name and package name coincide except for `diff`, which installs as the `diffutils` package — see `bin/bootstrap_system_commands:49`). Commands already
  present are reported and left alone — no upgrade sweep; the
  system's apt state belongs to the user. A failed update or
  install aborts with exit 71.
- **End verification re-checks presence.** A required command
  still missing at the end fails with exit 69
  (`EX_UNAVAILABLE`); an optional one prints a notice and the
  script still succeeds. This makes declining the install of a
  required command exit 69 rather than the family's
  decline-exits-1 — **ruled correct by Carlos (2026-10-23):**
  the declined install means a missing required command (`diff` or `pandoc`), the script
  classifies by end state (required prerequisite unavailable),
  and `EX_UNAVAILABLE` is the more specific error.
- **Presence-only, no version floors.** The script checks that
  the commands exist, not their versions. Probing against
  floors is gone with the floors: `wile oscheck` reports
  installed versions and compares them against no floor (see
  [[Technical Debt|Technical-Debt]], "Single-source the version
  floors" — now closed; floors stay hardcoded). For the apt four,
  presence plus a current distro
  is a reasonable stand-in meanwhile; the one command whose
  version genuinely matters is `nvim`, and it is not here —
  see below.

Exit codes: 64 usage, 69 Linux gate or a required command
unavailable at the end, 71 an apt command failed, and an
optional-only miss ends 0. Missing utilities are no longer
fatal by themselves — see the gate-ordering fix below. See
[[Exit Codes|Exit-Codes]].

## The utilities gate ordering (fixed 2026-10-23)

As first landed, `verify_utilities!` ran in `initialize`,
*before* the script checked what was missing: a machine with
all three commands present but no `apt-get` in reach exited 69
even though there was nothing to install — the script
pronounced the system not viable without checking whether
there was any work to do. **Confirmed by Carlos (2026-10-23)**
— "it's possible the existing system is just fine."

Fixed upstream (`623dcca` + `196e6c9`, 2026-10-23): the script
now checks the commands first (`system_commands_check?`), and
an all-present system goes straight to the success line — the
utilities are never consulted. When something *is* missing and
the utilities are absent, `verify_utilities!` warns and falls
through to the end-state classification instead of failing on
its own: a missing required command still exits 69, an
optional-only miss exits `EX_OK` with its notice. Verified in
review across all paths (all-present with no `apt-get` in
`PATH` now exits 0; required missing with no utilities, 69;
declines, apt failure → 71, and install-but-still-missing → 69
all unchanged).

One cosmetic residue was noted in review — on the
no-utilities path the run exited from inside
`verify_utilities!`, so the optional-only case ended `EX_OK`
without printing the final success line — and addressed the
same day (`a461e94`): `verify_utilities!` became the predicate
`utilities_check?` with no exit of its own — the only exit is the
end-state classification in `verify_commands!`
(`bin/bootstrap_system_commands:68-74`, exiting 69 on a required
miss) — control returns to `initialize`, and the verdict line (now
"System commands setup OK.") prints on every successful path. Verified across
all paths; exit codes unchanged. The utilities warning itself
is still worded "Error:", now followed by the explicit OK
verdict on the paths that earn it.

## nvim gets its own script

The original spec covered four commands; the fourth, `nvim`,
was split out by Carlos's ruling (2026-10-23): the `nvim`
install is **not an `apt-get` install**, so it does not belong
in this script. It is the one command whose version genuinely
worries — pre-1.0, with breaking changes between releases —
and apt ships neovim far older than the latest stable
(Debian 12 ships neovim 0.7.2, Ubuntu 24.04 ships 0.9.5); it
must come from the upstream Neovim repo. The follow-on landed
the same day as
[[bootstrap_install_neovim|Bootstrap-Install-Neovim]], which
installs the latest stable release into `~/.local` with a
SHA256 digest check. Keeping this script apt-only is also
what keeps it simple: the one command→package name mapping is
`diff` → `diffutils` (`bin/bootstrap_system_commands:49`), and
there is no second install route.

## Out of scope, deliberately

- **The base system.** The remaining TSV rows — `bash`, `cat`, `clear`, `egrep`, `grep`, `head`, `kill`, `ls`, `man`, `md5sum`, `sort`, `tput`, `tr`, `which` — are coreutils,
  grep, diffutils, man-db, ncurses, and friends: what any
  sensible Linux already has. This phase assumes them, the same
  assumption [[bootstrap_ruby_rbenv|Bootstrap-Ruby-Rbenv]] makes;
  if one is genuinely missing, `wile oscheck` shows it and
  the distro's base install is the fix, not this script.
- **The registry-only rows.** `data/command_version.tsv`
  is a version-probe registry serving every project Wile
  helps maintain, not just Wile's own requirements
  (Carlos's reframing, 2026-10-22 — see
  [[Technical Debt|Technical-Debt]]). The in-code
  `COMMAND_VERSION` constant it replaced is gone.
  Rows like `GET`, `ripper-tags`, `stree`, `todo.sh`, and
  `xdg-open` are never invoked by Wile or its template; they
  belong to other projects. This script installs only what Wile
  and the template actually invoke — it does not install things
  just to turn rows green.

## The tmuxinator gap (install home resolved; config still open)

Noted by Carlos, 2026-10-21: the `tmuxinator` gem was missed by
the gems phase — and the miss was structural. Its only occurrence
in the entire repo was the requirements probe itself (the
in-code `COMMAND_VERSION` registry, since replaced by
`data/command_version.tsv:238`); it was in neither the `Gemfile` nor
`wile.gemspec`, so the bundle-driven
[[bootstrap_ruby_gems|Bootstrap-Ruby-Gems]] could never install it.
That install leg was resolved 2026-11-02: tmuxinator is now a
runtime dependency in the `Gemfile` and `wile.gemspec`
(`e31ffa1`, `~> 3.4, >= 3.4.2`), so it arrives with the gem,
and Carlos ruled the same day that this does not break the
install. What remains open is the configuration: nothing in
Wile invokes `tmuxinator`, and there is still no tmuxinator
configuration for it to run — installing the gem alone delivers
nothing functional. The config work (see
[[Technical Debt|Technical-Debt]], "The tmuxinator configuration
is missing") is still outstanding.

## Review

Fluffy reviewed the landed script and verified it by execution
in sandbox `PATH`s (fake `apt-get`/`sudo`): all present → exit 0
with no prompt; accept → exactly one `apt-get update` and one
targeted install, exit 0; required missing + decline → 69, no
success line; optional missing + decline → notice and success.
`--help`/`--version` exit 0, unknown argument 64; syntax and
rubocop clean. All six review findings were dispositioned by
Carlos on 2026-10-23, as recorded above: `nvim` split out, tmux
optional, probe-against-floors deferred, root guard
unnecessary, decline-of-required exits 69 — and the utilities
gate ordering confirmed, then fixed the same day (see above).
