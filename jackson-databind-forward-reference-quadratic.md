# jackson-databind: Quadratic forward-reference completion

- **Library:** jackson-databind
- **Ecosystem:** Java
- **IDs:** CVE-2026-91777, GHSA-cxp5-3px4-pw24
- **Class:** Algorithmic complexity / DoS
- **Affected:** See advisory
- **Fixed:** See advisory
- **Severity:** High, CVSS 7.5
- **Published:** 2026-09-22
- **Category:** JSON library

## Details

For `@JsonIdentityInfo` collections or maps, resolving each pending object ID scans the unresolved-reference list. A document that first references many IDs and then defines them in reverse order causes quadratic comparisons. The input can remain shallow, so nesting limits do not address it.

## Checking another library

**Probe:** With identity-enabled collections/maps, supply N unresolved references followed by their definitions in reverse order. Compare resolved-in-advance and forward-order controls.

**Expected result:** Reference completion is bounded or uses keyed lookup. Measure N and 2N with shallow JSON to distinguish identity-resolution cost from nesting cost.

## Sources

- https://github.com/FasterXML/jackson-databind/security/advisories
- https://nvd.nist.gov/vuln/detail/CVE-2026-91777
- https://github.com/advisories/GHSA-cxp5-3px4-pw24
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/91xxx/CVE-2026-91777.json
