# hMailServer JSON reader: Duplicate detection scans every earlier object member

- **Library:** hMailServer JSON reader
- **Ecosystem:** C++
- **IDs:** CVE-2026-107574
- **Class:** Algorithmic complexity / DoS
- **Affected:** 6.2.28 to < 6.3.6
- **Fixed:** 6.3.6
- **Severity:** See CVE record
- **Published:** 2026-10-08
- **Category:** JSON parser embedded in another project

## Details

The reader preserves the first duplicate by scanning previously read members for each new name. An object with N distinct keys therefore costs quadratic work. The disclosed unauthenticated route is mail to a configured TLS-RPT report mailbox, where decompressed reports reach delivery workers; authenticated webmail routes are another path. The smaller unauthenticated sign-in body limit is not the reported attack route.

## Checking another library

Benchmark wide objects containing N and 2N distinct short keys, keeping nesting constant. Compare with repeated-key controls and inspect lookup counts. Expect roughly linear total insertion cost or an explicit member/work limit. In an embedding service, measure decompressed input limits and worker occupancy rather than relying only on the compressed request size.

## Sources

- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/107xxx/CVE-2026-107574.json
- https://gitlab.com/hmailserver/hmailserver/-/work_items/76
