# jackson-coreutils: Unbounded allocation in the JSON Pointer parser

- **Library:** jackson-coreutils
- **Ecosystem:** Java
- **IDs:** CVE-2026-86513
- **Class:** Resource exhaustion / DoS
- **Affected:** 2.0
- **Fixed:** No fix
- **Severity:** Medium, CVSS 5.3
- **Published:** 2026-09-08
- **Category:** JSON-adjacent (query, schema, superset or binary format)

## Details

The JSON Pointer parser allocates without bound on crafted pointers.

## Checking another library

**Probe:** Vary pointer length, segment count and escape density independently; measure tokenization allocations before resolution against a document.

**Expected result:** Pointer parsing enforces length/segment budgets and avoids repeated suffix copies. Use the linked report for the exact allocation path; a document-size cap does not automatically cap separately supplied pointers.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-86513
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/86xxx/CVE-2026-86513.json
