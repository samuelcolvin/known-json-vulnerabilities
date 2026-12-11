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

## Checking another library

**Probe:** Compare equal nested objects at successive depths, counting recursive calls if possible. Include an early unequal leaf as a control.

**Expected result:** Work tracks total visited nodes rather than doubling per extra level. A parser depth cap can still permit enough levels for exponential comparison to deny service.

## Sources

- https://joshua.hu/cjson-json-parser-cve-vulnerabilities
- https://www.openwall.com/lists/oss-security/2026/07/30/22
- https://nvd.nist.gov/vuln/detail/CVE-2026-67216
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/67xxx/CVE-2026-67216.json
