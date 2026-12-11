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

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-47770
- https://github.com/advisories/GHSA-3pgx-frr7-3jxp
