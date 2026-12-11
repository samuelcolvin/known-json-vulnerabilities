# Cpanel::JSON::XS: Canonical comparison and output disagree on encoding

- **Library:** Cpanel::JSON::XS
- **Ecosystem:** Perl
- **IDs:** CVE-2026-110687
- **Class:** Incorrect output
- **Affected:** 4.43 to < 4.80
- **Fixed:** 4.80
- **Severity:** Not individually scored in the reviewed record
- **Published:** 2026-10-19
- **Category:** JSON library

## Details

If any hash key is UTF-8 flagged, `utf16_cmp` interprets all keys as UTF-8, including byte strings that the encoder emits as Latin-1. Distinct output names can compare equal or sort incorrectly, making canonical output depend on hash iteration order across processes.

## Checking another library

**Probe:** Canonicalize mixed byte-string and UTF-8 keys, including equivalent-looking encodings, across insertion orders and fresh process hash seeds.

**Expected result:** Comparison uses the same character interpretation as emission and yields deterministic bytes. Distinct emitted names must not compare equal accidentally.

## Sources

- https://www.openwall.com/lists/oss-security/2026/10/19/4
- https://nvd.nist.gov/vuln/detail/CVE-2026-110687
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/110xxx/CVE-2026-110687.json
- https://github.com/rurban/Cpanel-JSON-XS/commit/bb9da30b67f637f4d57922f0e043376363f28f0c.patch
