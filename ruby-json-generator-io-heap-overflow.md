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

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-54696
- https://github.com/advisories/GHSA-x2f5-4prf-w687
