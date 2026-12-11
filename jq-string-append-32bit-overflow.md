# jq / libjq: jvp_string_append overflow on 32-bit

- **Library:** jq / libjq
- **Ecosystem:** C
- **IDs:** CVE-2026-54679, GHSA-29gj-222p-j7vx
- **Class:** Integer overflow
- **Affected:** ≤ 1.8.1
- **Fixed:** 1.8.2 (per GHSA/NVD data)
- **Severity:** Medium, CVSS 5.5
- **Published:** 2026-06-25
- **Category:** JSON library

## Details

`jvp_string_append` size arithmetic overflows on 32-bit builds.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-54679
- https://github.com/advisories/GHSA-29gj-222p-j7vx
