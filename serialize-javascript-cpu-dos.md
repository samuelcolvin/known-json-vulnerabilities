# serialize-javascript: CPU denial of service

- **Library:** serialize-javascript
- **Ecosystem:** JavaScript
- **IDs:** CVE-2026-34043, GHSA-qj8w-gfj5-8c6v
- **Class:** Algorithmic complexity / DoS
- **Affected:** 5.0.0 to < 7.0.5
- **Fixed:** 7.0.5
- **Severity:** Medium, CVSS 5.9
- **Published:** 2026-03-27
- **Category:** JSON-adjacent (query, schema, superset or binary format)

## Details

An array-like object inheriting from `Array.prototype` can supply an enormous `length`. Serialization loops over that length, consuming CPU out of proportion to the object’s actual contents. The attacker must influence such an in-memory object; plain JSON does not encode its prototype.

## Checking another library

**Probe:** Create an Array.prototype-derived object with few own entries and a large length; increase length while keeping actual content fixed.

**Expected result:** Serialization validates the object representation or bounds index iteration. Plain JSON arrays do not represent the same sparse/forged runtime object.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-34043
- https://github.com/advisories/GHSA-qj8w-gfj5-8c6v
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/34xxx/CVE-2026-34043.json
