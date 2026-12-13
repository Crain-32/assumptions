---
name: verify-finding
description: Turn a security lead from research/TO-CHECK.md into a verified result by building a standalone reproducer in the gitignored research/ folder and running it across a version matrix, including the upstream snapshot. Use when a lead needs confirming or ruling out, or before any claim goes into a report.
---

# Verify a finding

The rule is **read to find, run to claim**. This skill turns a lead into either a verified issue
with a version matrix, or a documented "not a problem". Both outcomes are worth recording.

## 1. Build a standalone reproducer in `research/`

- Location: `research/reports/<project>-<yyyy-mm-dd>/repro/<short-name>/`, gitignored. Never in the
  suite's tracked sources. A throwaway probe inside the suite is fine for a first look, but delete
  it before committing.
- Use a minimal build of its own (its own settings file, so the suite's build doesn't pick it
  up), with the version under test as a build property, so the same tests run on every line: `./gradlew test -P<lib>Version=<older>`.
- Use the **realistic configuration**: start from the project's reference docs or samples, plus the
  smallest change that triggers the behavior. A finding that needs a contrived setup is weaker, so
  say if it does.
- Drive the real entry point where possible, such as a request through the full stack or the
  public parser. Avoid calling an internal class directly.
- Assert both sides: what the **decision layer** concluded and what the **acting layer** did (the
  handler ran, data came back, state changed). "The check said yes" alone is not impact.
- Make each observation print a machine-readable line (e.g. `RESULT <case> <version> <outcome>`)
  and append it to a results file named after the versions, so the matrix comes from runs and
  isn't typed by hand.

## 2. Run the matrix

- **Current release** (the default), the **previous minor lines**, and at least one line from
  **before** the suspected change, to find where it started and to get a "not affected" row.
- The **upstream development snapshot**, so the report can say whether it's fixed on main. Record
  the snapshot build identifiers and the date.
- Paired components move together: when two libraries ship in step, test the matching pairs, and
  say which.
- Record the environment: OS, runtime version, build tool version.
- When the behavior depends on an external system (a proxy, a database, …), run the real one,
  e.g. official container images bound to localhost, and keep its results in a separate
  `RESULTS.md` in the repro folder.

## 3. Write down what you saw

Update the lead in `research/TO-CHECK.md`:
- A results table: request/input × version → outcome.
- Which **To check** boxes are now answered, and how.
- Anything not run is marked **not tested**, with the reason.
- If it turned out fine (blocked further down, by design, documented), move it to a "checked and not
  a problem" list with the reason. That saves the next person re-checking it.

## 4. Test the obvious workaround and fix

Run the workaround you'd suggest, and if feasible the fix. A plausible fix that doesn't actually
close the gap is common, and only a run shows it.

## Done when

Every version and claim that will go into a report has a run behind it. Then use `upstream-report`.
