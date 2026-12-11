# jackson-core: Async parser ignores maxNumberLength

- **Library:** jackson-core
- **Ecosystem:** Java
- **IDs:** CVE-2026-18401, GHSA-72hv-8253-57qq
- **Class:** Resource exhaustion / DoS
- **Affected:** 2.15.0-2.18.5, 2.19.0-2.21.0, 3.0.x
- **Fixed:** 2.18.6, 2.21.1, 3.1.0
- **Severity:** Medium, CVSS v4 6.9
- **Published:** 2026-02-28
- **Category:** JSON library

## Details

The non-blocking (async) parser does not enforce `StreamReadConstraints.maxNumberLength`. Very long numbers cause out-of-memory errors and O(n²) BigInteger/BigDecimal parsing. NVD published it on 2026-08-04.

## Checking another library

**Probe:** Set a small number limit and feed long integer, fraction and exponent tokens into the non-blocking parser, both complete and chunked. Also request BigInteger/BigDecimal values.

**Expected result:** Oversized tokens fail before large accumulation or conversion, consistently with the synchronous parser. A limit checked only by one numeric accessor is insufficient.

## Sources

- https://app.opencve.io/cve/CVE-2026-18401
- https://nvd.nist.gov/vuln/detail/CVE-2026-18401
- https://github.com/advisories/GHSA-72hv-8253-57qq
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/18xxx/CVE-2026-18401.json
