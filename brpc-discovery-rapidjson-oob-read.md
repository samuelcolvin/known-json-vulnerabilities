# Apache bRPC (RapidJSON-based): OOB read in the Discovery response parser

- **Library:** Apache bRPC (RapidJSON-based)
- **Ecosystem:** C++
- **IDs:** CVE-2026-87849
- **Class:** OOB read
- **Affected:** < 1.18.0
- **Fixed:** 1.18.0
- **Severity:** Medium, CVSS 4.3
- **Published:** 2026-10-21
- **Category:** JSON parser embedded in another project

## Details

The Discovery response reader calls object-only RapidJSON accessors such as `FindMember` without checking the JSON value’s type. Scalar entries in the response’s data, service or instance positions violate that precondition and can cause an out-of-bounds read. A malformed or compromised configured Discovery backend can crash clients refreshing their server lists. This is an integration bug, not evidence that ordinary RapidJSON parsing alone is unsafe.

## Checking another library

**Probe:** Replace expected objects in a Discovery response with null, numbers, strings and arrays, including entries inside the instance list. Exercise the consumer’s refresh code with release assertions disabled.

**Expected result:** Every object-only accessor is preceded by a type check. Invalid entries are rejected or skipped according to policy without undefined behavior.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-87849
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/87xxx/CVE-2026-87849.json
