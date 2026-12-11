# flatted: __proto__ index leads to prototype pollution

- **Library:** flatted
- **Ecosystem:** JavaScript
- **IDs:** CVE-2026-33228, GHSA-rf6f-7fwh-wjgh
- **Class:** Prototype pollution
- **Affected:** ≤ 3.4.1
- **Fixed:** 3.4.2
- **Severity:** Critical, CVSS 9.8 (v4 8.9)
- **Published:** 2026-03-19
- **Category:** JSON library

## Details

A `__proto__` key in the flattened data is written through during revival, polluting `Object.prototype`.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-33228
- https://github.com/advisories/GHSA-rf6f-7fwh-wjgh
