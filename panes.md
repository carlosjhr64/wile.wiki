# panes

The broadcast half of the template's tmux workstation: `panes` sends
one command to many tmux panes at once. Like [[pane]], it is a Ruby
script shipped in the template's `.bin/` (and in Wile's own `.bin/`;
the two copies are identical), on the path via the per-project
`.config/fish`.

## Usage

```console
$ panes [<cmd>] [<pane>+]
$ panes [<pane>+] # numeric-only: refresh each pane's dashboard
$ panes [-h | --help] # Any flag displays this help
```

- `<cmd>` — a single argument, so quote multi-word commands:
  `panes 'git pull'`. Any flag prints HELP and exits 0 before
  anything is sent — the
  [[Zero-Option Exemption|Zero-Option-Exemption]]: `panes`
  defines no operational flags. If the arguments are purely numeric pane
  indices, the command defaults to `pane <i>` for each target pane
  — that is, refresh every pane's [[pane]] dashboard with its own
  number.
- `<pane>+` — the pane numbers to target. With none given, all
  idle panes in the current window, from a single
  `tmux list-panes -F '#P #{pane_current_command}'` query.

## How it works

`panes` asks tmux once for every pane's number and current
command (`tmux list-panes -F '#P #{pane_current_command}'`),
keeps the idle fish panes, and sends to each target among them
via direct `system('tmux', 'send-keys', '-t', ":.<i>", <cmd>,
'Enter')` — no shell wrapping.

The fish check is the safety property. A pane busy running an editor
or a test suite never has keystrokes typed into it; only panes
sitting at a fish prompt receive the command. Panes that don't
qualify are skipped silently.

The typical flow: arrive in a project ([[goto]] `<project>`, whose
greeting hook sets up the per-project environment), then run bare
`panes`. Every idle pane fills with its assigned dashboard — git
diff, status, lexicon and dictionary checks, rubocop, todos,
calendar, file list, log, and the AI CLI — and the session is ready.
Run `panes` again after a pull or a branch switch to refresh all of
them at once.

## Limits

`panes` addresses panes in the *current* window only (`":.<i>"`),
and — like [[pane]] — it presumes the 11-pane session layout;
no session ships in the template (see [[Workstation]] for the
reference project). Quoted multi-word arguments used to lose
their quotes in a broadcast — fish stripped them before
[[pane]] re-joined the arguments. Fixed in wile `1e6734d`:
`panes` now `Shellwords.escape`s the command when it builds
the action, so `pane` receives it as a single argument and the
inner quotes survive to the shell that runs it (verified live
in a detached session: `panes "grep 'foo bar' file" 1` ran
`grep` with pattern `foo bar` on `file`).
