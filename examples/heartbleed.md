# Heartbleed (CVE-2014-0160)

**Component:** OpenSSL's implementation of the TLS/DTLS Heartbeat extension.
**Affected:** OpenSSL 1.0.1 through 1.0.1f (March 2012 to April 2014). Fixed in 1.0.1g.
**Sources:** [heartbleed.com](https://heartbleed.com/),
[OpenSSL advisory (2014-04-07)](https://www.openssl.org/news/secadv/20140407.txt),
[RFC 6520](https://www.rfc-editor.org/rfc/rfc6520), [NVD](https://nvd.nist.gov/vuln/detail/CVE-2014-0160).

## What happened

A heartbeat request carries a payload and a 16-bit `payload_length` field. The peer echoes the
payload back. OpenSSL sized the response by `payload_length` and copied that many bytes from the
request, without checking that the record actually contained them. A request that declared up to 64 KB but
carried a few bytes got back whatever sat next to it in memory: private keys, session cookies,
passwords. The read was silent and left no trace in normal logs.

## The assumptions

| Who | Assumed | What was true |
|---|---|---|
| The implementation | The length a message declares equals the bytes it carries. | The sender controls the field. RFC 6520 §4 says a message whose `payload_length` is too large "MUST be discarded silently". The code never checked. |
| The implementation | Reading past the record is harmless, or the allocator would catch it. | OpenSSL reused buffers through its own freelists, so the over-read tended to return recently used sensitive data. Platform allocator hardening that might have caught it didn't apply. |
| Deployers | An optional extension that almost nobody uses is low risk. | It was compiled in and negotiated by default, so every server exposed it. |
| Everyone downstream | A ubiquitous, long-audited library has had its edge cases tested. | The two-year-old feature had no test for the spec's own "too large" case. |

## Patterns (see `skills/security-triage`)

- **Parser differential within one message:** the declared length and the actual length are two
  answers to "how big is this?", and the code trusted the one the attacker wrote.
- **Docs promise more than code does:** here the spec stated the rule outright. The gap was between
  the spec and the implementation, which is the inverse of the usual "unspecified" case, and just as
  easy to pin.

## What a pin would have looked like

- `heartbeatLongerThanItsRecordIsDiscarded`: send a heartbeat whose `payload_length` exceeds the
  record, and assert there is no response (the RFC's MUST). On 1.0.1–1.0.1f it fails. On 1.0.1g it passes.
- Edges: a length equal to the record minus padding, a length of zero, and a record at the maximum size.
- General lesson for pin suites: **pin the spec's MUSTs for malformed input**, not only the
  unspecified behavior. "Nobody sends that" is an assumption.
