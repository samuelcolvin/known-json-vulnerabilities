# simdjson: Integer overflow in string_builder::escape_and_append() on 32-bit builds

- **Library:** simdjson
- **Ecosystem:** C++
- **IDs:** CVE-2026-8295
- **Class:** Integer overflow (CWE-190) / OOB read
- **Affected:** < 4.6.4
- **Fixed:** 4.6.4
- **Severity:** Medium, CVSS v4 6.9
- **Published:** 2026-05-14
- **Category:** JSON library

## Details

In the document-builder API, `string_builder::escape_and_append()` computes an undersized buffer for very large strings when `size_t` is 32 bits. SIMD routines then read out of bounds, with possible memory corruption. Credit: Michał Majchrowicz and Marcin Wyczechowski (AFINE).

## Checking another library

**Probe:** On a 32-bit or checked-arithmetic build, exercise escape_and_append with lengths near expansion and growth boundaries and varied escape density.

**Expected result:** Capacity calculations cannot wrap before SIMD copying/scanning. Verify read bounds as well as writes; a 64-bit successful run does not cover the reported width.

## Sources

- https://cert.pl/en/posts/2026/05/CVE-2026-8295/
- https://nvd.nist.gov/vuln/detail/CVE-2026-8295
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/8xxx/CVE-2026-8295.json
