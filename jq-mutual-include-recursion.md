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

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-44777
- https://github.com/advisories/GHSA-rmpv-jgvr-wpr9
