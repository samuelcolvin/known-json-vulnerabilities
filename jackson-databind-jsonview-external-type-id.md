# jackson-databind: @JsonView bypass with external type id

- **Library:** jackson-databind
- **Ecosystem:** Java
- **IDs:** GHSA-mhm7-754m-9p8w
- **Class:** Access control bypass
- **Affected:** See advisory
- **Fixed:** 2.18.9, 2.21.5; 3.x path fixed in 3.1.4
- **Severity:** Medium, CVSS 6.5
- **Published:** 2026-07-21
- **Category:** JSON library

## Details

The external-type-id creator path fails to check whether a constructor property is visible in the active view. A parameter using `@JsonTypeInfo(include = EXTERNAL_PROPERTY)` can be populated under a restricted view. The 3.x fix initially missed the 2.x backports; the reviewed GHSA lists fixes in 2.18.9 and 2.21.5, with the 3.x path fixed in 3.1.4.

## Checking another library

**Probe:** Combine property-based creation, an excluded creator property and EXTERNAL_PROPERTY type metadata. Place the external type ID before and after the value under a restricted active view.

**Expected result:** Neither constructor arguments nor buffered replay populate the excluded property. Repeat against each supported release line because the original backport coverage differed.

## Sources

- https://github.com/FasterXML/jackson-databind/security/advisories
- https://github.com/advisories/GHSA-mhm7-754m-9p8w
