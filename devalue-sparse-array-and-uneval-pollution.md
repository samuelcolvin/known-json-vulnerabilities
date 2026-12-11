# devalue: Sparse-array amplification; uneval prototype pollution

- **Library:** devalue
- **Ecosystem:** JavaScript
- **IDs:** GHSA-33hq-fvwr-56pm, GHSA-8qm3-746x-r74r
- **Class:** DoS / prototype pollution
- **Affected:** ≤ 5.6.2
- **Fixed:** > 5.6.2
- **Severity:** Low
- **Published:** 2026-02-19
- **Category:** JSON-adjacent (query, schema, superset or binary format)

## Details

Two low-severity advisories: sparse arrays amplify memory use, and `uneval` output can pollute prototypes.

## Sources

- https://github.com/advisories/GHSA-33hq-fvwr-56pm
- https://github.com/advisories/GHSA-8qm3-746x-r74r
