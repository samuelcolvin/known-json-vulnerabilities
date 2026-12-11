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

## Checking another library

**Probe:** Exercise concat and replacement when combined lengths cross the internal 31/32-bit representation boundary, using a reduced-limit harness where necessary.

**Expected result:** All length/capacity arithmetic is checked, including expansion paths, before copying source bytes. A small fixed input limit does not help if runtime expressions generate huge strings.

## Sources

- https://seclists.org/oss-sec/2026/q2/141
- https://nvd.nist.gov/vuln/detail/CVE-2026-32316
- https://github.com/advisories/GHSA-q3h9-m34w-h76f
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/32xxx/CVE-2026-32316.json
