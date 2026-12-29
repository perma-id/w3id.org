# /dpp-manifest/

Permanent identifiers of DPP Manifest, the signed list of every
version of a digital product passport, with a rule for which version
applied on a date.

`https://w3id.org/dpp-manifest/` redirects to
<https://transpareo.github.io/dpp-manifest/>, the GitHub Pages of the
repository <https://github.com/transpareo/dpp-manifest>, where the
specification, the JSON-LD context and the JSON Schema are
maintained.

| Identifier | Answers with |
| --- | --- |
| `https://w3id.org/dpp-manifest/` | the project page |
| `https://w3id.org/dpp-manifest/v1` | the JSON-LD context for a JSON-LD or JSON client, the specification for every other client |
| `https://w3id.org/dpp-manifest/v1/schema.json` | the JSON Schema |
| `https://w3id.org/dpp-manifest/ext/` and `ext/<name>/v<n>` | the extensions the specification defines |

The identifiers are names. Implementations ship the context and the
schema and never fetch them; the specification prints the SHA-384
digest of every published file, and a published file never changes.

The source of this entry is the folder `w3id/dpp-manifest/` of the
repository, where a change is made and tested first.

## Contacts

- Transpareo AG, owner
  - GitHub organisation: [@transpareo](https://github.com/transpareo)
  - Issues: <https://github.com/transpareo/dpp-manifest/issues>
- Maintainer
  - GitHub: [@punkrats](https://github.com/punkrats)
