# flatcc: JSON number parser over-read

- **Library:** flatcc
- **Ecosystem:** C
- **IDs:** CVE-2026-116733
- **Class:** OOB read
- **Affected:** ≤ 0.6.4
- **Fixed:** Not stated
- **Severity:** Low, CVSS 3.7 (v4 6.3)
- **Published:** 2026-10-26
- **Category:** JSON library

## Details

`__flatcc_json_parser_number` can read beyond the supplied input when the final number ends immediately after its decimal point. The path is exposed through generated JSON parsers. An exact-sized buffer ending at an unmapped page turns the over-read into a crash; a NUL-padded test buffer can conceal it.

## Checking another library

**Probe:** End an exact-sized input buffer immediately after a number’s decimal point. Test the generated parser with no accessible trailing padding and with a guard page.

**Expected result:** It reports incomplete/invalid numeric syntax without reading beyond the supplied length. A test using a NUL-terminated literal can conceal the read.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-116733
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/116xxx/CVE-2026-116733.json
