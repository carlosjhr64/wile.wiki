# GitHub Releases

A GitHub release is the published, human-facing package for one
version of a repository: a git tag dressed up with a title, release
notes, and downloadable files. The canonical documentation is
[Managing releases in a repository](https://docs.github.com/en/repositories/releasing-projects-on-github/managing-releases-in-a-repository).

## A release is not a tag

A tag is a git pointer to one commit. A release is a GitHub object
built on a tag. Pushing a tag does not, by itself, create a release:
no release page, no release notes, and no uploaded files appear
until a release is explicitly created from that tag — on the web
via **Draft a new release**, with `gh release create TAG`, or
through the Releases API. Creating a release can also create its
tag, if the tag does not exist yet.

That distinction matters in both directions. Deleting a release
removes the GitHub object, not the history it pointed at; and a
repository can have many tags that were never releases, for
internal milestones or for a tool like `wile publish` that tags
without publishing to GitHub (see below).

## A release is an endorsement

Every commit is a state of the code, but only a release says: *this*
state is the one to use. Everything in between is development —
work in progress, possibly incomplete, untested, or broken, and
nobody is claiming otherwise. Publishing a release is the
developers' statement that this snapshot is, to their knowledge,
the correct version at this moment: the one users should download
and depend on.

Two qualifications keep that statement honest. A pre-release is
published precisely to *withhold* it — it is offered for testing,
not endorsed as stable. And the endorsement is point-in-time: a
bug found later does not make the intervening commits correct, it
makes the next release the corrected version, superseding this one.

## What a release contains

- **A tag and a target.** The tag names the version (conventionally
  a version number, often with a `v` prefix, as in `v1.2.3`), and
  the target is the branch or commit the tag points at.
- **A title and release notes.** The notes say what changed, in
  human terms. GitHub can generate them automatically from the
  merged pull requests since the previous tag, and @mentions in the
  notes produce a contributors list.
- **Assets.** Files uploaded to the release: compiled binaries,
  installers, tarballs, checksums. These are the files a user
  actually downloads, as opposed to the source code.
- **Source archives, free.** GitHub automatically offers the tagged
  source as a zip and a tarball on every release page. Those are
  not assets anybody uploaded; they are generated from the tag.

## Draft, pre-release, and latest

A release has a state, and the state is part of the message:

- **Draft** — not yet published. Visible only to people with write
  access, useful for assembling notes and assets before announcing
  anything.
- **Pre-release** — published, but flagged as not ready for
  production: an alpha, beta, or release candidate. Consumers that
  track "latest" should not pick it up as the stable version.
- **Latest** — the release GitHub labels as the current one. The
  label can be set explicitly ("Set as latest release"); if it is
  not, GitHub assigns it automatically based on semantic-version
  ordering (see [[Semantic Versions|Semantic-Versions]] for the
  ordering rules), not simply by which release was published most
  recently.

## How Wile relates

Wile's own release ritual and GitHub releases are two different
things that happen to share a tag:

- `wile publish` (see [[wile publish|wile-publish]]) verifies the
  project, runs the tests, pushes the gem to RubyGems, then
  commits, tags, and pushes git. It creates no GitHub release: no
  notes page, no uploaded assets. A Wile project that wants those
  has to create the release from the published tag as a separate
  step.
- On the consuming side, [[bootstrap_install_neovim|Bootstrap-Install-Neovim]]
  is built entirely on GitHub releases: one fetch of Neovim's
  `releases/latest` gives both the latest stable version and the
  per-asset digest — but the script does *not* download that
  fetched asset's URL. It downloads from the
  `/releases/latest/download/` redirect instead, so a release
  landing between the fetch and the download would mismatch the
  fetched digest. That is the release as a distribution
  channel — the version, the file, and something to verify the
  file against, all in one place — with that one race in the
  wiring between the fetch and the download.
