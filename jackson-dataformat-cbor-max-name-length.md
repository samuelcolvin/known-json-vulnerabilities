# jackson-dataformat-cbor: CBOR parser does not enforce maxNameLength

- **Library:** jackson-dataformat-cbor
- **Ecosystem:** Java
- **IDs:** CVE-2026-68495
- **Class:** Resource exhaustion / DoS
- **Affected:** 2.16.0 onwards
- **Fixed:** 2.18.10, 2.21.6, 2.22.2, 3.1.6, 3.2.2
- **Severity:** High, CVSS 7.5
- **Published:** 2026-10-01
- **Category:** JSON-adjacent (query, schema, superset or binary format)

## Details

The CBOR backend skips the `maxNameLength` stream constraint.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-68495
