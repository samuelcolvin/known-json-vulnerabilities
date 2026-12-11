# cJSON: 30 further memory-safety and correctness bugs without CVEs

- **Library:** cJSON
- **Ecosystem:** C
- **IDs:** None assigned
- **Class:** Use after free, double free, integer overflow, data race, others
- **Affected:** ≤ 1.7.19
- **Fixed:** No upstream release
- **Severity:** Not scored
- **Published:** 2026-07-25
- **Category:** JSON library

## Details

Joshua Rogers' post "33 Vulnerabilities in cJSON" reported 33 bugs, of which three received CVEs (CVE-2026-67215, -67216, -67217). The rest include:

- use-after-free and double free in `overwrite_item`, `cJSONUtils_ApplyPatches`, `merge_patch` and `cJSON_ReplaceItemViaPointer`
- integer overflow in the JSON Pointer array-index decoder
- `cJSON_Minify` corrupting data
- invalid `\u` escapes accepted as NUL
- a data race on `global_error`

Upstream development has been mostly stalled for about four years and no fixed release exists.

## Sources

- https://joshua.hu/cjson-json-parser-cve-vulnerabilities
- https://www.openwall.com/lists/oss-security/2026/07/30/22
- https://news.ycombinator.com/item?id=49061790
