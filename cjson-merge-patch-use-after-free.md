# cJSON: Use-after-free in cJSONUtils_MergePatch()

- **Library:** cJSON
- **Ecosystem:** C
- **IDs:** CVE-2026-87933
- **Class:** Use after free
- **Affected:** 1.7.0 to 1.7.19
- **Fixed:** No upstream release
- **Severity:** High, CVSS 7.3
- **Published:** 2026-09-10
- **Category:** JSON library

## Details

`cJSONUtils_MergePatch()` can free an item that is still referenced and then use it. This may be one of the use-after-free bugs in Joshua Rogers' July report.

## Sources

- https://joshua.hu/cjson-json-parser-cve-vulnerabilities
- https://nvd.nist.gov/vuln/detail/CVE-2026-87933
