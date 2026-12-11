# cJSON: Integer overflow in print_string_ptr() on 32-bit platforms

- **Library:** cJSON
- **Ecosystem:** C
- **IDs:** CVE-2026-16554
- **Class:** Integer overflow / heap overflow
- **Affected:** Confirmed in 1.7.19
- **Fixed:** No upstream release
- **Severity:** High, CVSS 7.8 (CERT.PL v4 5.1)
- **Published:** 2026-07-27
- **Category:** JSON library

## Details

On 32-bit platforms the escaped-length calculation in `print_string_ptr()` can overflow for very long strings, so the output buffer is allocated too small and the escape loop writes past it.

## Checking another library

**Probe:** In a 32-bit or checked-arithmetic harness, exercise escaped-length calculations for strings dominated by control characters near multiplication/addition limits, including preallocated printing.

**Expected result:** Reject overflow before reserving or writing. Reservation must include worst-case escaping and terminators; normal printable strings do not exercise the expansion factor.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-16554
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/16xxx/CVE-2026-16554.json
