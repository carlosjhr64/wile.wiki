# Zero-Option Exemption

**Adopted 2026-11-02 (Carlos).** A rule for tools that define no
flags at all. It does not soften Wile's flag discipline — it states
where that discipline stops applying.

## The rule

If a command defines **no operational flags**, any option-like
argument (anything starting with `-`) may be treated as a request
for help, and the command exits 0 after printing it.

In Wile's `.bin` scripts the shape is:

```ruby
if ARGV.any? { it.start_with?('-') }
  puts HELP
  exit 0
end
```

## Why this is not a typo hole

Wile's strict rule — an unrecognized flag is `Unrecognized` and
exits 64 — exists because a configurable command can run under
parameters the user did not intend. A typo like `--verboze` for
`--verbose` must fail loudly, before anything runs.

That argument needs a flag namespace to be about. A tool with
zero operational flags has no valid flag to mistype and no
parameter a typo could silently change. There is nothing for a
dash argument to collide with, so the only sensible reading of
one is exploratory: the user is asking how the tool works. Help
with exit 0 answers exactly that question, with no error
spurious to the session.

The two rules therefore live side by side, by interface, not by
taste:

- **Configurable CLI** (`bin/wile` and its tasks, via
  `HelpParser`): flags exist, so an unknown flag is an error,
  exit 64.
- **Zero-option utility** ([[panes]], [[pane]]): no flags exist,
  so any flag is help, exit 0.

See [[Options Dictionary|Options-Dictionary]] for the
configurable side.

## When a tool qualifies

All three, not just the first:

1. **Empty flag namespace.** The tool takes only positional
   arguments, a passthrough string, subcommands, or nothing.
   It exposes no configurable switch of its own.
2. **Action with side effects if misread.** The tool dispatches,
   executes, or orchestrates something — so treating a dash
   argument as data could do real work the user did not ask for.
3. **Halting is the safe move.** Printing usage and stopping
   costs nothing and prevents the unwanted execution.

## The circuit-breaker case

Broadcast tools are where the rule earns its keep. `panes`
types keystrokes into other panes; a mistyped or exploratory
flag must not become a broadcast. Help-first stops the tool
before any `send-keys` happens, so no pane receives anything.
The same holds for any wrapper that would otherwise forward a
flag-like string into a subshell it does not control.

## The price, stated plainly

The exemption is bought with one limitation: a zero-option tool
cannot tell a help request apart from a passthrough string that
happens to start with `-`. Such a string will show help instead
of running. For `panes` and `pane` that is acceptable — their
commands are ordinary shell words — but it is a real boundary,
not a detail to discover by accident.

And the exemption ends the moment the namespace stops being
empty. If a tool gains even one operational flag, an unknown
flag is a typo again, and the strict rule applies. The
exemption is a property of the interface, not a habit of the
tool.

## Examples in Wile

- [[panes]]: no operational flags; any flag prints HELP and
  exits 0, before any pane is targeted.
- [[pane]]: the same check, before any dashboard or command
  runs. Its pane numbers and commands are positional arguments,
  not flags, so the exemption does not swallow them.
