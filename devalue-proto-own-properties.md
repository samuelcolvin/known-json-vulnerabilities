# devalue: __proto__ own properties

- **Library:** devalue
- **Ecosystem:** JavaScript
- **IDs:** GHSA-mwv9-gp5h-frr4
- **Class:** Own-property hardening / downstream prototype injection
- **Affected:** 4.0.0 to < 5.6.4
- **Fixed:** 5.6.4
- **Severity:** Low
- **Published:** 2026-03-12
- **Category:** JSON-adjacent (query, schema, superset or binary format)

## Details

`parse`/`unflatten` can produce an object with its own `__proto__` data property. That alone does not change any prototype and is also possible with ordinary `JSON.parse`. A later unsafe copy, such as assignment into a normal object, can invoke a prototype setter. The advisory describes defensive hardening of this downstream hazard.

## Checking another library

**Probe:** Parse a value with an own __proto__ property, inspect its property descriptor, then copy it through the application’s actual merge/assignment operation into a fresh target.

**Expected result:** Distinguish harmless own data from a later setter invocation. If the format promises to reject that property, test the rejection; otherwise the downstream copy must preserve it as data or reject it safely.

## Sources

- https://github.com/advisories/GHSA-mwv9-gp5h-frr4
