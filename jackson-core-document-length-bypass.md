# jackson-core: Document-length constraint bypass

- **Library:** jackson-core
- **Ecosystem:** Java
- **IDs:** GHSA-2m67-wjpj-xhg9
- **Class:** Resource exhaustion / DoS
- **Affected:** 3.0.0 to 3.1.0
- **Fixed:** 3.1.1
- **Severity:** High, CVSS 7.5
- **Published:** 2026-04-04
- **Category:** JSON library

## Details

`maxDocumentLength` is not enforced on some input paths. No CVE.

## Sources

- https://github.com/advisories/GHSA-2m67-wjpj-xhg9
