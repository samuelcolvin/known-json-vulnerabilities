# jackson-dataformat-smile: Smile parser does not enforce maxNameLength

- **Library:** jackson-dataformat-smile
- **Ecosystem:** Java
- **IDs:** CVE-2026-68496
- **Class:** Resource exhaustion / DoS
- **Affected:** 2.16.0 onwards
- **Fixed:** 2.18.10, 2.21.6, 2.22.2, 3.1.6, 3.2.2
- **Severity:** High, CVSS 7.5
- **Published:** 2026-10-01
- **Category:** JSON-adjacent (query, schema, superset or binary format)

## Details

The Smile (binary JSON) backend skips the `maxNameLength` stream constraint.

## Checking another library

**Probe:** Set a small name cap and feed long-field-name Smile tokens through the binary factory, monitoring buffer growth.

**Expected result:** The configured name limit is checked while decoding, before unconstrained array growth. Treat each binary backend as an independent constraint implementation.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-68496
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/68xxx/CVE-2026-68496.json
