# JSONata: Arbitrary code execution via crafted expressions (3 CVEs)

- **Library:** JSONata
- **Ecosystem:** JavaScript
- **IDs:** CVE-2026-77413, GHSA-8gq3-vp5j-2grp, CVE-2026-77414, GHSA-2943-5xfg-gq5f, CVE-2026-77415, GHSA-66mm-25pp-rfff
- **Class:** Code injection / RCE
- **Affected:** See advisory
- **Fixed:** 1.8.8 / 2.2.1 cover all three; $toMillis separately requires 1.8.9 on 1.x
- **Severity:** Critical, CVSS v4 9.3
- **Published:** 2026-08-21
- **Category:** JSON-adjacent (query, schema, superset or binary format)

## Details

The attacker must control an evaluated expression, rather than only the JSON data:

| ID | Distinct escape path | Fixed |
| --- | --- | --- |
| CVE-2026-77413 | `lookup` exposes inherited properties, enabling access to host constructors and functions. | 1.8.8 / 2.2.0 |
| CVE-2026-77414 | `environment.lookup` uses a bypassable own-property check; expression operations can still reach prototypes. | 1.8.8 / 2.2.1 |
| CVE-2026-77415 | Transform, clone and function/lambda handling expose mutable evaluator internals; forged internal state can reach host execution. | 1.8.8 / 2.2.1 |

All three can execute JavaScript with the embedding process’s privileges. A test of only direct `constructor` lookup does not cover the other routes.

## Checking another library

**Probe:** Use harmless sentinels to test inherited lookup, shadowed own-property checks, transforms, clone replacement and forged lambda-like objects in attacker-supplied expressions.

**Expected result:** Each of the three paths preserves evaluator isolation and rejects host-function access. A passing direct-constructor test does not cover indirect mutation of interpreter internals.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-77413
- https://github.com/advisories/GHSA-8gq3-vp5j-2grp
- https://nvd.nist.gov/vuln/detail/CVE-2026-77414
- https://github.com/advisories/GHSA-2943-5xfg-gq5f
- https://nvd.nist.gov/vuln/detail/CVE-2026-77415
- https://github.com/advisories/GHSA-66mm-25pp-rfff
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/77xxx/CVE-2026-77413.json
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/77xxx/CVE-2026-77414.json
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/77xxx/CVE-2026-77415.json
