# ajv: ReDoS with $data

- **Library:** ajv
- **Ecosystem:** JavaScript
- **IDs:** CVE-2025-69873, GHSA-2g4f-4pwh-qvx6
- **Class:** ReDoS
- **Affected:** Before 6.14.0 / 8.18.0
- **Fixed:** 6.14.0, 8.18.0
- **Severity:** Medium, CVSS v4 5.5
- **Published:** 2026-02-11
- **Category:** JSON-adjacent (query, schema, superset or binary format)

## Details

With `$data` enabled, a `pattern` taken from the instance document is compiled as a regex, so the attacker supplies both the pattern and the input.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2025-69873
- https://github.com/advisories/GHSA-2g4f-4pwh-qvx6
