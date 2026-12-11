# jackson-coreutils: Unbounded allocation in the JSON Pointer parser

- **Library:** jackson-coreutils
- **Ecosystem:** Java
- **IDs:** CVE-2026-86513
- **Class:** Resource exhaustion / DoS
- **Affected:** 2.0
- **Fixed:** No fix
- **Severity:** Medium, CVSS 5.3
- **Published:** 2026-09-08
- **Category:** JSON-adjacent (query, schema, superset or binary format)

## Details

The JSON Pointer parser allocates without bound on crafted pointers.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-86513
