# simdjson: 1-byte heap over-read in parse_unpadded() on truncated documents

- **Library:** simdjson
- **Ecosystem:** C++
- **IDs:** CVE-2026-88358
- **Class:** OOB read (CWE-125)
- **Affected:** 4.6.1
- **Fixed:** Commit 20b28712 (no release stated)
- **Severity:** Medium, CVSS 6.5
- **Published:** 2026-09-24
- **Category:** JSON library

## Details

In `dom::parser::parse_unpadded()`, a truncated document whose last token closes a nested array or object makes `json_iterator::walk_document()` read one byte past the end of the buffer. Issue #2815, fixed by PR #2817.

## Checking another library

**Probe:** Give parse_unpadded an exact-sized truncated document whose final structural token closes an inner container, placing a guard page immediately after the buffer.

**Expected result:** The iterator stops before buf[len]. Do not add the normal SIMD padding contract to a test specifically for the unpadded API.

## Sources

- https://www.strix.ai/cve/CVE-2026-88358
- https://nvd.nist.gov/vuln/detail/CVE-2026-88358
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/88xxx/CVE-2026-88358.json
