# jackson-databind: @JsonView bypass with unwrapped creator parameters

- **Library:** jackson-databind
- **Ecosystem:** Java
- **IDs:** CVE-2026-54518, GHSA-rcqc-6cw3-h962
- **Class:** Access control bypass
- **Affected:** See advisory
- **Fixed:** See advisory
- **Severity:** Medium, CVSS 6.5
- **Published:** 2026-06-23
- **Category:** JSON library

## Details

`@JsonUnwrapped` creator parameters ignore the active `@JsonView`.

## Checking another library

**Probe:** Use an unwrapped creator parameter excluded by the active view and supply its flattened fields, including alternate input field orders.

**Expected result:** Creator replay applies the same view gate as direct creator binding. A restricted parameter must not be populated by deferred buffered data.

## Sources

- https://github.com/FasterXML/jackson-databind/security/advisories
- https://nvd.nist.gov/vuln/detail/CVE-2026-54518
- https://github.com/advisories/GHSA-rcqc-6cw3-h962
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/54xxx/CVE-2026-54518.json
