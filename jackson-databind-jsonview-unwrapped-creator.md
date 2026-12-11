# jackson-databind: @JsonView bypass with unwrapped creator parameters

- **Library:** jackson-databind
- **Ecosystem:** Java
- **IDs:** CVE-2026-54518, GHSA-rcqc-6cw3-h962
- **Class:** Access control bypass
- **Affected:** See advisory
- **Fixed:** See advisory
- **Severity:** Medium, CVSS 6.5
- **Published:** 2026-06-23
- **Category:** JSON library

## Details

`@JsonUnwrapped` creator parameters ignore the active `@JsonView`.

## Sources

- https://github.com/FasterXML/jackson-databind/security/advisories
- https://nvd.nist.gov/vuln/detail/CVE-2026-54518
- https://github.com/advisories/GHSA-rcqc-6cw3-h962
