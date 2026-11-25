# agy

Google's Antigravity CLI — `agy`, the command-line form of Google's
agentic coding platform. It is an AI coding agent that works in the
terminal: interactive sessions, headless print mode (`-p`), and
conversations that persist per workspace and can be resumed.

## Managed by `.bin/pane`

Pane 10 of the workstation belongs to `agy`:

```ruby
system('agy -c')
```

`-c` is short for `--continue`: resume the most recent conversation
for the current working directory (Antigravity scopes conversation
history to the workspace, so each project gets its own continuing
thread). Every time [[panes]] refreshes the session, pane 10 comes
back as the same ongoing conversation in that project — see
[[pane]].

## Requirements — the probed row

`agy` has a registry row: the TSV reads `agy agy --version`, so
`wile oscheck` probes it like every other row. What also exists
is a gemspec requirement, `agy: 1.5`, scraped from `.bin/pane`'s
`system('agy -c')` call by the dependencies scrape, with the
version probed live at `wile update` time. Corollary: run
`wile update` on a machine without `agy` and the row drops out
silently — the missing-command warning fires only under verbose
output, which the update does not use.

`agy` is installed from Google's Antigravity distribution and
self-updates (`agy update`); it is not an apt package or a gem,
and no bootstrap phase installs it:

```console
$ curl -fsSL https://antigravity.google/cli/install.sh | bash
```

Reference: [Antigravity CLI docs — Managing conversations](https://antigravity.google/docs/cli/conversations/).
