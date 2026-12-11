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

## Checking another library

**Probe:** Supply unapproved @type names referring to harmless local test classes with constructor/magic-method counters, including nested objects.

**Expected result:** Class selection is allowlisted before instantiation and untrusted data cannot invoke unexpected magic methods. Code execution additionally requires reachable dangerous classes; it is not established by dependency presence alone.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-27206
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/27xxx/CVE-2026-27206.json
