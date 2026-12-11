# serde_json: Non-UTF-8 error string when deserializing `HashMap<bool, _>`

- **Library:** serde_json
- **Ecosystem:** Rust
- **IDs:** RUSTSEC-2026-0659
- **Class:** Undefined behaviour (invalid str)
- **Affected:** from 1.0.105
- **Fixed:** 1.0.156 per OSV (verify)
- **Severity:** No CVSS
- **Published:** 2026-12-08
- **Category:** JSON library

## Details

Deserializing into `HashMap<bool, _>` with a non-ASCII key builds an error message that is not valid UTF-8, which is undefined behaviour in Rust. OSV lists 1.0.156 as fixed, which conflicts with the other two December advisories fixed in 1.0.157.

## Sources

- https://rustsec.org/advisories/RUSTSEC-2026-0659.html
