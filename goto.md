# goto

Directory jumping, with the project's environment applied on
arrival. `goto` is not one program but a pair of Carlos's Fisher
plugins, designed to work together:

- **`carlosjhr64/pkg-goto`** provides the `goto` command — a fuzzy
  directory finder and `cd`.
- **`carlosjhr64/theme-local`** provides the `fish_greeting` that
  `goto` invokes after landing — the hook that applies the new
  directory's local environment.

Neither half does the other's job: `pkg-goto` alone is just a jump,
and `theme-local`'s greeting would only ever run at shell startup
without something to call it on arrival. Together they are the
"environment is part of the project" mechanism (see [[Home]]).

## Usage

```console
$ goto [<basename>...]
```

The matcher is an embedded Ruby script (`pkg-goto_ruby_code` —
fish wraps it, Ruby does the glob/regex work, which is why the
fisher-plugins phase gates on Ruby ≥ 4.0). It resolves, in order:

1. **No arguments** → `$HOME`.
2. **One argument naming an environment variable** whose value is
   a directory → that directory.
3. **`$HOME/<argument>` is a directory** → that directory (with a
   second argument, it becomes the search root instead).
4. **Fuzzy search** under the root: the arguments become a pattern
   — dots escaped, arguments joined with `.*`, anchored at the end
   of the path — matched against every subdirectory. An argument
   starting with `.` turns on dotfile matching. Of the matches,
   the *shortest path* wins.

On a match, `goto` does a `builtin cd`, then — if `fish_greeting`
exists — calls it explicitly, and returns success. On no match it
prints `# Directory not found.` to stderr and fails. Current
version: 2.1.1 (`goto --version`).

## theme-local: the arrival hook

Fish runs `fish_greeting` itself only when a shell starts.
`theme-local` defines it to read the *current* directory:

```fish
function fish_greeting
  if test -e .config.fish
    source .config.fish
  end
  if test -e .greeting
    cat .greeting
  end
end
```

Its prompt and title functions follow the same local-dotfiles
pattern: the prompt comes from `.prompt` if present (else the
directory basename), and the terminal title from `.title`, with
`.version` and `.ruby-version` appended when they exist. The theme
is "local" because every directory restyles and re-configures the
shell for itself.

What `.config.fish` does in a Wile project is the template's two
lines (`cache/.config.fish`):

```fish
set -gx fish_user_paths bin .bin
set -gx RUBYLIB lib
```

So arriving in a project puts its `bin/` and `.bin/` on the path
and its `lib/` on `RUBYLIB` — which is why bare `wile`, [[pane]],
and the rest of the template's commands resolve in a fresh clone
with no install step. It is, in effect, direnv implemented through
fish's greeting hook.

## The catch: plain `cd` doesn't do this

Fish's greeting fires at shell startup, not on directory change,
and nothing hooks plain `cd`. Moving with `cd` lands you in the
directory *without* its environment; moving with `goto` lands you
with it. The workflow therefore treats `goto` — not `cd` — as the
way into a project (the README's install flow reads `cd wile` for
everyone else; in Carlos's environment that step is a `goto wile`,
see [[Tasks]]).

## Install and requirements

Both plugins are Fisher packages, installed by the
[[bootstrap_fisher_plugins|Bootstrap-Fisher-Plugins]] phase:

```console
$ fisher install carlosjhr64/pkg-goto
$ fisher install carlosjhr64/theme-local
```

Mind the names: the repo is **pkg-goto** (`carlosjhr64/goto`
404s). `wile oscheck` probes them as `carlosjhr64/pkg-goto`
(`fish -c 'goto --version'`, `data/command_version.tsv:25`) and
`carlosjhr64/theme-local` (a `:fish_plugin` presence probe,
`data/command_version.tsv:26` — theme-local reports no version
anywhere, so the probe returns `0` when the plugin is listed).
There are no version floors any more — `oscheck` reports the
installed version only. See [[wile oscheck|wile-oscheck]].
