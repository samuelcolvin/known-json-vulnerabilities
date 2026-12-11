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

## Checking another library

**Probe:** Compile malformed schema patterns ending at each escape, bracket and group boundary in an exact-sized buffer. Include the upstream issue’s regression case.

**Expected result:** The regex scanner checks for end-of-pattern before Take/advance and rejects incomplete syntax without over-reading. This needs schema-pattern control, not merely instance data.

## Sources

- https://www.strix.ai/cve/CVE-2026-116620
- https://nvd.nist.gov/vuln/detail/CVE-2026-116620
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/116xxx/CVE-2026-116620.json
