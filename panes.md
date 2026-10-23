# panes

The broadcast half of the template's tmux workstation: `panes` sends
one command to many tmux panes at once. Like [[pane]], it is a Ruby
script shipped in the template's `.bin/` (and in Wile's own `.bin/`;
the two copies are identical), on the path via the per-project
`.config/fish`.

## Usage

```console
$ panes [<cmd> [<pane>+]]
```

- `<cmd>` — a single argument, so quote multi-word commands:
  `panes 'git pull'`. The default command is `pane <i>` for each
  target pane — that is, refresh every pane's [[pane]] dashboard
  with its own number.
- `<pane>+` — the pane numbers to target. With none given, all
  panes in the current window, from `tmux list-panes -F '#P'`.

## How it works

For each target pane, `panes`:

1. Asks tmux what the pane is currently running
   (`pane_current_command`).
2. **Only if the answer is `fish`** does it send anything: the
   command, escaped with `Shellwords.escape`, via
   `tmux send-keys -t ":.<i>" <cmd> Enter`.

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
and — like [[pane]] — it presumes the 11-pane session layout that
nothing in the template yet creates; see
[[Technical Debt|Technical-Debt]].
