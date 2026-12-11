# serialize-javascript: Cross-site scripting

- **Library:** serialize-javascript
- **Ecosystem:** JavaScript
- **IDs:** CVE-2026-115897, GHSA-m5m4-p8h7-m29v
- **Class:** Cross-site scripting
- **Affected:** < 7.1.3
- **Fixed:** 7.1.3
- **Severity:** Low
- **Published:** 2026-10-23
- **Category:** JSON-adjacent (query, schema, superset or binary format)

## Details

A further escaping gap allows script injection when the output is inlined into an HTML page.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-115897
- https://github.com/advisories/GHSA-m5m4-p8h7-m29v
