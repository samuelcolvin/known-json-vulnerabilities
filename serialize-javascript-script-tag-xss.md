# serialize-javascript: XSS via </script>

- **Library:** serialize-javascript
- **Ecosystem:** JavaScript
- **IDs:** CVE-2026-97711, GHSA-gfhx-hw2g-v5hg
- **Class:** Cross-site scripting
- **Affected:** 7.1.1
- **Fixed:** Not stated
- **Severity:** Low
- **Published:** 2026-09-30
- **Category:** JSON-adjacent (query, schema, superset or binary format)

## Details

A `</script>` sequence gets past the HTML-safety escaping.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-97711
- https://github.com/advisories/GHSA-gfhx-hw2g-v5hg
