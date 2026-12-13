---
name: security-triage
description: Review pinned undocumented behavior for consequences that could make code built on it fail open (parser differentials, abstain-as-allow, doc/implementation mismatches, security-relevant drift), and record each lead privately in the gitignored research/TO-CHECK.md. Use after a round of pins, or when asked to look at a suite or library area from a security angle.
---

# Security triage

Go over the pins (new ones, or a whole area) and ask of each: **if an application relied on the
documented behavior, or on the old behavior, could a check let something through that it should
stop?** Record each plausible yes as a lead. Leads are hypotheses. None of them is a finding yet.

Everything this skill produces is **private**. Read the Confidentiality rules in AGENTS.md first.

## Patterns that fail open

Look for these shapes. Most real findings are one of them.

1. **Parser differentials between layers.** The layer that decides (an authorization rule, a
   validator, a gateway, a policy checker) and the layer that acts (routing, dispatch, a
   deserializer, another tool) parse the same input differently. Typical axes: empty segments,
   trailing separators, case, percent-encoding and double encoding, path parameters, alternative
   separators, Unicode normalization, first-vs-last-vs-all for repeated items (headers, query
   parameters, keys), trailing data after a valid prefix.
2. **Drift that split two layers.** One layer changed its matcher, normalizer or default in version
   N and the layer it pairs with didn't. Both behaviors may be fine alone. The mismatch is the bug.
   Compare *pairs* of components across versions, not just each component.
3. **Abstain treated as allow.** A decision returns `null`, empty, "no opinion" or "unknown", and the
   caller only denies on an explicit negative. Look for inputs that make a check return nothing:
   missing values, empty lists, missing config, unknown enum values.
4. **Typed concepts compared as strings.** A privileged marker (a role, a scope, a tenant) is
   checked by name, so any source that can emit that string grants it. Ask which external inputs
   can produce it, given the prefixes and mappings in use.
5. **A protection wired into one path only.** A defense (validation, rate limiting, audit) runs
   on one entry point but not on a sibling that reaches the same state, such as another protocol or
   an async variant of the same API.
6. **Docs promise more than code does.** "Rejects X", "only returns Y", "always Z". Code written
   to the docs relies on the promise.
7. **Defaults that loosened, or state that leaks.** A secure default relaxed in a release, or a
   cached decision reused for a different input.

Also note the **by-design and docs-only** cases. They're useful for reports and for not re-checking them
later.

## Process

1. Read the pin, then read the implementation it pins (`references/<repo>/…`), to understand the
   mechanism.
2. Find the **pairing**: what other component would an application put in front of or behind it?
   Read that one too.
3. Check the public record: existing advisories/CVEs for the same class, the project's issue tracker
   and changelog. Search with **generic terms** only, never the specifics of your lead.
4. Write a lead in `research/TO-CHECK.md` using `templates/TO-CHECK.template.md`:
   - **Doc says** (quoted) / **Actual** (with file and line at the tag) / **Pinned by** (test name).
   - **Reproduced:** only if you ran it. Give the exact configuration and a version table.
   - **To check:** concrete open questions as checkboxes, each one testable.
   - Say plainly at the top of the section: unconfirmed, undisclosed.
5. Rank leads: does a stock configuration or a configuration from the official docs reach it?
   Does it need attacker-controlled input only, or also an unusual setup?
6. Hand the strong ones to `verify-finding`.

## Don'ts

- Don't write attack framing into tests, test names, commit messages or anything tracked.
- Don't stage, commit or copy anything under `research/`, or paste its contents into a shared place.
- Don't state a lead as a finding before `verify-finding` has run it.
