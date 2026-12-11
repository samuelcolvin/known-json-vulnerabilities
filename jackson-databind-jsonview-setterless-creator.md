# jackson-databind: View bypass for setterless containers during property-based creation

- **Library:** jackson-databind
- **Ecosystem:** Java
- **IDs:** CVE-2026-54517, GHSA-5hh8-q8hv-fr38
- **Class:** Access control bypass
- **Affected:** See advisory
- **Fixed:** See advisory
- **Severity:** Medium, CVSS 5.3
- **Published:** 2026-06-23
- **Category:** JSON library

## Details

During property-based creation, active-view checks cover creator parameters but omit buffered regular properties. Setterless Collection/Map properties routed through that branch are mutated even when their `@JsonView` excludes the active view. This is a setterless container beside a creator, not simply an unchecked constructor parameter.

## Checking another library

**Probe:** Use a property-based creator alongside a getter-only Collection or Map excluded by the active view. Supply elements for that container under the restricted view.

**Expected result:** The existing container is not mutated through the regular-property buffering branch. Testing only constructor parameters misses the reported setterless path.

## Sources

- https://github.com/FasterXML/jackson-databind/security/advisories
- https://nvd.nist.gov/vuln/detail/CVE-2026-54517
- https://github.com/advisories/GHSA-5hh8-q8hv-fr38
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/54xxx/CVE-2026-54517.json
