# fastjson: Gadget-free pre-auth RCE via checkAutoType resource probing

- **Library:** fastjson
- **Ecosystem:** Java
- **IDs:** CVE-2026-16723, GHSA-crf3-v9rr-v7hj
- **Class:** Deserialization / RCE
- **Affected:** 1.2.68 to 1.2.83
- **Fixed:** 1.2.84
- **Severity:** Critical, CVSS 9.0, exploited in the wild
- **Published:** 2026-07-21
- **Category:** JSON library

## Details

`checkAutoType` probes for a class resource using an attacker-controlled type name. Inside a Spring Boot fat jar the class loader follows a nested URL and loads remote code. It works with default settings (AutoType and SafeMode both off) and needs no gadget class, only a target class with an `Object` or `Map` field. 1.2.83 had been treated as the safe release for years. fastjson2 is not affected by this bug.

## Checking another library

**Probe:** Exercise type resolution inside the real executable-jar class loader using harmless instrumented resource/class loaders and a model with Object/Map fields. Compare with a plain classpath.

**Expected result:** Rejected type names must not cause attacker-directed resource loading or network activity before rejection. Test the documented default configuration, not only explicit AutoType enablement.

## Sources

- https://blog.vonng.com/en/cloud/fastjson-boom/
- https://fearsoff.org/research/fastjson-1-2-83-rce
- https://advisories.gitlab.com/maven/com.alibaba/fastjson/CVE-2026-16723/
- https://news.ycombinator.com/item?id=49063234
- https://nvd.nist.gov/vuln/detail/CVE-2026-16723
- https://github.com/advisories/GHSA-crf3-v9rr-v7hj
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/16xxx/CVE-2026-16723.json
