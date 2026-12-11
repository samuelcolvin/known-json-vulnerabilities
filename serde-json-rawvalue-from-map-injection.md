# serde_json: RawValue deserialized from a Map skips validation

- **Library:** serde_json
- **Ecosystem:** Rust
- **IDs:** RUSTSEC-2026-0649
- **Class:** Missing validation / JSON injection
- **Affected:** 1.0.131 to < 1.0.157
- **Fixed:** 1.0.157
- **Severity:** No CVSS
- **Published:** 2026-12-07
- **Category:** JSON library

## Details

Deserializing a `RawValue` from a `Map<String, Value>` holding untrusted data does not check that the content is a single JSON value. It can contain commas or newlines, which lets an attacker inject structure when the `RawValue` is embedded in larger JSON output. Upstream issue serde-rs/json#1382.

## Sources

- https://rustsec.org/advisories/RUSTSEC-2026-0649.html
