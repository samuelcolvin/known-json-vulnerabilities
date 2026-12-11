# ArduinoJson: Large negative exponents overrun the powers-of-ten table

- **Library:** ArduinoJson
- **Ecosystem:** C++
- **IDs:** Upstream issue #2220; no CVE identified
- **Class:** Out-of-bounds read / numeric conversion
- **Affected:** Since 5.11.1, before the branch-specific fixes (vendor)
- **Fixed:** 5.13.6, 6.21.6, 7.2.2, 7.3.2, 7.4.3
- **Severity:** Not scored
- **Published:** 2026-03-01 (public issue); vendor notice 2026-03-02
- **Category:** JSON library

## Details

String-to-number conversion can accumulate a large negative exponent from a long fractional part. The positive-exponent bound does not cover this direction, and `make_float()` indexes beyond its powers-of-ten table. The public reproducer parses a numeric string and explicitly converts it with `as<int>()`; successful JSON decoding alone is not a sufficient test. The vendor reports possible crashes and memory disclosure.

## Checking another library

Exercise both numeric tokens and numeric strings followed by each numeric accessor. Start with `0.` plus a growing run of zeros and a final `1`; vary explicit positive/negative exponents too. Check table indices and underflow handling in both float and double builds. The expected result is a documented conversion or bounded error without reading outside the table.

## Sources

- https://arduinojson.org/news/2026/03/02/security-update/
- https://github.com/bblanchon/ArduinoJson/issues/2220
