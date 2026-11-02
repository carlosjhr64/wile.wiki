# wile update

Regenerates `README.md`'s version, copyright, and console-output sections, regenerates `<project>.gemspec` from scraped dependencies, and/or regenerates the man page (`man/<project>.1` from `man/<project>.md` via pandoc) — see "Manpage update" below.

## Help

```console
$ wile help update

## wile update ##
Will update README's version, copyright, and active console blocks.
In ```console blocks, a first line matching:
  $ <project> [<args>] #>>
runs ./bin/<project> [<args>] and inserts its output into the block.
(Only when bin/<project> exists; only run on projects you trust.)
Will also update gemspec and manpage.
You can optionally specify which if not all.
Git status must be clean, unless forced.
Usage:
  wile update [README|gemspec|man] [-f|--force] # update project files
```

## How it works

`lib/wile/tasks/update.rb:26-33`. Requires a clean git tree unless `--force`. With no argument, updates README, gemspec, and manpage; `README`, `gemspec`, or `man` selects one (`UPDATE_USAGE`, `update.rb:17-18`). Afterwards it shows `git diff` of README and gemspec, plus `man/` when a `man/` directory exists (or `up-to-date` in green; in the diff case it also prints `verify updated changes` in red) so you can verify before committing (`do_update_report`, `update.rb:35-42`).

**README update** — `Readme#update!` (`lib/wile/autoloads/readme.rb:29-35`)
rewrites three things in place:

1. Only the version token on the first `\d+\.\d+\.\d+` line is replaced
   (with `Info#version`, i.e. the project's `.version` file, the
   authoritative version); the rest of the line is preserved
   (`readme_version_check`, `readme.rb:40-46`).
2. The copyright line becomes `Copyright (c) <year> <username>`
   (`readme_copyright_check`, `readme.rb:49-56`).
3. Only a ```` ```console ```` block whose *first* line after the fence
   matches `$ <project> <args> #>>` has that command **executed** and its
   output spliced in after the `$` line, replacing whatever was there
   before (`readme_console_check`, `readme.rb:61-78`; `readme_console_insert`, `readme.rb:81-87`). A block whose `$` line is
   second is skipped entirely.

   The console check runs only if `bin/<project>` exists — version and
   copyright still update without it; console blocks do not.

**Gemspec update** — `Gemspec#update!`
(`lib/wile/autoloads/gemspec.rb:9-11`) regenerates the whole
`<project>.gemspec` from the dependency scrape (same data as
[[wile dependencies|wile-dependencies]]): name, version, homepage, author,
email, date, file list (git files minus `.gemignore`), executables, runtime
deps as `~> x.y, >= x.y.z`, `required_ruby_version`, and `s.requirements`
for runtime OS commands. `Gemspec.new` defaults `verbose: false`, so dev
gems and dev OS requirements are excluded from a default `wile update`.
The generated gemspec also contains `s.licenses = ['MIT']`,
summary/description from the README, and `s.require_paths = ['lib']`. The gemspec is built from git-tracked files (`Gemspec#files` uses `Git.files`, `gemspec.rb:25-27`).

**Manpage update** — `Manpage#update!` (`lib/wile/autoloads/manpage.rb:20-29`) regenerates `man/<project>.1` from `man/<project>.md` with `pandoc -s -f markdown -t man` (heading level shifted by −1, title/section/date/footer filled from the project). Three behaviours to know: if `man/<project>.md` does not exist the man target silently does nothing (see CONFUSION T-C2); if `pandoc` is not installed it warns and skips; if pandoc runs and fails it raises, aborting the update (exit `1`). The template ships `man/project.md.erb`, so `wile mkdir` projects start with a man source.

## Examples

```console
$ wile update
$ wile update README
$ wile update gemspec --force
```

## Gotchas

- **Trust assumption:** the text between `$ <project> ` and ` #>>` in README
  console blocks is executed verbatim as a shell command (prefixed with
  `./bin/`). A malicious or mistyped line runs arbitrary commands as you.
  Only run `wile update` on READMEs you trust — including your own, after
  checking what you pasted.
- The console matcher requires the line to start with `$ <project> ` and end
  with ` #>>` exactly; anything else is left alone.
- `update` only *shows* the diff. You commit it yourself.
- Encoding: `bin/wile` pins `Encoding.default_external = Encoding::UTF_8`
  as its first statement, so file reads default to UTF-8 even under a
  `POSIX`/`C` locale (`LANG` unset). Before this fix, `update` and `info`
  crashed with `invalid byte sequence in US-ASCII` in that case
  (exit `70`).
  Note: the Ruby docs discourage this setter in favor of `ruby -E`, but
  `bin/wile`'s shebang is never interpreted when installed as a gem
  (rbenv-shim → RubyGems wrapper → `load` chain), so `-E` isn't available.
