# jackson-core: Document-length constraint bypass

- **Library:** jackson-core
- **Ecosystem:** Java
- **IDs:** GHSA-2m67-wjpj-xhg9
- **Class:** Resource exhaustion / DoS
- **Affected:** 3.0.0 to 3.1.0
- **Fixed:** 3.1.1
- **Severity:** High, CVSS 7.5
- **Published:** 2026-04-04
- **Category:** JSON library

## Details

Blocking parsers omit the final buffered bytes from document-length validation; async parsers similarly miss the final chunk when input ends. The reported DataInput path does not enforce the constraint at all. A complete oversized document can therefore pass even when a small `maxDocumentLength` is configured. The reviewed GHSA covers Jackson 3.0.0 through 3.1.0.

## Checking another library

**Probe:** Set the document cap below a small valid document’s size. Feed it in one buffer, several chunks with an oversized final chunk, Reader, byte-stream and DataInput forms; signal EOF explicitly.

**Expected result:** Every supported capped entry point rejects excess input, including its last buffered bytes. Record units and any documented unsupported constraint rather than assuming bytes and characters are interchangeable.

## Sources

- https://github.com/advisories/GHSA-2m67-wjpj-xhg9
