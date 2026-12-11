# flatted: Recursive revive DoS

- **Library:** flatted
- **Ecosystem:** JavaScript
- **IDs:** CVE-2026-32141, GHSA-25h7-pfq9-p65f
- **Class:** Uncontrolled recursion / DoS
- **Affected:** < 3.4.0
- **Fixed:** 3.4.0
- **Severity:** High, CVSS 7.5
- **Published:** 2026-03-12
- **Category:** JSON library

## Details

`parse` revives circular references recursively, so crafted input overflows the call stack.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-32141
- https://github.com/advisories/GHSA-25h7-pfq9-p65f
