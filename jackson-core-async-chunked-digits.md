# jackson-core: Incomplete fix for CVE-2026-18401 with chunked digits

- **Library:** jackson-core
- **Ecosystem:** Java
- **IDs:** CVE-2026-68494, GHSA-r7wm-3cxj-wff9
- **Class:** Resource exhaustion / DoS
- **Affected:** See advisory
- **Fixed:** 2.18.8, 2.21.4, 3.1.4
- **Severity:** High, CVSS v4 8.7
- **Published:** 2026-07-21
- **Category:** JSON library

## Details

Splitting a long number across many input chunks to the async parser gets around the length check added for CVE-2026-18401.

## Checking another library

**Probe:** Configure a small maxNumberLength and stream one unterminated integer over many small chunks, stopping before a delimiter. Measure buffered characters after every feed.

**Expected result:** The limit is enforced before returning “need more input”, not only when the number completes. Compare the whole-input path, fraction path and concurrent parser instances.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-68494
- https://github.com/advisories/GHSA-r7wm-3cxj-wff9
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/18xxx/CVE-2026-18401.json
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/68xxx/CVE-2026-68494.json
