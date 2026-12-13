# research/ (private)

This folder holds the private side of the method: security leads, draft upstream reports and
reproducers. **Everything here except this README is gitignored.**

```
research/
  TO-CHECK.md                       leads (start from templates/TO-CHECK.template.md)
  reports/<project>-<yyyy-mm-dd>/
    index.md|html                   everything in the round, by kind, with how to file each
    security/<slug>.md|html         private disclosures (templates/security-report.template.md)
    bugs/<slug>.md|html             public bug and docs reports
    repro/<slug>/                   standalone reproducers, each with its own build
    held-back-pins/                 pins kept off the shared branch until an advisory is published
```

Rules (see AGENTS.md, Confidentiality):

- Never `git add -f` anything here. `git check-ignore -v research/<path>` shows which rule covers a file.
- Gitignored does not mean excluded. Zips, folder copies, cloud sync and uploads still include this
  folder. Share the repository through git, never as a copy of the folder.
- Nothing from here goes into tests, commit messages or branches that get shared, until the project
  has published an advisory.
