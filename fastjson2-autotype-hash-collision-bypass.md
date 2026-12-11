# fastjson2: AutoType allowlist bypass through FNV-1a hash collisions

- **Library:** fastjson2
- **Ecosystem:** Java
- **IDs:** None assigned
- **Class:** Weak hash / deserialization
- **Affected:** Before 2.0.63
- **Fixed:** 2.0.63 (and hardening in fastjson 1.2.84)
- **Severity:** Not scored
- **Published:** 2026-07-27
- **Category:** JSON library

## Details

The AutoType allowlist matched class names by FNV-1a hash without comparing the actual name after a hit, so constructed collisions pass the check. Made public about six days after the fastjson 1.x advisory and fixed on 2026-07-29. Only source found is the vonng blog; no CVE seen.

## Sources

- https://blog.vonng.com/en/cloud/fastjson-boom/
