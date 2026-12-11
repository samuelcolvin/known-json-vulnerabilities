# devalue: stringify/uneval leak the whole backing ArrayBuffer

- **Library:** devalue
- **Ecosystem:** JavaScript
- **IDs:** CVE-2026-92708, GHSA-j22f-vq7h-c4qm
- **Class:** Information disclosure
- **Affected:** 5.1.0 to 5.9.2
- **Fixed:** 5.9.3
- **Severity:** High, CVSS 7.5
- **Published:** 2026-09-18
- **Category:** JSON-adjacent (query, schema, superset or binary format)

## Details

Serializing a typed-array view writes out its entire backing `ArrayBuffer`, not just the view's slice, disclosing unrelated memory contents.

## Checking another library

**Probe:** Fill a backing buffer with distinguishable sentinels outside a small view; serialize only the view with stringify and uneval, including a pooled Node Buffer and a nonzero offset.

**Expected result:** Decoded output contains only view bytes, with no prefix/suffix sentinel. A view over the same buffer is not a copy; test aliasing and visible byte ranges explicitly.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-92708
- https://github.com/advisories/GHSA-j22f-vq7h-c4qm
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/92xxx/CVE-2026-92708.json
