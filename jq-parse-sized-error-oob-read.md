# jq / libjq: OOB read in jv_parse_sized() error formatting

- **Library:** jq / libjq
- **Ecosystem:** C
- **IDs:** CVE-2026-39979, GHSA-2hhh-px8h-355p
- **Class:** OOB read
- **Affected:** ≤ 1.8.1
- **Fixed:** 1.8.2 (per GHSA/NVD data)
- **Severity:** Medium, CVSS 6.5
- **Published:** 2026-04-13
- **Category:** JSON library

## Details

When `jv_parse_sized()` is given a buffer that is not NUL-terminated, the error path formats the input as a C string and reads past the end of the buffer.

## Sources

- https://seclists.org/oss-sec/2026/q2/141
- https://nvd.nist.gov/vuln/detail/CVE-2026-39979
- https://github.com/advisories/GHSA-2hhh-px8h-355p
