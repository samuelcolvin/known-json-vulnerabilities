# ujson: Reference leak in Object_beginTypeContext with a recursive default= handler

- **Library:** ujson
- **Ecosystem:** Python
- **IDs:** CVE-2026-145573, GHSA-2rgv-xv42-4wpf, GHSA-8g3h-c45c-7pg3
- **Class:** Reference leak / DoS
- **Affected:** 4.2.0 to < 6.0.0
- **Fixed:** 6.0.0
- **Severity:** Low, CVSS 3.7
- **Published:** 2026-09-06
- **Category:** JSON library

## Details

A recursive `default=` handler that hits the recursion limit leaks a reference on every failure. The repository advisory (GHSA-8g3h-c45c-7pg3, 2026-09-06) and the unreviewed global advisory with a CVE (GHSA-2rgv-xv42-4wpf, 2026-12-05) appear to describe the same bug.

## Checking another library

**Probe:** Use a default handler returning another unsupported value and repeatedly trigger encoding failure/recursion limits; track returned objects with finalizers or allocation tools.

**Expected result:** Every callback-produced temporary is released during unwinding. A custom default handler is required; plain serialization of supported types is a control.

## Sources

- https://github.com/ultrajson/ultrajson/security/advisories
- https://nvd.nist.gov/vuln/detail/CVE-2026-145573
- https://github.com/advisories/GHSA-2rgv-xv42-4wpf
- https://github.com/advisories/GHSA-8g3h-c45c-7pg3
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/145xxx/CVE-2026-145573.json
