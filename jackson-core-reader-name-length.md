# jackson-core: Name-length limit not enforced in `ReaderBasedJsonParser._parseName2`

- **Library:** jackson-core
- **Ecosystem:** Java
- **IDs:** CVE-2026-68498
- **Class:** Resource exhaustion / DoS
- **Affected:** 2.16.0 onwards
- **Fixed:** 2.18.10, 2.21.6, 2.22.2, 3.1.6, 3.2.2
- **Severity:** High, CVSS 7.5
- **Published:** 2026-10-16
- **Category:** JSON library

## Details

`_parseName2` skips the `maxNameLength` check, so a single property name of around 200 MB is accepted.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-68498
