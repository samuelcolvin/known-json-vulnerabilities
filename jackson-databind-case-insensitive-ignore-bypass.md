# jackson-databind: Case-insensitive matching bypasses @JsonIgnoreProperties

- **Library:** jackson-databind
- **Ecosystem:** Java
- **IDs:** CVE-2026-54515, GHSA-5jmj-h7xm-6q6v
- **Class:** Access control bypass / mass assignment
- **Affected:** Before 2.18.9 / 2.21.5 / 3.1.4
- **Fixed:** 2.18.9, 2.21.5, 3.1.4 (per HeroDevs)
- **Severity:** Medium, CVSS 5.3
- **Published:** 2026-06-23
- **Category:** JSON library

## Details

With `ACCEPT_CASE_INSENSITIVE_PROPERTIES`, a property listed in `@JsonIgnoreProperties` can be set by changing its case.

## Sources

- https://github.com/FasterXML/jackson-databind/security/advisories
- https://nvd.nist.gov/vuln/detail/CVE-2026-54515
- https://github.com/advisories/GHSA-5jmj-h7xm-6q6v
