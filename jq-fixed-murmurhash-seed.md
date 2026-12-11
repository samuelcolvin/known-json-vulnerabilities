# jq / libjq: Hardcoded MurmurHash3 seed allows hash flooding

- **Library:** jq / libjq
- **Ecosystem:** C
- **IDs:** CVE-2026-40164, GHSA-wwj8-gxm6-jc29
- **Class:** Hash collision DoS
- **Affected:** ≤ 1.8.1
- **Fixed:** 1.8.2 (per GHSA/NVD data)
- **Severity:** High, CVSS 7.5
- **Published:** 2026-04-14
- **Category:** JSON library

## Details

Object keys are hashed with MurmurHash3 using a fixed seed, so an attacker can precompute colliding keys and make object operations quadratic.

## Sources

- https://seclists.org/oss-sec/2026/q2/141
- https://nvd.nist.gov/vuln/detail/CVE-2026-40164
- https://github.com/advisories/GHSA-wwj8-gxm6-jc29
