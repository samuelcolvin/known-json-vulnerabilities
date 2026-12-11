# Jawn: No nesting-depth limit leads to heap exhaustion

- **Library:** Jawn
- **Ecosystem:** Scala
- **IDs:** CVE-2026-59990, GHSA-cc4v-rvgp-2pf3
- **Class:** Resource exhaustion (CWE-770)
- **Affected:** Before 1.7.0
- **Fixed:** 1.7.0
- **Severity:** High, CVSS 7.5
- **Published:** 2026-09-23
- **Category:** JSON library

## Details

Jawn stores parser contexts on an explicit heap stack without a nesting cap, so deep input can exhaust JVM memory. An iterative parser can still be vulnerable to nesting DoS. The current CVE record says versions before 1.7.0 are affected and 1.7.0 fixes it; the earlier “before 1.6.1” wording has been corrected.

## Checking another library

**Probe:** Parse arrays and objects around the configured nesting cap through both whole-input and async methods while measuring retained parser contexts.

**Expected result:** Depth is bounded before creating the next context. Heap-based iterative parsing is not itself a resource limit; check cleanup after rejection too.

## Sources

- https://advisories.gitlab.com/maven/org.typelevel/jawn-parser_2.12/CVE-2026-59990/
- https://nvd.nist.gov/vuln/detail/CVE-2026-59990
- https://github.com/advisories/GHSA-cc4v-rvgp-2pf3
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/59xxx/CVE-2026-59990.json
