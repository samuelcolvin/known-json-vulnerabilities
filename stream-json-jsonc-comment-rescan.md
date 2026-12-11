# stream-json: JSONC comment rescan is quadratic

- **Library:** stream-json
- **Ecosystem:** JavaScript
- **IDs:** CVE-2026-104182, GHSA-hqr4-qq8f-hg3x
- **Class:** Algorithmic complexity (CWE-407)
- **Affected:** ≤ 3.5.0
- **Fixed:** 3.6.0
- **Severity:** Medium, CVSS 6.2
- **Published:** 2026-10-01
- **Category:** JSON library

## Details

The JSONC parser and verifier rescan comments that span input chunks, stalling the event loop. The plain JSON parser is not affected.

## Checking another library

**Probe:** Feed a long valid block or line comment in tiny chunks to the JSONC parser and verifier; compare the same comment in one chunk and plain JSON mode.

**Expected result:** Comment scanning resumes at prior progress and handles EOF without repeatedly scanning the retained prefix. Record the intended local-configuration scope of this component.

## Sources

- https://www.thehackerwire.com/vulnerability/CVE-2026-104182/
- https://nvd.nist.gov/vuln/detail/CVE-2026-104182
- https://github.com/advisories/GHSA-hqr4-qq8f-hg3x
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/104xxx/CVE-2026-104182.json
