# bootstrap_system_commands

Phase 5 of the fresh-machine install story: the system commands
Wile's workflow shells out to that no earlier phase installs —
the apt-provided tools, installed with `apt-get`. It is a Ruby
script like its siblings, so it needs the Ruby and the gems the
earlier phases guarantee. See [[Install]] for the sequence.

## Why it exists

With [[bootstrap_ruby_rbenv|Bootstrap-Ruby-Rbenv]] (Ruby),
[[bootstrap_ruby_gems|Bootstrap-Ruby-Gems]] (gems),
[[bootstrap_fish|Bootstrap-Fish]] (the shell), and
[[bootstrap_fisher_plugins|Bootstrap-Fisher-Plugins]] (the plugins)
done, four system commands that Wile, its tasks, or the template's
pane scripts actually invoke were still covered by no phase:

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

`diff` is required because Wile's own tasks and tests shell out
to it; `pandoc` is required because `wile update` generates the
man page through it. `tmux` is just optional: nothing in Wile
itself invokes it — only the `.bin/pane` workflow presumes it —
and `ncal` is optional on the same pane-only logic. A missing
optional command earns a notice, not a failure.

## Gates (up front, in this order)

- **Flags only.** `-h`/`--help` and `-v`/`--version` (provided by
  `help_parser`, as in the other Ruby tooling); anything else exits
  64. A recognized flag anywhere wins, so `--help --bogus` exits 0.
  HelpParser runs at load, before the gate below, and with no
  project-root gate, `--help` works from anywhere.
- **Linux-only.** `verify_linux!`: `uname -s != Linux` exits 69
  (`EX_UNAVAILABLE`), naming the detected OS.

This script's install work is apt work on a Debian-family Linux,
so it gates on Linux. For users on other Linux systems the table
above is the *what*; translating it to their package manager is
theirs.

No project-root guard. The script installs system commands and
never touches the project tree, so it works from anywhere.

## Exit codes

Exit codes are classified by cause: 64 usage, 69 unavailable
prerequisite (not Linux, or a required command still missing at
the end), 71 an apt command failed (`apt-get update` or
`install`). There is no decline exit in this script: declining
the install doesn't exit at the prompt — the script classifies
by end state, so a required command still missing exits 69,
while an optional-only miss prints a notice and the script still
succeeds (0). See [[Exit Codes|Exit-Codes]] and
[[Wile Sysexits|Wile-Sysexits]].

## What it does

1. **Checks what's missing.** Presence is checked per command
   (`which`-based); commands already present are reported and
   left alone. If all four are present, the script prints the
   success line and exits 0 — `apt-get` and `sudo` are never
   consulted.
2. **Installs only what's missing.** If any are missing, one
   confirm prompt (default No) names the packages, then a single
   `sudo apt-get update` and one targeted `sudo apt-get install -y`
   of the missing set (command name and package name coincide
   except for `diff`, which installs as the `diffutils` package).
   No upgrade sweep; the system's apt state belongs to the user.
   A failed update or install aborts with exit 71.
3. **Re-checks presence at the end.** A required command still
   missing fails with exit 69 (`EX_UNAVAILABLE`); an optional one
   prints a notice and the script still succeeds.

   If `apt-get` or `sudo` are missing when something needs
   installing, the script warns and falls through to this same
   end-state classification instead of failing on its own: a
   missing required command still exits 69, an optional-only miss
   exits 0 with its notice.

The script checks that the commands exist, not their versions —
presence-only, no version floors.

## nvim gets its own script

nvim is not installed here. It doesn't come from apt — apt ships
neovim far older than the latest stable — so it has its own
phase, [[bootstrap_install_neovim|Bootstrap-Install-Neovim]],
which installs the latest stable release into `~/.local` with a
SHA256 digest check. Keeping this script apt-only is also what
keeps it simple: the one command→package name mapping is
`diff` → `diffutils`, and there is no second install route.

## Out of scope, deliberately

- **The base system.** The remaining TSV rows — `bash`, `cat`,
  `clear`, `egrep`, `grep`, `head`, `kill`, `ls`, `man`, `md5sum`,
  `sort`, `tput`, `tr`, `which` — are coreutils, grep, diffutils,
  man-db, ncurses, and friends: what any sensible Linux already
  has. This phase assumes them, the same assumption
  [[bootstrap_ruby_rbenv|Bootstrap-Ruby-Rbenv]] makes; if one is
  genuinely missing, `wile oscheck` shows it and the distro's
  base install is the fix, not this script.
- **The registry-only rows.** `data/command_version.tsv` is a
  version-probe registry serving every project Wile helps
  maintain, not just Wile's own requirements. Rows like `GET`,
  `stree`, `todo.sh`, and `xdg-open` are never invoked by Wile
  or its template; they belong to other projects. This script
  installs only what Wile and the template actually invoke — it
  does not install things just to turn rows green.
