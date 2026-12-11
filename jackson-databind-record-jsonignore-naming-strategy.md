# jackson-databind: @JsonIgnore on a Record bypassed with a PropertyNamingStrategy

- **Library:** jackson-databind
- **Ecosystem:** Java
- **IDs:** CVE-2026-59888, GHSA-3pjw-73gf-8qr5
- **Class:** Access control bypass / mass assignment
- **Affected:** See advisory
- **Fixed:** See advisory
- **Severity:** Medium, CVSS 6.5
- **Published:** 2026-07-10
- **Category:** JSON library

## Details

With a `PropertyNamingStrategy`, the renamed name of a `@JsonIgnore` record component is still accepted.

## Checking another library

**Probe:** Ignore a record component, enable a naming strategy, and supply both its original and transformed names. Inspect constructor arguments and the final component value.

**Expected result:** Exclusions follow the logical property through naming changes. The transformed name cannot restore an ignored constructor binding.

## Sources

- https://github.com/FasterXML/jackson-databind/security/advisories
- https://nvd.nist.gov/vuln/detail/CVE-2026-59888
- https://github.com/advisories/GHSA-3pjw-73gf-8qr5
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/59xxx/CVE-2026-59888.json
