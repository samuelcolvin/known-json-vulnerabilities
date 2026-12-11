# simdjson_plus PHP extension (MISP): Heap table overflow from oversized objects in compressed bodies

- **Library:** simdjson_plus PHP extension (MISP)
- **Ecosystem:** PHP / C
- **IDs:** CVE-2026-147170
- **Class:** Heap overflow
- **Affected:** simdjson_plus 1.0.0, MISP < 2.5.54
- **Fixed:** MISP 2.5.54
- **Severity:** Critical, CVSS v4 9.4
- **Published:** 2026-12-08
- **Category:** JSON parser embedded in another project

## Details

Oversized objects inside compressed request bodies overflow an internal heap table.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-147170
