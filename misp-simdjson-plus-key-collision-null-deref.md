# simdjson_plus PHP extension (MISP): NULL dereference on key collision

- **Library:** simdjson_plus PHP extension (MISP)
- **Ecosystem:** PHP / C
- **IDs:** CVE-2026-147264
- **Class:** NULL dereference
- **Affected:** simdjson_plus 1.0.0, MISP < 2.5.54
- **Fixed:** MISP 2.5.54
- **Severity:** High, CVSS v4 8.7
- **Published:** 2026-12-08
- **Category:** JSON parser embedded in another project

## Details

A key collision in the decoder's key table leads to a NULL pointer dereference.

## Checking another library

**Probe:** Mix numeric-looking and ordinary string keys in the wrapper’s PHP hash table and force or generate a shared collision chain.

**Expected result:** Chain traversal checks key representation before dereferencing string pointers; numeric-key entries may legitimately have no string. A no-collision test does not cover this branch.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-147264
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/147xxx/CVE-2026-147264.json
