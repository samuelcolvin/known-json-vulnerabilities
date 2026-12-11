# Various (upb, gjson, ruby/json): Duplicate-key parser differentials reported as issues

- **Library:** Various (upb, gjson, ruby/json)
- **Ecosystem:** Various
- **IDs:** None assigned
- **Class:** Parser differential
- **Affected:** See details
- **Fixed:** See details
- **Severity:** Not scored
- **Published:** 2026
- **Category:** JSON-adjacent (query, schema, superset or binary format)

## Details

Issues found by search but not deeply verified:

- protobuf upb issue #28632: the upb JSON decoder keeps the first duplicate `@type` key, while most parsers keep the last.
- gjson issue #393: `ForEach` and `Get` disagree on duplicate keys.
- ruby/json issue #1154: duplicate-key detection is bypassed by keys that only collide after UTF-8 transcoding.
- LiteLLM issue #53556 (an application, not a library): a duplicate `user_role` key escalates a user to proxy_admin, showing the real-world impact of this class.

## Sources

- Found through the sources listed in the README; no direct link recorded.
