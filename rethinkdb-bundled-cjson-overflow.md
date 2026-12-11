# RethinkDB bundled cJSON: Buffer overflow in bundled src/cjson

- **Library:** RethinkDB bundled cJSON
- **Ecosystem:** C
- **IDs:** CVE-2026-24810
- **Class:** Buffer overflow
- **Affected:** Not stated
- **Fixed:** Not stated
- **Severity:** Critical, CVSS v4 10.0
- **Published:** 2026-01-27
- **Category:** JSON parser embedded in another project

## Details

RethinkDB ships an old copy of cJSON under `src/cjson`. The copy has a buffer overflow.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-24810
