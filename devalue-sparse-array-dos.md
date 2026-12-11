# devalue: Sparse-array DoS

- **Library:** devalue
- **Ecosystem:** JavaScript
- **IDs:** CVE-2026-42570, GHSA-77vg-94rm-hx3p
- **Class:** Resource exhaustion / DoS
- **Affected:** 5.6.3 to 5.8.0
- **Fixed:** 5.8.1
- **Severity:** High, CVSS 7.5
- **Published:** 2026-05-14
- **Category:** JSON-adjacent (query, schema, superset or binary format)

## Details

Sparse arrays with huge lengths make `parse` allocate or iterate far beyond the input size.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-42570
- https://github.com/advisories/GHSA-77vg-94rm-hx3p
