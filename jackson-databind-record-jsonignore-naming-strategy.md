# jackson-databind: @JsonIgnore on a Record bypassed with a PropertyNamingStrategy

- **Library:** jackson-databind
- **Ecosystem:** Java
- **IDs:** CVE-2026-59888, GHSA-3pjw-73gf-8qr5
- **Class:** Access control bypass / mass assignment
- **Affected:** See advisory
- **Fixed:** See advisory
- **Severity:** Medium, CVSS 6.5
- **Published:** 2026-07-10
- **Category:** JSON library

## Details

With a `PropertyNamingStrategy`, the renamed name of a `@JsonIgnore` record component is still accepted.

## Sources

- https://github.com/FasterXML/jackson-databind/security/advisories
- https://nvd.nist.gov/vuln/detail/CVE-2026-59888
- https://github.com/advisories/GHSA-3pjw-73gf-8qr5
