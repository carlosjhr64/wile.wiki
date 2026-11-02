# Workstation

The optional multi-pane tmux setup the template is built around.
tmux is optional — Wile is perfectly usable without it. This page
is the setup guide for the workstation, not a requirement.

Current as of wile `e5d8fb9` (2026-11-02). Companion pages:
[[pane]], [[panes]].

## The pieces

- **tmux** — the multiplexer. One window, 11 panes. The tmux binary
  is a declared requirement (`tmux: 3.3`) and an optional system
  command installed by `bootstrap_system_commands` (via apt-get);
  it is not installed by the gem.
- **tmuxinator** — builds the session from a project file.
  Declared as a runtime gem dependency (3.4.2), so it arrives with
  the gem; its `tmuxinator start <project>` command creates the session. It shells out to
  tmux — it does not install tmux. Carlos's ruling, 2026-11-02:
  this does not break the install — tmuxinator is always
  available in RubyGems, and arriving with the gem makes it a
  nice-to-have ready for whenever the user decides to use tmux,
  rather than a dependency only tmux users should pay for.
- **`.bin/panes` and `.bin/pane`** — the consumer side, shipped in
  the template (`.bin/`, root and `cache/` copies identical), on
  PATH in a project via the per-project fish config. `panes`
  broadcasts; `pane` fills one pane.
- **Nothing in the repo or the template creates the session.** The
  reference project below is Carlos's personal config, not a
  shipped file.

## Starting it

1. Save the project below as `~/.config/tmuxinator/project.yml`
   (its `name:` is `project`).
2. `tmuxinator start project` — tmuxinator builds the window.
3. `goto <project>`, then bare `panes` — every idle pane fills
   with its dashboard. Re-run `panes` after a pull or a branch
   switch to refresh.

Focus lands on pane 5 (`startup_pane: 5`), the work pane.

## The reference layout

Carlos's large-display arrangement: 479×124 cells overall. The
yml's pane names (`zero`..`ten`) are positional — index 0..10 in
order. Their roles come from [[pane]]'s presets:

- 0 Git diff (colora), 1 Git status, 2 Lexicon check,
  3 Dictionary check, 4 RuboCop, 5 work (blank by design),
  6 `wile todo`, 7 calendar (`ncal`), 8 file list
  (`wile nvim --list`), 9 git log (last 7), 10 `agy -c`.

```yaml
name: project
enable_pane_titles: true
startup_pane: 5
windows:
  - main:
      layout: 4c49,479x124,0,0{91x124,0,0,76,80x124,92,0[80x36,92,0,79,80x50,92,37,78,80x36,92,88,81],132x124,173,0[132x31,173,0,77,132x60,173,32,80,132x31,173,93,82],80x124,306,0[80x36,306,0,83,80x50,306,37,84,80x36,306,88,85],92x124,387,0,86}
      panes:
        - zero:
          - sleep 0.1
          - clear
        - one:
          - sleep 0.1
          - clear
        - two:
          - sleep 0.1
          - clear
        - three:
          - sleep 0.1
          - clear
        - four:
          - sleep 0.1
          - clear
        - five:
          -
        - six:
          - sleep 0.1
          - clear
        - seven:
          - sleep 0.1
          - clear
        - eight:
          - sleep 0.1
          - clear
        - nine:
          - sleep 0.1
          - clear
        - ten:
          - sleep 0.1
          - clear
```

Each pane runs `sleep 0.1` then `clear` — the shell and greeting
settle, then a clean screen — except pane five, which runs
nothing: it is left empty because that is where you work.
`enable_pane_titles: true` shows pane titles.

## Broadcasting

`panes [<cmd>] [<pane>+]`; any flag shows HELP, exiting 0 only
for `-h`/`--help` alone and 64 otherwise (wile `e5d8fb9`). No arguments:
every idle pane in the current window. Numeric-only arguments:
refresh those panes' dashboards (`pane <idx>`). With a command:
`panes <cmd> <pane>+` runs `pane <idx> <cmd>` in each target — a
blue `# <cmd>:` header, then the command.

Safety: keys go only to panes idle at a fish prompt. A pane
running an editor, a test suite, or `panes` itself is skipped
silently — so the pane you broadcast from never broadcasts to
itself. Panes are addressed in the current window only.

Quoting, fixed in wile `1e6734d`: quoted multi-word arguments
used to lose their quotes in a broadcast — fish stripped them
before `pane` re-joined the arguments, so `panes "grep 'foo bar'
file" 1` ran `grep foo bar file`. `panes` now
`Shellwords.escape`s the command when it builds the action, so
`pane` receives it as a single argument and the inner quotes
survive to the shell that runs it (verified live in a detached
session on this VM).

## Adapting to smaller displays

Two honest routes; neither needs hand-editing layout coordinates:

- **Keep all 11 panes.** The same layout string still works on a
  smaller screen — tmux fits the splits to the client size, so
  panes just get smaller.
- **Fewer panes.** Arrange the panes you want in a live session,
  then capture its layout string with
  `tmux display-message -p '#{window_layout}'` and paste it into
  your project file. Or use one of tmux's named layouts
  (`even-vertical`, `main-vertical`, `tiled`, …) in place of a
  string.

If you drop panes, keep the roles that matter most, in this
order: work (5), status (1), diff (0), rubocop (4) first; then
log (9), lexicon (2), dictionary (3); then todo (6), calendar
(7), file list (8), `agy` (10) as you like. Note the roles are
tied to pane indices in [[pane]]'s presets — a smaller session
with different indices needs the case branches edited (below),
not just a shorter yml.

## Customizing pane

Edit the case branches in your project's `.bin/pane` (the root
copy is yours; `cache/.bin/pane` is the template's, for new
projects). Keep the branch numbers aligned with your yml's pane
order — pane `n` in the yml is index `n`. A pane with no branch
prints only its `#<n>` heading, which is how pane 5 stays blank.
Your edits will show as template drift (Δ) in `wile compare` —
that is expected; compare reports customization, it doesn't
forbid it. `pane` without a number detects its own index via
`tmux display-message -p '#P'`; with a number it uses it directly
and never calls tmux.
