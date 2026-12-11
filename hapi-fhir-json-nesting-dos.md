# HAPI FHIR core JSON parser: No nesting limit in the JSON parser

- **Library:** HAPI FHIR core JSON parser
- **Ecosystem:** Java
- **IDs:** CVE-2026-62295
- **Class:** Uncontrolled recursion / DoS
- **Affected:** < 6.9.11
- **Fixed:** 6.9.11
- **Severity:** High, CVSS 7.5
- **Published:** 2026-08-07
- **Category:** JSON parser embedded in another project

## Details

HAPI FHIR core's own JSON parser has no nesting limit.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-62295
