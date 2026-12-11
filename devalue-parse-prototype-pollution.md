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

## Checking another library

**Probe:** Feed the format’s prototype-sensitive object records through both parse and unflatten. Snapshot global prototypes and each returned object’s prototype before and after.

**Expected result:** No unauthorized prototype mutation occurs. Check global pollution, per-object replacement and an own __proto__ property separately; they have different downstream requirements.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-30226
- https://github.com/advisories/GHSA-cfw5-2vxh-hr84
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/30xxx/CVE-2026-30226.json
