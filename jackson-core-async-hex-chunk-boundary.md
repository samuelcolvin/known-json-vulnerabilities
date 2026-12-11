# jackson-core: Async parser hex-number length check missed at chunk boundary

- **Library:** jackson-core
- **Ecosystem:** Java
- **IDs:** CVE-2026-110729
- **Class:** Resource exhaustion / DoS
- **Affected:** 3.2.0 to 3.2.3
- **Fixed:** 3.2.4
- **Severity:** Low, CVSS 3.7
- **Published:** 2026-12-01
- **Category:** JSON library

## Details

A hex number split at a chunk boundary in the async parser escapes the number-length check.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-110729
