# jackson-databind: @JsonView bypass with @JsonUnwrapped containers

- **Library:** jackson-databind
- **Ecosystem:** Java
- **IDs:** CVE-2026-59889, GHSA-5gvw-p9qm-jgwh
- **Class:** Access control bypass
- **Affected:** See advisory
- **Fixed:** See advisory
- **Severity:** Medium, CVSS 6.5
- **Published:** 2026-07-21
- **Category:** JSON library

## Details

Properties inside an `@JsonUnwrapped` container are populated regardless of the active `@JsonView`.

## Checking another library

**Probe:** Put a restricted view on an unwrapped container and feed its flattened member names while a public view is active. Compare with an ordinary wrapped container.

**Expected result:** Buffered unwrapped-property replay honors the container’s visibility before deserializeAndSet. Verify the underlying object’s state, not only serialized output.

## Sources

- https://github.com/FasterXML/jackson-databind/security/advisories
- https://nvd.nist.gov/vuln/detail/CVE-2026-59889
- https://github.com/advisories/GHSA-5gvw-p9qm-jgwh
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/59xxx/CVE-2026-59889.json
