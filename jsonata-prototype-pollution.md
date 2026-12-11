# JSONata: Prototype pollution

- **Library:** JSONata
- **Ecosystem:** JavaScript
- **IDs:** CVE-2026-12208, GHSA-663r-x48j-fg8p
- **Class:** Prototype pollution
- **Affected:** See advisory
- **Fixed:** 1.8.8/1.8.9 or 2.2.0/2.2.1 (see advisory)
- **Severity:** Medium, CVSS 5.3
- **Published:** 2026-06-15
- **Category:** JSON-adjacent (query, schema, superset or binary format)

## Details

Expressions can write to `Object.prototype`.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-12208
- https://github.com/advisories/GHSA-663r-x48j-fg8p
