# jackson-databind: Ignored setter bypass through a renamed getter and inferred field

- **Library:** jackson-databind
- **Ecosystem:** Java
- **IDs:** CVE-2026-54516, GHSA-9fxm-vc8v-hj55
- **Class:** Access control bypass / mass assignment
- **Affected:** See advisory
- **Fixed:** See advisory
- **Severity:** Medium, CVSS 5.3
- **Published:** 2026-06-23
- **Category:** JSON library

## Details

The reported combination has `@JsonProperty` on the getter and `@JsonIgnore` on the setter. With the default `INFER_PROPERTY_MUTATORS`, the private backing field survives property renaming and becomes writable directly. Supplying the renamed JSON key therefore bypasses the ignored setter; the setter itself need not run.

## Checking another library

**Probe:** Give a getter an explicit renamed property, ignore the setter and retain a private backing field with inferred mutators enabled. Supply the renamed key and inspect the field directly.

**Expected result:** The ignore policy survives property merging/renaming and inference. No setter call is needed for the vulnerable field-write path.

## Sources

- https://github.com/FasterXML/jackson-databind/security/advisories
- https://nvd.nist.gov/vuln/detail/CVE-2026-54516
- https://github.com/advisories/GHSA-9fxm-vc8v-hj55
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/54xxx/CVE-2026-54516.json
