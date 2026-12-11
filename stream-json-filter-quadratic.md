# stream-json: Filter is O(depth²)

- **Library:** stream-json
- **Ecosystem:** JavaScript
- **IDs:** CVE-2026-71429, GHSA-528h-pc64-c93x
- **Class:** Algorithmic complexity / DoS
- **Affected:** ≤ 3.4.0
- **Fixed:** 3.5.0
- **Severity:** Medium, CVSS 6.2
- **Published:** 2026-09-03
- **Category:** JSON library

## Details

String/RegExp path filters join the full nesting stack for each relevant token, so processing depth D costs O(D²). A small deeply nested document can block the event loop even before a requested path matches. The streamArray, streamObject and streamValues streamers do not use this affected path.

## Checking another library

**Probe:** Benchmark deeply nested input through pick/ignore/filter/replace with string and RegExp rules; compare streamer-only and function-filter controls.

**Expected result:** Path construction is bounded or avoids repeated full-stack joins. Measure depth scaling even when the requested path never matches.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-71429
- https://github.com/advisories/GHSA-528h-pc64-c93x
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/71xxx/CVE-2026-71429.json
