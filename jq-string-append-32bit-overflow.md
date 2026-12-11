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

## Checking another library

**Probe:** Test append length and capacity-growth calculations on a 32-bit build near size_t limits, including repeated appends and replacements.

**Expected result:** Checked addition and multiplication reject unrepresentable capacity before allocation or copy. A 64-bit-only sanitizer run does not establish this architecture-specific case is fixed.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-54679
- https://github.com/advisories/GHSA-29gj-222p-j7vx
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/54xxx/CVE-2026-54679.json
