# jq / libjq: --rawfile heap out-of-bounds write

- **Library:** jq / libjq
- **Ecosystem:** C
- **IDs:** CVE-2026-49839, GHSA-cfh2-vwfq-qfmm
- **Class:** Heap OOB write
- **Affected:** ≤ 1.8.1
- **Fixed:** 1.8.2 (per GHSA/NVD data)
- **Severity:** High, CVSS 7.1
- **Published:** 2026-06-25
- **Category:** JSON library

## Details

Reading a file with `--rawfile` can write past the end of a heap buffer.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-49839
- https://github.com/advisories/GHSA-cfh2-vwfq-qfmm
