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

## Checking another library

**Probe:** Trace the wrapper’s object-member count into PHP table allocation, testing its count ceiling with an allocation-failing or reduced-limit harness and then decompressed request input.

**Expected result:** Count saturation cannot yield an undersized table followed by unchecked insertion. Check post-decompression limits and the exact PHP extension build, not just the upstream simdjson version.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-147170
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/147xxx/CVE-2026-147170.json
