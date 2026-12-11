# cJSON: Exponential running time in cJSON_Compare()

- **Library:** cJSON
- **Ecosystem:** C
- **IDs:** CVE-2026-67216
- **Class:** Algorithmic complexity / DoS
- **Affected:** ≤ 1.7.19
- **Fixed:** No upstream release
- **Severity:** High, CVSS 7.5 (v4 8.2)
- **Published:** 2026-07-29
- **Category:** JSON library

## Details

`cJSON_Compare()` recurses into shared subtrees twice with no depth guard, so comparing crafted nested objects takes exponential time.

## Sources

- https://joshua.hu/cjson-json-parser-cve-vulnerabilities
- https://www.openwall.com/lists/oss-security/2026/07/30/22
- https://nvd.nist.gov/vuln/detail/CVE-2026-67216
