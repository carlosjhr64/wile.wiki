# wile publish

The release ritual: verifies the project, runs the full test suite, builds
the gem, pushes it to RubyGems, archives it, then commits, tags, and pushes
git.

## Help

```console
$ wile help publish

## wile publish ##
Usage:
  wile publish <version> # publish a new version
```

## How it works

`lib/wile/tasks/publish.rb:19-25`, in order:

1. `verify_version!` (`publish.rb:29-32`): the argument must match
   `/^\d+\.\d+\.\d+$/` and equal the current project version
   (`Info#verify_version!`, `lib/wile/autoloads/info.rb:33-35`); the version
   must not already exist as a git tag (`Git.already_published!`,
   `lib/wile/autoloads/git.rb:27-30`).
2. `project_ready!` (`publish.rb:42-48`): git tree must be clean, no leftover
   `.gem` — then `Test.test!` runs the
   *entire* test suite. Any failure aborts the publish. Note the
   gemspec-freshness check does *not* run here: `gmu.clean! &&
   gmu.ready!` short-circuits because `clean!` returns `nil` on success,
   so `ready!` (the 5-minute check) is never called in the publish flow,
   and a stale gemspec will not make `project_ready!` refuse.
3. `publish_and_archive!` (`publish.rb:35-40`): `gem build`, then
   `gem push <pkg>` to rubygems.org, then `Project.archive`
   (`lib/wile/autoloads/project.rb:8-14`) moves the `.gem` into `pkg/` and
   appends a `History.txt` entry: `# <version> / <timestamp>` plus the
   `md5sum` of the archived gem.
4. `commit_and_tag!` (`publish.rb:29-33`): `git commit -a -m <version>`,
   `git tag <version>`, `git push`.

## Examples

```console
$ wile bump build
$ wile update
$ wile publish 0.0.261019
```

## Gotchas

- `publish` does not call `bump` or `update` — stamp the version first.
  (A stale gemspec alone will not make `project_ready!` refuse; see
  step 2 above.)
- `Project.archive` renames the gem into `pkg/`. The template ships
  `cache/pkg/README.md` (upstream `f63f3c2`), and `.gitignore` only
  ignores `pkg/*.gem`, so fresh clones and `wile mkdir` projects have a
  tracked `pkg/` and the rename no longer hits `Errno::ENOENT` after
  the push.
- `git push` pushes the current branch with no remote/branch arguments.
