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

## Checking another library

**Probe:** Inspect key hashing, seed lifetime and collision resolution. Use a controlled collision set or forced-collision test build to compare wide-object insertion cost with random keys.

**Expected result:** Adversarial collisions cannot cause unbounded quadratic work. This is performance degradation with exact key comparison, distinct from key substitution caused by treating hashes as identity.

## Sources

- https://seclists.org/oss-sec/2026/q2/141
- https://nvd.nist.gov/vuln/detail/CVE-2026-40164
- https://github.com/advisories/GHSA-wwj8-gxm6-jc29
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/40xxx/CVE-2026-40164.json
