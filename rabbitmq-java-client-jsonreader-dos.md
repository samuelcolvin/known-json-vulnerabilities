# RabbitMQ Java client JSONReader: Hang or heap exhaustion on truncated input

- **Library:** RabbitMQ Java client JSONReader
- **Ecosystem:** Java
- **IDs:** CVE-2026-106121
- **Class:** Resource exhaustion / DoS
- **Affected:** < 5.37.0
- **Fixed:** 5.37.0
- **Severity:** High, CVSS 7.5
- **Published:** 2026-10-06
- **Category:** JSON parser embedded in another project

## Details

The client's bundled `JSONReader` hangs or allocates without bound on truncated input.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-106121
