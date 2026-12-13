<!-- PRIVATE. Copy to research/TO-CHECK.md. It must stay untracked: check that `git check-ignore research/TO-CHECK.md` prints the path. -->
# To check

Behavior the suite pins that might be a security problem for code built on it. Each entry says
what the docs promise, what the code does, which test pins it, and what to try next.
**None of these is confirmed, and none is disclosed** unless its entry says otherwise.

## <Area, e.g. "Input parsing in component X">

Triage of <suite or area> on <yyyy-mm-dd> (<library> <version> unless noted).

### 1. <One-line statement of the behavior, in neutral terms>

- **Doc says:** "<exact quote>" (<where: API doc / reference doc section>).
- **Actual:** <what the code does, with `File.java:line` at tag <tag>>.
- **Pinned by:** `<TestClass.testMethod>` (or **Not pinned yet.**)
- **Pairs with:** <the other layer an application puts in front of or behind it, and how it differs>.
- **Reproduced:** <only if run: the configuration, then a table. Otherwise "not run".>

  | Input | <old line> | <previous minor> | <current> | <snapshot> |
  |---|---|---|---|---|
  | `<input>` | <outcome> | <outcome> | <outcome> | <outcome> |

- **To check:**
  - [ ] <a concrete, testable question>
  - [ ] Which release introduced it, and was it intended?
  - [ ] Is there an existing advisory or issue? (Search generic terms only.)

## Lower severity, by design, or docs only

- `<TestClass.testMethod>`: <one line>.

## Checked and not a problem

- <What was checked, and why it holds: blocked by a later layer, documented, or by design.>
