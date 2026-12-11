# bson-ruby: Type confusion in Extended JSON parsing

- **Library:** bson-ruby
- **Ecosystem:** Ruby
- **IDs:** CVE-2026-135226
- **Class:** Type confusion
- **Affected:** 4.8.0 to < 5.2.1
- **Fixed:** 5.2.1
- **Severity:** High, CVSS 7.5 (v4 8.7)
- **Published:** 2026-11-25
- **Category:** JSON-adjacent (query, schema, superset or binary format)

## Details

Extended JSON type confusion can make content intended as one value become additional or replacement fields when the BSON document is serialized and read back. Applications that accept attacker-controlled Extended JSON and store the result can suffer data modification. The reviewed public record does not identify the exact Extended JSON wrapper or minimal triggering value.

## Checking another library

**Probe:** Round-trip Extended JSON wrappers through the native document type and back. Vary wrapper types and include quotes, delimiters and sentinel sibling fields in their values.

**Expected result:** Values cannot create, replace or remove sibling fields. These are investigative probes: the reviewed record lacks the exact wrapper and payload needed for a CVE-specific regression.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-135226
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/135xxx/CVE-2026-135226.json
