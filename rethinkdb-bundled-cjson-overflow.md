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

## Checking another library

**Probe:** Locate the affected src/cjson copy and compare its printing/parsing buffers with the referenced fix or reproducer; run those paths under ASan.

**Expected result:** Bounds hold in the bundled revision. The reviewed record does not identify the exact trigger; an upgrade to a system cJSON package does not establish that a vendored copy changed.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-24810
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/24xxx/CVE-2026-24810.json
