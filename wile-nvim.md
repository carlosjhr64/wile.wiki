# wile nvim

Opens the project's standard files in nvim, optionally filtered by matchers.

## Help

```console
$ wile help nvim

## wile nvim ##
Opens project standard files in Neovim.
Options:
  --list # list files instead of launching Neovim
Usage:
  wile nvim [<match>+] [--list] # spawn nvim with(matching) files
```

## How it works

The file list comes from `NvimFiles#nvim_files`: `README.md` first,
then executable `bin/*` files, then `lib/**/*.rb` ranked by how the
code requires itself — `lib/<project>.rb` first, then files in the
order its `require_relative`/`autoload` lines pull them in
(`nvim_ranks`), then `lib/<project>/requires.rb` ordering
(`more_ranks`), then the rest sorted by depth. That sequence is
right, but the mechanism is depth-major, not pull order: both rank
lists end with a depth sort (`sort_by { it.count('/') }`), and `more`
is appended after `ranks` — so pull order survives only within the
same depth. Live `wile nvim --list` happens to show pull order (the
ranked files are all at the same depth), but a deeper file pulled
early would sort after a shallower file pulled later. With `--list`
it prints the list; otherwise it `exec`s `nvim` with the files.
Matchers filter the list by filename regex.

## Examples

```console
$ wile nvim
$ wile nvim order --list
```

## Gotchas

- Without `--list` this replaces the wile process with nvim (`exec`) —
  there is no return.
- The ranking only understands `require_relative` and `autoload` lines in
  the two canonical files; anything else falls to depth-sorted order.
