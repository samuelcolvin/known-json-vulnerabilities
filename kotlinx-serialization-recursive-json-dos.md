# kotlinx.serialization: Recursive JSON decoding DoS

- **Library:** kotlinx.serialization
- **Ecosystem:** Kotlin
- **IDs:** CVE-2026-135271
- **Class:** Uncontrolled recursion / DoS
- **Affected:** Before 1.12.0
- **Fixed:** 1.12.0
- **Severity:** Low, CVSS 3.1 3.7
- **Published:** 2026-11-23
- **Category:** JSON library

## Details

JetBrains reports a denial of service through recursive JSON decoding. Its public CVE gives a fix version but no precise target type, nesting threshold or reproducer. That is enough to identify a dependency update, but not enough to establish the exact failing path in another implementation.

## Checking another library

Test increasing array/object nesting through tree decoding, typed decoding and custom serializers, checking any configured limit at its boundary. Expect a controlled error and a usable decoder afterwards. These are class-level probes, not a reproduction of this CVE; obtain the fixing diff or regression test before asserting that the same defect is present or absent.

## Sources

- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/135xxx/CVE-2026-135271.json
- https://www.jetbrains.com/privacy-security/issues-fixed/
