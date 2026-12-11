# zumba/json-serializer: Object injection via @type

- **Library:** zumba/json-serializer
- **Ecosystem:** PHP
- **IDs:** CVE-2026-27206
- **Class:** Deserialization of untrusted data / possible RCE
- **Affected:** < 3.2.3
- **Fixed:** 3.2.3
- **Severity:** High, CVSS 8.1
- **Published:** 2026-02-21
- **Category:** JSON library

## Details

The `@type` key instantiates arbitrary PHP classes during unserialization, enabling object-injection gadget chains.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-27206
