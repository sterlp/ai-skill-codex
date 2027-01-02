---
name: test-seams-and-timeouts
description: Decide how long a test may wait and where a test may substitute a real dependency. Read before adding, keeping or removing a JUnit @Timeout, before writing a static helper that touches the file system, before choosing between a real file system, an in-memory file system, an in-memory database and Testcontainers, and before a test binds a fixed network port. Carries the mechanism (why a timeout often cannot terminate a test) and the seam rule, plus where each item bit us.
score: 2
---

# Test seams and timeouts

Trigger: adding or reviewing `@Timeout`; writing a helper that reads, writes, deletes or walks files;
choosing a test substitute for a real dependency (file system, database, clock, network); a suite that
is flaky, slow, or hangs on a shared runner.

A seam is one place in the code where a test can put something else in place of a real dependency. The
word is the standard term (Google's *Software Engineering at Google* ch. 13 uses it and links it to the
original definition); if a name is wanted in prose, call it a substitution point.

This skill answers two questions and nothing else:

1. How long may this test wait, and does the bound I wrote actually fire?
2. Where may a test replace the real file system or database, and where must it not?

## Part A — timeouts: a hang guard, not a speed budget

`@Timeout` exists to stop a test from hanging the suite. Nobody who documents it (JUnit user guide,
Awaitility docs) presents it as a performance assertion, and no document exists that recommends it as
one. If the code under test cannot block forever, a `@Timeout` on it measures the machine, not the code.

### The mechanism, because it decides the design

- Default thread mode: on expiry JUnit calls `Thread.interrupt()` on the test thread and then waits for
  that thread to finish. Code that does not block interruptibly — a spin loop, some native or file I/O,
  a `Display.readAndDispatch()` loop — never ends, so the suite hangs anyway. A JUnit maintainer states
  plainly that no Java API terminates a thread reliably; the issue is closed won't-fix.
  https://github.com/junit-framework/junit-framework/issues/2087
