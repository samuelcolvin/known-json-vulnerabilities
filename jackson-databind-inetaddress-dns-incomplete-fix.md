# jackson-databind: Incomplete fix of CVE-2026-54514 for InetAddress

- **Library:** jackson-databind
- **Ecosystem:** Java
- **IDs:** CVE-2026-77310, GHSA-vvgp-rfg2-7rr6
- **Class:** SSRF / information disclosure
- **Affected:** See advisory
- **Fixed:** See advisory
- **Severity:** Medium, CVSS 5.3
- **Published:** 2026-08-21
- **Category:** JSON library

## Details

The fix for CVE-2026-54514 did not cover `InetAddress`, which still resolved names eagerly.

## Checking another library

**Probe:** Bind attacker-chosen hostnames to InetAddress with a recording resolver; test it separately from InetSocketAddress after applying the earlier fix.

**Expected result:** Deserialization does not perform unintended name resolution before application policy. A resolver callback demonstrates DNS activity, not arbitrary HTTP access.

## Sources

- https://github.com/FasterXML/jackson-databind/security/advisories
- https://nvd.nist.gov/vuln/detail/CVE-2026-77310
- https://github.com/advisories/GHSA-vvgp-rfg2-7rr6
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/54xxx/CVE-2026-54514.json
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/77xxx/CVE-2026-77310.json
