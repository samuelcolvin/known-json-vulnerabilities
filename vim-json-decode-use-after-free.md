# Vim JSON decoder: Use-after-free in json_decode_item() during channel reads

- **Library:** Vim JSON decoder
- **Ecosystem:** C
- **IDs:** GHSA-69ch-22ch-r887
- **Class:** Use after free / OOB read
- **Affected:** 9.2.0511 to < 9.2.0844
- **Fixed:** 9.2.0844
- **Severity:** Medium (vendor); no CVSS stated
- **Published:** 2026-07-24
- **Category:** JSON parser embedded in another project

## Details

During channel JSON decoding, a refill replaces and frees the buffer while the surrounding item keeps an old pointer. If string decoding subsequently fails, diagnostic formatting uses that pointer. Reachability requires channel input split across reads and a failure after refill. Freed bytes normally appear only in enabled channel logs, not in a reply to the peer.

## Checking another library

**Probe:** Split a string across channel reads so refill replaces the buffer, then introduce an invalid escape and trigger diagnostic formatting.

**Expected result:** Positions are stable offsets or refreshed pointers after refill. Inspect channel logs and memory instrumentation; the disclosed path does not normally return freed bytes to the peer.

## Sources

- https://www.openwall.com/lists/oss-security/2026/07/24/28
- https://github.com/advisories/GHSA-69ch-22ch-r887
