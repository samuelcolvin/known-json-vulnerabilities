# Power Grid Model JSON reader: SAX visitor allocates buffers at every nesting level

- **Library:** Power Grid Model JSON reader
- **Ecosystem:** C++ / Python
- **IDs:** CVE-2026-76912, GHSA-jch4-ggwc-h4q5
- **Class:** Nesting-driven heap amplification / DoS
- **Affected:** 1.6.0 to < 1.13.111
- **Fixed:** 1.13.111
- **Severity:** Moderate (vendor)
- **Published:** 2026-07-21 (repository advisory)
- **Category:** JSON parser embedded in another project

## Details

`json_deserialize()` uses nlohmann’s SAX parser with a visitor that allocates another buffer for each nested container. Without a depth cap, modest input can consume much more heap than its byte length. The flaw is in the surrounding visitor’s allocation policy, not a claim that SAX parsing is inherently recursive or that all nlohmann/json users are affected.

## Checking another library

Feed increasingly nested arrays and objects through the complete visitor, measuring allocation per container as well as parser stack use. Expect a limit checked before the next visitor allocation. Test early EOF and rejected input too, ensuring all accumulated buffers are released. An iterative parser still needs memory budgets in its consumers.

## Sources

- https://github.com/PowerGridModel/power-grid-model/security/advisories/GHSA-jch4-ggwc-h4q5
- https://www.shielder.com/it/blog/2026/10/power-grid-model-security-audit/
