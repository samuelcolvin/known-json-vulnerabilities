# serialize-javascript: RCE via RegExp.flags / Date.toISOString

- **Library:** serialize-javascript
- **Ecosystem:** JavaScript
- **IDs:** GHSA-5c6j-r48x-rmvq
- **Class:** Code injection
- **Affected:** ≤ 7.0.2
- **Fixed:** 7.0.3
- **Severity:** High, CVSS 8.1
- **Published:** 2026-02-28
- **Category:** JSON-adjacent (query, schema, superset or binary format)

## Details

Attacker-controlled `RegExp.flags` or `Date.toISOString` values end up unescaped in the output, so evaluating the serialized code runs attacker code.

## Checking another library

**Probe:** Supply RegExp-like objects with controlled flags and Date-like objects with controlled toISOString results, then evaluate generated output only in a test realm with a harmless sentinel.

**Expected result:** Both generated arguments are escaped as data and cannot alter code structure. Serialization alone is not the execution step; the application must later evaluate/embed the output.

## Sources

- https://github.com/advisories/GHSA-5c6j-r48x-rmvq
