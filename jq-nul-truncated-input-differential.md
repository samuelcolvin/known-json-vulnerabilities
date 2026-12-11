# jq / libjq: Input truncated at an embedded NUL

- **Library:** jq / libjq
- **Ecosystem:** C
- **IDs:** CVE-2026-33948, GHSA-32cx-cvvh-2wj9
- **Class:** Parser differential
- **Affected:** ≤ 1.8.1
- **Fixed:** 1.8.2 (per GHSA/NVD data)
- **Severity:** Medium, CVSS 5.3
- **Published:** 2026-04-14
- **Category:** JSON library

## Details

The CLI stops reading input at an embedded NUL byte, so only the prefix is parsed and validated. Another parser reading the same bytes sees different content.

## Checking another library

**Probe:** Feed a valid JSON prefix followed by a literal NUL and trailing bytes through stdin and files; compare counted-buffer parsing and the downstream consumer.

**Expected result:** Validation covers the whole intended input. Strict consumers should reject the raw NUL; a consumer that also rejects it is not evidence of an exploitable interpretation mismatch.

## Sources

- https://seclists.org/oss-sec/2026/q2/141
- https://nvd.nist.gov/vuln/detail/CVE-2026-33948
- https://github.com/advisories/GHSA-32cx-cvvh-2wj9
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/33xxx/CVE-2026-33948.json
