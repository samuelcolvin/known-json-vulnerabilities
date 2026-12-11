# devalue: Memory DoS in parse

- **Library:** devalue
- **Ecosystem:** JavaScript
- **IDs:** CVE-2026-22774, GHSA-vw5p-8cq8-m7mv
- **Class:** Resource exhaustion / DoS
- **Affected:** 5.3.0 to 5.6.1
- **Fixed:** 5.6.2
- **Severity:** High, CVSS 7.5
- **Published:** 2026-01-15
- **Category:** JSON-adjacent (query, schema, superset or binary format)

## Details

Typed-array hydration assumes a decoded value is an `ArrayBuffer` but does not check its type before passing it to a typed-array constructor. A different value can select an allocation-size overload, turning compact untrusted serialized input into a large allocation. This affects `parse`, not ordinary JSON parsing.

## Checking another library

**Probe:** Supply numbers, strings and ordinary arrays where a typed-array record expects an ArrayBuffer reference. Trace which constructor overload is selected.

**Expected result:** Validate the hydrated buffer type and element count before construction. A small numeric value in the wire format must not become an unbounded allocation length.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-22774
- https://github.com/advisories/GHSA-vw5p-8cq8-m7mv
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/22xxx/CVE-2026-22774.json
