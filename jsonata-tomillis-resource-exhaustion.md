# JSONata: $toMillis resource exhaustion

- **Library:** JSONata
- **Ecosystem:** JavaScript
- **IDs:** CVE-2026-52746, GHSA-86vw-mfpg-wwv9
- **Class:** Resource exhaustion / DoS
- **Affected:** See advisory
- **Fixed:** 1.8.9, 2.2.0
- **Severity:** High, CVSS 7.5
- **Published:** 2026-07-02
- **Category:** JSON-adjacent (query, schema, superset or binary format)

## Details

`$toMillis` uses an ISO-8601 validation regex with superlinear behavior on non-matching strings. Applications evaluating attacker-influenced arguments can block the evaluator. The branch-specific fixes are 1.8.9 and 2.2.0; they differ from the code-execution fixes.

## Checking another library

**Probe:** Call $toMillis with increasingly long near-valid date strings that fail at the end; test the specific default ISO-8601 validation path.

**Expected result:** Failure time remains bounded or approximately linear. Successful dates and general evaluator recursion limits do not cover regex backtracking.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-52746
- https://github.com/advisories/GHSA-86vw-mfpg-wwv9
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/52xxx/CVE-2026-52746.json
