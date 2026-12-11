# jq / libjq: Integer overflow in string concat/replace

- **Library:** jq / libjq
- **Ecosystem:** C
- **IDs:** CVE-2026-32316, GHSA-q3h9-m34w-h76f
- **Class:** Integer overflow / heap overflow
- **Affected:** ≤ 1.8.1
- **Fixed:** 1.8.2 (per GHSA/NVD data)
- **Severity:** High, CVSS 7.5 (GHSA 8.2)
- **Published:** 2026-04-13
- **Category:** JSON library

## Details

String append and replace compute lengths in 32-bit signed integers, so strings over 2^31 bytes overflow the size and the copy writes past the heap allocation.

## Sources

- https://seclists.org/oss-sec/2026/q2/141
- https://nvd.nist.gov/vuln/detail/CVE-2026-32316
- https://github.com/advisories/GHSA-q3h9-m34w-h76f
