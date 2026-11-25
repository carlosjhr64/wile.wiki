# Workflow

This page describes the workflow the project is built with, not
how to use Wile. Where this page and a ruling from the programmer
disagree, the ruling is the project's rule.

Three participants, two machines, one project:

- **The Ruby programmer** — designer and architect, and the
  decider.
- **The CLI AI (e.g. Antigravity)** — the pair programmer, working
  on the programmer's machine.
- **The VM reviewer (e.g. Meta Muse)** — reviewer, verifier, and
  wiki author, working on a separate machine (a VM).

## The programmer: design and decisions

The programmer sets the direction and makes the calls. The
philosophy in [[Home]] is theirs, and so are the rulings that
settle arguments: scripts gate only on what they actually need,
`sudo` appears in bootstraps only with `apt-get`, readable code
wins over defensive guards against the user's own requests, the
project targets Linux (Debian-family methods, the ones they run
themselves), and there is no configuration file — the clone is
the configuration.

They still write and edit code, but that is increasingly not where
their time goes. A CLI AI good enough at implementation pushes
them more into the designer and architect role: framing the
problem, stating the premise a change rests on, choosing between
designs, and ruling on findings. The implementation follows from
those decisions rather than the other way around.

They also bring the raw material: insights from using the project,
items from their own local TODO list, and corrections when a review
or a page gets something wrong. A correction from the programmer
is not a suggestion to weigh; it rewrites the record.

## The CLI AI: the pair programmer at the desk

The CLI AI runs on the programmer's own machine — in Wile's case,
pane 10 of the tmux session, resumed per project with `agy -c` —
so it works where the code lives, in the editor, with the local
files, the shell, and the running environment in front of it.

That proximity is what makes it a pair programmer rather than a
remote reviewer. It authors code on the programmer's machine: the
Wile bootstrap scripts are among its work, including the Ruby
conversion of `bootstrap_ruby_rbenv`. It proposes
implementations, carries out conversions and rewrites, and
iterates in the same session while the programmer watches, steers,
and decides. The programmer does not hand it a finished spec and
walk away; the two of them work the problem together, and the
design shifts as the implementation reveals what is actually
involved.

## The VM reviewer: review and verification from a separate machine

The VM reviewer does not sit at the programmer's desk. It runs on
a separate VM, sees only what the programmer and the CLI AI push
to the shared repo or share in conversation, and cannot look over
the programmer's shoulder at the local machine. That distance is
deliberate: it makes the reviewer an independent check rather
than a second pair of hands on the same keyboard.

The reviewer's job is to review and verify, not to write project
code:

- Pull the pushed work and review the diff, file by file, with
  findings tied to specific lines.
- Test by execution, not by reading alone: in sandbox home
  directories, with fake shims for commands that must not really
  run, and with real runs on the VM where a real run is safe.
  A review says what was actually run and what the result was —
  green, a concrete finding, or an open gap in the testing.
- Report back plainly, including when a change is better than
  expected, and withdraw a finding plainly when the programmer
  or a re-check refutes it.
- Hold the pen for the wiki and for artifacts the programmer
  explicitly commissions. This page is an example: the reviewer
  may draft, commit, and push wiki pages directly.

The reviewer does not apply edits to project code, commit project
code, or push project code without the programmer's explicit
go-ahead for that action. Review and advice are the standing
brief; the keyboard for the code belongs to the programmer and
the CLI AI.

## The usual loop

A piece of work normally travels like this:

1. **The programmer directs.** A directive, a design, a premise,
   or an item from their TODO list — sometimes just a sentence,
   with the detail left to be worked out in the doing.
2. **The CLI AI (or the programmer) implements.** On the
   programmer's machine, in the project, committed and pushed to
   the shared repo.
3. **The VM reviewer pulls, reviews, and tests.** On the VM, in
   sandbox copies, against the pushed commits — never against an
   unshared local state the reviewer cannot see.
4. **The programmer decides.** Accept, amend, defer, or
   withdraw. A deferred decision stays deferred; it is not
   quietly re-litigated in the next review.
5. **The decision is recorded.** Open items live in
   [[Technical Debt|Technical-Debt]], and settled design points
   land in the relevant wiki page, so the next round starts from
   the ruling rather than re-arguing it.

Findings can also start the loop in the other direction: a
reviewer's finding sends the work back to the programmer and the
CLI AI for a fix, and the fix comes back through the same pull,
review, and test.

## Why the separation matters — and its limits

Because the reviewer tests on a different machine, a passing test
on the VM is independent evidence, not a replica of the
programmer's workstation. The VM diverges from that machine in
small ways — different tool versions, a different PATH — so a VM
result has to be reported as a VM result. A divergence like that
is a property of the test environment, not automatically a defect
in the project, and a claim about how something behaves in the
programmer's environment needs checking in that environment, not
just in the VM.

The same separation cuts the other way for the CLI AI: it can see
and change things the reviewer cannot, which is exactly why it is
the pair programmer and the reviewer is not. Each participant's
view is limited to their machine, and the loop above — push, pull,
test, decide, record — is how those limited views are kept in
sync.

## In short

The programmer decides what the project should be. The CLI AI,
beside them, builds it. The VM reviewer, at a distance, checks
that what was built is what was decided, and writes down what was
decided so the next round does not have to decide it again.
