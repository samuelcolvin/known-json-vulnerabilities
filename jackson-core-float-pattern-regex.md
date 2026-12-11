# jackson-core: Quadratic regex in NumberInput.PATTERN_FLOAT

- **Library:** jackson-core
- **Ecosystem:** Java
- **IDs:** CVE-2026-89407, GHSA-p6pp-m3f8-5c89
- **Class:** ReDoS
- **Affected:** See advisory
- **Fixed:** 2.18.11, 2.21.7, 2.22.3, 3.1.7, 3.2.2
- **Severity:** High, CVSS 7.5
- **Published:** 2026-10-01
- **Category:** JSON library

## Details

The `NumberInput.PATTERN_FLOAT` regular expression takes quadratic time on crafted input.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-89407
- https://github.com/advisories/GHSA-p6pp-m3f8-5c89
