# jq / libjq: Input truncated at an embedded NUL

- **Library:** jq / libjq
- **Ecosystem:** C
- **IDs:** CVE-2026-33948, GHSA-32cx-cvvh-2wj9
- **Class:** Parser differential
- **Affected:** ≤ 1.8.1
- **Fixed:** 1.8.2 (per GHSA/NVD data)
- **Severity:** Medium, CVSS 5.3
- **Published:** 2026-04-14
- **Category:** JSON library

## Details

The CLI stops reading input at an embedded NUL byte, so only the prefix is parsed and validated. Another parser reading the same bytes sees different content.

## Sources

- https://seclists.org/oss-sec/2026/q2/141
- https://nvd.nist.gov/vuln/detail/CVE-2026-33948
- https://github.com/advisories/GHSA-32cx-cvvh-2wj9
