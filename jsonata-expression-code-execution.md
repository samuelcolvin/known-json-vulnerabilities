# JSONata: Arbitrary code execution via crafted expressions (3 CVEs)

- **Library:** JSONata
- **Ecosystem:** JavaScript
- **IDs:** CVE-2026-77413, GHSA-8gq3-vp5j-2grp, CVE-2026-77414, GHSA-2943-5xfg-gq5f, CVE-2026-77415, GHSA-66mm-25pp-rfff
- **Class:** Code injection / RCE
- **Affected:** See advisory
- **Fixed:** 1.8.8/1.8.9 or 2.2.0/2.2.1 (see advisory)
- **Severity:** Critical, CVSS v4 9.3
- **Published:** 2026-08-21
- **Category:** JSON-adjacent (query, schema, superset or binary format)

## Details

Three advisories published together: crafted JSONata expressions escape the evaluator and run arbitrary JavaScript. This matters wherever users can supply expressions, such as low-code and integration platforms.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-77413
- https://github.com/advisories/GHSA-8gq3-vp5j-2grp
- https://nvd.nist.gov/vuln/detail/CVE-2026-77414
- https://github.com/advisories/GHSA-2943-5xfg-gq5f
- https://nvd.nist.gov/vuln/detail/CVE-2026-77415
- https://github.com/advisories/GHSA-66mm-25pp-rfff
