# orjson: key substitution through hash collisions in the `loads()` key cache

- **Library:** [orjson](https://github.com/ijl/orjson) (Python, Rust extension)
- **IDs:** CVE-2026-111182 (assigned by OpenAI's CNA), no GHSA
- **Class:** CWE-328 Use of Weak Hash, CWE-1025 Comparison Using Wrong Factors
- **Affected:** 2.0.10 through 3.13.0
- **Fixed:** Not fixed upstream as of 3.13.0. Trail of Bits recommends its `meteorjson` fork
- **Severity:** No CVSS published. Trail of Bits calls the orjson findings "critical"
- **Published:** 2026-12-10
- **Credit:** Trail of Bits (Alexis Challande, William Tan) and OpenAI (Predrag Gruevski)

- **Ecosystem:** Python
- **Category:** JSON library

## Details

`orjson.loads()` caches JSON object keys by their 64-bit hash. On a hash match it
reuses the cached Python string without comparing the key bytes. The cache persists
across calls, so it is shared by every request a process handles.

Code locations cited in the CVE record:

- 2.0.10: `src/decode.rs#L195-L216`
- 3.13.0: `src/deserialize/pyobject.rs#L6-L36` (commit `bd00937c`)

## Trigger

An attacker picks a key whose hash collides with a security-relevant key. In the
Trail of Bits example, `group:tkim2bobgfja6gmln7n` collides with `admin`:

```python
print(json.loads(payload))   # {'admin': False, 'group:tkim2bobgfja6gmln7n': True}
print(orjson.loads(payload)) # {'admin': True}
```

The collision also works across documents:

```python
orjson.loads(b'{"admin":false}')
print(orjson.loads(b'{"group:tkim2bobgfja6gmln7n":true}'))  # {'admin': True}
```

## Impact

An attacker can overwrite or hide fields in what the application reads, including
authorization fields. Signature checks over the raw bytes do not help: a signed JWT
payload can parse differently under orjson than under any other parser. The post
describes this as a path to privilege escalation. No exploitation in the wild was
reported.

## Mitigation

Switch to the stdlib `json` module or `pydantic_core`, or use the Trail of Bits
fork [meteorjson](https://github.com/trailofbits/meteorjson). Trail of Bits says it
will fix security bugs in meteorjson until 2027-05-31. Don't downgrade orjson:
older versions are affected too.

## Timeline

Trail of Bits found the issue on 2026-07-25 and emailed the maintainer on
2026-08-06. The maintainer replied once, on 2026-08-26, and did not confirm the
issues. Public disclosure followed on 2026-12-10, after a 2026-11-17 advisory
deadline passed with no reply. The orjson repository had turned off GitHub issues
and PRs before the disclosure.

## Checking another library

**Probe:** Inspect the cache hit path for full byte comparison. In a test build force hash collisions, then parse colliding keys in one document and across successive calls in both orders.

**Expected result:** Distinct keys remain distinct regardless of cache history. Changing or randomizing the hash does not replace exact equality; the published collision pair is implementation/version-specific.

## Sources

- https://blog.trailofbits.com/2026/12/10/unpatched-critical-vulnerabilities-in-orjson/
- https://cveawg.mitre.org/api/cve/CVE-2026-111182
- https://news.ycombinator.com/item?id=50837317
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/111xxx/CVE-2026-111182.json
