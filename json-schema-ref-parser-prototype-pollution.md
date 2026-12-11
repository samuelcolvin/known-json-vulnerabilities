# json-schema-ref-parser: Prototype pollution in Refs.set/Pointer.set

- **Library:** json-schema-ref-parser
- **Ecosystem:** JavaScript
- **IDs:** CVE-2026-15195
- **Class:** Prototype pollution
- **Affected:** 7.1.4 to 15.3.5
- **Fixed:** 15.3.6
- **Severity:** Medium, CVSS 6.3
- **Published:** 2026-07-09
- **Category:** JSON-adjacent (query, schema, superset or binary format)

## Details

`$ref` pointers containing `__proto__` segments write onto `Object.prototype`.

## Checking another library

**Probe:** Pass a prototype-sensitive path to the public $Refs.set API, with a harmless sentinel leaf, and inspect global prototypes. Test traversal through constructor/prototype as well.

**Expected result:** Pointer mutation cannot traverse inherited prototype objects. Merely parsing a schema containing a $ref is not the public API precondition confirmed by the maintainer.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-15195
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/15xxx/CVE-2026-15195.json
