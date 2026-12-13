# assumptions: a method for finding security bugs in undocumented behavior

Agent instructions and skills for a two-part workflow:

1. **Pin** the behavior a runtime or library has but doesn't document, as tests, preferring behavior
   that drifted between versions ([Hyrum's Law](https://www.hyrumslaw.com/)).
2. **Triage** those pins for consequences that fail open, **verify** each lead by running it across
   versions, and draft **upstream reports**, with the findings kept private throughout.

## Contents

- `AGENTS.md`: the rulebook: stages, evidence rules, confidentiality, neutral wording. `CLAUDE.md`
  imports it for Claude Code.
- `skills/`: one skill per stage, in Agent Skills format (`SKILL.md` with frontmatter).
  `.claude/skills` links here so Claude Code picks them up.
  - `pin-assumptions`: write pins, with drift first.
  - `security-triage`: look for fail-open patterns and record leads privately.
  - `verify-finding`: build a standalone reproducer and run the version matrix.
  - `upstream-report`: classify findings, then draft private disclosures and public bug reports.
- `examples/`: well-known vulnerabilities (Log4Shell, Heartbleed, NemesIIS) read as assumptions
  that turned out false, with the pins that would have caught them.
- `CONTRIBUTING.md`: how to add examples and skills, the two main ways to contribute.
- `research/`: the gitignored place for leads, draft reports and reproducers. Only its README is
  tracked.
- `templates/`: `TO-CHECK.md` lead format, a security report skeleton, `.gitignore` lines and a
  Claude Code `settings.json` deny list that keep the research untracked.

## Using it

Copy `AGENTS.md`, `CLAUDE.md`, `skills/`, `.claude/` and `research/README.md` into your suite's
repository, append `templates/gitignore` to its `.gitignore`, and merge
`templates/claude-settings.json` into `.claude/settings.json`. Adapt the layout section of
`AGENTS.md` to your build tool and language.

## Contributing

Contributions are mainly **examples** (public vulnerabilities read as broken assumptions) and
**skills** (techniques for a stage of the method). See [CONTRIBUTING.md](CONTRIBUTING.md). Never
contribute anything undisclosed.

## License

Copyright 2026 Peter Eastham. Licensed under the [Apache License 2.0](LICENSE): you may use, modify
and redistribute this, including commercially, as long as you keep the license and notices. It comes
**as is, without warranty**, and the authors accept no liability for its use (sections 7 and 8).
You are responsible for having permission to test whatever you point it at.
