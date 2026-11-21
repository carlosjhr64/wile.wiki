# wile publish

The release ritual: verifies the project, runs the full test suite, builds
the gem, pushes it to RubyGems, archives it, then commits, tags, and pushes
git.

## Help

```console
$ wile help publish

## wile publish ##
Verifies version, git state, gemspec freshness, and tests, then builds and
pushes the gem to RubyGems, archives it to pkg/ and History.txt, and
commits, tags, and pushes with --follow-tags.
Usage:
  wile publish <version> # publish a new version
```

## How it works

`lib/wile/tasks/publish.rb:15-21`, in order:

1. `verify_version` (`publish.rb:40-43`): the argument must match
   `/^\d+\.\d+\.\d+$/` and equal the current project version
   (`Info#verify_version!`, `lib/wile/autoloads/info.rb:37-38`); the version
   must not already exist as a git tag (`Git.verify_unpublished!`,
   `lib/wile/autoloads/git.rb:34-37`).
2. `verify_ready` (`publish.rb:51-56`): `Git.clean!`, `@gmu.clean!` (no
   stray `.gem`), `@gmu.ready!` (the gemspec must have been touched
   within the last 5 minutes, else refuse), then `Test.test!` runs the
   *entire* test suite. Any failure aborts the publish.
3. `publish_and_archive` (`publish.rb:45-49`): `gem build`, then
   `gem push <pkg>` to rubygems.org, then `Project.archive`
   (`lib/wile/autoloads/project.rb:11-25`) moves the `.gem` into `pkg/` and
   appends a `History.txt` entry: `# <version> / <timestamp>` plus the
   `md5sum` of the archived gem.
4. `commit_and_tag` (`publish.rb:58-63`): stages `History.txt` only
   (`Git.add!`), `git commit -a -m <version> --no-verify`, annotated
   `git tag -a <version> -m <version>`, `git push --follow-tags` (no
   remote/branch arguments).

## Examples

```console
$ wile bump build
$ wile update
$ wile publish 0.7.261121
```

## Gotchas

- `publish` does not call `bump` or `update` — stamp the version first.
- `Project.archive` renames the gem into `pkg/`, creating the
  directory first (`FileUtils.mkdir_p('pkg')`, `project.rb:19`), so
  the rename never hits `Errno::ENOENT`.
- `git push --follow-tags` pushes the current branch with no
  remote/branch arguments.
