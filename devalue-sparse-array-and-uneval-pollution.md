# devalue: Sparse-array amplification; uneval prototype pollution

- **Library:** devalue
- **Ecosystem:** JavaScript
- **IDs:** GHSA-33hq-fvwr-56pm, GHSA-8qm3-746x-r74r
- **Class:** DoS / prototype pollution
- **Affected:** ≤ 5.6.2
- **Fixed:** 5.6.3
- **Severity:** Low
- **Published:** 2026-02-19
- **Category:** JSON-adjacent (query, schema, superset or binary format)

## Details

Two different paths were fixed in 5.6.3. GHSA-33hq-fvwr-56pm concerns CPU/memory amplification while `uneval` or `stringify` serializes an in-memory sparse array. An attacker needs a way to create that sparse structure; ordinary JSON has no holes. GHSA-8qm3-746x-r74r concerns generated `uneval` code that creates an object with the wrong prototype when later evaluated. It does not establish direct global-prototype pollution by `parse`.

## Checking another library

**Probe:** For the sparse-array issue, benchmark stringify and uneval on in-memory arrays with fixed populated entries and increasing length. Separately evaluate generated prototype-sensitive object literals in a test realm.

**Expected result:** Both serialization cost and reconstructed prototype match the contract. Creating sparse objects on the server and evaluating generated code are separate reachability requirements.

## Sources

- https://github.com/advisories/GHSA-33hq-fvwr-56pm
- https://github.com/advisories/GHSA-8qm3-746x-r74r
