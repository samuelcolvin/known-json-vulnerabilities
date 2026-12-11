# struct2json: NULL pointer dereference

- **Library:** struct2json
- **Ecosystem:** C
- **IDs:** CVE-2026-82803
- **Class:** NULL dereference
- **Affected:** 1.0
- **Fixed:** Not stated
- **Severity:** Medium, CVSS v4 5.5
- **Published:** 2026-08-31
- **Category:** JSON library

## Details

`S2J_STRUCT_GET_string_ELEMENT` in `inc/s2jdef.h` uses a JSON member’s `valuestring` without proving it is non-NULL. Supplying a different JSON type to a string-field mapping can dereference NULL. Audit the schema-to-native conversion macro, not just the underlying tokenizer.

## Checking another library

**Probe:** Map a field expected to be a string from null, number, boolean, array and missing-member inputs through the string conversion macro.

**Expected result:** Type and null checks precede valuestring use, and failure is reported without dereferencing NULL or partially corrupting the native destination.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-82803
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/82xxx/CVE-2026-82803.json
