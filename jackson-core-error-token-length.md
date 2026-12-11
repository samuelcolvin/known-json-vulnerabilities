# jackson-core: Unbounded error-token length in UTF8DataInputJsonParser

- **Library:** jackson-core
- **Ecosystem:** Java
- **IDs:** CVE-2026-89425, GHSA-7hhh-6rmp-j9qf
- **Class:** Resource exhaustion / DoS
- **Affected:** 2.8.0 onwards
- **Fixed:** 2.18.11, 2.21.7, 2.22.3, 3.1.7, 3.2.3
- **Severity:** High, CVSS 7.5
- **Published:** 2026-09-23
- **Category:** JSON library

## Details

When reporting an unrecognized token, the parser accumulates the whole token into the error message with no length limit.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-89425
- https://github.com/advisories/GHSA-7hhh-6rmp-j9qf
