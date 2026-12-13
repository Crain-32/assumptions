# Contributing

This repository holds a method, not findings. The two main ways to contribute are **examples** and
**skills**. Changes to `AGENTS.md`, the templates and the docs are welcome too, but they should
usually come out of one of those two.

## Before anything else: nothing undisclosed

Never put an undisclosed or unpatched vulnerability in this repository, in an issue or in a pull
request. That covers leads, repros, "a project I won't name" hints, and test names that point at
one. If you found something while using the method, report it privately through the affected
project's security policy, and contribute the example **after** its advisory is public.

Your own work in progress belongs in `research/`, which is gitignored. Before opening a pull
request, check that nothing from it is staged:

```sh
git ls-files research    # must print only research/README.md
git status --ignored     # research/ contents should be listed as ignored, not staged
```

## Contributing an example

An example takes a publicly known vulnerability and reads it as **assumptions that turned out
false**. It doesn't have to have been found with this method. It should show how pinning or triage
would have surfaced it.

**What qualifies**
- The issue is public: an advisory or CVE is published, or the maintainers have disclosed it.
- It turns on an assumption about behavior: unspecified, drifted between versions, or contradicting
  the spec or docs. A plain coding error with no assumption behind it makes a weak example.
- It adds something: a new component, a new pattern, or a clearer case of an existing one.

**How to write it**
1. Copy [`examples/TEMPLATE.md`](examples/TEMPLATE.md) to `examples/<short-name>.md`.
2. **Sources first.** Link the advisory, the CVE record, the fix commit or release notes, and the
   original write-up. Every factual claim (versions, dates, mechanism) should be traceable to one of
   them. If something comes from a secondary source or you couldn't confirm it, say so.
3. **The assumptions table is the core.** For each layer or role, write the belief as they would
   have stated it, then what was actually true. Quote the spec or docs where they speak to it.
4. **Map it to the patterns** in [`skills/security-triage`](skills/security-triage/SKILL.md). If it
   fits none, propose a new pattern in the same pull request: add it to the skill's list with a
   one-line description.
5. **Sketch the pins**: test names in neutral wording, the input, the assertion, and which versions
   fail or pass. Include the edges (limits, thresholds, empty and maximum values).
6. Add a row to [`examples/README.md`](examples/README.md).

**What to leave out**
- Working exploit payloads, request sequences or step-by-step exploitation. Describe the mechanism at
  the level a reviewer needs and link the write-up for the rest.
- Speculation presented as fact, and blame. Credit the researchers who found the issue.

## Contributing a skill

A skill teaches an agent one stage or one technique of the method. Skills follow the
[Agent Skills](https://agentskills.io) format, so they work in Claude Code and other agents.

**Good candidates**
- A technique within a stage, e.g. differential testing of two parsers, probing a version matrix for
  a given package ecosystem, or pinning spec MUSTs for malformed input.
- An ecosystem adaptation, e.g. pinning for Python, Go, Rust or Node packages, or for HTTP servers
  and proxies, with that ecosystem's test tooling and version mechanics.
- A triage pattern that has grown big enough to need its own procedure.

**Format**
1. Create `skills/<name>/SKILL.md`. `<name>` is kebab-case and matches the frontmatter `name`.
2. Frontmatter: `name` and `description`. The description says **what the skill does and when to use
   it**, because agents decide from it whether to load the skill. Name the triggering situations.
3. Body: the procedure, imperative and specific. Keep it under about 150 lines. Put long
   reference material in extra files in the skill's folder and link them.
4. Keep it tool-agnostic and self-contained: no private infrastructure, hosts or paths, no personal
   details, and no findings. Use `research/` for any private output it produces, and follow the
   Confidentiality and Neutral wording rules in [`AGENTS.md`](AGENTS.md).
5. Say how it fits the existing stages, and link the skills before and after it.

**Test it before submitting.** Run the skill with an agent on a public target, ideally one of the
`examples/`, and check that it triggers when it should, that it follows the evidence rule (read to
find, run to claim), and that nothing lands outside `research/` that shouldn't. Mention in the pull
request what you ran it on.

Add the skill to the contents list in [`README.md`](README.md).

## Pull requests

- One example or one skill per pull request, with a short description of what it adds.
- Run the checks at the top of this page.
- By contributing, you confirm the material is yours to share and contains nothing undisclosed.
- Contributions are licensed under the project's [Apache License 2.0](LICENSE).
