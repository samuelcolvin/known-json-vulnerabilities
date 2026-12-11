# java-json-tools json-patch: Repeated patch operations repeatedly copy the document

- **Library:** java-json-tools json-patch
- **Ecosystem:** Java
- **IDs:** CVE-2026-86319
- **Class:** Algorithmic complexity / DoS
- **Affected:** Through 1.13
- **Fixed:** No fixed release established
- **Severity:** Medium, CVSS 3.1 5.3 / v4 6.9 (CNA)
- **Published:** 2026-07-29 (public issue); CVE 2026-09-07
- **Category:** JSON-adjacent (query, schema, superset or binary format)

## Details

`JsonPatch.apply()` accepts a sequence of operations whose implementations copy the target tree. Repeated additions make later copies increasingly expensive. Cost depends on both operation count and target size; a shallow patch can consume substantial CPU and allocation traffic. Total allocated bytes should not be confused with simultaneous live heap.

## Checking another library

Measure batches of N and 2N small additions against fixed-size and growing documents. Record time, allocation volume and peak heap separately. Expect an operation/output budget or predictable bounded work; also test cancellation and failure cleanup. Limiting JSON nesting does not limit the number of copies or resulting document growth.

## Sources

- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/86xxx/CVE-2026-86319.json
- https://github.com/java-json-tools/json-patch/issues/167
