# MongoDB Server $jsonSchema: JSON Pointer memory amplification in $jsonSchema

- **Library:** MongoDB Server $jsonSchema
- **Ecosystem:** C++
- **IDs:** CVE-2026-82054
- **Class:** Resource exhaustion / DoS
- **Affected:** Before the fixed versions
- **Fixed:** 7.0.41, 8.0.30, 8.3.9
- **Severity:** Medium, CVSS 6.5
- **Published:** 2026-09-08
- **Category:** JSON-adjacent (query, schema, superset or binary format)

## Details

JSON Pointer references inside `$jsonSchema` validators can amplify memory use.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-82054
