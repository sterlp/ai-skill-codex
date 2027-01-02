---
name: test-honesty
description: Recurring shapes of dishonest tests — green-without-feature, hand-built stand-ins for external exception shapes, falsifiability per test, text and wording, surface pin inventories, green-before declarations, stub-LLM both directions — with origin stories. Stack-independent; the one-liner rules stay in AGENTS.md / AGENTS-DEV.md.
---

# Test honesty — recurring shapes and origin stories

**Trigger:** writing tests, reporting an increment green, mutation checks, inventories of affected
tests.

The short rules live in `AGENTS.md` / `AGENTS-DEV.md`; this skill carries the shapes and where each
one bit us. Origin dates are provenance, not a schedule — the shape recurs across projects.

One question decides everything: what would have to change in production for this test to go red?
If nobody can answer it in one sentence naming a line, the test proves nothing.

## A test that would also be green without the feature is not a test

Recurring shapes (2026-09-03):

- cleanup in `finally` running before the assertion
- assertions on a constant suffix only
- the test builds the object graph directly and thereby bypasses the resolution chain it claims to
  prove
- a fixture that already sits in the target state, so the assertion holds before the trigger

## Keyed on an external exception shape → reproduce it through the real wrapping layer

One test must produce that shape through the real wrapping layer. A hand-built exception of the same
class is not the production case. (2026-10-29, error-URL enrichment: six green tests each built
`new RuntimeException()` themselves; the production shape — a `CompletionException` envelope carrying
the cause's class name as its message — never reached the trigger, so the feature was dead in the
reported case until the shape test. Review REJECTED → fix.)

## Falsifiability per test

- Prove falsifiability per test and name the path the mutation hits — not "all red under mutation X".
  A mutation that only flips a filter says nothing about the cropping.
- New branch in production code ⇒ one test per branch. The test inventory derives from the branching
  of the new code (null guard, case normalisation, default fallback, suffix match), not only from the
  doc's acceptance bullets. Each mutation must turn exactly its own test red; a branch whose mutation
  leaves the suite green is unpinned, whatever the doc said. (2026-10-24: 4 of 6 new branches
  unpinned.)
- Mutation proof is risk-based, not per branch by default: demand it where no honest negative or edge
  test can pin the rule (concurrency, caching, secrets, data loss). Elsewhere a red-first test is the
  cheaper, durable proof. (Six reviews 2026-11 flagged blanket mutation lists as ceremony.)
- Red first, per new test: every new test shows its own red run before the fix — one red test does not
  vouch for four others. A test that cannot be red first is declared a characterization test.
  (2026-11-13: only 1 of 5 new tests was shown red.)
- A new seam has no red-first (new signature, new call sites): the mutation proof replaces it — report
  the red set per mutation and prove the revert with a `grep` for the mutation marker returning
  nothing. (2026-12-29.)

## Text in a test: three cases, never a copied fragment

- The value is the contract (wire literal, a number the model must see, a message something reacts to):
  literal in the test — the test is the acceptance of that wording.
- The text only travels (prompt → request, label → widget, title → header): no copy in the test.
  Production owns the constant, the test loads the source itself (resource file or that constant) and
  proves the seam — non-blank, lands where it must, changes when the source changes. Copying a
  fragment into a test is always wrong: it stays green while the real text drifts.
- Pure UI wording: constant in production; the test asserts non-blank and "not the neighbour's label".
  The wording lives in the feature doc, so a reword touches one file.
- Tautology trap: `assertEquals(Prod.LABEL, widget.getText())` where production sets exactly
  `Prod.LABEL` can never fail — a typo ("Forger") stays green. Keep such a comparison only together
  with a non-blank or not-the-neighbour assertion, never as the sole proof. (2026-12-29.)

## Adding tests to existing production code

- Red is only proven by mutating the responsible line — a constructor or import error never counts, and
  the mutation has to sit in the same path as the claim. (2026-02 cycle: three "green" mutations
  because the oracle was vague or the observer mis-wired.)
- Every hook, stub or injected fault must be provably firing. A hook that never ran, a fault attached
  to the wrong call, or wrong tool arguments leave the test green without evidence.
- One exact oracle per line, never `contains(whole text)`, `or`, or `>=`. A neighbouring line with the
  same substring masks the mutation.
- Observers record calls, not just non-null returns. Two guards gated on different states look
  identical to a "was it non-null" observer, and order becomes unobservable.

## Absence and negative tests need a valid neighbour

- "X is not shown / not restored / not rendered" is self-green when the code path draws nothing at all.
  Pair every absence assertion with a valid neighbour on the same path that is drawn (the safe picture
  next to the unsafe one, the named image before the unnamed one). (2026-11-13: three such tests, all
  green without the feature.)

## Transitions, rendezvous and timing

- Assert the transition, not a snapshot: state before the trigger, the trigger, the end state. Fix the
  expected value before the trigger, never derive it from the actual result.
- Every future, promise or async callback is asserted: read the outcome with a short deadline; a missed
  rendezvous must fail, never time out silently into green.
- A test exceeding its time budget is split, never given a longer timeout; a timeout that cannot fire
  inside the test is no assertion.
- Order and teardown claims: probe the mechanism, not the symptom stack — own listener on the object
  being torn down (fixture alive, probe inside the listener, loud assertion if the probe never ran).
  Needs no OS-level focus. (2026-12-29.)

## Surface format changed → pin inventory

Grep-inventory all test pins on that surface; never trust the plan's or the doc's list as complete
(2026-09-19, read-numbers change: plan named 4 pins, the tree held 13).

## "Green before the change" declarations

- Only for tests that can actually run against the pre-change state. A new test coupled to the new type
  is swap-falsifiable by construction and must be declared as such — never as a regression guard that
  "was green before". (2026-09-12: all three tests were red before the swap; the plan had declared two
  of them green before and after.)
- If a test really is green before the fix, say so before building it and label it a characterization or
  regression test. Reporting that as a blocker is the correct move, not a failure.

## Stubbed or mocked model calls: both directions

Assert what is sent and what is received. Capture the request payload (built messages, parameters) and
assert it — not merely that a call happened. Whenever the send path holds logic (dedup, filtering,
truncation, mapping), that logic is the feature under test. (2026-09-11: a dedup was inverted, so the
compact input was always empty; both tests asserted system prompt and response side and stayed green.)

## Removing a gate or trigger → inventory tests by their usage

Inventory the affected tests by how they use the removed thing, not by its name. Tests that need the
gate as their only trigger (no tool round, no alternate path of their own) go red or NPE. (2026-10-28,
second occurrence of the shape; first one 2026-10-19.)

## Stack-specific reminders

Only these lines depend on a stack; everything above holds anywhere.

- DOM tests (jsdom): assert on the element and its identity (`toBeTruthy()` on a class selector), never
  `.not.toBeNull()` (true on `undefined`) or "some `svg`"; scope selectors to the owning component's DOM,
  not to `document`. (2026-11-13.)
- UI-toolkit tests that need the event loop: drain it (`readAndDispatch` or the framework's pump) inside
  the wait; sleeping never delivers a queued UI update. (2026-12-30.)
