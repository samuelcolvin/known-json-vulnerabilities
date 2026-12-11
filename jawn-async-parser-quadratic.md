# Jawn: AsyncParser rescans incomplete tokens on every chunk

- **Library:** Jawn
- **Ecosystem:** Scala
- **IDs:** CVE-2026-61814, GHSA-w4cm-gvhj-cgw6
- **Class:** Algorithmic complexity (CWE-407)
- **Affected:** ≤ 1.6.0
- **Fixed:** 1.7.0
- **Severity:** High, CVSS 7.5
- **Published:** 2026-09-23
- **Category:** JSON library

## Details

`AsyncParser` restarts scanning an incomplete token from its beginning on every `absorb` call, so a token delivered in many small chunks costs quadratic time.

## Sources

- https://advisories.gitlab.com/maven/org.typelevel/jawn-parser_3/CVE-2026-61814/
- https://nvd.nist.gov/vuln/detail/CVE-2026-61814
- https://github.com/advisories/GHSA-w4cm-gvhj-cgw6
