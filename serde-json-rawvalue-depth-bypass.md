# serde_json: RawValue private key bypasses the nesting-depth limit

- **Library:** serde_json
- **Ecosystem:** Rust
- **IDs:** RUSTSEC-2026-0650
- **Class:** Stack overflow / DoS
- **Affected:** 1.0.29 to < 1.0.157
- **Fixed:** 1.0.157
- **Severity:** No CVSS
- **Published:** 2026-12-07
- **Category:** JSON library

## Details

Input using the `"$serde_json::private::RawValue"` key gets around the 128-level recursion limit when parsing into `serde_json::Value`, so deeply nested input overflows the stack.

## Checking another library

**Probe:** Nest private RawValue-tagged strings whose contents each contain near-limit JSON, then parse into Value with the relevant feature configuration recorded.

**Expected result:** Depth/work accounting spans nested internal deserialization rather than restarting per embedded raw value. Ordinary syntactic nesting tests may not exercise this representation.

## Sources

- https://rustsec.org/advisories/RUSTSEC-2026-0650.html
