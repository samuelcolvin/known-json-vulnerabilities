# ujson: dump() leaks the serialized string when write() raises

- **Library:** ujson
- **Ecosystem:** Python
- **IDs:** CVE-2026-44660, GHSA-c38f-wx89-p2xg
- **Class:** Reference leak / DoS
- **Affected:** ≤ 5.12.0
- **Fixed:** 5.12.1
- **Severity:** High, CVSS 7.5 (v4 8.7)
- **Published:** 2026-05-12
- **Category:** JSON library

## Details

`ujson.dump()` leaks a reference to the serialized output when the file object's `write()` raises. `dumps()` is not affected.

## Sources

- https://github.com/ultrajson/ultrajson/security/advisories
- https://nvd.nist.gov/vuln/detail/CVE-2026-44660
- https://github.com/advisories/GHSA-c38f-wx89-p2xg
