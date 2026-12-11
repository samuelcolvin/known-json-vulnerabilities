# jackson-coreutils: Plain-decimal output expands short exponent notation

- **Library:** jackson-coreutils
- **Ecosystem:** Java
- **IDs:** CVE-2026-86511
- **Class:** Output memory amplification / DoS
- **Affected:** 2.0 (confirmed by CNA)
- **Fixed:** No fixed release established
- **Severity:** Medium, CVSS 3.1 5.3 / v4 6.9 (CNA)
- **Published:** 2026-07-28 (public issue); CVE 2026-09-08
- **Category:** JSON-adjacent (query, schema, superset or binary format)

## Details

The configured mapper combines BigDecimal decoding with plain-decimal output. A compact exponent such as `1e10000` can therefore expand into thousands of output digits when the parsed value is serialized. The expensive step can occur later in logging, caching or forwarding. This is independent of the URL-loading issue and does not require network fetching.

## Checking another library

Round-trip short numbers with increasingly positive and negative exponents through the actual configured writer. Measure output length and allocation before bytes are emitted. Expect exponent/scale and output-size limits, or compact exponent output. A limit on the number of input digits alone does not bound the size of the decimal expansion.

## Sources

- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/86xxx/CVE-2026-86511.json
- https://github.com/java-json-tools/jackson-coreutils/issues/65
