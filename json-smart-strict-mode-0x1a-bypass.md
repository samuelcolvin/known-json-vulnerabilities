# json-smart: Strict-mode trailing-data check bypassed with a 0x1A byte

- **Library:** json-smart
- **Ecosystem:** Java
- **IDs:** CVE-2026-113602, GHSA-77mf-7xf5-w9wc
- **Class:** Parser differential
- **Affected:** ≤ 2.6.0
- **Fixed:** None listed
- **Severity:** Medium, CVSS 5.3 (v4 6.9)
- **Published:** 2026-10-20
- **Category:** JSON library

## Details

A literal 0x1A (SUB) byte followed by junk gets past the trailing-data checks in `JSONValue.parseStrict` and `isValidJsonStrict`. Jackson and Gson parse or reject the same input differently.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-113602
- https://github.com/advisories/GHSA-77mf-7xf5-w9wc
