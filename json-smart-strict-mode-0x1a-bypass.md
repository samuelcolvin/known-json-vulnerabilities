# json-smart: Strict-mode trailing-data check bypassed with a 0x1A byte

- **Library:** json-smart
- **Ecosystem:** Java
- **IDs:** CVE-2026-113602, GHSA-77mf-7xf5-w9wc
- **Class:** Parser differential
- **Affected:** ≤ 2.6.0
- **Fixed:** None listed
- **Severity:** Medium, CVSS 5.3 (v4 6.9)
- **Published:** 2026-10-20
- **Category:** JSON library

## Details

A literal 0x1A (SUB) byte followed by junk gets past the trailing-data checks in `JSONValue.parseStrict` and `isValidJsonStrict`. Jackson and Gson parse or reject the same input differently.

## Checking another library

**Probe:** Append a literal byte 0x1A and invalid trailing data to a valid value; run both strict-validation APIs and the downstream parser over identical bytes.

**Expected result:** End-of-input is tracked separately from character values and strict mode accounts for all bytes. The escaped string sequence \u001a is not the raw EOF-sentinel probe.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-113602
- https://github.com/advisories/GHSA-77mf-7xf5-w9wc
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/113xxx/CVE-2026-113602.json
