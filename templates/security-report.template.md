<!-- PRIVATE. Lives in research/reports/<project>-<yyyy-mm-dd>/security/ (gitignored). Never tracked. -->
# <Title: what check is bypassed, with what input, since which version>

> **Confidential: undisclosed.** Report this privately through <the project's channel, from its
> security policy>. Do not post it in a public issue.

| | |
|---|---|
| **Project** | <project (and the paired project, if two are involved)> |
| **Component** | <module and classes> |
| **Affected (verified)** | <every version actually run> |
| **Not affected (verified)** | <versions run where it does not reproduce> |
| **Current main** | <fixed / not fixed>, snapshot <build ids>, run <date> |
| **Environment** | <OS, runtime, build tool; any external systems> |
| **Severity (estimate)** | <qualitative>, proposed CVSS 3.1 `<vector>` (<score>), and the conditions it depends on |

## Summary

<Two or three paragraphs: the decision layer, the acting layer, how they disagree, and since when.>

## Steps to reproduce

<Configuration shaped like the official docs, as code. The actor and their privileges. The inputs.>

| Input | <affected versions> | <unaffected version> |
|---|---|---|
| `<baseline input>` | denied | denied |
| `<variant>` | **allowed; <effect>** | denied |

Runnable reproducer: `repro/<slug>/` (`./gradlew test -P<lib>Version=<v>`).

## Expected behavior

## Actual behavior

## Analysis

<Code references at the release tag for each layer. "What changed" between the last unaffected and
first affected version.>

## Impact

<Who is affected, who is not. Precise, not oversold.>

## Workaround

<Tested.>

## Suggested fix

<Tested if possible. If not, say "not tested".>
