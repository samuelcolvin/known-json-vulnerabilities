# vault-java-driver JSON parser: No nesting limit in the bundled JSON parser

- **Library:** vault-java-driver JSON parser
- **Ecosystem:** Java
- **IDs:** CVE-2026-112072
- **Class:** Uncontrolled recursion / DoS
- **Affected:** 5.2.0 to < 7.0.0
- **Fixed:** 7.0.0
- **Severity:** Medium, CVSS 6.5
- **Published:** 2026-11-05
- **Category:** JSON parser embedded in another project

## Details

The vendored minimal-json parser has no nesting cap, so a deeply nested Vault response can throw `StackOverflowError`, which is not caught by `catch (Exception)`. The disclosed storage path requires write access to a KV v2 path and Vault 1.19.x or earlier; Vault 1.20+ limits stored nesting. A malicious response source is a separate trust boundary.

## Checking another library

**Probe:** Feed a controlled deep Vault JSON response directly to the bundled parser, then assess whether the deployed Vault can store such a value and who can write it.

**Expected result:** Parsing has a depth bound regardless of upstream policy. Keep the storage-mediated preconditions separate from a compromised-response-source scenario.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-112072
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/112xxx/CVE-2026-112072.json
