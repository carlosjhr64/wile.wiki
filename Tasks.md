# Tasks

Wile dispatches to task files in `.tasks/` (custom tasks, first) and
`lib/wile/tasks/` (built-ins).
`bin/wile` parses global options with `help_parser`, fuzzy-matches the task
name, and calls the matching task method (dispatch in `lib/wile/run.rb`,
fuzzy matching in `lib/wile/tasks.rb`). User-defined tasks are documented
in [[Custom Tasks|Custom-Tasks]].

## The dispatcher

- **Global options** (`bin/wile`): `-h --help`, `-v --version`,
  `-a --all`, `--batch`, `-c --check`, `-d --dump`, `-f --force`,
  `--format=WORD`, `-l --list`, `--name=WORD`, `--only=CSV`,
  `-q --quiet`, `-r --raw`, `-s --strict`, `-t --trace`, `-y --yes`.
  Word/FILE types are regex-validated; WORD now allows hyphens
  (`/^[\w-]+$/`). Below that, a "Reserved flags for custom tasks"
  section lists 44 more flags (`--color`, `--config`, `--context`,
  `--detailed`, `--jobs`, `--output`, `--simulate`, …) that custom
  tasks may accept. Being on the global list does not mean a task
  accepts the flag: each task accepts only its own `Set` (see
  [[Options Dictionary|Options-Dictionary]]). The flags that went
  live in task `Set`s are `--all` (gemcheck, oscheck, review),
  `--batch` (test), `--check` (dictionary, lexicon), `--dump`
  (content), `--force` (build, cp, install, update), `--format`
  (list), `--list` (nvim, test), `--name` (methods), `--only`
  (review), `--quiet` (test), `--raw` (content, tc), `--strict`
  (review), `--trace` (cp), and `--yes` (dictionary, lexicon);
  `--config`, `--detailed`, `--output`, and `--simulate`
  moved to Reserved.
- **Fuzzy matching** (`lib/wile/tasks.rb:15-19`): a task name matches by prefix,
  then suffix, then substring. Minimum 2 characters. Only a *unique*
  match counts: `wile upd` → `update`, but `wile c` matches nothing
  and raises `UsageError` (exit `64`, with a list-help fragment in
  the message). Bare `wile` with no options shows the man page
  (`man/wile.1` via `man -l` on a tty, else the `man/wile.md` text);
  bare `wile` with options shows the Options Dictionary instead
  (`run.rb:50-51`). `wile <task> --help` shows the global help; task
  help comes from `wile help <task>`.
- **Argument validation**: each task declares a `Usage` contract
  (`lib/wile/usage.rb`). Bad args raise `UsageError`.
- **Exit codes** (`lib/wile/run.rb`, `handle_error`, sysexits): `64` bad usage,
  `1` runtime error, `70` internal software error (backtrace to stderr).
  The conversion landed at `c695f10`: `handle_error` exits `EX_USAGE` /
  `EX_FAIL` / `EX_SOFTWARE` via the `Wile::Sysexits` constants (landed
  `f9377a3`) — see [[Wile Sysexits|Wile-Sysexits]].
- **Known debt, resolved**: piping into a closing reader
  (`wile compare | head -5`) used to raise `EPIPE` and exit `70`
  with a backtrace; it now exits `EX_OK` (`run.rb:79-81`, landed
  `9a4c76a`). `UsageError` construction masking the real error is
  fixed too (`usage.rb:8-14` guards nil help; `help.rb:13-21`
  raises `ArgumentError`, no bare ENOENT; L9 closed in the wiki
  (`a7a3d83`, a wiki commit).

## Task index

| Task | Purpose |
|------|---------|
| [[wile build|wile-build]] | Build the gem package. |
| [[wile bump|wile-bump]] | Bump the version number. |
| [[wile compare|wile-compare]] | Compare the project with the template. |
| [[wile content|wile-content]] | Show a file's methods and names. |
| [[wile cp|wile-cp]] | Copy template files into the project. |
| [[wile dependencies|wile-dependencies]] | List Ruby and system dependencies. |
| [[wile dictionary|wile-dictionary]] | Check and update the spelling dictionary. |
| [[wile gemcheck|wile-gemcheck]] | Find gems missing under the current rbenv Ruby. |
| [[wile gemfile|wile-gemfile]] | Print a Gemfile from scraped dependencies. |
| [[wile help|wile-help]] | Show a task's help. |
| [[wile info|wile-info]] | Show project info. |
| [[wile install|wile-install]] | Install the current local project. |
| [[wile lexicon|wile-lexicon]] | Check and update the code lexicon. |
| [[wile list|wile-list]] | List tasks, optionally filtered. |
| [[wile mkdir|wile-mkdir]] | Scaffold a new project from the template. |
| [[wile note|wile-note]] | Scrape `# NOTE` comments from Ruby files. |
| [[wile nvim|wile-nvim]] | Open project files in nvim. |
| [[wile order|wile-order]] | Suggest a method ordering. |
| [[wile oscheck|wile-oscheck]] | Check system commands and versions. |
| [[wile publish|wile-publish]] | Build, push, archive, commit, tag. |
| [[wile review|wile-review]] | Walk files through content/order/reek/rubocop. |
| [[wile ruby|wile-ruby]] | List all Ruby files. |
| [[wile methods|wile-methods]] | Classify methods (unused, undefined, ...). |
| [[wile tc|wile-tc]] | List the project's custom unit tests. |
| [[wile test|wile-test]] | Run the test suite. |
| [[wile todo|wile-todo]] | Show TODO items. |
| [[wile update|wile-update]] | Update README and gemspec. |

## First run

Wile is not on RubyGems, and it runs only on Linux. The README's
INSTALL block is the flow: clone, run the bootstrap chain (one gated
script per layer — Ruby, gems, fish, fisher plugins, system commands,
neovim), then install:

```console
$ git clone https://github.com/carlosjhr64/wile.git
$ cd wile
$ ./bin/bootstrap_ruby_rbenv
$ ./bin/bootstrap_ruby_gems
$ ./bin/bootstrap_fish
$ ./bin/bootstrap_fisher_plugins
$ ./bin/bootstrap_system_commands
$ ./bin/bootstrap_install_neovim
$ wile install
```

The bootstrap scripts come first because `bin/wile` does
`require_relative '../lib/wile'`, and `lib/wile.rb` requires `colorize`
(while autoloading `HelpParser`) before the gem exists — on a fresh
machine there is no plain `./bin/wile` until the gems phase has run. In Carlos's own environment the `cd` above
is a [[goto]] `wile`: `pkg-goto` + `theme-local` source the project's
`.config/fish` on arrival, putting `bin`/`.bin` on the path and `lib`
on `RUBYLIB`, so bare `wile` resolves even pre-install. The final
plain `wile install` still gates on a clean tree and a recently
touched gemspec — see [[Technical Debt|Technical-Debt]].
