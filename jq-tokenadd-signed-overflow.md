# jq / libjq: Signed overflow in parser tokenadd

- **Library:** jq / libjq
- **Ecosystem:** C
- **IDs:** GHSA-hj52-j2c9-r8r4
- **Class:** Integer overflow
- **Affected:** ≤ 1.8.1
- **Fixed:** 1.8.2 (per GHSA/NVD data)
- **Severity:** Low
- **Published:** 2026-04-26
- **Category:** JSON library

## Details

The token buffer growth in the JSON parser's `tokenadd` can overflow a signed integer. No CVE.

## Sources

- https://seclists.org/oss-sec/2026/q2/141
- https://github.com/advisories/GHSA-hj52-j2c9-r8r4
