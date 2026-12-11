# Vim JSON decoder: Use-after-free in json_decode_item() during channel reads

- **Library:** Vim JSON decoder
- **Ecosystem:** C
- **IDs:** GHSA-69ch-22ch-r887
- **Class:** Use after free / OOB read
- **Affected:** 9.2.0511 to < 9.2.0844
- **Fixed:** 9.2.0844
- **Severity:** Not scored (CVE requested)
- **Published:** 2026-07-24
- **Category:** JSON parser embedded in another project

## Details

`json_decode_item()` keeps a pointer into a buffer that `channel_fill()` replaces while more input is read.

## Sources

- https://www.openwall.com/lists/oss-security/2026/07/24/28
- https://github.com/advisories/GHSA-69ch-22ch-r887
