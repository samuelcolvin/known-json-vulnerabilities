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

## Checking another library

**Probe:** Construct flat reference tables encoding long chains, cycles and repeated references, then call the reviver with a low stack budget.

**Expected result:** Graph revival is bounded and terminates while preserving legitimate cycles. Textual nesting limits alone do not bound the logical graph depth represented by indices.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-32141
- https://github.com/advisories/GHSA-25h7-pfq9-p65f
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/32xxx/CVE-2026-32141.json
