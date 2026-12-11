# Eclipse Parsson (Jakarta JSON-P): No default cap on characters per document

- **Library:** Eclipse Parsson (Jakarta JSON-P)
- **Ecosystem:** Java
- **IDs:** CVE-2026-9563
- **Class:** Resource exhaustion / DoS
- **Affected:** 1.0.0 to 1.1.7
- **Fixed:** 1.1.8
- **Severity:** High, CVSS 7.5
- **Published:** 2026-07-02
- **Category:** JSON library

## Details

Parsson places no default limit on the number of characters in a document.

## Checking another library

**Probe:** Set a small document budget and exercise whitespace, wide objects, arrays, strings and numbers through the streaming reader; include input that never completes a value.

**Expected result:** The parser counts all consumed characters and checks before excessive accumulation. Define the unit and the scope per document, especially for multi-document streams.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-9563
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/9xxx/CVE-2026-9563.json
