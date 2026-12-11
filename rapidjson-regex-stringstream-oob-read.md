# RapidJSON: OOB read in GenericStringStream::Take in the regex parser

- **Library:** RapidJSON
- **Ecosystem:** C++
- **IDs:** CVE-2026-116620
- **Class:** OOB read
- **Affected:** 1.0, 1.1.0
- **Fixed:** No fix
- **Severity:** High, CVSS 7.3 (v4 5.5), public PoC
- **Published:** 2026-10-27
- **Category:** JSON library

## Details

The internal regex parser used for JSON Schema `pattern` reads past the end of the pattern in `GenericStringStream::Take`. A public exploit exists (issue #2401).

## Sources

- https://www.strix.ai/cve/CVE-2026-116620
- https://nvd.nist.gov/vuln/detail/CVE-2026-116620
