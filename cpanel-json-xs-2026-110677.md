# Cpanel::JSON::XS: Duplicate-value accumulator leak

- **Library:** Cpanel::JSON::XS
- **Ecosystem:** Perl
- **IDs:** CVE-2026-110677
- **Class:** Memory leak / DoS
- **Affected:** 4.28 to < 4.80
- **Fixed:** 4.80
- **Severity:** Not individually scored in the reviewed record
- **Published:** 2026-10-19
- **Category:** JSON library

## Details

With `dupkeys_as_arrayref`, `decode_hv` retains an extra reference to the array collecting duplicate values. The array and its contents survive destruction of the result, including when a later parse error rejects the document. Ordinary repeated successful decodes can therefore leak too.

## Checking another library

**Probe:** Repeatedly decode duplicate keys with large values using duplicate-as-array handling, then discard the result; include a later syntax failure.

**Expected result:** The accumulator and all contained values are released after success or failure, with stable live memory across iterations.

## Sources

- https://www.openwall.com/lists/oss-security/2026/10/19/4
- https://nvd.nist.gov/vuln/detail/CVE-2026-110677
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/110xxx/CVE-2026-110677.json
- https://github.com/rurban/Cpanel-JSON-XS/commit/edb13030a708afc2cde0d2629fb6bdd31288ce6c.patch
