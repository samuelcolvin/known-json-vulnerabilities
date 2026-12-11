# jackson-databind: Deep JsonNode toString() StackOverflowError

- **Library:** jackson-databind
- **Ecosystem:** Java
- **IDs:** CVE-2026-50193, GHSA-3wrr-7qpf-2prh
- **Class:** Stack overflow / DoS
- **Affected:** 2.10.0 to 2.13.5
- **Fixed:** 2.14.0
- **Severity:** High, CVSS 7.5
- **Published:** 2026-06-23
- **Category:** JSON library

## Details

`JsonNode.toString()` recurses without limit, so serializing a deeply nested tree throws `StackOverflowError`. One web source attributed this CVE to Gson; the GHSA names jackson-databind.

## Checking another library

**Probe:** Build a deeply nested JsonNode programmatically and call toString; compare ordinary mapper serialization and parsed-tree paths under the same stack size.

**Expected result:** Tree serialization has bounded stack use or a depth limit. Parser constraints do not protect trees assembled through node APIs.

## Sources

- https://github.com/FasterXML/jackson-databind/security/advisories
- https://nvd.nist.gov/vuln/detail/CVE-2026-50193
- https://github.com/advisories/GHSA-3wrr-7qpf-2prh
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/50xxx/CVE-2026-50193.json
