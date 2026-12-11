# jackson-databind: @JsonView bypass with external type id

- **Library:** jackson-databind
- **Ecosystem:** Java
- **IDs:** GHSA-mhm7-754m-9p8w
- **Class:** Access control bypass
- **Affected:** See advisory
- **Fixed:** See advisory
- **Severity:** Medium, CVSS 6.5
- **Published:** 2026-07-21
- **Category:** JSON library

## Details

Properties handled through `@JsonTypeInfo(include = EXTERNAL_PROPERTY)` ignore the active `@JsonView`. No CVE.

## Sources

- https://github.com/FasterXML/jackson-databind/security/advisories
- https://github.com/advisories/GHSA-mhm7-754m-9p8w
