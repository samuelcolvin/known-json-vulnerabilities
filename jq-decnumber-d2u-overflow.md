# jq / libjq: decNumber D2U() overflow leads to a stack write

- **Library:** jq / libjq
- **Ecosystem:** C
- **IDs:** CVE-2026-43894, GHSA-5v7p-2r57-2g4g
- **Class:** Stack buffer overflow
- **Affected:** ≤ 1.8.1
- **Fixed:** 1.8.2 (per GHSA/NVD data)
- **Severity:** Medium, CVSS 5.5 (GHSA 6.2)
- **Published:** 2026-05-11
- **Category:** JSON library

## Details

The `D2U()` digit-to-unit macro in the bundled decNumber library overflows for numbers with very many digits, leading to an out-of-bounds stack write.

## Checking another library

**Probe:** Exercise digit-to-unit rounding near the signed integer limit using checked arithmetic or a reduced-limit test harness; include the bundled decimal conversion path.

**Expected result:** Overflow is detected before selecting stack storage, allocating or computing copy offsets. Tiny ordinary numeric literals cannot demonstrate this large-size precondition.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-43894
- https://github.com/advisories/GHSA-5v7p-2r57-2g4g
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/43xxx/CVE-2026-43894.json
