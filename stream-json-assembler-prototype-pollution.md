# stream-json: Assembler prototype pollution

- **Library:** stream-json
- **Ecosystem:** JavaScript
- **IDs:** CVE-2026-104183, GHSA-mjw6-4jj6-33hc
- **Class:** Parsed-object prototype replacement
- **Affected:** < 3.6.0
- **Fixed:** 3.6.0
- **Severity:** Medium, CVSS 5.1
- **Published:** 2026-10-05
- **Category:** JSON library

## Details

`Assembler` uses ordinary assignment for an input `__proto__` key, invoking the inherited setter instead of creating a data property. This replaces the assembled object’s prototype and can affect inherited-property decisions. It does not modify global `Object.prototype`. The maintainer and reporter differ on whether remote untrusted input is within the intended use.

## Checking another library

**Probe:** Assemble a token stream for an object with a __proto__ member and inspect its own descriptor, prototype identity and inherited sentinel values.

**Expected result:** The member becomes own data or is rejected according to contract; global Object.prototype also stays unchanged. Distinguish object-prototype replacement from global pollution in the finding.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-104183
- https://github.com/advisories/GHSA-mjw6-4jj6-33hc
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/104xxx/CVE-2026-104183.json
