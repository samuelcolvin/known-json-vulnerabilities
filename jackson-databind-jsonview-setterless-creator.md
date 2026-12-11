# jackson-databind: @JsonView bypass with setterless creator properties

- **Library:** jackson-databind
- **Ecosystem:** Java
- **IDs:** CVE-2026-54517, GHSA-5hh8-q8hv-fr38
- **Class:** Access control bypass
- **Affected:** See advisory
- **Fixed:** See advisory
- **Severity:** Medium, CVSS 5.3
- **Published:** 2026-06-23
- **Category:** JSON library

## Details

Creator properties without setters are populated even when excluded by the active `@JsonView`.

## Sources

- https://github.com/FasterXML/jackson-databind/security/advisories
- https://nvd.nist.gov/vuln/detail/CVE-2026-54517
- https://github.com/advisories/GHSA-5hh8-q8hv-fr38
