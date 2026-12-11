# jq / libjq: Mutual-include module loader recursion

- **Library:** jq / libjq
- **Ecosystem:** C
- **IDs:** CVE-2026-44777, GHSA-rmpv-jgvr-wpr9
- **Class:** Uncontrolled recursion / DoS
- **Affected:** ≤ 1.8.1
- **Fixed:** 1.8.2 (per GHSA/NVD data)
- **Severity:** Medium, CVSS 5.5
- **Published:** 2026-05-11
- **Category:** JSON library

## Details

Modules that include each other make the loader recurse without limit.

## Checking another library

**Probe:** Create a small module cycle A→B→A and a longer cycle, alongside a deep acyclic chain. Invoke the actual loader with a timeout/stack cap.

**Expected result:** Cycles are detected and acyclic depth is bounded with a controlled diagnostic. JSON document nesting is unrelated to module dependency recursion.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-44777
- https://github.com/advisories/GHSA-rmpv-jgvr-wpr9
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/44xxx/CVE-2026-44777.json
