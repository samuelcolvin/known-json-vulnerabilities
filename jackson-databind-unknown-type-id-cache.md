# jackson-databind: Unbounded cache growth from unknown type ids

- **Library:** jackson-databind
- **Ecosystem:** Java
- **IDs:** CVE-2026-91776, GHSA-wv8q-qhhj-9h54
- **Class:** Resource exhaustion / DoS
- **Affected:** See advisory
- **Fixed:** See advisory
- **Severity:** High, CVSS 7.5
- **Published:** 2026-09-22
- **Category:** JSON library

## Details

Every unknown raw type id is retained in a cache, so a stream of unique ids grows memory without bound.

## Sources

- https://github.com/FasterXML/jackson-databind/security/advisories
- https://nvd.nist.gov/vuln/detail/CVE-2026-91776
- https://github.com/advisories/GHSA-wv8q-qhhj-9h54
