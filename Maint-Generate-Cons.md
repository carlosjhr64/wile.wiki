# maint_generate_cons

Regenerates `test/cons.gz`, the trigram whitelist that
`test/tc_dictionary` checks project words against. It is a
maintainer tool for Wile itself, not an install step: it is
not in README's INSTALL sequence, and it lives in Wile's
`bin/` only, not in the `cache/` template. Template projects
receive the generated `cons.gz` through `cache/test/cons.gz`,
not by running this script.

**Status: landed** — upstream `0ab7927` (2026-11-01), as
`bin/bootstrap_generate_cons` (135 lines). The script was
introduced as `bin/generate_cons` (`0a08dc3`) and renamed
in the same range (`a030e61`) to follow Wile's
`bin/bootstrap_*` naming. This page is anchored to that
range, `310ad44..0ab7927`, and updated for the rename
below.

**Renamed 2026-11-02** — upstream `6a35e55` (wile
`0.3.261102`, range `5a1c812..518908e`) renamed the script
to `bin/maint_generate_cons`, class `MaintGenerateCons`,
to mark it as maintainer tooling rather than a bootstrap
phase. The script itself is unchanged apart from the name;
it is still 135 lines, and the `bin/maint` exclusion was
added to root and `cache/.gemignore` alongside the
existing `bin/bootstrap` exclusion.

## What cons.gz is

`test/tc_dictionary` extracts every word from `README.md`,
`bin/*`, and `lib/**/*.rb`, splits camelCase, lowercases,
and dedupes. A word is known only when every one of its
3-letter chunks (trigrams) appears in `test/cons.gz`; any
word with a missing trigram lands in `tmp/dictionary` and
must match `.dictionary` exactly, or the test fails. See
[[wile dictionary|wile-dictionary]] and [[Project Tests|Project-Tests]]
(`tc_dictionary`).

The committed list holds 6,583 trigrams. The regeneration
replaces a historically personal list with an objective
corpus: the Linux system dictionary plus the active Ruby
standard library. Against the pre-rebuild list, the new
list keeps 6,007 trigrams (91.3%), drops 576 (personal
surname clusters such as `mcc`/`mck`, and old
abbreviations such as `cbr`/`lns`), and adds 576
(system and standard vocabulary such as `cpu`/`ctx`).
Those numbers were verified from the committed files,
not just from the push report.

## Running it

Run from a Wile project root:

```console
$ ruby bin/maint_generate_cons
Generated test/cons.gz (6583 trigrams).
Run `bin/wile test dictionary` or `bin/wile dictionary` to verify.
```

Options, via HelpParser:

- `--count=NUMBER` — how many top trigrams to keep
  (default 6583, validated as digits only).
- `-h --help`, `-v --version` as usual.

Guards, in the family's gate-only-on-what-it-needs
spirit:

- Outside a project root, it exits 66 (`verify_project_root!` with
  the default `ROOT_FILES`: `.version`, `.ruby-version`, and
  `Gemfile` must all exist, else the first missing one is named —
  unlike `bootstrap_ruby_rbenv`, which checks only `.version` and
  `.ruby-version`).
- With no system dictionary in its paths, it exits 69
  (`EX_UNAVAILABLE`). It does not install the dictionary
  for you.

## How it works

`bin/maint_generate_cons` (`MaintGenerateCons`):

1. **Corpus.** It takes the first dictionary file that
   exists, in this order:
   `/usr/share/dict/words`,
   `/usr/share/dict/american-english`, `/usr/dict/words`
   (on Debian/Ubuntu, the `wamerican` package provides
   the first two). Then it reads every `*.rb` file under
   the active Ruby's `rubylibdir` — the standard library
   only, not installed gems.
2. **Words.** `extract_words` is the same rule as
   `test/tc_dictionary`: split camelCase and PascalCase,
   scan alphabetical tokens (optionally backslash-prefixed),
   strip the escape prefix, drop empties, downcase.
   The script and the test share this rule, so a regenerated
   list and the test agree by construction. The docstring
   on both now spells the rule out in four steps.
3. **Ranking.** `TrigramCounts` counts each word's
   trigrams, then `top(limit)` sorts by descending
   frequency with alphabetical tie-breaking, keeps the
   first `limit`, and sorts the survivors alphabetically
   for output. Tie-breaking is what makes the output
   deterministic for a given corpus.
4. **Output.** It writes `test/cons.gz` only, with
   `Zlib::BEST_COMPRESSION`, one trigram per line.

## The cache copy is manual

The script writes `test/cons.gz` and nothing else.
The template twin, `cache/test/cons.gz`, must be copied
by hand after a regeneration, or template projects keep
the stale list:

```console
$ cp test/cons.gz cache/test/cons.gz
$ ruby bin/wile compare   # test/cons.gz and cache/test/cons.gz should both show ✓
$ ruby bin/wile test dictionary lexicon
```

`wile compare` catches a forgotten copy: the two
`cons.gz` files show as differing. In the landed range
both files are byte-identical, because the second is a
copy of the first — not because two runs produce
identical bytes (see below).

## Reproducibility, verified

Regeneration was verified in a sandbox copy on this
VM (Ubuntu, `wamerican` 2020.12.07, Ruby 4.0.7),
after installing the dictionary package the VM lacked:

- Default run: 6,583 trigrams, decompressed content
  identical to the committed `test/cons.gz`
  (overlap 6,583 of 6,583).
- `--count=100`: 100 trigrams, as expected.
- After regeneration, piped `tc_dictionary` and
  `tc_lexicon` pass with 0 ANSI escape codes.
- The script itself: `ruby -c` clean, RuboCop 0
  offenses, no line over 80 characters.

Two qualifications belong in the record:

- **Gzip bytes are not reproducible across runs.**
  `Zlib::GzipWriter` stamps the header with the current
  time, so two runs with identical trigram lists give
  the same compressed size (14,610 bytes here) but
  different md5sums. Compare decompressed content, not
  file hashes.
- **The corpus depends on its inputs.** A different
  dictionary package version or Ruby stdlib version can
  shift frequencies and the cutoff. A regenerated list
  that differs is not by itself a failure — it is a
  reason to re-run `wile dictionary` and `wile lexicon`
  and accept the resulting `.dictionary`/`.lexicon`
  updates, as the landed range did (`.dictionary`
  77 lines to 46 — 44 now, after later vocabulary updates;
  `.lexicon` gained the script's new
  identifiers; `wile.gemspec` got a 2026-11-01 date
  and dropped the `diff: 3.8` requirement — since
  restored by `99f9e68`, which still lists it).

## Review notes

Two small points from the review, neither blocking:

- The push report says 34 `.dictionary` entries were
  pruned; the diff shows 36 deletions and 5 additions
  (net 77 to 46 lines). The code and the resulting
  lists are what matter, and both check out; the
  report's count is just off.
- The missing-dictionary exit (69) was read from the
  code, not executed: the VM had no dictionary before
  this review, so the package was installed in order to
  run the script at all. That install is a VM
  prerequisite, not a Wile change.
