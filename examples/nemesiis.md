# NemesIIS (Microsoft IIS with ASP.NET)

**Component:** Microsoft IIS (HTTP.sys and native IIS path handling) with ASP.NET on .NET Framework.
**Published:** December 2026 by Searchlight Cyber.
**Source:** [NemesIIS: The Path to RCE in Microsoft IIS](https://www.slcyber.io/research/nemesiis-writeup).
Read the write-up for the exact chain, affected configurations and advisory details. This page
summarizes only the assumptions and includes no request payloads.

## What happened

A request passes through several layers that each parse its path: HTTP.sys, IIS, and ASP.NET (which
calls back into IIS for path work). The write-up chains several places where those layers disagree
into path traversal to any `.aspx` on disk, bypass of path-based authorization, source code
disclosure, and finally remote code execution.

## The assumptions

| Where | Assumed | What the write-up found |
|---|---|---|
| ASP.NET legacy path handling | Three dots is just a filename, as it is to HTTP.sys and IIS. | Legacy normalization turns `...` into `..`. Legacy handling is the default whenever the configured `targetFramework` is below 4.6.2, and the write-up notes that most applications don't set it higher. The installed runtime version doesn't matter. |
| ASP.NET's suspicious-path check | One check covers every path. | Paths over 259 characters (or with a stray colon) take a different branch that only looks for `\..\`, not `\...\`. Padding a path past the limit is enough. |
| Configuration limits | `maxUrlLength` (default 260) bounds the risk. | The webroot's length counts toward it, so the reachable space depends on where the site is installed. Raising the limit widens it. |
| IIS cookieless-token rewriting | Cookieless session handling is dead code if the app doesn't use it. | `aspnet_filter.dll` strips `(S(…))` tokens whenever ASP.NET 4 is installed. A pointer to the query string start goes stale after a `..` backs up the path, so part of what HTTP.sys validated as query ends up in the path. |
| ASP.NET path-info arithmetic | The length difference between `Path` and `FilePath` equals the difference in the physical path. | IIS strips trailing backslashes, so ASP.NET trims too many characters. A static handler then serves `.aspx` source. |
| ASP.NET input validation | The banned-character check sees what the attacker sent. | It runs on the normalized path, after characters have been rewritten or moved. |
| Compilation of on-disk pages | Code generated from a file path is just data in a string literal. | The write-up describes characters (look-alike quotes and line separators) that the generator doesn't escape but the compiler treats as syntax, which turns a reachable file into code execution. |
| Authorization | Path-based rules see the same path the handler runs. | The write-up: IIS and ASP.NET "need to make independent routing and authorization decisions". |

## Patterns (see `skills/security-triage`)

- **Parser differentials between layers:** most rows above are two layers answering "what is this
  path?" differently. Examples: dots, length thresholds, where the query begins, trailing separators.
- **Drift that split two layers:** legacy path handling is a compatibility switch keyed to a
  configured framework version. Behavior that was fixed for new targets is still the default for
  everything that never raised the version.
- **A protection wired into one path only:** the suspicious-path check had a long-path branch that
  checked less.
- **Escaping between languages:** a code generator and the compiler it feeds disagree on which
  characters end a string. This is the same class as any injection into generated source.

## What a pin would have looked like

- `legacyNormalizationCollapsesThreeDots`: run `Path.GetFullPath` on `a\...\b` with legacy handling on
  and off, and pin both. Then pin the target-framework threshold that switches it.
- `suspiciousPathCheckAt259And260`: the same traversal just under and just over the length
  threshold. Edges around documented limits are where branches hide.
- `cookielessTokenBeforeQueryAfterDotDot`: where the query starts after rewriting.
- `generatedSourceEscapesUnicodeQuotesAndLineSeparators`: every character the target language's
  lexer treats as a string terminator or line break, not only the ASCII ones.
