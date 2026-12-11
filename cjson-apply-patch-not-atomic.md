# cJSON: JSON Patch operations are not atomic

- **Library:** cJSON
- **Ecosystem:** C
- **IDs:** CVE-2026-67217
- **Class:** Incorrect behaviour order (CWE-696)
- **Affected:** ≤ 1.7.19
- **Fixed:** No upstream release
- **Severity:** Medium, CVSS 5.3 (v4 6.9)
- **Published:** 2026-07-29
- **Category:** JSON library

## Details

In cJSON_Utils `apply_patch()`, a `replace` or `move` deletes the target member before validation fails, so a rejected patch still changes the document.

## Sources

- https://joshua.hu/cjson-json-parser-cve-vulnerabilities
- https://www.openwall.com/lists/oss-security/2026/07/30/22
- https://nvd.nist.gov/vuln/detail/CVE-2026-67217
