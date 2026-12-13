# Log4Shell (CVE-2021-44228)

**Component:** Apache Log4j 2, together with the JDK's JNDI.
**Affected:** Log4j 2.0-beta9 through 2.14.1. Disclosed December 2021. CVSS 10.0.
**Sources:** [Apache Log4j security page](https://logging.apache.org/log4j/2.x/security.html),
[NVD CVE-2021-44228](https://nvd.nist.gov/vuln/detail/CVE-2021-44228),
[CVE-2021-45046](https://nvd.nist.gov/vuln/detail/CVE-2021-45046).

## What happened

Log4j 2 resolved `${…}` *lookups* in the text of logged messages, not only in its configuration.
One of those lookups, added in 2.0-beta9 (2013), was `jndi:`. A JNDI lookup against an
LDAP or RMI server can return a reference to a class to load, or a serialized object to rebuild.
So any string an application logged, such as a user agent, a username or a chat message, could make the
server contact an attacker's directory and, depending on the JDK and the classpath, run code.

## The assumptions

Several layers each made an assumption that was reasonable locally. Over eight years, the
implementation and the mental model people had of it drifted apart.

| Who | Assumed | What was true |
|---|---|---|
| Application developers | Logging a string is inert: `log.info("user {}", name)` writes `name` and nothing else. | The formatted message went through lookup substitution. Nothing in the logging call site hinted at it. |
| Log4j | Lookup syntax in a message comes from the developer, so it's as trusted as configuration. | Messages routinely carry untrusted input. That's much of what logs are for. |
| JNDI users | A naming lookup returns data. | JNDI's object factories and serialization turn a lookup into class loading or deserialization. |
| Operators | A patched JDK makes JNDI safe. 8u121 (RMI) and 8u191 (LDAP) set `trustURLCodebase=false` by default. | Remote class loading was off, but local object factories and deserialization gadgets already on the classpath still gave code execution. Lookups such as `${env:…}` leaked secrets through DNS on any JDK. |
| Defenders in the first week | `formatMsgNoLookups=true` (added in 2.10.0) and the 2.15.0 fix close it. | Context lookups in non-default patterns still reached JNDI (CVE-2021-45046). Fixes kept coming: 2.16.0, 2.17.0 and 2.17.1. |

## Patterns (see `skills/security-triage`)

- **Unspecified behavior (the core pin target):** lookups were known as a configuration feature.
  Their evaluation inside message text was the edge that everyone relied on not existing.
- **Drift that split two layers:** the JDK hardened JNDI defaults in 2017–2018. Log4j's use of JNDI
  didn't change, and the hardening was widely read as a fix when it only closed one route.
- **A protection wired into one path only:** the first mitigations covered message lookups, but not
  every other place a lookup was evaluated.

## What a pin would have looked like

- In a Log4j suite: `messageTextIsNotInterpreted`. Log a message containing `${java:version}` and
  assert that the output contains the literal text. It fails on 2.14.1, which surfaces the surprise,
  and passes from 2.15.0, where message lookups are off by default.
- In a JDK suite: `ldapReferenceWithRemoteCodebaseIsNotLoaded`, plus the edges: which object
  factories still run with `trustURLCodebase=false`, run on several JDK lines to pin the drift.
- Triage question: "this pin says message text is interpreted, so what can a lookup reach?"
