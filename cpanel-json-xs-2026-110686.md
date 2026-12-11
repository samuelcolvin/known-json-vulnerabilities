# Cpanel::JSON::XS: Self-removing filter leaves dangling callbacks

- **Library:** Cpanel::JSON::XS
- **Ecosystem:** Perl
- **IDs:** CVE-2026-110686
- **Class:** Use after free
- **Affected:** Before 4.80
- **Fixed:** 4.80
- **Severity:** Not individually scored in the reviewed record
- **Published:** 2026-10-19
- **Category:** JSON library

## Details

A decode borrows filter callbacks without retaining them. If a callback removes the last single-key filter, it frees the table still used by the active decode. Dispatching the next object can then read freed memory. The trigger requires a callback that changes filter registration.

## Checking another library

**Probe:** Register a filter that removes itself or the last single-key filter while processing the first object, then continue to another object in the same decode.

**Expected result:** An active dispatch owns its callback references or refreshes them safely after mutation; no freed table is reused.

## Sources

- https://www.openwall.com/lists/oss-security/2026/10/19/4
- https://nvd.nist.gov/vuln/detail/CVE-2026-110686
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/110xxx/CVE-2026-110686.json
- https://github.com/rurban/Cpanel-JSON-XS/commit/c3e7e3c5b0b72d82b072c6a7cfb8c34cec4c7ea2.patch
