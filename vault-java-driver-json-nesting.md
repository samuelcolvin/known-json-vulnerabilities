# vault-java-driver JSON parser: No nesting limit in the bundled JSON parser

- **Library:** vault-java-driver JSON parser
- **Ecosystem:** Java
- **IDs:** CVE-2026-112072
- **Class:** Uncontrolled recursion / DoS
- **Affected:** 5.2.0 to < 7.0.0
- **Fixed:** 7.0.0
- **Severity:** Medium, CVSS 6.5
- **Published:** 2026-11-05
- **Category:** JSON parser embedded in another project

## Details

The driver's bundled JSON parser has no nesting limit, so a malicious Vault response can crash the client.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-112072
