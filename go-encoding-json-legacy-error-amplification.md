# encoding/json (Go stdlib): Legacy error semantics let input create huge numbers of error values

- **Library:** encoding/json (Go stdlib)
- **Ecosystem:** Go
- **IDs:** CVE-2026-97050, GO-2026-7038
- **Class:** Resource exhaustion / DoS
- **Affected:** Before Go 1.26.12 / 1.27.5
- **Fixed:** Go 1.26.12, 1.27.5
- **Severity:** Not stated
- **Published:** 2026-12-08
- **Category:** JSON library

## Details

`encoding/json` always decodes with `ReportErrorsWithLegacySemantics(true)`. In that mode, malicious input makes the decoder build large numbers of error values that are never used, so CPU and memory grow far beyond the input size. Go issue 83251. Credit: Anthropic and Ada Logics.

## Checking another library

**Probe:** Decode many invalid elements into typed destinations that produce conversion errors, with legacy error semantics enabled; compare the v2 mode with that option disabled.

**Expected result:** Error construction and retention stay bounded relative to input and the reported errors. Successful-input benchmarks and untyped Value-like decoding may miss the failing conversion path.

## Sources

- https://www.openwall.com/lists/oss-security/2026/12/08/7
- https://nvd.nist.gov/vuln/detail/CVE-2026-97050
- https://pkg.go.dev/vuln/GO-2026-7038
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/97xxx/CVE-2026-97050.json
