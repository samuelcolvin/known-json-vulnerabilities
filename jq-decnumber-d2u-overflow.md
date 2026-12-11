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

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-43894
- https://github.com/advisories/GHSA-5v7p-2r57-2g4g
