# jackson-databind: Unbounded cache growth from unknown type ids

- **Library:** jackson-databind
- **Ecosystem:** Java
- **IDs:** CVE-2026-91776, GHSA-wv8q-qhhj-9h54
- **Class:** Resource exhaustion / DoS
- **Affected:** See advisory
- **Fixed:** See advisory
- **Severity:** High, CVSS 7.5
- **Published:** 2026-09-22
- **Category:** JSON library

## Details

With name-based polymorphism and a fallback such as `defaultImpl`, each fresh unknown type ID is cached separately even though all resolve to the same fallback deserializer. A reused mapper retains these attacker-controlled keys across requests. This needs fallback-enabled polymorphism, not merely arbitrary unknown JSON property names.

## Checking another library

**Probe:** Reuse one mapper with name-based polymorphism and a default fallback. Send many distinct unknown IDs, then repeat one unknown ID as a control.

**Expected result:** Retained cache size stays bounded and does not grow with rejected/fallback ID cardinality. Measure live retained entries after collection, not just temporary allocations.

## Sources

- https://github.com/FasterXML/jackson-databind/security/advisories
- https://nvd.nist.gov/vuln/detail/CVE-2026-91776
- https://github.com/advisories/GHSA-wv8q-qhhj-9h54
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/91xxx/CVE-2026-91776.json
