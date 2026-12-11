# cJSON: Stack exhaustion applying untrusted RFC 6902 JSON Patch

- **Library:** cJSON
- **Ecosystem:** C
- **IDs:** CVE-2026-67215
- **Class:** Uncontrolled recursion (CWE-674)
- **Affected:** ≤ 1.7.19
- **Fixed:** No upstream release
- **Severity:** High, CVSS 7.5 (v4 8.7)
- **Published:** 2026-07-29
- **Category:** JSON library

## Details

JSON Patch `add`/`copy` operations graft duplicated subtrees, so a patch can build a document deeper than the parser's nesting limit. The recursive `cJSON_Delete()` then exhausts the stack.

## Checking another library

**Probe:** Start with a shallow parsed document and use repeated add/copy operations to increase its depth; then duplicate and destroy the result.

**Expected result:** A shared depth/node budget applies to constructed results and cleanup. Parser-only nesting checks do not protect trees grown by patch operations.

## Sources

- https://joshua.hu/cjson-json-parser-cve-vulnerabilities
- https://www.openwall.com/lists/oss-security/2026/07/30/22
- https://nvd.nist.gov/vuln/detail/CVE-2026-67215
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/67xxx/CVE-2026-67215.json
