# Semantic Versions

A version number of the form `MAJOR.MINOR.PATCH` — `1.2.3`, `2.0.0`,
`0.9.1` — where each number carries a promise about compatibility.
The canonical specification is [Semantic Versioning 2.0.0](https://semver.org/).

## What each number means

- **MAJOR** — incremented when you make incompatible changes to the
  public API. A consumer upgrading across a major version should
  expect to change its own code.
- **MINOR** — incremented when you add functionality in a
  backwards-compatible manner. Existing consumers should keep working
  unchanged; they gain something new if they want it.
- **PATCH** — incremented when you make backwards-compatible bug
  fixes. Nothing new, nothing broken, just something wrong put right.

When MAJOR goes up, MINOR and PATCH reset to 0; when MINOR goes up,
PATCH resets to 0. The size of a change does not decide its number —
a one-line change that breaks the API is still a major bump, and a
large new feature that breaks nothing is still minor. What matters
is the contract with consumers, not the size of the diff.

## The rules that make it work

A version number is only useful if it is a promise kept, so the
specification adds a few rules around the numbers:

- Declare what your public API is. The promise is meaningless
  without it — everything the version numbers talk about is changes
  *to that API*.
- Once a version is released, its contents must not be modified.
  Any change, however small, gets a new version number.
- **0.x versions are special.** Major version zero (`0.y.z`) is for
  initial development: anything may change at any time, and the
  public API should not be considered stable. A minor bump inside
  `0.x` carries no compatibility promise. Stability begins at
  `1.0.0`, which is the version that defines the public API.

## Pre-release and build metadata

Two suffixes extend the three numbers:

- **Pre-release**, after a hyphen: `1.0.0-alpha`, `1.0.0-alpha.1`,
  `1.0.0-rc.1`. A pre-release version is *less* than the release it
  leads up to, so `1.0.0-alpha < 1.0.0`. The canonical ordering
  runs `1.0.0-alpha < 1.0.0-alpha.1 < 1.0.0-alpha.beta <
  1.0.0-beta < 1.0.0-beta.2 < 1.0.0-beta.11 < 1.0.0-rc.1 <
  1.0.0`: numeric identifiers compare numerically, alphanumeric
  ones lexically, a numeric identifier always has lower precedence
  than an alphanumeric one, and a longer pre-release wins when all
  preceding identifiers are equal.
- **Build metadata**, after a plus sign: `1.0.0+20130313144700`.
  It is ignored when determining precedence — two versions that
  differ only in build metadata are the same version for ordering
  purposes.

Numeric identifiers must not carry leading zeroes, so `1.02.3` is
not a valid semantic version.

## How Wile differs

Wile's own versioning is *not* Semantic Versioning, and its numbers
should not be read as SemVer promises. `wile bump` (see
[[wile bump|wile-bump]]) writes the build segment as today's date
(`%y%m%d`), so `0.1.261025` is a build stamped 25 October 2026,
not the 261025th patch. Only `major` and `minor` are real version
steps in Wile's scheme; a plain `bump` just re-stamps the date.
That is a reasonable scheme for a tool whose releases are frequent
and date-driven — but it means a new third segment says nothing
about whether anything broke, and a consumer cannot reason about
Wile upgrades the way SemVer lets consumers reason about a
SemVer library. See [[Wile Architecture|Wile-Architecture]] for
the full list of Wile's drifts from the conventional shape.
