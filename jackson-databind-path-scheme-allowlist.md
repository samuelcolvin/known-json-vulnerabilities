# jackson-databind: No scheme allowlist for Path FileSystemProvider

- **Library:** jackson-databind
- **Ecosystem:** Java
- **IDs:** CVE-2026-19032, GHSA-wjgm-6hv5-3cvf
- **Class:** SSRF / unsafe resource access
- **Affected:** See advisory
- **Fixed:** See advisory
- **Severity:** Medium, CVSS 5.3
- **Published:** 2026-09-28
- **Category:** JSON library

## Details

Deserializing `java.nio.file.Path` from a URI accepts any scheme with an installed `FileSystemProvider`; there is no allowlist.

## Sources

- https://github.com/FasterXML/jackson-databind/security/advisories
- https://nvd.nist.gov/vuln/detail/CVE-2026-19032
- https://github.com/advisories/GHSA-wjgm-6hv5-3cvf
