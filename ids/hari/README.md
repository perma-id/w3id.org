# /hari/

Permanent identifiers for the `.hari` open file format for verifiable, signed
history across 20 vocabularies and 165 fact kinds.

`https://w3id.org/hari/` redirects to <https://hari.wiki/>.

- Versioned predicate-type IRIs (`https://w3id.org/hari/<vocab>/<kind>/v0.1`)
  and the record schema (`https://w3id.org/hari/record/v0.1`) negotiate on
  `Accept`:
  - `text/html` (browsers) → human-readable reference page on `hari.wiki/reference/...`
  - `text/markdown` → raw Markdown reference on `hari.wiki/reference/...`
  - `application/schema+json`, `application/json`, `*/*`, no `Accept` header, or
    `.json` suffix → JSON Schema Draft 2020-12 on `hari.wiki/schema/...`
- Namespace root (`https://w3id.org/hari/`) returns <https://hari.wiki/> for
  browsers and by default, `vocabularies.json` for `application/json`, and
  `llms.txt` for `text/markdown`.

- Documentation: <https://hari.wiki/>
- Specification repository: <https://github.com/zoptiks/hari>

## Contacts

- Zoptiks LLC
  - GitHub: [@zoptiks](https://github.com/zoptiks)
