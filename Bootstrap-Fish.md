# bootstrap_fish

Phase 3 of the fresh-machine install story: a standalone Ruby script
(`bin/bootstrap_fish`) that sets up the fish shell layer — fish >= 4.0,
rbenv initialization inside fish, and fish as the default login shell.
Steps that change the system ask first. See [[Install]] for the sequence.

It is *not* a `wile` task. It is written in Ruby, which is why it runs
third: [[bootstrap_ruby_rbenv|Bootstrap-Ruby-Rbenv]] guarantees the Ruby,
and [[bootstrap_ruby_gems|Bootstrap-Ruby-Gems]] guarantees the gems —
this script loads `help_parser` through `lib/wile.rb`'s autoload, so
it cannot even start until both earlier phases have run.

## Gates (up front, in this order)

- **Flags only.** `-h`/`--help` and `-v`/`--version` (provided by
  `help_parser`, as in the other Ruby tooling); anything else exits
  64. A recognized flag anywhere wins, so `--help --bogus` exits 0.
  HelpParser runs at load, before the gates below, and with no
  project-root gate, `--help` works from anywhere.
- **Linux-only.** `verify_linux!`: `uname -s != Linux` exits 69
  (`EX_UNAVAILABLE`), naming the detected OS.
- **rbenv present.** `verify_rbenv!`: `~/.rbenv/bin/rbenv` must be
  executable, or the script exits 69 telling you to run
  `./bin/bootstrap_ruby_rbenv` first and re-run. The gate probes the
  exact path the generated config line will point at — not
  `which rbenv` — and it runs before anything is installed or edited.
  Without it, the script would write an rbenv init line into fish's
  config for an rbenv that isn't there, and every interactive fish
  startup would error.

## Exit codes

Exit codes are classified by cause: 64 usage, 69 unavailable
prerequisite (not Linux, rbenv missing, fish still missing or too
old after the apt attempt), 71 a command failed (`apt-get update`
or `install`, `chsh`). Declining the rbenv-config prompt exits 2
(`EX_NO`). The other two prompts only skip on a decline: declining
the apt install attempt falls through to the manual-instructions
exit (69), while declining to make fish the default shell lets the
script finish (0). See [[Exit Codes|Exit-Codes]] and
[[Wile Sysexits|Wile-Sysexits]].

## What it does

1. **Ensures fish >= 4.0.** If the installed fish already qualifies, it
   reports it and moves on. Otherwise it explains how Wile uses fish —
   the per-project `.config.fish` / `.greeting` mechanism that
   `carlosjhr64/theme-local` applies on arrival — then tries to install.
2. **Installs via apt — only when that can work.**
   `apt_fish_available?` reads the `apt-cache policy fish` candidate
   first: if the candidate is older than 4.0 (e.g. Debian 12 offers
   3.6, Ubuntu 24.04 offers 3.7), it says so and skips the attempt
   entirely, rather than running a long `apt-get update` and installing
   a fish that still fails the requirement. If the candidate qualifies
   and you confirm, it runs `sudo apt-get update` and
   `sudo apt-get install -y fish` (either failing exits 71,
   `EX_OSERR`). Declining the install simply skips the apt attempt.
   Afterwards it re-checks the installed version; if fish is still
   missing or too old — whether apt couldn't provide it or you
   declined — it exits 69 with manual instructions: install
   a current fish following https://fishshell.com/ and re-run.
3. **Configures rbenv in fish.** Appends this line to
   `~/.config/fish/config.fish` (creating the directory if needed),
   confirm first; declining aborts with exit 2, after first printing
   the manual instructions — the exact init line, the config path, and
   to re-run the script afterwards — so aborting doesn't leave the user
   guessing. Idempotent: if the file already mentions `rbenv init`, it
   reports that and skips.

   ```
   status --is-interactive; and ~/.rbenv/bin/rbenv init - --no-rehash fish | source
   ```

4. **Offers fish as the default shell.** If `$SHELL` isn't the fish
   path, it offers `chsh -s <fish>` (declining just skips the step);
   a failed `chsh` exits 71. On success the script ends
   with `Fish setup complete: fish, version …`.

## Gotchas

- Run it after the rbenv and gems phases — see the INSTALL sequence
  in the README.
- On Debian 12 / Ubuntu 24.04 stock archives, the manual fishshell.com
  path *is* the path; the apt branch only fires where a >= 4.0
  candidate exists.
- This script deliberately does **not** install fisher or the plugins
  (`carlosjhr64/pkg-goto`, `carlosjhr64/theme-local`). That's the next
  phase, [[bootstrap_fisher_plugins|Bootstrap-Fisher-Plugins]] — one
  script per layer.
