# Workflow

**Status: Fluffy's understanding, 2026-10-28** — this page describes
how Wile itself is currently being built, not how to use Wile. It is
written as Fluffy understands the arrangement, for Carlos to correct.
Where this page and a ruling from Carlos disagree, Carlos's ruling
is the project's rule.

Three participants, two machines, one project:

- **Carlos** — designer and architect, and the decider.
- **Antigravity** — his pair programmer, working on his machine.
- **Fluffy** — reviewer, verifier, and wiki author, working on a
  separate machine (a VM).

## Carlos: design and decisions

Carlos sets the direction and makes the calls. The philosophy in
[[Home]] is his, and so are the rulings that settle arguments:
scripts gate only on what they actually need, `sudo` appears in
bootstraps only with `apt-get`, readable code wins over defensive
guards against the user's own requests, Wile targets Linux
(Debian-family methods, the ones he runs himself) and fish, and
there is no configuration file — the clone is the configuration.

He still writes and edits code, but that is increasingly not where
his time goes. As he puts it, Antigravity is good enough at
implementation that he has been pushed more into the designer and
architect role: framing the problem, stating the premise a change
rests on, choosing between designs, and ruling on findings. The
implementation follows from those decisions rather than the other
way around.

He also brings the raw material: insights from using Wile, items
from his own local TODO list, and corrections when a review or a
page gets something wrong. A correction from Carlos is not a
suggestion to weigh; it rewrites the record.

## Antigravity: the pair programmer at the desk

Antigravity ([[agy]]) runs on Carlos's own workstation — pane 10
of the tmux session, resumed per project with `agy -c` — so it
works where the code lives, in his editor, with his local files,
his shell, and his running environment in front of it.

That proximity is what makes it a pair programmer rather than a
remote reviewer. It authors code on his machine: the Wile bootstrap
scripts are among its work, including the Ruby conversion of
`bootstrap_ruby_rbenv`. It proposes implementations, carries out
conversions and rewrites, and iterates in the same session while
Carlos watches, steers, and decides. Carlos does not hand it a
finished spec and walk away; the two of them work the problem
together, and the design shifts as the implementation reveals what
is actually involved.

## Fluffy: review and verification from a separate machine

Fluffy does not sit at Carlos's desk. Fluffy runs on a separate
VM, sees only what Carlos and Antigravity push to GitHub or share
in conversation, and cannot look over Carlos's shoulder at his
local machine. That distance is deliberate: it makes Fluffy an
independent check rather than a second pair of hands on the same
keyboard.

Fluffy's job is to review and verify, not to write project code:

- Pull the pushed work and review the diff, file by file, with
  findings tied to specific lines.
- Test by execution, not by reading alone: in sandbox home
  directories, with fake shims for commands that must not really
  run, and with real runs on the VM where a real run is safe.
  A review says what was actually run and what the result was —
  green, a concrete finding, or an open gap in the testing.
- Report back plainly, including when a change is better than
  Fluffy expected, and withdraw a finding plainly when Carlos
  or a re-check refutes it.
- Hold the pen for the wiki and for artifacts Carlos explicitly
  commissions. This page is an example: Fluffy may draft, commit,
  and push wiki pages directly.

Fluffy does not apply edits to project code, commit project code,
or push project code without Carlos's explicit go-ahead for that
action. Review and advice are the standing brief; the keyboard
for the code belongs to Carlos and Antigravity.

## The usual loop

A piece of work normally travels like this:

1. **Carlos directs.** A directive, a design, a premise, or an
   item from his TODO list — sometimes just a sentence, with the
   detail left to be worked out in the doing.
2. **Antigravity (or Carlos) implements.** On Carlos's machine,
   in the project, committed and pushed to GitHub.
3. **Fluffy pulls, reviews, and tests.** On the VM, in sandbox
   copies, against the pushed commits — never against an
   unshared local state Fluffy cannot see.
4. **Carlos decides.** Accept, amend, defer, or withdraw. A
   deferred decision stays deferred; it is not quietly
   re-litigated in the next review.
5. **The decision is recorded.** Open items live in
   [[Technical Debt|Technical-Debt]], and settled design points
   land in the relevant wiki page, so the next round starts from
   the ruling rather than re-arguing it.

Findings can also start the loop in the other direction: a Fluffy
finding sends the work back to Carlos and Antigravity for a fix,
and the fix comes back through the same pull, review, and test.

## Why the separation matters — and its limits

Because Fluffy tests on a different machine, a passing test on the
VM is independent evidence, not a replica of Carlos's workstation.
The VM diverges from his machine in small ways — its fish is
3.7.0 where his is 4.9.3, for example, and its PATH is not his
PATH — so a VM result has to be reported as a VM result. A
divergence like that is a property of the test environment, not
automatically a defect in Wile, and a claim about how something
behaves in Carlos's fish-and-`goto` environment needs checking in
that environment, not just in the VM.

The same separation cuts the other way for Antigravity: it can see
and change things Fluffy cannot, which is exactly why it is the
pair programmer and Fluffy is not. Each participant's view is
limited to their machine, and the loop above — push, pull, test,
decide, record — is how those limited views are kept in sync.

## In short

Carlos decides what Wile should be. Antigravity, beside him,
builds it. Fluffy, at a distance, checks that what was built is
what was decided, and writes down what was decided so the next
round does not have to decide it again.
