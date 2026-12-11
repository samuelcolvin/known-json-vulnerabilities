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

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-147264
