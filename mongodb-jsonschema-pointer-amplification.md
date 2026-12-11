# MongoDB Server $jsonSchema: JSON Pointer memory amplification in $jsonSchema

- **Library:** MongoDB Server $jsonSchema
- **Ecosystem:** C++
- **IDs:** CVE-2026-82054
- **Class:** Resource exhaustion / DoS
- **Affected:** Before the fixed versions
- **Fixed:** 7.0.41, 8.0.30, 8.3.9
- **Severity:** Medium, CVSS 6.5
- **Published:** 2026-09-08
- **Category:** JSON-adjacent (query, schema, superset or binary format)

## Details

The affected parser processes a JSON Pointer in a `$jsonSchema` filter supplied to a `find` command without adequate iteration or allocation bounds. Concurrent queries amplify memory use until `mongod` can terminate. This is query-filter processing, not only installing a persistent collection validator.

## Checking another library

**Probe:** Exercise the JSON Pointer path inside a $jsonSchema find filter, varying segment count and concurrent requests while tracking allocated bytes.

**Expected result:** Query validation has iteration/allocation budgets before amplification. Check actual query access permissions and distinguish this route from collection-validator installation.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-82054
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/82xxx/CVE-2026-82054.json
