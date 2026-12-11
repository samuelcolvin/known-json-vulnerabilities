# jsonpath (npm, dchester): Code injection via static-eval

- **Library:** jsonpath (npm, dchester)
- **Ecosystem:** JavaScript
- **IDs:** CVE-2026-1615, GHSA-87r5-mp6g-5w5j
- **Class:** Code injection / RCE
- **Affected:** ≤ 1.2.1
- **Fixed:** 1.3.0
- **Severity:** Critical, CVSS 9.8
- **Published:** 2026-02-09
- **Category:** JSON-adjacent (query, schema, superset or binary format)

## Details

Filter expressions are evaluated with `static-eval`, which can be escaped to run arbitrary code when the path comes from an attacker.

## Checking another library

**Probe:** Allow an untrusted filter expression to operate only on inert fixtures, instrumenting access to host functions and constructors. Repeat for query, nodes, paths, value, parent and apply.

**Expected result:** All expression-evaluating APIs enforce the same restrictions. Passing attacker data to a trusted fixed expression is not equivalent to letting the attacker supply executable path syntax.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-1615
- https://github.com/advisories/GHSA-87r5-mp6g-5w5j
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/1xxx/CVE-2026-1615.json
