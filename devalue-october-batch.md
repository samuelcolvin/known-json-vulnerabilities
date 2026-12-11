# devalue: Six GHSA-only advisories fixed in 5.9.3

- **Library:** devalue
- **Ecosystem:** JavaScript
- **IDs:** GHSA-hx4r-w6wj-j8fg, GHSA-mcm9-63f2-9j32, GHSA-wf3x-273g-mvxv, GHSA-r9w8-h9r3-54w4, GHSA-x5rw-q4pp-hg5g, GHSA-4q55-j62x-fr9h
- **Class:** CPU/memory amplification, unhandled rejection, own-property hardening
- **Affected:** < 5.9.3
- **Fixed:** 5.9.3
- **Severity:** Low-impact or constrained cases; see individual advisories
- **Published:** 2026-10-01
- **Category:** JSON-adjacent (query, schema, superset or binary format)

## Details

These are six separate mechanisms, not six equivalent parse-time vulnerabilities. All are fixed in 5.9.3.

| Advisory | Trigger and distinction |
| --- | --- |
| [GHSA-hx4r-w6wj-j8fg](https://github.com/advisories/GHSA-hx4r-w6wj-j8fg) | `uneval` does work proportional to sparse-array length. Creating an attacker-influenced sparse array on the server is a substantial precondition. |
| [GHSA-mcm9-63f2-9j32](https://github.com/advisories/GHSA-mcm9-63f2-9j32) | Repeated primitive strings can expand quadratically when parsed data is passed to `uneval`. |
| [GHSA-wf3x-273g-mvxv](https://github.com/advisories/GHSA-wf3x-273g-mvxv) | Evaluating generated sparse-array code allocates by declared length; the resource failure happens in the consumer. Affected from 1.0.0. |
| [GHSA-r9w8-h9r3-54w4](https://github.com/advisories/GHSA-r9w8-h9r3-54w4) | A malformed custom ArrayBuffer reviver bypasses typed-array allocation validation. This is not the default reviver path. |
| [GHSA-x5rw-q4pp-hg5g](https://github.com/advisories/GHSA-x5rw-q4pp-hg5g) | In `stringifyAsync` (introduced in 5.8.0), a later promise can reject while an earlier one is pending, leaving an internal unhandled rejection even if the returned promise is caught. |
| [GHSA-4q55-j62x-fr9h](https://github.com/advisories/GHSA-4q55-j62x-fr9h) | Property-key coercion can bypass the own-`__proto__` rejection for null-prototype objects. The own property alone does not pollute a prototype. |

The maintainer describes several as difficult to exploit or primarily application mistakes. Keep serialization, evaluation and application callbacks separate when assessing reachability.

## Checking another library

**Probe:** For each row above, test the named stage: uneval time, repeated-string output size, evaluated sparse output memory, custom-reviver type checks, out-of-order promise rejection, and coerced null-prototype keys.

**Expected result:** No unbounded expansion or unhandled rejection escapes the returned promise. Inspect own properties and prototype identity independently. Passing one parse test does not cover the other five mechanisms.

## Sources

- https://github.com/advisories/GHSA-hx4r-w6wj-j8fg
- https://github.com/advisories/GHSA-mcm9-63f2-9j32
- https://github.com/advisories/GHSA-wf3x-273g-mvxv
- https://github.com/advisories/GHSA-r9w8-h9r3-54w4
- https://github.com/advisories/GHSA-x5rw-q4pp-hg5g
- https://github.com/advisories/GHSA-4q55-j62x-fr9h
