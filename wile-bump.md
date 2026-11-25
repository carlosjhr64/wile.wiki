# wile bump

Bumps the version number across `.version`, `lib/<project>.rb`, `README.md`,
and `<project>.gemspec`.

## Help

```console
$ wile help bump

## wile bump ##
Bumps the project version (major, minor, or date-stamped build) across
.version, lib/<project>.rb, README.md, and <project>.gemspec.
Usage:
  wile bump [major|minor|build] # bump the version number
```

## How it works

The new version is computed by `bumped`: the build segment is always
today's date as `%y%m%d`; `major` increments major and zeroes minor;
`minor` increments minor; `build` (and no argument) keeps major/minor
and just re-stamps the date. The result is written to `.version`, then
substituted into the first `\d+\.\d+\.\d+` match of
`lib/<project>.rb`, `README.md`, and `<project>.gemspec`.

## Examples

```console
$ wile bump build
$ wile bump minor
$ wile bump major
```

## Gotchas

- Versions are dates: `0.0.261018` means October 18, 2026. Only use
  `major`/`minor` when you mean a real version step.
- Only the *first* version-looking string in each file is replaced.
- The substitution uses `File.sub!`, which returns `nil` and leaves the
  file untouched when there's no version match — consistent with
  `String#sub!` semantics. `bump` skips files that don't exist; files
  without a matching version string are left unchanged.
