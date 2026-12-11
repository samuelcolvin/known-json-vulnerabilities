# Cpanel::JSON::XS: Bignum serialization expands compact exponents

- **Library:** Cpanel::JSON::XS
- **Ecosystem:** Perl
- **IDs:** CVE-2026-110676
- **Class:** Resource exhaustion / DoS
- **Affected:** Before 4.80
- **Fixed:** 4.80
- **Severity:** Not individually scored in the reviewed record
- **Published:** 2026-10-19
- **Category:** JSON library

## Details

With `allow_bignum`, decoding exponent notation creates a compact `Math::BigFloat`. Encoding that value again as a number expands the exponent into decimal digits without an output bound. A short input can therefore consume large amounts of memory during re-encoding, although decoding itself was cheap.

## Checking another library

**Probe:** With bignums enabled, round-trip short exponent forms while measuring serialized size; vary exponent magnitude independently of input length.

**Expected result:** A scale or output-size budget is checked before decimal expansion. Cheap decoding must not hide expensive serialization.

## Sources

- https://www.openwall.com/lists/oss-security/2026/10/19/4
- https://nvd.nist.gov/vuln/detail/CVE-2026-110676
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/110xxx/CVE-2026-110676.json
- https://github.com/rurban/Cpanel-JSON-XS/commit/996ab96972b967a917536d291947b5f3cf42e960.patch
