# serialize-javascript: XSS via </script>

- **Library:** serialize-javascript
- **Ecosystem:** JavaScript
- **IDs:** CVE-2026-97711, GHSA-gfhx-hw2g-v5hg
- **Class:** Cross-site scripting
- **Affected:** 7.1.1
- **Fixed:** 7.1.2
- **Severity:** Low
- **Published:** 2026-09-30
- **Category:** JSON-adjacent (query, schema, superset or binary format)

## Details

In 7.1.1, the function-source escaping regex can consume two closing-script tags in one match and leave a closing tag effective. Embedding the serialized function in an HTML script element can then expose subsequent text as markup. Function values are required; ordinary data and `isJSON` output are not affected by this record.

## Checking another library

**Probe:** Serialize functions with multiple adjacent closing-script sequences in their source and embed the exact result in a test HTML script element.

**Expected result:** No surviving sequence closes the element. Test actual HTML parsing, since JavaScript string correctness alone does not establish safe script-element embedding.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-97711
- https://github.com/advisories/GHSA-gfhx-hw2g-v5hg
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/97xxx/CVE-2026-97711.json
