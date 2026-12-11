# jackson-core: Unbounded error-token length in UTF8DataInputJsonParser

- **Library:** jackson-core
- **Ecosystem:** Java
- **IDs:** CVE-2026-89425, GHSA-7hhh-6rmp-j9qf
- **Class:** Resource exhaustion / DoS
- **Affected:** 2.8.0 onwards
- **Fixed:** 2.18.11, 2.21.7, 2.22.3, 3.1.7, 3.2.3
- **Severity:** High, CVSS 7.5
- **Published:** 2026-09-23
- **Category:** JSON library

## Details

`UTF8DataInputJsonParser._reportInvalidToken()` appends an entire malformed identifier to an error buffer instead of respecting `maxErrorTokenLength`. The affected entry point is `JsonFactory.createParser(DataInput)`. The sibling stream parser truncates the diagnostic. The accumulation bypasses the ordinary string-token constraint, so rejecting the input still consumes excessive heap.

## Checking another library

**Probe:** Use DataInput to feed a long identifier-like invalid token, with maxErrorTokenLength set very low; compare the same bytes through InputStream.

**Expected result:** Diagnostic accumulation stops near its cap before creating the exception. Inspect allocation and message length, not merely whether parsing ultimately fails.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-89425
- https://github.com/advisories/GHSA-7hhh-6rmp-j9qf
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/89xxx/CVE-2026-89425.json
