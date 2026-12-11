# RabbitMQ Java client JSONReader: Hang or heap exhaustion on truncated input

- **Library:** RabbitMQ Java client JSONReader
- **Ecosystem:** Java
- **IDs:** CVE-2026-106121
- **Class:** Resource exhaustion / DoS
- **Affected:** < 5.37.0
- **Fixed:** 5.37.0
- **Severity:** High, CVSS 7.5
- **Published:** 2026-10-06
- **Category:** JSON parser embedded in another project

## Details

`JSONReader.read()` fails to recognize `CharacterIterator.DONE` inside a string or line comment. An unfinished string keeps appending the end marker until memory runs out; a line comment without a newline loops without progress. The default JSON-RPC mapper reaches this parser for server messages and client replies; ordinary AMQP transport alone does not establish reachability.

## Checking another library

**Probe:** Call the JSON-RPC reader on an unterminated quoted string and a line comment ending at EOF, then repeat with chunked/truncated input.

**Expected result:** EOF exits every scanner: no appending end markers and no zero-progress loops. Confirm the application uses JSON-RPC mapping rather than assuming every RabbitMQ message invokes this parser.

## Sources

- https://nvd.nist.gov/vuln/detail/CVE-2026-106121
- https://github.com/CVEProject/cvelistV5/blob/main/cves/2026/106xxx/CVE-2026-106121.json
