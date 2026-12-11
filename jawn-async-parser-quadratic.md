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

## Checking another library

**Probe:** Deliver one long incomplete string or number in tiny chunks and compare with one complete chunk of the same bytes. Repeat at doubled total size and fixed chunk size.

**Expected result:** Scanning resumes from previous progress rather than rescanning the entire prefix. Memory and CPU stay bounded while a token is unfinished.

## Sources

- https://advisories.gitlab.com/maven/org.typelevel/jawn-parser_3/CVE-2026-61814/
- https://nvd.nist.gov/vuln/detail/CVE-2026-61814
- https://github.com/advisories/GHSA-w4cm-gvhj-cgw6
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/61xxx/CVE-2026-61814.json
