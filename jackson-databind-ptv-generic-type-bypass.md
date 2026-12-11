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

## Checking another library

**Probe:** Allow a benign container but deny an inert element class. Try direct, generic-container, nested-generic and map-key type IDs, recording class loading and constructors.

**Expected result:** Every nested type is validated before loading or construction, not only the outer class. Confirm polymorphic class-name handling is reachable in the application.

## Sources

- https://github.com/FasterXML/jackson-databind/security/advisories
- https://nvd.nist.gov/vuln/detail/CVE-2026-54512
- https://github.com/advisories/GHSA-j3rv-43j4-c7qm
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/54xxx/CVE-2026-54512.json
