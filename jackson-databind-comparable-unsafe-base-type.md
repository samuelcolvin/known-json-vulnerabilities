# jackson-databind: Comparable missing from unsafe base types in the default validator

- **Library:** jackson-databind
- **Ecosystem:** Java
- **IDs:** CVE-2026-83557, GHSA-gx83-3vf8-gh7j
- **Class:** Deserialization of untrusted data
- **Affected:** See advisory
- **Fixed:** See advisory
- **Severity:** Medium, CVSS 5.6
- **Published:** 2026-09-28
- **Category:** JSON library

## Details

The default `PolymorphicTypeValidator` treats `Comparable` as a safe base type, so a property declared as `Comparable` accepts arbitrary subtypes.

## Sources

- https://github.com/FasterXML/jackson-databind/security/advisories
- https://nvd.nist.gov/vuln/detail/CVE-2026-83557
- https://github.com/advisories/GHSA-gx83-3vf8-gh7j
