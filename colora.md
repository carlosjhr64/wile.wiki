# colora

A Ruby gem ([carlosjhr64/colora](https://github.com/carlosjhr64/colora)).
`colora` colorizes terminal output using Rouge's `Terminal256`
formatter; its home use is color-coding a `git diff`, turning the
plain diff into syntax-highlighted output that's easier to scan.

## Managed by `.bin/pane`

Pane 0 of the workstation is the Git Diff pane, and its whole
display is:

```ruby
blue '# Git Diff:'
system('colora')
```

Bare `colora` runs the diff itself: with no file argument and
stdin a TTY, it runs `git diff` and colorizes the result — pane
0 pipes nothing into it.

`pane` declares the dependency without requiring the library — the
`# wile: require 'colora'` line in `.bin/pane` is one of the
"magic comments" the Gemfile/gemspec generators scrape (see
[[wile gemfile|wile-gemfile]] and [[pane]]). `colora`'s other
in-project use is `wile todo`, which runs it over `TODO.md` with
`--on`/`--off` patterns —
`colora --on='^#\sTODO' --off='^#' TODO.md` — highlighting the TODO
section and muting the rest.

## Install and requirements

```console
$ gem install colora
```

It is a runtime dependency of Wile itself (`wile.gemspec`:
`colora ~> 1.0, >= 1.0.250401`), so the bootstrap gems phase
installs it with the bundle on a fresh machine — no separate step.
`wile oscheck` probes it as `colora --version`; it reports the
installed version only, there is no version floor. See
[[wile oscheck|wile-oscheck]].
