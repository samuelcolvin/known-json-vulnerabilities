# jackson-databind: PolymorphicTypeValidator bypass via generic type parameters

- **Library:** jackson-databind
- **Ecosystem:** Java
- **IDs:** CVE-2026-54512, GHSA-j3rv-43j4-c7qm
- **Class:** Deserialization of untrusted data (CWE-502)
- **Affected:** 2.10.0-2.18.7, 2.19.0-2.21.3, 3.0.0-3.1.3
- **Fixed:** 2.18.8, 2.21.4, 3.1.4
- **Severity:** High, CVSS 8.1
- **Published:** 2026-06-16
- **Category:** JSON library

## Details

Only the outer class of a generic type id was validated, so a type id like `ArrayList<com.evil.Gadget>` instantiates a denied class.

## Sources

- https://github.com/FasterXML/jackson-databind/security/advisories
- https://nvd.nist.gov/vuln/detail/CVE-2026-54512
- https://github.com/advisories/GHSA-j3rv-43j4-c7qm
