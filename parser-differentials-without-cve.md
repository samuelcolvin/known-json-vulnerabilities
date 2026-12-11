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

These are public issue reports and integration hazards, not independently reproduced CVEs:

- [protobuf/upb #28632](https://github.com/protocolbuffers/protobuf/issues/28632): `google.protobuf.Any` decoding with `ignore_unknowns` uses the first reached duplicate `@type`. The maintainer explicitly moved the report out of the security channel and questions whether the behavior is a bug.
- [gjson #393](https://github.com/tidwall/gjson/issues/393): in the reported 1.19.0 test, `Get` uses the first member while `ForEach` yields all occurrences. A separate consumer may use the last. These API semantics are not automatically an authorization vulnerability.
- [ruby/json #1154](https://github.com/ruby/json/issues/1154): the report concerns **generation** in 3.0.0, 3.1.0 and 3.2.0. Different Ruby string encodings can become the same UTF-8 output key after duplicate detection has already run.

Duplicate-name behavior is not universally last-wins. The security question is whether validation, authorization and consumption agree on the same document. An unverified application anecdote has been removed from this library catalogue.

## Checking another library

**Probe:** Compare duplicate-key behavior across every parser, lookup API and downstream consumer using identical bytes. Also compare keys after escapes/transcoding and test generator duplicate guards.

**Expected result:** The application has one explicit duplicate policy at its trust boundary. First-wins, last-wins and all-occurrences APIs can be valid individually; a discrepancy needs a concrete security decision to become a vulnerability.

## Sources

- https://github.com/protocolbuffers/protobuf/issues/28632
- https://github.com/tidwall/gjson/issues/393
- https://github.com/ruby/json/issues/1154
