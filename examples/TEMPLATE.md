# <Name> (<CVE or advisory id, if any>)

**Component:** <project and module; the paired component if two are involved>.
**Affected:** <versions, from the advisory>. <Disclosure month and year.>
**Sources:** <advisory, CVE record, fix commit or release notes, original write-up. Primary sources first.>

## What happened

<One or two paragraphs: the mechanism at the level a reviewer needs, and the impact. No working
payloads or step-by-step exploitation.>

## The assumptions

| Who | Assumed | What was true |
|---|---|---|
| <layer, project or role> | <the belief, stated as they would have stated it> | <what the code or spec actually did, with a source> |

## Patterns (see `skills/security-triage`)

- **<pattern name>:** <how this case fits it. If it fits none, propose a new pattern in the same PR.>

## What a pin would have looked like

- `<testNameInNeutralWording>`: <input, assertion, and on which versions it fails/passes>.
- <The edges worth pinning around it.>
