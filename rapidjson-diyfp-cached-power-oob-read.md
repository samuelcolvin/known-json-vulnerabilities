# RapidJSON: OOB read in GetCachedPowerByIndex (diyfp.h)

- **Library:** RapidJSON
- **Ecosystem:** C++
- **IDs:** CVE-2026-124586
- **Class:** OOB read
- **Affected:** 1.1.0
- **Fixed:** No fix
- **Severity:** High, CVSS 7.3, public PoC
- **Published:** 2026-11-09
- **Category:** JSON library

## Details

`GetCachedPowerByIndex` in `diyfp.h` indexes its table of cached powers out of bounds for some inputs to the number conversion code.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-124586
