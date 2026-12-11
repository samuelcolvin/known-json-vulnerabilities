# jackson-core: Quadratic regex in NumberInput.PATTERN_FLOAT

- **Library:** jackson-core
- **Ecosystem:** Java
- **IDs:** CVE-2026-89407, GHSA-p6pp-m3f8-5c89
- **Class:** ReDoS
- **Affected:** See advisory
- **Fixed:** 2.18.11, 2.21.7, 2.22.3, 3.1.7, 3.2.2
- **Severity:** High, CVSS 7.5
- **Published:** 2026-10-01
- **Category:** JSON library

## Details

`NumberInput.looksLikeValidNumber()` uses overlapping digit quantifiers that repeatedly reconsider how a long digit sequence should be split when the final character makes the match fail. Default string-to-number coercion can reach it for numeric target types. Because the digits are inside a JSON string, the numeric-token length limit does not bound this regex input.

## Checking another library

**Probe:** Bind a JSON string containing many digits followed by a nonnumeric suffix into BigInteger, BigDecimal, Double and Float targets. Double the digit count under a timeout.

**Expected result:** String-to-number prevalidation is linear or length-bounded before regex/conversion work. An ordinary JSON-number-token test does not cover string coercion.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-89407
- https://github.com/advisories/GHSA-p6pp-m3f8-5c89
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/89xxx/CVE-2026-89407.json
