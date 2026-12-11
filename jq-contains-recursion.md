# jq / libjq: Unbounded recursion in jv_contains

- **Library:** jq / libjq
- **Ecosystem:** C
- **IDs:** CVE-2026-40612, GHSA-r7m6-x9c7-h69j
- **Class:** Uncontrolled recursion / DoS
- **Affected:** ≤ 1.8.1
- **Fixed:** 1.8.2 (per GHSA/NVD data)
- **Severity:** Medium, CVSS 5.5
- **Published:** 2026-05-11
- **Category:** JSON library

## Details

`jv_contains` recurses into nested values with no depth limit.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-40612
- https://github.com/advisories/GHSA-r7m6-x9c7-h69j
