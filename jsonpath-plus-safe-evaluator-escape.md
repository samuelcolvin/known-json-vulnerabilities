# jsonpath-plus: Nested filters escape the safe evaluator

- **Library:** jsonpath-plus
- **Ecosystem:** JavaScript
- **IDs:** CVE-2026-135499
- **Class:** Evaluator sandbox escape / code execution
- **Affected:** Before 11.0.1
- **Fixed:** 11.0.1
- **Severity:** Critical, CVSS 3.1 9.8 / v4 9.3
- **Published:** 2026-09-25 (public fix); CVE 2026-12-09
- **Category:** JSON-adjacent (query, schema, superset or binary format)

## Details

An attacker-controlled JSONPath expression can reach host constructors through a nested filter despite the default safe evaluator. The nested-filter branch reads `obj[prop]` without the member-access guard used by SafeEval, exposing real host constructors. The CVE describes chaining constructor access, property descriptors and a native RegExp matching hook into JavaScript execution; the public fix also demonstrates global prototype modification. This requires control of the expression, not merely a JSON value matched by a trusted fixed path. The fix is in 11.0.1.

## Checking another library

Use harmless sentinel callbacks to check that nested filters enforce the same property-access restrictions as top-level filters. Include computed property names, inherited members, descriptors and native coercion/matching hooks. No expression should expose a host function or invoke the sentinel outside the allowed evaluator operations. Test the documented non-evaluating mode separately; a “safe” option name is not evidence of isolation.

## Sources

- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/135xxx/CVE-2026-135499.json
- https://github.com/JSONPath-Plus/JSONPath/pull/278
- https://github.com/JSONPath-Plus/JSONPath/releases/tag/v11.0.1
