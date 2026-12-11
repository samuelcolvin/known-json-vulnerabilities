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

## Checking another library

**Probe:** Exercise expression variable/function binding with prototype-sensitive names, then inspect the binding frame and global prototypes independently.

**Expected result:** Environment frames use safe own-property access and cannot mutate inherited prototypes. Distinguish expression control from ordinary data supplied to a fixed trusted expression.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-12208
- https://github.com/advisories/GHSA-663r-x48j-fg8p
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/12xxx/CVE-2026-12208.json