- Timeout threads in JUnit 5 are not daemon threads, so an abandoned run can also block JVM exit
  (same issue; JUnit 4's `FailonTimeout` used a daemon thread).
- `@Timeout(threadMode = SEPARATE_THREAD)` and `assertTimeoutPreemptively` let the *test* finish while
  the worker keeps running. They also move the body off the thread that owns thread-bound state, which
  the JUnit user guide warns about explicitly (assertions page).
- Consequence: the bound belongs on the wait itself. `latch.await(10, SECONDS)`,
  `await().atMost(10, SECONDS)` (Awaitility), a bounded job wait — these end the wait at the deadline,
  fail cleanly, and leave nothing behind. JUnit's own polling section says the same.

What actually terminates a hung test:

| shape | test ends? | nothing left running? |
|---|---|---|
| `latch.await(n)` / Awaitility `atMost(n)` | yes | yes |
| `@Timeout` default thread mode | only if the code is interruptible | no |
| `@Timeout(SEPARATE_THREAD)` / `assertTimeoutPreemptively` | yes | no, worker lives on |
| own daemon thread + bounded `join` + `isAlive()` assert | yes | yes |

The last row is the one to reach for when the code under test can wedge: a daemon probe answers the
question and cannot hold the JVM. One such helper per repo is enough (in one of our repos it is
`TerminationProbe.run` in core tests).

### Every `@Timeout` carries its reason

A `@Timeout` without a visible reason is wrong, in the same way `@Transactional(REQUIRES_NEW)` without
a reason is wrong. Either the reason is obvious in the code next to it (a latch, a queue poll, a child
process, a retry backoff), or the annotation gets a one-line comment saying which hang it guards:

```java
// guards the ApiRetry backoff: without the fix this test waits forever
@Timeout(10)
```

Remove the annotation rather than keep an unexplained number. Reviewer's question, per annotation:
what can hang here, and where in this file does it hang?

### Choosing the bound

No authority exists for the numbers — every "use 10 s on CI" text found online is a blog. Ours is a
convention, stated so it can be argued about:

- 5 s floor, 10 s typical. A bound that a warm laptop can only just meet is a timer for runner noise.
- A guard that must never fire in practice (deadlock protection) gets a generous bound: 60–120 s. It is
  there to produce a report instead of a silent night, not to grade speed.
- Never 1 s on anything that touches disk, a temp directory, or a real socket.
- Prefer environment config over per-class numbers when the whole suite needs a different bound on CI:
  `junit.jupiter.execution.timeout.default`, `...testable.method.default`, `...lifecycle.method.default`
  (value format `<number> [ns|us|ms|s|m|h|d]`). Lookup order is launcher config, then system properties,
  then `junit-platform.properties` — so `-Djunit.jupiter.execution.timeout.default="30 s"` on the runner
  wins over the checked-in file.
- Debugging a bound without changing it: `junit.jupiter.execution.timeout.mode=disabled_on_debug`,
  and `junit.jupiter.execution.timeout.threaddump.enabled=true` dumps every stack before interrupting;
  a `PreInterruptCallback` extension runs just before the interrupt.
  https://docs.junit.org/current/writing-tests/timeouts.html

A test that is merely slow is not a timeout case. Remove its I/O, its sleep, or its repeated setup.

### UI-thread and container harnesses

In an Eclipse PDE/SWT test run `@Timeout` is the wrong tool twice over: the body leaves the UI thread
(`SWTException: Invalid thread access` on any control access) and the interrupt cannot break the
dispatch loop, so the whole suite hangs instead of turning red. Measured by us, not documented anywhere
— searches over JUnit issues, Eclipse Platform, PDE (`org.eclipse.test`) and SWTBot turn up nothing
authoritative, so treat this repo's measurement as the source and re-verify rather than trusting a
general rule. Use the daemon probe pattern there and keep `Display.syncExec`/`asyncExec` inside the
test's own bounded wait.

And because a timeout can fail to fire, keep one bound that always works around the run: a CI job
timeout (`timeout-minutes` on the job) or a bounded wait on the launched process. That is the guard for
a night run; per-test annotations are not.

### Where this bit us

- 2026-12-31, repo `peon-ai`: a class-level `@Timeout(1)` on a chat-input rendering test turned the
  whole suite red on a loaded machine — the test had no thread, no latch and nothing to hang on. The
  guard was deleted, not raised.
- Same repo, same sweep: a large share of its test classes carried a `@Timeout` with nothing to wait for.
  Do not count these with a grep for `new Thread` — that pattern also matches helper types that merely
  start with the word (in our case `new ThreadSafeMemory()`), and a number produced that way is not
  reproducible by the next agent. Count with `new Thread\(` and then decide per class. Measured there:
  56 classes carry a timeout, 50 of them in a file with no wait at all, 24 at one second.
- The reason for a timeout often lives outside the test file, and that is a legitimate reason: the code
  under test reaches the network, starts a child process, or drains a queue that production fills. Ask
  "can this block, here or through its fixture and SUT?" not "does this file mention a thread?" — the
  literal reading strips network tests of their only hang guard and makes night runs unwatched. Removal
  is for the class where neither the file nor anything it touches can block.
- Same repo, 2026-10-22: a `@Timeout` in a PDE test could not kill a non-interruptible loop; the suite
  hung instead of failing. That is when the daemon-probe helper was written.
- Awaitility-specific trap, if it is ever used: a JVM-wide uncaught-exception handler can fail another
  test's await under parallel execution, and `Awaitility.setDefaultTimeout(..)` leaks across tests
  without `Awaitility.reset()` — https://www.awaitility.org/docs/usage/pitfalls/

## Part B — seams: substituting a real dependency

### The decision rule first

Google's rule (SEAI ch. 13, https://abseil.io/resources/swe-book/html/ch13.html) is the one to argue
from, and it is against substituting on principle:

- "A real implementation is preferred if it is fast, deterministic, and has simple dependencies."
- Use a real implementation until it becomes too slow; replace it with a test double when flakiness is
  frequent.
- A fake is an optimisation: if it costs more to build and maintain than it saves, keep the real thing.

So the question is never "may we use an in-memory file system" but "is this dependency the subject of
the test, or only storage for it".

### File system: two kinds of use, two answers

- The file system is the subject — deleting recursively, permissions and read-only bits, locks, walk
  order, symlinks, path and separator semantics, atomic replace. Keep the real disk. A fake would be
  green while the real behaviour is broken, which is the one test shape worse than no test.
- The file system is storage — a store that happens to persist JSON/JSONL, a history file, a cache
  directory. Give the code a root `Path` and let the test point it somewhere cheap; if the tree is
  large or the runner is Windows, substitute.

Proof for the first bullet, from the substitute itself: Jimfs states that "permissions will not actually
affect the behavior of the file system" and that it is modelled after UNIX
(https://github.com/google/jimfs). One of our delete tests deliberately blocks a directory to prove that
a run names its blocker — on Jimfs that fixture is impossible, and a test written against it would
prove nothing.

### Static methods with side effects are the blocker

A `public static` helper that reads, writes or deletes has no seam: the test cannot point it anywhere
else. This is not taste, it is how `java.nio.file` binds:

- `Path.of(...)`, `Paths.get(...)` and `FileSystems.getDefault()` always resolve against the default
  provider, so such a helper can never see another file system. Replacing the default provider applies
  to the whole JVM (including JDK-internal file access) and is refused upstream for testing purposes —
  the Jimfs maintainer: "methods that tie you to the default FileSystem are generally an anti-pattern
  ... inject a `FileSystem` into your code and use it to get Paths", better still `public void foo(Path file)`,
  and "we're pretty strongly against the use of static state for enabling testing".
  https://github.com/google/jimfs/issues/12

The rule that follows, for new code that must be testable:

- A helper with side effects takes an object (a collaborator, or at minimum a root `Path`). Static is
  for pure functions: formatting, parsing, comparing, no I/O.
- Derive everything from what was injected: `base.resolve(...)`, `fs.getPath(...)`.
- Where a substitute is intended, stay in `java.nio.file`: no `java.io.File`, no `FileInputStream` /
  `FileOutputStream`, no `RandomAccessFile`, no `Path#toFile()`
  (https://github.com/marschall/memoryfilesystem, "Guidelines for Testable File Code").
- Existing static helpers are not converted in a sweep — same incremental rule as everywhere else: the
  day a test must stub one of them is the day it becomes an instance or takes a root.
- Mocking a static is an escape hatch, not a design: static mocking arrived in Mockito 3.4 and only via
  the inline mock maker, i.e. a different bytecode engine.
- A seam substitutes the whole step, not half of it. One repo kept the read-only retry in the loop instead
  of inside the injected step: the seam answered "this entry stays", the retry then lowered the read-only
  bit and deleted the file for real — green where the `dos` attribute view is missing, red where it exists
  (measured 2027-01-01: macOS reports `[owner, basic, posix, user, unix]`, Linux reports `dos`). Same test,
  two answers, one platform. If a fallback reaches into the real world, it belongs inside the seam boundary
  and the injected answer is final.

### What is actually available

| option | status | limits |
|---|---|---|
| `com.github.marschall:memoryfilesystem` | 3.0.0, zero dependencies, MIT, "only intended for testing purposes"; ships a JUnit provider so `@TempDir` can be backed by it | no `FileChannel#map`, no `SecureDirectoryStream`, no `WatchService`, no ACL view, files up to 16 MB; permissions are not modelled like a real one |
| `com.google.jimfs:jimfs` | alive, 1.3.2 (2026-08) | permissions do not affect behaviour, UNIX-modelled, and the `posix`/`dos` attribute views are missing entirely — a permission fixture does not fail there, it throws `UnsupportedOperationException` or skips; never reachable through `Path.of` |
| JDK zip/jar provider | in the JDK | backed by a real file — removes many small files, not disk I/O |
| `ephemeralfs`, `robtimus/memory-fs` | exist | maintenance unverified; do not adopt without checking |
| JUnit `@TempDir(factory = ...)` | documented extension point; verified present in 5.14.4 (`TempDirFactory` is a `Closeable` with one method `createTempDirectory(ctx, ctx)`), plus the global default `junit.jupiter.tempdir.factory.default`, `junit.jupiter.tempdir.scope`, `junit.jupiter.tempdir.cleanup.mode.default` | a factory-backed directory must be held as `Path`, never `File`; verify the attributes of *your* version with `javap -constants ... org.junit.jupiter.api.io.TempDir` instead of trusting this line |

Eclipse/OSGi caveat, learned expensively: a filesystem provider on a *plugin runtime* classpath means a
foreign bundle in the p2 update site, which can break the user's workbench. Test scope only, and in a
Tycho run verify which classpath the test bundle really resolves.

### The repo-wide switch: measure first, then the trap

The cheap way to get most of a suite off the disk is not migrating test classes one by one. Implement one
`TempDirFactory` that returns a directory on an in-memory file system and closes that file system in
`close()`, then set `junit.jupiter.tempdir.factory.default` in `junit-platform.properties`. Every existing
`@TempDir` then lands in memory without an edit, and the few tests that must keep the real disk say so
per declaration: `@TempDir(factory = TempDirFactory.Standard.class)`.

The trap decides the whole migration list: a substitute file system does not survive a `Path.of(String)`
boundary. `Path.of` always yields a path of the default provider, and `base.resolve(other)` throws
`ProviderMismatchException` when the providers differ (`Path#resolve` javadoc). A substitution therefore
reaches exactly as far as the code carries `java.nio.file.Path`:

- takes a `Path` root and derives with `resolve` — redirects,
- takes a path `String` and calls `Path.of` / `Paths.get` inside — cannot redirect without changing that
  signature,
- hands the path to a child process, a shell, or a library that opens `java.io.File` — cannot redirect at
  all, and should not pretend to.

Switch the default once and let the failures be the inventory. Each red test names one of the three cases,
and the answer per test is either "override to `Standard`" (the file system is the subject) or "carry a
`Path`" (the seam is missing). Converting a test whose subject is real disk behaviour, only to make the
run green, replaces a slow suite with a decorative one.

Second honest limit: a substitute models one platform. Configured as UNIX, it says nothing to a Windows
developer about path length, separators or read-only directories — the same class of lie as a green UI
test on the wrong toolkit. Keep at least one real-disk test per behaviour that only exists on one
platform.

Measure before adopting, and put the number in front of the change. "Disk is slow" is testable: one repo
built the switch, timed the suite both ways on the same machine, and got 26 s with real directories versus
26 s with a memory file system as the default — zero gain against 14 broken classes and six `Path.of`
boundaries, so the substitute was dropped the same day. Without the timing it would have been merged on
the argument instead of the measurement.

A green suite is then not the evidence it looks like. A `Given` guard written as
`assumeTrue(views.contains("posix"))` skips silently when the substitute has no such view: two permission
tests in a config-store test stopped asserting anything, the run reported green, and the coverage was gone.
A substitute default needs a skip-count comparison before and after, not "suite green" — and where a class
may skip on a platform, name the platform it actually proves.

Child-process and shell fixtures are real-disk by their nature: a memory file system is invisible to another
process. They usually surface on an incidental precheck (`path.toFile().isDirectory()`) rather than on a
provider boundary — do not soften the precheck, the substitute is simply unusable there.

### A fixed port in a test is the runner's port allocation

A test that binds a hard-coded port silently inherits whatever the machine handed out recently. Ephemeral
ranges differ per OS: Linux starts at 32768, macOS at 49152 — a number in the low 30 000s can already
belong to an outgoing socket on the runner and never can on the developer's laptop. The shape of that bug:
red only in CI, sometimes red in the first attempt and green in the retry, never reproducible locally. A
green retry proves nothing; compare the ranges, not the runs.

When the fixed number is a product decision (a registered OAuth redirect, a well-known debug port), keep it
in the product and take the test off it: inject the object that binds the port through a small factory, and
let the test bind port 0 — `new ServerSocket(0)` then `getLocalPort()`, always read from the bound socket,
never probe-then-rebind (that races). The assertion then names the port the product *asked for*, which is
the statement actually worth pinning, and the binding itself is free. Skipping such a test is the wrong
cure: it trades a flaky run for a lost assertion, and the fallback path stops being proven at all.


### Database analogy, and the numbers behind the Windows complaint

- In-memory database (H2) for unit-speed data tests, Testcontainers when fidelity is the point
  ("always start with a known state", complete compatibility with the real engine):
  https://java.testcontainers.org/. No vendor document states the "H2 = unit, Testcontainers =
  integration" split; it is a working convention, not a citation. Decision rule stays the one above.
- Windows makes real-file fixtures expensive in documented ways, which is the honest argument for
  substituting storage-shaped fixtures:
  - `@TempDir` cleanup fails on Windows for read-only *directories* (junit-framework#3352), for
    junctions (#4299), with no way to ignore cleanup errors (#4567) and historically on Java 11 (#2811).
  - `MAX_PATH` is 260 unless the process opts into long paths, so deeply nested temp trees fail
    differently on a second machine
    (https://learn.microsoft.com/en-us/windows/win32/fileio/maximum-file-path-limitation).
  - Antivirus: folder exclusions do not cover subfolders behind reparse points, and excluding an
    executable does not stop scanning of the files it opens
    (https://learn.microsoft.com/en-us/defender-endpoint/microsoft-defender-antivirus-exclusions-overview).
    A measured per-file cost: not found, do not quote one.
- `@TempDir` on a `static` field or a `@BeforeAll` parameter shares one directory across the class.
  Documented and supported; isolation is the price. JUnit does not recommend it for speed, and neither
  do we — it is the option when the tree, not the emptiness, is what the test needs.

## Part C — review checklist

1. For each `@Timeout`: what can hang here? If nothing can, delete the annotation. If something can, is
   the bound generous enough for a loaded runner, and does a comment name the hang?
2. Does the guard terminate the code under test, or only the test's own waiting? Prefer the bound on the
   wait; prefer a daemon probe over `SEPARATE_THREAD` when the code can wedge.
3. Is the file system the subject or the storage of this test? Storage may be substituted; the subject
   must stay real, or the test is decorative.
4. Does new I/O code reach for a collaborator or a root `Path` instead of a static that opens files
   itself? If a static grew side effects, name it and say which seam is missing.
5. Any substitute added as a dependency: test scope, and in an OSGi/Tycho project, what does that do to
   the resolved bundles and the update site?
6. Is the suite's outer bound real (CI job timeout or bounded process wait)? A per-test timeout is not a
   night-run guard, because an interrupt does not end a wedged thread.
7. Does a test bind a hard-coded network port? If the number is a product decision, seam the object that
   binds it: the test asks for the number and binds 0, so the runner's port range cannot decide the result.

### Where this bit us (file systems, statics, ports)

- Repo `peon-ai`, 2027-01-01: 15 core test classes already run on an in-memory file system through one
  shared base class that exposes the `FileSystem` plus a `/tmp` root created in `@BeforeAll` and closed in
  `@AfterAll`; roughly 45 others still create real directories. The delete and permission tests must keep
  doing so — the substitute declares that permissions do not change its behaviour.
- Same repo: `shared.FileUtils` is a wall of static helpers that open files themselves, which is why every
  test around it needs a real directory. It is the counter-example, not the pattern; the architecture doc of
  that repo now says new helpers take an object or a root `Path`.
- Same repo, 2027-01-02: CI was red on exactly the two OAuth fallback tests (`Bind: Address already in use`
  on the fixed callback port 33418) and green on the retry — that port lies inside Linux's ephemeral range,
  while macOS starts handing out ports at 49152, so no local run can hit it. The fix was a receiver factory
  on the login job: the product kept its port, the test binds 0 and asserts the requested pair
  `[0, 33418]`.

## Where this can grow

- Measure once per machine how much of a suite's wall time is real file I/O at all. One data point (core
  suite, 45 classes with real directories): 26 s on disk, 26 s with a memory file system as the default. A
  substitute bought for speed has to beat that baseline, not the intuition.
- Which behaviours exist only on one platform and therefore keep a real-disk test (for us: read-only bit on
  Windows, junctions, path length).
- PDE/SWT: nothing authoritative exists on timeouts in a UI-thread harness; if we ever measure it properly
  (thread mode vs daemon probe in a real launch), replace the paragraph above with the measurement.
- Awaitility as the standard bounded wait — not adopted anywhere near us yet, deliberately not recommended
  here without a dependency decision.
