# devalue: Prototype pollution in parse/unflatten

- **Library:** devalue
- **Ecosystem:** JavaScript
- **IDs:** CVE-2026-30226, GHSA-cfw5-2vxh-hr84
- **Class:** Prototype pollution
- **Affected:** < 5.6.4
- **Fixed:** 5.6.4
- **Severity:** Medium, CVSS v4 6.3 (NVD 7.5)
- **Published:** 2026-03-11
- **Category:** JSON-adjacent (query, schema, superset or binary format)

## Details

`parse` and `unflatten` can set properties on `Object.prototype`.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-30226
- https://github.com/advisories/GHSA-cfw5-2vxh-hr84
