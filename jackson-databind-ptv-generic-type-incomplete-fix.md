# jackson-databind: Incomplete fix for CVE-2026-54512 enables RCE

- **Library:** jackson-databind
- **Ecosystem:** Java
- **IDs:** CVE-2026-110879, GHSA-m8xf-2cr7-77ph
- **Class:** Deserialization of untrusted data / RCE
- **Affected:** 2.10.0-2.18.11, 2.19.0-2.21.7, 2.22.0-2.22.3, 3.0.0-3.1.7, 3.2.0-3.2.3
- **Fixed:** 2.18.12, 2.21.8, 2.22.4, 3.1.8, 3.2.4
- **Severity:** Critical, CVSS 9.8
- **Published:** 2026-10-20
- **Category:** JSON library

## Details

Generic type arguments and array element types in a class-name type id were still not validated after the CVE-2026-54512 fix. The advisory's PoC reaches `ProcessBuilder.start()` with Spring on the classpath.

## Checking another library

**Probe:** Repeat generic and array probes after the earlier fix, including declared Map<String,String>, mismatched embedded arguments and allowIfBaseType rules. Use inert constructor sentinels.

**Expected result:** Validation respects declared generic bindings and actual element types throughout the graph. A valid outer type cannot substitute a permissive validator for forbidden inner types.

## Sources

- https://github.com/FasterXML/jackson-databind/security/advisories
- https://nvd.nist.gov/vuln/detail/CVE-2026-110879
- https://github.com/advisories/GHSA-m8xf-2cr7-77ph
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/54xxx/CVE-2026-54512.json
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/110xxx/CVE-2026-110879.json
