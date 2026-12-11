# NanaZip ASAR JSON reader: ASAR JSON header nesting exhausts the stack

- **Library:** NanaZip ASAR JSON reader
- **Ecosystem:** C++
- **IDs:** CVE-2026-42355, GHSA-4gxf-p4q6-gfrf
- **Class:** Uncontrolled recursion / DoS
- **Affected:** 5.0.1250.0 to < 6.0.1698.0 in version metadata; description says 5.0.1252.0
- **Fixed:** 6.0.1698.0
- **Severity:** See vendor advisory
- **Published:** 2026-05-12
- **Category:** JSON parser embedded in another project

## Details

A crafted ASAR archive can supply a deeply nested JSON header that reaches parsing and the handler’s recursive `GetAllPaths` traversal. The process can exhaust its stack while opening the archive. This is a report about NanaZip’s parser integration; it does not establish a universal affected range for nlohmann/json. The CVE’s description and affected-version metadata disagree on the first build.

## Checking another library

Build a small archive fixture with successively deeper header objects, then test parsing and path enumeration separately. Also supply an already constructed tree to the traversal. Expect bounded depth or iterative traversal through cleanup; identify whether the parser, consumer or destructor actually fails before attributing the issue to a dependency.

## Sources

- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/42xxx/CVE-2026-42355.json
- https://github.com/M2Team/NanaZip/security/advisories/GHSA-4gxf-p4q6-gfrf
