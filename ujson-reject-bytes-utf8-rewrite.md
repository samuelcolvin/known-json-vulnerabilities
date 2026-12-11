# ujson: Malformed UTF-8 silently rewritten with reject_bytes=False

- **Library:** ujson
- **Ecosystem:** Python
- **IDs:** CVE-2026-54911, GHSA-3j69-69wj-xqx2
- **Class:** Improper input validation / OOB read
- **Affected:** ≤ 5.12.1
- **Fixed:** 5.13.0
- **Severity:** Medium, CVSS 6.5
- **Published:** 2026-06-19
- **Category:** JSON library

## Details

With `reject_bytes=False`, `dumps()` accepts malformed or truncated UTF-8 in `bytes` values and silently rewrites it. Truncated sequences at the end of the input cause a read past the end of the buffer.

## Checking another library

**Probe:** With reject_bytes=False, serialize byte values containing malformed UTF-8 and truncated multibyte sequences at the exact buffer end.

**Expected result:** Invalid sequences are rejected or follow an explicit consistent replacement contract without over-read. Compare accepted code points, not only whether the output is syntactically valid JSON.

## Sources

- https://github.com/ultrajson/ultrajson/security/advisories
- https://nvd.nist.gov/vuln/detail/CVE-2026-54911
- https://github.com/advisories/GHSA-3j69-69wj-xqx2
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/54xxx/CVE-2026-54911.json
