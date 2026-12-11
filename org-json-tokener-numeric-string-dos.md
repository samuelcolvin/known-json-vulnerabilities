# org.json (JSON-java): Unbounded numeric string DoS in JSONTokener

- **Library:** org.json (JSON-java)
- **Ecosystem:** Java
- **IDs:** CVE-2026-59171, GHSA-ghc9-756g-vrcv
- **Class:** Resource exhaustion / DoS
- **Affected:** >= 20150729 to < 20260719
- **Fixed:** 20260719
- **Severity:** Medium, CVSS 5.9
- **Published:** 2026-11-09
- **Category:** JSON library

## Details

`JSONTokener` accepts numeric strings of unbounded length, and converting them costs enough CPU to deny service.

## Checking another library

**Probe:** Parse increasing long numeric literals through JSONObject/JSONArray and relevant XML conversion paths; compare strict and keep-strings configurations.

**Expected result:** Length is bounded before BigInteger/BigDecimal conversion. Record time for doubled digits; a superficially permissive option must not be assumed to disable conversion.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-59171
- https://github.com/advisories/GHSA-ghc9-756g-vrcv
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/59xxx/CVE-2026-59171.json
