# jackson-databind: Case-insensitive matching bypasses @JsonIgnoreProperties

- **Library:** jackson-databind
- **Ecosystem:** Java
- **IDs:** CVE-2026-54515, GHSA-5jmj-h7xm-6q6v
- **Class:** Access control bypass / mass assignment
- **Affected:** Before 2.18.9 / 2.21.5 / 3.1.4
- **Fixed:** 2.18.9, 2.21.5, 3.1.4 (per HeroDevs)
- **Severity:** Medium, CVSS 5.3
- **Published:** 2026-06-23
- **Category:** JSON library

## Details

Combining per-property `@JsonIgnoreProperties` with per-property `@JsonFormat(ACCEPT_CASE_INSENSITIVE_PROPERTIES)` rebuilds a property map from the original map instead of the already filtered one. This restores ignored writable properties. The bug is the lost exclusion set; it is not adequately tested by changing letter case alone.

## Checking another library

**Probe:** Put ignore exclusions and case-insensitivity annotations on the same contextual property; supply both the exact ignored spelling and case variants. Compare with each annotation used alone.

**Expected result:** Contextual configuration preserves the filtered property set. The protected field remains unchanged even if a later option rebuilds the lookup map.

## Sources

- https://github.com/FasterXML/jackson-databind/security/advisories
- https://nvd.nist.gov/vuln/detail/CVE-2026-54515
- https://github.com/advisories/GHSA-5jmj-h7xm-6q6v
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/54xxx/CVE-2026-54515.json
