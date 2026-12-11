# flatted: __proto__ index leads to prototype pollution

- **Library:** flatted
- **Ecosystem:** JavaScript
- **IDs:** CVE-2026-33228, GHSA-rf6f-7fwh-wjgh
- **Class:** Prototype-reference exposure / downstream prototype pollution
- **Affected:** ≤ 3.4.1
- **Fixed:** 3.4.2
- **Severity:** Critical, CVSS 9.8 (v4 8.9)
- **Published:** 2026-03-19
- **Category:** JSON library

## Details

`parse` uses an unvalidated string as an index into its internal array. The index `__proto__` resolves through inheritance to `Array.prototype`, which can be returned as a value in the revived result. Parsing exposes a live global-prototype reference; a later application write through that reference causes pollution. This is not a direct write to `Object.prototype` during parsing.

## Checking another library

**Probe:** Supply non-numeric reference indices, especially __proto__, in the flatted wire format. Compare revived object identities with Array.prototype and perform a harmless write in an isolated realm.

**Expected result:** Reference indices resolve only to valid own array entries. The result must never expose a live global prototype; ordinary object fields named __proto__ are a different path.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-33228
- https://github.com/advisories/GHSA-rf6f-7fwh-wjgh
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/33xxx/CVE-2026-33228.json
