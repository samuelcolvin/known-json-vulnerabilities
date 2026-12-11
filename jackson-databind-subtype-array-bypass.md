# jackson-databind: allowIfSubTypeIsArray allowlist bypass

- **Library:** jackson-databind
- **Ecosystem:** Java
- **IDs:** CVE-2026-54513, GHSA-rmj7-2vxq-3g9f
- **Class:** Deserialization of untrusted data
- **Affected:** See advisory
- **Fixed:** See advisory
- **Severity:** High, CVSS 8.1
- **Published:** 2026-06-23
- **Category:** JSON library

## Details

The `allowIfSubTypeIsArray` rule accepted array types without checking the element type.

## Sources

- https://github.com/FasterXML/jackson-databind/security/advisories
- https://nvd.nist.gov/vuln/detail/CVE-2026-54513
- https://github.com/advisories/GHSA-rmj7-2vxq-3g9f
