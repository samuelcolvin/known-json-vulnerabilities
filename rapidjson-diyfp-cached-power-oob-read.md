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

## Checking another library

**Probe:** Trace exponent/decimalPosition into cached-power indices with boundary, underflow and overflow numeric inputs. Also review direct helper calls versus documented public conversion APIs.

**Expected result:** Validate table indices before access. The reviewed CVE names decimalPosition but does not establish a minimal public-API payload, so retain that reachability question until reproduced.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-124586
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/124xxx/CVE-2026-124586.json
