# java-json-tools json-patch: Merge Patch conversion recurses without a depth guard

- **Library:** java-json-tools json-patch
- **Ecosystem:** Java
- **IDs:** CVE-2026-86318
- **Class:** Uncontrolled recursion / stack exhaustion
- **Affected:** Through 1.13
- **Fixed:** No fixed release established
- **Severity:** Medium, CVSS 3.1 5.3 / v4 6.9 (CNA)
- **Published:** 2026-07-29 (public issue); CVE 2026-09-07
- **Category:** JSON-adjacent (query, schema, superset or binary format)

## Details

`JsonMergePatch.fromJson()` recursively converts object nodes without enforcing a depth budget. An already constructed deep tree can bypass limits in the preceding JSON text parser and cause `StackOverflowError`. The CVE labels this a stack-based buffer overflow; the linked Java reproducer demonstrates stack exhaustion, not a native memory overwrite. Remote reachability depends on how the application obtains the tree.

## Checking another library

Construct a nested object through the node API and pass it directly to Merge Patch conversion, then compare with parsing equivalent JSON text. Use several JVM stack sizes and measure the first rejected depth. Both entry points should enforce a usable bound; a parse-time cap alone must not be claimed to protect programmatically assembled trees.

## Sources

- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/86xxx/CVE-2026-86318.json
- https://github.com/java-json-tools/json-patch/issues/168
