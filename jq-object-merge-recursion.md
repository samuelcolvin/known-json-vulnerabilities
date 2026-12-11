# jq / libjq: Recursive object merge stack overflow

- **Library:** jq / libjq
- **Ecosystem:** C
- **IDs:** CVE-2026-43896, GHSA-mg96-6h3q-g846
- **Class:** Uncontrolled recursion / DoS
- **Affected:** ≤ 1.8.1
- **Fixed:** 1.8.2 (per GHSA/NVD data)
- **Severity:** Medium, CVSS 5.5
- **Published:** 2026-05-11
- **Category:** JSON library

## Details

Recursive object merge (`*` on objects) has no depth limit and overflows the stack on deeply nested input.

## Checking another library

**Probe:** Generate nested object pairs through the runtime and apply the recursive merge operator, including overlapping branches and early scalar replacements.

**Expected result:** Merge depth/work is bounded independently of parse depth. Test cleanup of partially constructed results when the limit is exceeded.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-43896
- https://github.com/advisories/GHSA-mg96-6h3q-g846
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/43xxx/CVE-2026-43896.json
