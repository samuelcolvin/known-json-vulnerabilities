# Jawn: No nesting-depth limit leads to heap exhaustion

- **Library:** Jawn
- **Ecosystem:** Scala
- **IDs:** CVE-2026-59990, GHSA-cc4v-rvgp-2pf3
- **Class:** Resource exhaustion (CWE-770)
- **Affected:** ≤ 1.6.0
- **Fixed:** 1.7.0
- **Severity:** High, CVSS 7.5
- **Published:** 2026-09-23
- **Category:** JSON library

## Details

Jawn keeps an explicit stack, so deep nesting grows the heap instead of overflowing the thread stack. 1.7.0 adds a default depth cap of 4096. The record's description says "before 1.6.1", which conflicts with the fixed version.

## Sources

- https://advisories.gitlab.com/maven/org.typelevel/jawn-parser_2.12/CVE-2026-59990/
- https://nvd.nist.gov/vuln/detail/CVE-2026-59990
- https://github.com/advisories/GHSA-cc4v-rvgp-2pf3
