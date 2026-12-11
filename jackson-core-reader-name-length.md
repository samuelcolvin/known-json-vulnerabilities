# jackson-core: Name-length limit not enforced in `ReaderBasedJsonParser._parseName2`

- **Library:** jackson-core
- **Ecosystem:** Java
- **IDs:** CVE-2026-68498
- **Class:** Resource exhaustion / DoS
- **Affected:** 2.16.0 onwards
- **Fixed:** 2.18.10, 2.21.6, 2.22.2, 3.1.6, 3.2.2
- **Severity:** High, CVSS 7.5
- **Published:** 2026-10-16
- **Category:** JSON library

## Details

For `String`, `Reader` and `char[]` inputs, `_parseName2` grows the name buffer using the much larger string-value limit. `maxNameLength` is checked only after the name is fully buffered. Oversized names may eventually be rejected, but memory has already been consumed. Byte-input implementations validate during growth; testing only the final exception misses this bug.

## Checking another library

**Probe:** Make maxNameLength small and maxStringLength much larger; parse a long key via Reader/String/char[] and raw UTF-8 bytes while tracing allocation.

**Expected result:** Reject during accumulation near the name limit. A correct final exception after buffering the whole key still fails the intended resource bound.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-68498
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/68xxx/CVE-2026-68498.json
