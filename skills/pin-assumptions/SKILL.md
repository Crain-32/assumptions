---
name: pin-assumptions
description: Write tests that pin behavior a language runtime or library exhibits but its docs don't promise (Hyrum's Law), so changes between versions are caught. Use when surveying an API area for undocumented behavior, comparing versions for drift, or adding pins to an assumptions-style suite.
---

# Pin assumptions

A pin is a test that asserts something observable that the spec or docs don't guarantee, but that
real code leans on. When a new version changes it, the pin fails, and that's the point.

## The bar

Not "strictly absent from the spec", but: **behavior people build on, that could plausibly change
between releases, and that upstream's own tests don't already pin.**

Calibrate with examples like these:
- In: `ScopedValue.Carrier.run` executes the operation on the calling thread. The Javadoc only says
  values are bound "in the current thread". It never says the operation runs there.
- Out: `CompletableFuture`'s async methods default to the common `ForkJoinPool`. The class Javadoc
  documents it. (But its edge, the fallback when common-pool parallelism is below 2, may be in.)

Check the **exact doc wording** for every pin rather than assuming something is implied. For
libraries, check both the API docs and the reference documentation, since frameworks often promise
in the reference docs what the API docs leave out.

## Lens: drift first

Behavior that changed between releases is the most valuable, because code written for the old
release still assumes it.

1. Write a small probe that prints the behavior for a set of inputs.
2. Run the same probe on several versions: older LTS lines of the runtime, and the previous one or
   two minor lines of a library (via a build property such as `-P<lib>Version=`).
3. Prefer the inputs whose results differ. Pin the **default** version's result and write
   "changed in <Lib> N" (or "changed in JDK N") in the test's doc comment, with the old result.

Pin **API consequences**, not raw data tables that upstream already validates. For example, pin what
`Currency` does for a country whose code changed, not the ISO 4217 table itself.

## Before writing a pin

- Search upstream's tests in `references/<repo>/` for the behavior. If they pin it, skip it, and
  note the skip in the commit message.
- Read the implementation to find edges: null/empty/unknown inputs, fallbacks, caching, ordering,
  normalization, what happens on the second call.

## Writing it

- One test class per pinned class, in a package that mirrors the pinned class's package under your
  own root package, e.g. `com.example.pins.java.util.HashMapTest`. Behavior not tied to one class
  (VM-wide, process-wide) gets its own package.
- The class doc frames the topic. Each non-obvious test's doc says **why it's unspecified, quoting
  the doc wording**. When the doc contradicts the implementation, pin the implementation and say so.
- Use whatever the project's test stack is (e.g. JUnit + AssertJ). Avoid general-purpose helper
  libraries; the pins should depend on the thing under test and little else.
- Behavior that depends on startup configuration (system properties, flags, default locale/zone,
  environment variables) or that would change global state: run it in a **child process** and read
  back reported values, rather than mutating the test process.
- Tag timing-, GC-, JIT- or host-dependent tests (e.g. `@Tag("nondeterministic")`) so they can be
  excluded. Guard OS-specific behavior (`@EnabledOnOs`), and when platforms differ, pin both sides.
- Note build flags that a behavior depends on (e.g. compiling with `-parameters`).
- **Neutral wording** (see AGENTS.md): describe the behavior, not what someone could do with it.

## Commits

One commit per area or class family. The message lists what was pinned and what was skipped as
already covered upstream.

## Afterwards

A pin that makes you think "a security check built on this would let something through" goes to
the `security-triage` skill, not into the test's Javadoc.
