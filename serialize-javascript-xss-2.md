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

Function-source escaping misses an incomplete closing-script prefix at the very end of a function’s source. Surrounding serialized output can supply the delimiter, ending the HTML script element and exposing a later value as markup. This requires attacker-influenced function source, for example a spoofed `toString`, and HTML embedding.

## Checking another library

**Probe:** End a controlled function-source string at an incomplete closing-script prefix, then append other serialized values that can supply delimiters/markup.

**Expected result:** Escaping is safe across serialization-fragment boundaries. Testing each function’s source independently misses a delimiter supplied by surrounding output.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-115897
- https://github.com/advisories/GHSA-m5m4-p8h7-m29v
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/115xxx/CVE-2026-115897.json
