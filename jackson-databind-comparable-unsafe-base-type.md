# jackson-databind: Comparable missing from unsafe base types in the default validator

- **Library:** jackson-databind
- **Ecosystem:** Java
- **IDs:** CVE-2026-83557, GHSA-gx83-3vf8-gh7j
- **Class:** Deserialization of untrusted data
- **Affected:** See advisory
- **Fixed:** See advisory
- **Severity:** Medium, CVSS 5.6
- **Published:** 2026-09-28
- **Category:** JSON library

## Details

`DefaultBaseTypeLimitingValidator` omits `Comparable` from its unsafe-base-type set. With class-name `@JsonTypeInfo`, a Comparable-typed property and no custom validator can accept attacker-selected implementations of that interface. The record demonstrates arbitrary `File` construction, but does not identify code execution through this issue alone. `activateDefaultTyping` requires an explicit validator and is not this default-validator case.

## Checking another library

**Probe:** Use a Comparable-typed field with class-name type annotations and the default validator, then try an inert unapproved implementation with a constructor counter.

**Expected result:** Broad interfaces do not implicitly authorize arbitrary implementations. Record this annotation/default-validator configuration separately from explicitly configured default typing; construction alone does not demonstrate code execution.

## Sources

- https://github.com/FasterXML/jackson-databind/security/advisories
- https://nvd.nist.gov/vuln/detail/CVE-2026-83557
- https://github.com/advisories/GHSA-gx83-3vf8-gh7j
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/83xxx/CVE-2026-83557.json
