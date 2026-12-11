# jq / libjq: Deep array == stack exhaustion

- **Library:** jq / libjq
- **Ecosystem:** C
- **IDs:** CVE-2026-47770, GHSA-3pgx-frr7-3jxp
- **Class:** Uncontrolled recursion / DoS
- **Affected:** ≤ 1.8.1
- **Fixed:** 1.8.2 (per GHSA/NVD data)
- **Severity:** Medium, CVSS 5.5
- **Published:** 2026-06-25
- **Category:** JSON library

## Details

Comparing deeply nested arrays with `==` recurses without limit and exhausts the stack.

## Checking another library

**Probe:** Compare two equal deeply nested arrays with ==, then exercise sorting/comparison where applicable. Use an unequal shallow control and record the failing routine.

**Expected result:** Structural comparison has bounded stack use or a depth cap. Parsing both arrays successfully does not prove comparison is safe.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-47770
- https://github.com/advisories/GHSA-3pgx-frr7-3jxp
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/47xxx/CVE-2026-47770.json
