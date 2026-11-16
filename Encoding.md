# Encoding

Wile assumes UTF-8 everywhere: in the files it reads, in the
dictionary and lexicon entries it sorts, and in the output it
prints. Ruby does not make that assumption for it. Ruby takes its
external encoding from the process locale, and on a machine whose
locale is `C` or `POSIX` that encoding is US-ASCII — so a Wile
entry point has to say UTF-8 out loud, before anything else runs.

## The line

Every Wile executable carries the line, as its first statement
after the shebang and the `# frozen_string_literal: true` magic
comment, and before any `require`. Test runners get it
transitively: each runner begins with
`require_relative 'test_helper'`, and `test/test_helper.rb`
carries the line at line 3, before any other require:

```ruby
Encoding.default_external = Encoding::UTF_8
```

In `bin/wile` it sits at line 4. The placement is the whole
point: it runs before any library is loaded, before any thread
is spawned, and before any file or stream is opened, so the rest
of the process behaves exactly as it would have under a UTF-8
locale.

Note what the line is *not* about. Ruby source files are
already UTF-8 by default, so a UTF-8 literal in the source
itself is fine under any locale. The line governs external
data — what `File.read`, standard input, and the like hand the
program — which is where the locale actually bites.

## What goes wrong without it

On a desktop session, `LANG` is typically something like
`en_US.UTF-8`, and Ruby quietly defaults to UTF-8. But Wile is
also run where no such locale exists: minimal installs, headless
servers, containers, systemd units, chroots, CI runners, and
this VM, whose locale is `POSIX`. There, Ruby sets
`Encoding.default_external` to US-ASCII.

A file read under that default comes back tagged US-ASCII.
Merely printing it may still work, but the first real operation
on it — a regular-expression match, a sort, a comparison —
raises:

```console
ArgumentError: invalid byte sequence in US-ASCII
```

That is not a corrupt file; it is a correctly encoded UTF-8
file being read under the wrong label. In a `wile` task, an
uncaught `ArgumentError` is a software error (see
[[Wile Sysexits|Wile-Sysexits]]), so the run ends with exit code 70
and a backtrace, for what is really a locale misconfiguration.

Verified on this VM with Ruby 4.0.7: under `LC_ALL=C`,
`Encoding.default_external` reports US-ASCII and matching a
regex against a UTF-8 file's contents raises the error above;
with the line in place first, it reports UTF-8 and the match
succeeds.

## Why not `-E UTF-8`?

Ruby's own documentation discourages changing the default
after startup and recommends the `-E` command-line option
instead. That advice is written for libraries and for programs
invoked directly, and neither fits how Wile is usually run.

An installed `wile` is not executed from its shebang. The
command goes through an rbenv shim to a RubyGems-generated
wrapper, which starts the interpreter and then loads the real
script with `Kernel#load`. By then the interpreter's flags are
fixed, and anything written in the script's shebang line is
never seen at all — so `-E` in the shebang would silently do
nothing on exactly the installed path that matters most. The
shebang route has a second weakness: `#!/usr/bin/env` lines do
not split multiple arguments portably, so spelling the flag
there (`env -S ruby -E UTF-8`) is fragile across systems.

The entry-point line, by contrast, works on every invocation
path — installed gem, `./bin/wile` from a clone, and test
runner alike — with nothing for the caller to remember. The
documentation's caution is about mutating a global encoding
mid-flight, where open streams and other threads could already
depend on the old value. At the very top of an entry point,
nothing yet depends on anything, so there is nothing to
corrupt. That distinction is also why the line belongs in
entry points only: library code in `lib/` must never set it,
because a library does not own its host process's encoding.

## Where the line lives

As of Wile `35eaf60` (16 November 2026), verified by searching the tree:

- `bin/wile`, all six `bin/bootstrap_*` install scripts, and `bin/maint_generate_cons` (which also carries the line)
- `cache/git/hooks/pre-commit` (line 4)
- Every `tc_*` test runner in `test/` and its twin in `cache/test/`, transitively: each runner begins with `require_relative 'test_helper'`, and `test/test_helper.rb` (and its `cache/test/` twin) carries the line at line 3, before any other require. The shared helper is therefore `test_helper.rb` itself (the former `test_module.rb` was renamed to it in `310ad44`), not a file loaded after a runner that already set the encoding.

## Former gap, closed by test_helper.rb

Three test runners once lacked the line directly — `test/tc_comments`, `test/tc_cucumber`, and the template-only `cache/test/tc_lib_tests`. Since `310ad44` (in Wile `5a1c812`) that gap is closed a different way: every `tc_*` runner begins with `require_relative 'test_helper'`, and `test/test_helper.rb` (and its `cache/test/` twin) carries the line at line 3, so every runner gets the Encoding line transitively before any other require. No runner is left without it. A failure with `invalid byte sequence in US-ASCII` from one of these runners is therefore a real encoding problem in the code or fixture under test, not a missing line.
