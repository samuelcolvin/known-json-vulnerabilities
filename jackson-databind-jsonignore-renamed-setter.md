# jackson-databind: @JsonIgnore bypass via renamed setters

- **Library:** jackson-databind
- **Ecosystem:** Java
- **IDs:** CVE-2026-54516, GHSA-9fxm-vc8v-hj55
- **Class:** Access control bypass / mass assignment
- **Affected:** See advisory
- **Fixed:** See advisory
- **Severity:** Medium, CVSS 5.3
- **Published:** 2026-06-23
- **Category:** JSON library

## Details

A setter renamed with `@JsonProperty` still writes a field marked `@JsonIgnore`.

## Sources

- https://github.com/FasterXML/jackson-databind/security/advisories
- https://nvd.nist.gov/vuln/detail/CVE-2026-54516
- https://github.com/advisories/GHSA-9fxm-vc8v-hj55
