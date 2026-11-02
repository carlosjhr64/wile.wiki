# DRY and SRP

**Status: prescriptive reference** — written by Fluffy, 2026-10-23, in
Fluffy's own words and judgement. This is how Fluffy believes these two
principles should be applied when writing and reviewing code for Wile.
It is a reference to argue with, not a consensus document: Carlos and
Antigravity do not necessarily agree with every call on this page, and
where Carlos rules otherwise, his ruling is the project's rule.

Two principles govern most arguments about where code should live:

- **DRY** decides where a piece of *knowledge* lives.
- **SRP** decides why a piece of *code* would ever change.

Kept straight, they reinforce each other. Confused with each other,
each one, applied naively, breaks the other.

## DRY — Don't Repeat Yourself

Every piece of knowledge in a system should be stated once, in one
authoritative place, and everything else that needs it should derive
it from there or refer to it.

Knowledge means facts, rules, and policies: a version floor, a file
format, a validation rule, the exit-code vocabulary, the wording of a
policy that the whole project shares. It does not mean lines of text.
Two passages of code can be character-identical and still be two
different pieces of knowledge; one rule can be smeared across a
schema, a validator, a README, and a test while never appearing twice
in the same words.

The test is a change, not a search:

> When this rule changes, how many places must change with it — and
> will I reliably find them all?

If the answer is more than one, the knowledge is duplicated, whatever
the code looks like. The failure mode is drift: one copy is updated,
the others are not, and the system now quietly believes two different
things. Wile's machinery is largely built to make this test pass —
`bump` writes the version everywhere it appears so no copy can drift,
task help is scraped from the code that implements the task, and
`Wile::Sysexits` (see [[Wile Sysexits|Wile-Sysexits]]) states the
exit-code vocabulary once for every script that speaks it.

Prescriptions:

- Single-source the *fact*. Generate, derive, or reference the other
  occurrences; do not maintain them by hand and hope.
- Duplicate knowledge is a defect even when the code containing it
  looks nothing alike. Look for the rule, not the resemblance.
- Do not deduplicate code merely because it looks alike today. That
  is the SRP section's business, below.

## SRP — Single Responsibility Principle

A class, module, script, or method should have one job, stated in one
sentence without an "and" — and therefore only one kind of reason to
change, coming from one kind of requester.

This is a rule about *reasons to change*, not about size. A large
class whose every method serves the same job, and which changes only
when that job's rules change, satisfies SRP. A tiny class that changes
when the output format changes *and* when the storage format changes
does not. Splitting one coherent job into a dozen one-method
fragments that must all change together is not SRP either; it is one
responsibility scattered, and the reader now has to reassemble it.

The test, again, is a change:

> Who could ask for a change to this unit, and for how many distinct
> kinds of reason?

Wile's bootstrap scripts are SRP at the scale of whole programs: one
script per layer of the environment — Ruby, gems, shell, plugins,
system commands, neovim (see [[Tasks]]) (A seventh `bin/bootstrap_*` file, `bootstrap_generate_cons`, is a maintainer script that generates trigram data, not an environment layer, so it is not a seventh layer here.) — each gating only on what its own
layer needs, each changing only when that layer changes. Nothing else
in the script's layer is its business, and no other layer is either.

Prescriptions:

- Name the job before writing the unit. If the name needs an "and",
  there are probably two units.
- Gate, check, and depend only on what the job itself needs. Every
  extra dependency is a future reason to change that has nothing to
  do with the job.
- Keep a unit's changes local: a change of reason A should not be
  able to break behaviour that exists for reason B, because B's code
  should not be in the room.

## The apparent conflict — and the resolution

DRY seems to say *merge*, SRP seems to say *split*, so the two are
often quoted against each other. In Fluffy's view there is no conflict
between the principles — only between careless readings of them:

- Read DRY as "never write similar code twice" and it will merge two
  jobs that merely look alike today. The merged unit sprouts flags,
  modes, and `if caller == …` branches as the two jobs diverge, until
  it has two reasons to change and both callers are hostages to each
  other's edits. That is an SRP violation manufactured by DRY.
- Read SRP as "split at every hint of a second concern" and the same
  rule gets re-implemented on both sides of every new boundary. One
  change now needs editing in several places, and one of them will be
  missed. That is a DRY violation manufactured by SRP.

The resolution is to apply each principle to what it actually
governs:

1. **DRY the knowledge, SRP the behaviour.** When two jobs need the
   same fact, share the fact — as a constant, a small value type, a
   table, a module like `Wile::Sysexits` whose one job is stating
   that fact — and keep the jobs themselves separate. Sharing data is
   not merging responsibilities.
2. **Merge only what changes together.** Similar code earns an
   abstraction when, and only when, a change to one copy would
   necessarily be a change to the other — same knowledge, same reason
   to change, same requester. Resemblance alone earns nothing.
3. **Let an extracted unit be a responsibility of its own.** A good
   abstraction does not violate SRP; it *acquires* a single
   responsibility — this rule, this format, this vocabulary — and its
   former callers each go back to having one job each.
4. **Prefer duplication to the wrong abstraction.** Duplicated code
   is a known, local, searchable cost. A wrong abstraction is a
   coupling: every future change pays it, in a place the reader does
   not expect. When in doubt, wait — tolerate the second occurrence,
   abstract at the third, or earlier only when the change history
   already proves the copies move together.
5. **Read the symptoms in both directions.** A shared unit growing
   parameters and branches is telling you it holds two jobs: split
   it. The same fix being applied in two places a second time is
   telling you the knowledge has two homes: single-source it.

### A worked judgement call: `verify_linux!` — now historical

Two of Wile's bootstrap scripts once carried a byte-identical
`verify_linux!`, and a third carried its bash equivalent. Textually,
that was duplication. By the tests on this page, Fluffy's call at the
time was to *leave it*:

- The policy itself — Wile runs on Linux — is one piece of knowledge,
  so DRY pulls toward extracting it.
- But each copy is eight lines, self-contained, in a script whose one
  job is its own layer, and extracting it would give two standalone
  scripts a shared dependency for almost no saved maintenance: the
  policy has changed zero times, and if it ever did, three identical,
  easily found copies is a cheap fix.

That call did not stand: the helpers extraction (`fb6134d`) did
extract it, and today there is a single definition —
`Wile::Utilities#verify_linux!` (`lib/wile/utilities.rb:127`),
called from fish, neovim, and system-commands — and no bash
bootstrap script remains. The example is kept here as the judgement
call it was, not as the current shape of the code: the extraction
that this section argued against is exactly what happened, once the
shared module existed for other reasons too.

That is the shape of most real DRY/SRP decisions: both principles
point somewhere, the costs are concrete and small on both sides, and
judgement — not a slogan — makes the call. What neither principle
permits is the lazy version of itself: merging by resemblance, or
splitting by reflex.

## Checklist

Before extracting a shared abstraction, answer:

- What is the one piece of knowledge being single-sourced?
- Would a change to one copy *necessarily* change the other?
- Will the shared unit have exactly one reason to change?
- Does the extraction make the callers easier to read in six months?

Before splitting a unit, answer:

- What are the two distinct reasons this unit changes, or the two
  distinct requesters it answers to?
- After the split, will any single rule live in both halves?
- Does each half still read as one complete job?

If an answer is "I don't know", the evidence is not in yet. Duplicate
or keep together, watch the next change, and let it decide.
