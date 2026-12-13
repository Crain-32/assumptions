# Examples

Well-known, publicly disclosed vulnerabilities, read as **assumptions that turned out false**. They
weren't all found with this method, but each shows how a behavior that people relied on, and nobody
pinned, became a serious issue. Each one names the assumptions and who held them, maps them to the
fail-open patterns in `skills/security-triage`, and sketches the pin tests that would have caught
the behavior or its drift.

| Example | Component | The assumption, in one line | Main patterns |
|---|---|---|---|
| [Log4Shell](log4shell.md) | Log4j 2 + JDK JNDI | Logging a string is inert, and a patched JDK makes JNDI safe. | unspecified behavior, drift between layers |
| [Heartbleed](heartbleed.md) | OpenSSL Heartbeat | The length a message declares is the length it carries. | parser differential within a message, spec MUST not implemented |
| [NemesIIS](nemesiis.md) | IIS + ASP.NET | Every layer sees the same path, and generated code escapes what the compiler treats as syntax. | parser differentials between layers, legacy-mode drift, escaping between languages |

New examples are welcome. See [CONTRIBUTING.md](../CONTRIBUTING.md) and start from [TEMPLATE.md](TEMPLATE.md).
