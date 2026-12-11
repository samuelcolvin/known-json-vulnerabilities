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

Binding a string to `java.nio.file.Path` can select an installed `FileSystemProvider` by URI scheme and trigger provider loading and `getPath`. Built-in JDK providers do not by themselves establish network access or mounting here. Further impact requires a third-party provider with side effects; assess provider behavior before labeling the result SSRF.

## Checking another library

**Probe:** Install an inert recording FileSystemProvider and bind a URI using its scheme to a Path property. Compare built-in and third-party schemes.

**Expected result:** Untrusted JSON cannot trigger provider side effects outside policy. Establish which providers are installed before claiming network or filesystem impact.

## Sources

- https://github.com/FasterXML/jackson-databind/security/advisories
- https://nvd.nist.gov/vuln/detail/CVE-2026-19032
- https://github.com/advisories/GHSA-wjgm-6hv5-3cvf
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/19xxx/CVE-2026-19032.json
