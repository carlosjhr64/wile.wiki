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
   `.gem`, gemspec touched within 5 minutes — then `Test.test!` runs the
   *entire* test suite. Any failure aborts the publish.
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

- `publish` does not call `bump` or `update` — stamp the version and refresh
  the gemspec first, or `project_ready!` will refuse.
- `Project.archive` renames the gem into `pkg/`, but the template has no
  `pkg/` directory and nothing creates it. The gem is already pushed to
  RubyGems before the archive step runs, so a missing `pkg/` aborts
  *after* the push — publish, tag, and commit never happen. Create `pkg/`
  first (or expect to repair by hand).
- `git push` pushes the current branch with no remote/branch arguments.
