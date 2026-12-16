# Tasks

Wile dispatches to task files in `.wile/` (custom tasks, first) and
`lib/wile/tasks/` (built-ins).
`bin/wile` parses global options with `help_parser`, matches the task
name by unambiguous substring, and calls the matching task method
(dispatch in `lib/wile/run.rb`, matching in `lib/wile/tasks.rb`).
User-defined tasks are documented in [[Custom Tasks|Custom-Tasks]].

## The dispatcher

- **Global options** (`bin/wile`): `-h --help`, `-v --version`,
  `-a --all`, `--batch`, `-c --check`, `-d --dump`, `-f --force`,
  `--format=WORD`, `-l --list`, `--name=WORD`, `--only=CSV`,
  `-q --quiet`, `-r --raw`, `-s --strict`, `-t --trace`, `-y --yes`.
  Word/FILE types are regex-validated; WORD allows hyphens
  (`/\A[\w-]+\z/`). Below that, a "Reserved flags for custom tasks"
  section lists 44 more flags (`--color`, `--config`, `--context`,
  `--detailed`, `--jobs`, `--output`, `--simulate`, …) that custom
  tasks may accept. Being on the global list does not mean a task
  accepts the flag: each task accepts only its own `Set` (see
  [[Options Dictionary|Options-Dictionary]]). The flags accepted by
  task `Set`s are `--all` (gemcheck, oscheck, review),
  `--batch` (test), `--check` (dictionary, lexicon), `--dump`
  (content, gemfile), `--force` (build, cp, install, update),
  `--format` (list), `--list` (nvim, test), `--name` (methods),
  `--only` (review), `--quiet` (test), `--raw` (content, tc),
  `--strict` (review), `--trace` (cp), and `--yes` (dictionary,
  lexicon).
- **Unambiguous substring matching** (`lib/wile/tasks.rb`): a task name
  matches by prefix, then suffix, then substring. Minimum 2 characters.
  Only a *unique* match counts: `wile upd` → `update`, but `wile c`
  matches nothing and raises `UsageError` (exit `64`, with a
  list-help fragment in the message). Bare `wile` with no options
  shows the man page (`man/wile.1` via `man -l` on a tty, else the
  `man/wile.md` text); bare `wile` with options shows the Options
  Dictionary instead. `wile <task> --help` shows the global help;
  task help comes from `wile help <task>`.
- **Argument validation**: each task declares a `Usage` contract
  (`lib/wile/usage.rb`). Bad args raise `UsageError`.
- **Exit codes** (`lib/wile/run.rb`, `handle_error`): `64` bad usage,
  `1` runtime error, `70` internal software error (backtrace to stderr).
  A labeled runtime error translates to its code instead (`NOINPUT:`
  → 66, `DATAERR:` → 65, `STOP:` → 2); only an unlabeled runtime
  error exits `1`. Piping into a closing reader
  (`wile compare | head -5`) exits `0` instead of failing. See
  [[Wile Sysexits|Wile-Sysexits]].

## Task index

| Task | Purpose |
|------|---------|
| [[wile build|wile-build]] | Build the gem package. |
| [[wile bump|wile-bump]] | Bump the version number. |
| [[wile compare|wile-compare]] | Compare the project with the template. |
| [[wile content|wile-content]] | Show a file's methods and names. |
| [[wile cp|wile-cp]] | Copy template files into the project. |
| [[wile dependencies|wile-dependencies]] | List Ruby and system dependencies. |
| [[wile dictionary|wile-dictionary]] | Check and update the dictionary. |
| [[wile gemcheck|wile-gemcheck]] | Find gems missing under the rbenv Ruby. |
| [[wile gemfile|wile-gemfile]] | Print a Gemfile from scraped dependencies. |
| [[wile help|wile-help]] | Show a task's help. |
| [[wile info|wile-info]] | Show project info. |
| [[wile install|wile-install]] | Install the current local project. |
| [[wile lexicon|wile-lexicon]] | Check and update the code lexicon. |
| [[wile list|wile-list]] | List tasks, optionally filtered. |
| [[wile methods|wile-methods]] | Classify methods (unused, undefined, ...). |
| [[wile mkdir|wile-mkdir]] | Scaffold a new project from the template. |
| [[wile note|wile-note]] | Scrape `# NOTE` comments from Ruby files. |
| [[wile nvim|wile-nvim]] | Open project files in nvim. |
| [[wile order|wile-order]] | Suggest a method ordering. |
| [[wile oscheck|wile-oscheck]] | Check system commands and versions. |
| [[wile publish|wile-publish]] | Build, push, archive, commit, tag. |
| [[wile receivers|wile-receivers]] | List names by receiver type. |
| [[wile review|wile-review]] | Walk files through content/order/reek/rubocop. |
| [[wile ruby|wile-ruby]] | List all Ruby files. |
| [[wile tc|wile-tc]] | List the project's custom unit tests. |
| [[wile test|wile-test]] | Run the test suite. |
| [[wile todo|wile-todo]] | Show TODO items. |
| [[wile update|wile-update]] | Update README, gemspec, and manpage. |

## First run

Wile runs on Linux, and the recommended way to use it is from a
local git clone — see [[Install]] for the full sequence (clone,
the bootstrap chain, then `wile install`).

The bootstrap scripts come first because `bin/wile` does
`require_relative '../lib/wile'`, and `lib/wile.rb` requires `colorize`
(while autoloading `HelpParser`) before the gem exists — on a fresh
machine there is no plain `./bin/wile` until the gems phase has run.
Once the fisher phase has installed the plugins, `goto wile` lands
in the project with `bin`/`.bin` on the path and `lib` on `RUBYLIB`,
so bare `wile` resolves even pre-install. The final `wile install`
still gates on a clean tree and a freshly generated gemspec.
