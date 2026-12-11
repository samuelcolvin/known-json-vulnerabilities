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

## Checking another library

**Probe:** Provide a file-like writer that raises on write; repeatedly dump a large object while catching errors and discarding all references. Compare dumps as a control.

**Expected result:** The serialized temporary is released on the exception path, and live memory stabilizes. The output’s write failure is required for this leak.

## Sources

- https://github.com/ultrajson/ultrajson/security/advisories
- https://nvd.nist.gov/vuln/detail/CVE-2026-44660
- https://github.com/advisories/GHSA-c38f-wx89-p2xg
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/44xxx/CVE-2026-44660.json
