---
name: upstream-report
description: Write verified findings up as upstream reports - private security disclosures, public bug reports or docs issues - in a dated folder under the gitignored research/ directory, with an index and runnable reproducers, ready for a human to file. Use when verified findings are ready to report, or when deciding whether something is a security issue, a bug or a docs fix.
---

# Upstream reports

You draft. **The human files.** Never submit, post, email or open an issue yourself.

## Classify each finding

| Kind | When | Channel |
|---|---|---|
| **Security** | A realistic configuration lets an unauthorized actor read, change or run something, or defeats a documented defense | The project's **private** channel from its security policy (`SECURITY.md`, a security page, GitHub private vulnerability reporting). Never a public issue. |
| **Bug** | Wrong behavior with no security consequence | Public issue tracker |
| **Docs** | Docs and implementation disagree, and the implementation is the sensible one | Public issue or docs PR |
| **Checked, not reported** | By design, already reported, or blocked further down | Listed in the index with the reason |

If you're unsure between security and bug, draft it as security. Downgrading later is cheap, and the
reverse isn't.

## Folder

```
research/reports/<project>-<yyyy-mm-dd>/
  index.html|md          table of everything, grouped by kind, with how to file each
  security/<slug>.html|md
  bugs/<slug>.html|md
  repro/<slug>/          standalone, runnable (see verify-finding)
  held-back-pins/        pins kept off the shared branch until an advisory is published
```

## Security report structure

Use `templates/security-report.template.md`. In short:

1. A **confidentiality banner** at the top: undisclosed, how to file it privately (link to the
   project's channel), do not post publicly.
2. A **metadata table**: project, component, **affected (verified)** versions, **not affected (verified)**
   versions, **current main** (fixed or not, with snapshot ids and date), environment, **severity (estimate)**
   with a proposed CVSS vector and the conditions it depends on.
3. **Summary**: the mechanism in two or three paragraphs, naming both layers and how they disagree.
4. **Steps to reproduce**: configuration shaped like the official docs, the inputs, and a
   results table by version.
5. **Expected / Actual.**
6. **Analysis**: code references at the release tag, and **what changed** between the last
   unaffected and first affected version.
7. **Impact**: which applications are affected and which aren't. Be precise, and don't oversell.
8. **Workaround**, tested. **Suggested fix**, tested if you could.

Bug reports use the same structure minus the banner, CVSS and impact sections, plus a **Related**
line for existing issues.

## Index

List the security reports first (affected versions, severity, link to the repro), then the bugs
(area, how to file), then **checked and not reported** with reasons, then the reproducers. Put the
private-filing banner at the top.

## Wording

- Factual and reproducible. Every version and claim has a run behind it (`verify-finding`). Mark
  anything else "not tested".
- Credit what upstream did right, e.g. where earlier versions behaved correctly.
- No personal details in reports beyond what the human chooses to add when filing.

## After filing

Keep the details out of the shared repository, its branches and commits **until the project
publishes an advisory**. After that, the held-back pins can be merged with neutral wording, and
the lead in `research/TO-CHECK.md` can be marked done with the advisory id.
