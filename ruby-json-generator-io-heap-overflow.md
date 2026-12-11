# json (Ruby gem): Generator heap overflow streaming to an IO

- **Library:** json (Ruby gem)
- **Ecosystem:** Ruby
- **IDs:** CVE-2026-54696, GHSA-x2f5-4prf-w687
- **Class:** Heap overflow
- **Affected:** 2.9.0 to < 2.19.9
- **Fixed:** 2.19.9
- **Severity:** Low, CVSS 3.7
- **Published:** 2026-06-11
- **Category:** JSON library

## Details

Generating JSON directly to an IO object can overflow the internal buffer when a string lands near the 16 KB flush boundary.

## Checking another library

**Probe:** Stream objects containing strings around the 16 KB flush boundary to IO through both JSON.dump and State#generate, varying preceding output length.

**Expected result:** Reservation and flush logic agree on remaining capacity for each write. Returning a complete string uses a different route and is not sufficient coverage.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-54696
- https://github.com/advisories/GHSA-x2f5-4prf-w687
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/54xxx/CVE-2026-54696.json
