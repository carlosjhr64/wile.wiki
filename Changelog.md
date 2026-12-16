# Changelog

What changed in Wile, in user-facing terms, newest first.

The first published release is 0.9.261203, 2026-12-03. Entries
begin there; development work before that point is recorded in
git history, not here as releases.

This is not `History.txt`. That file is Wile's publish record:
one version, timestamp, and md5sum per published package, written
by `wile publish`. This page is the narrative: what a user gains,
loses, or must adjust when moving to a new version.

It is also not a git log. Commit history is in the repository.
Entries here are curated at release time, not generated from
commits.

Wile is not SemVer: see [[Semantic Versions|Semantic-Versions]].
The third version segment is a date stamp, `YYMMDD`, set by
`wile bump`. See [[GitHub Releases|GitHub-Releases]] for how a
release differs from a tag.

## Entries

### Unreleased

Changes since 0.10.261215, towards the next release.

None yet.

### [0.10.261215](https://github.com/carlosjhr64/wile/releases/tag/0.10.261215)

2026-12-15.

- Added: TTY and color Cucumber command steps in the template
  (`When we run command in tty` and
  `Then stdout/stderr is <color> "<string>"` using `colorize`'s
  `String.color_codes`).
- Changed: project Ruby 4.0.7 -> 4.0.10 — a build change, bug
  fixes in Ruby (including security fixes); no change to Wile's
  behaviour.
- Changed: HelpParser upgraded to 10 and colora to 2.
- Changed: the neovim gem is now assumed a development
  requirement, in Wile and in the template; other projects
  also assume wile itself.
- Changed: [[wile compare|wile-compare]] now allows
  `test/test_helper.rb` to differ without flagging it red.
- Fixed: standard libraries are no longer reclassified as gems
  on updates, so an upgraded default gem stays out of `Gemfile`
  and gemspec.
- Fixed: excluded top-level `pkg/` in `.gemignore` and
  `cache/.gemignore` so `pkg/README.md` is not packaged into
  built gems.
- Fixed: anchored Cucumber command step regexes (`^...$`) in
  the template to prevent ambiguous matches.

### [0.9.261203](https://github.com/carlosjhr64/wile/releases/tag/0.9.261203)

First published release (Beta), 2026-12-03.

## Entry format

Each version gets, only as needed:

- Breaking: changes that require the user to adjust
- Added: new tasks, commands, or capabilities
- Changed: behaviour changes that are not breaking
- Fixed: bugs corrected
- Removed: tasks, options, or support dropped

Omit a heading when a version has nothing under it. Link to the
relevant task or reference page when that helps, and link each
version heading to its GitHub release page when one exists.
