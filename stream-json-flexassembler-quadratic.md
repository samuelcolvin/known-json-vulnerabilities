# stream-json: FlexAssembler is O(depth²)

- **Library:** stream-json
- **Ecosystem:** JavaScript
- **IDs:** CVE-2026-114129, GHSA-jj87-hc4r-jwfw
- **Class:** Algorithmic complexity / DoS
- **Affected:** 2.0.0 to 3.6.0
- **Fixed:** 3.7.0
- **Severity:** Medium, CVSS 6.2
- **Published:** 2026-10-22
- **Category:** JSON library

## Details

With string or RegExp rules, `FlexAssembler` joins the growing key stack at each container start before deciding whether the rule matches. Work grows quadratically with nesting. Function-only rules and configurations without rules are not affected. Version 3.7.0 adds a default depth limit.

## Checking another library

**Probe:** Apply non-matching string/RegExp rules to successively deeper objects and arrays; compare no-rule and function-only configurations.

**Expected result:** The depth limit applies before repeated joins or processing stays bounded. Rule failure must not still incur quadratic pre-match work.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-114129
- https://github.com/advisories/GHSA-jj87-hc4r-jwfw
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/114xxx/CVE-2026-114129.json
