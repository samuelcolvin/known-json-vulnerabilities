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

`--rawfile` repeatedly appends to one string accumulator. After an oversized-string error replaces that value with an invalid value, the loop continues. The next chunk treats the error value as a string. Assertions abort debug builds, while assertion-disabled builds can write outside the heap allocation. The important trigger is more data after the size error.

## Checking another library

**Probe:** Arrange a raw-file read that crosses the string-size limit and still has another chunk, using a test-build size cap if needed. Run with release assertions disabled and ASan.

**Expected result:** The loop stops immediately when append returns an invalid value; subsequent chunks cannot reinterpret the error object as a string.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-49839
- https://github.com/advisories/GHSA-cfh2-vwfq-qfmm
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/49xxx/CVE-2026-49839.json
