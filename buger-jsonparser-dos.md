# buger/jsonparser: Denial of service on crafted input

- **Library:** buger/jsonparser
- **Ecosystem:** Go
- **IDs:** CVE-2026-32285, GHSA-6g7g-w4f8-9c9x
- **Class:** DoS
- **Affected:** ≤ 1.1.1
- **Fixed:** 1.1.2
- **Severity:** High, CVSS 7.5
- **Published:** 2026-03-18
- **Category:** JSON library

## Details

The `Delete` API computes invalid offsets for malformed JSON and can form a slice with a negative index. Go then panics. Reachability requires calling this mutation API with attacker-controlled input; this record does not establish that every parsing API has the same defect.

## Checking another library

**Probe:** Call the deletion API on truncated objects, missing values and malformed separators, varying whether the requested member exists. Include offsets at the start and end of the buffer.

**Expected result:** Invalid syntax produces an error or documented failure, never negative/out-of-range slicing or a panic. A successful read-only parse does not cover this mutation path.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-32285
- https://github.com/advisories/GHSA-6g7g-w4f8-9c9x
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/32xxx/CVE-2026-32285.json
