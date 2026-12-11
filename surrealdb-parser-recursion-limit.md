# SurrealDB JSON/value parser: Recursion limit not enforced

- **Library:** SurrealDB JSON/value parser
- **Ecosystem:** Rust
- **IDs:** CVE-2026-63760
- **Class:** Uncontrolled recursion / DoS
- **Affected:** < 3.1.0
- **Fixed:** 3.1.0
- **Severity:** High, CVSS 7.5
- **Published:** 2026-07-20
- **Category:** JSON parser embedded in another project

## Details

SurrealDB's value parser, which also parses JSON input, does not enforce its recursion limit.

## Checking another library

**Probe:** Set a small recursion limit and test nested braces, brackets and supported value-language parentheses through each public parse entry point.

**Expected result:** Every recursive grammar branch charges the same budget. A limit on only ordinary JSON objects/arrays does not cover alternate value syntax.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-63760
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/63xxx/CVE-2026-63760.json
