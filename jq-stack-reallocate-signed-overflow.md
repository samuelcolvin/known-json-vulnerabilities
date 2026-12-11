# jq / libjq: Signed overflow in stack_reallocate

- **Library:** jq / libjq
- **Ecosystem:** C
- **IDs:** CVE-2026-41257, GHSA-4jm8-m363-4539
- **Class:** Integer overflow
- **Affected:** ≤ 1.8.1
- **Fixed:** 1.8.2 (per GHSA/NVD data)
- **Severity:** Medium, CVSS 5.5
- **Published:** 2026-05-11
- **Category:** JSON library

## Details

The interpreter stack growth calculation in `stack_reallocate` can overflow a signed integer.

## Checking another library

**Probe:** Review VM stack size types and exercise growth near the doubling boundary with checked arithmetic or reduced limits, including generator forks.

**Expected result:** Growth, realloc sizes and relocation offsets are checked before arithmetic wraps. Record the high-memory/untrusted-filter precondition rather than describing a tiny JSON-only trigger.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-41257
- https://github.com/advisories/GHSA-4jm8-m363-4539
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/41xxx/CVE-2026-41257.json
