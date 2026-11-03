# Custom Tasks

A project can define its own tasks. Put a Ruby file in the project's
`.tasks/` directory and it becomes a task, with no registration step:
`wile <name>` runs it, `wile help <name>` shows its help, and
`wile list <name>` lists it, exactly like a built-in task. Custom tasks
take precedence over built-ins of the same name, so the user can
override a built-in task (Carlos, 2026-11-03: overriding is supported,
not just a side effect of the lookup order).

Landed at wile `c7ffacb` (version `0.3.261103`): custom tasks in
`.tasks/` with the hello demo, direct absolute autoload paths in `Run`,
and `.tasks/` support in compare. The root guard landed in the same
range applies to built-in project tasks only — see *Project root*
below.

## Creating a task

Create `.tasks/<name>.rb` at the project root. The file reopens
`Wile::Tasks` and defines one method whose name matches the file's
basename. The file is required, not executed, so it needs no shebang
and the usual mode (`644`) is correct. The shipped demo, `.tasks/hello.rb`
(and its template twin `cache/.tasks/hello.rb`), is the whole pattern:

```ruby
# frozen_string_literal: true

# ## wile hello ##
# Usage:
#   wile hello # prints Hello World
module Wile
  # This file is loaded upon a :hello task request.
  class Tasks
    def hello(_options)
      puts 'Hello World'
    end
  end
end
```

The header matters. Help is scraped from the file itself
(`Help.scrape_help`, `lib/wile/help.rb:18-30`): scraping starts at the
first comment line beginning `# #` and yields every comment line until
the first non-comment line. Follow the demo's shape — a
`# ## wile <name> ##` header, then a `Usage:` block — and `wile help`
and `wile list` work with no extra wiring. The method takes one
argument, the parsed global options; name it `_options` when the task
ignores it.

## How dispatch works

`Tasks#initialize` (`lib/wile/tasks.rb:10-13`) builds the task list
from `Dir.glob('.tasks/*.rb')` first, then the built-ins in
`lib/wile/tasks/*.rb`, taking basenames and deduping with `.uniq`.
The custom-first order is what gives a custom task precedence, and the
dedup is what makes an override findable at all: without it, a
duplicated name would make `find`'s uniqueness check fail and the task
unfindable.

Matching is the same fuzzy matching as for built-ins
(`Tasks#find`, `lib/wile/tasks.rb:15-19`): prefix, then suffix, then
substring, minimum 2 characters, and only a unique match counts.
`Run#run` (`lib/wile/run.rb:35-49`) then requires the custom file if
one exists for the matched task, otherwise the built-in, and calls the
method. Only the requested task file is required. `wile list` and
`wile help` only read help text; they never execute custom task code,
so listing a project cannot run an arbitrary task.

## Options and arguments

Unknown flags are rejected by the global parse in `bin/wile` before
any task runs (`Unrecognized`, exit `64`), so a custom task never sees
a flag outside the global allow-list (see
[[Options Dictionary|Options-Dictionary]]). Argument and flag
validation inside the task is the author's job, using the same `Usage`
contract built-ins use (`lib/wile/usage.rb`): declare a usage message
and validators and call `Usage.new(options, ...)`, as built-in tasks
do. A custom task that skips that step silently accepts any
globally-parseable flag — for the demo, `wile hello --bogus` is
rejected globally, but `wile hello --force` would parse and be
ignored.

## Overriding a built-in

Because custom tasks are prepended, `.tasks/version.rb` defining
`version` replaces the built-in `version` task, including its help:
`wile help version` shows the custom header, and `wile version` runs
the custom method. This is supported behaviour, verified end to end
at `c7ffacb`. It follows that overriding is a sharp tool: the
project's own task silently wins, with no warning, so an override
should be deliberate and its help header should say what changed.

## Project root

Custom tasks are context-dependent: a custom task exists only where
a `./.tasks/` directory containing it exists. Discovery is relative
to the current directory, not to the project root, so from a
subdirectory a custom task is not found at all: `wile hello` from
`lib/` gives `No tasks matched 'hello'`, exit `64`. That is correct
behaviour, not a failure to locate the project root — outside its
context, the `hello` task does not exist (Carlos, 2026-11-03, closing
the open question from the `eb1bf58..49838a7` review). Note the
asymmetry with built-ins since `c7ffacb`: built-in project tasks are
found anywhere but carry the `Utilities.verify_project_root!` guard,
so from a subdirectory they fail clearly (exit `66`,
`.version not found`), while a custom task simply is not there.
Global tasks (`help`, `list`, `mkdir`, `requirements`, `gemcheck`,
`content`, `order`) are unguarded and run from anywhere, though
`list` from a subdirectory naturally shows no custom tasks.

## Compare and packaging

`wile compare` treats template custom tasks like other template
files (see [[wile compare|wile-compare]]): `.tasks/` is in
`EXPECTED_CHANGES` (`lib/wile/tasks/compare.rb:30-38`), so a modified
template custom task shows blue `Δ`, and `.tasks/` is rejected from
`# Missing:` (`compare.rb:48-53`), so deleting a template custom
task does not warn. A custom task with no template counterpart — one
the user created from scratch in `.tasks/` — is invisible to compare
by design: compare only iterates template files, so it is neither
listed, matched, nor flagged in any state.

Packaging follows the same split. The root `.tasks/hello.rb` is
excluded from the gem by `.gemignore`'s dot-file rule, while the
template twin `cache/.tasks/hello.rb` ships in the gem (in
`wile.gemspec`'s `s.files` since `d2835ff`) and lands in scaffolded
projects via the template — see
[[Template Files|Template-Files]]. A project's own `.tasks/` files
are project-local and never ship in the gem.

## Examples

```console
$ wile hello
Hello World
$ wile help hello

## wile hello ##
Usage:
  wile hello # prints Hello World
$ wile list hello --list
+ hello: prints Hello World
```
