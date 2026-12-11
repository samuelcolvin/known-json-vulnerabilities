# jq / libjq: Unbounded recursion in setpath/getpath/delpaths

- **Library:** jq / libjq
- **Ecosystem:** C
- **IDs:** CVE-2026-33947, GHSA-xwrw-4f8h-rjvg
- **Class:** Uncontrolled recursion / DoS
- **Affected:** ≤ 1.8.1
- **Fixed:** 1.8.2 (per GHSA/NVD data)
- **Severity:** Medium, CVSS 5.5
- **Published:** 2026-04-13
- **Category:** JSON library

## Details

`jv_setpath`, `jv_getpath` and `delpaths_sorted` recurse once per path element with no limit, so a long path exhausts the stack.

## Sources

- https://seclists.org/oss-sec/2026/q2/141
- https://nvd.nist.gov/vuln/detail/CVE-2026-33947
- https://github.com/advisories/GHSA-xwrw-4f8h-rjvg
