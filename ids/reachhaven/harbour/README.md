# Harbour Credentials Ontology

Harbour is a library and ontology for issuing and verifying W3C Verifiable Credentials with selective disclosure (SD-JWT-VC), designed for the Gaia-X ecosystem.

## Homepage

- <https://reachhaven.github.io/harbour-credentials/>

## Documentation

Refer to the documentation site for the schema reference and API docs:

- <https://reachhaven.github.io/harbour-credentials/reference/schemas/>

## URL Patterns

- `https://w3id.org/reachhaven/harbour/{domain}/{version}/` — Ontology namespace (for prefix)
- `https://w3id.org/reachhaven/harbour/{domain}/{version}` — Ontology IRI (for owl:Ontology)
- `https://w3id.org/reachhaven/harbour/{domain}/{version}/shapes` — SHACL shapes (`core` and `gx` only)
- `https://w3id.org/reachhaven/harbour/{domain}/{version}/context` — JSON-LD context

Domains: `core`, `gx`, `delegate`

`{version}` is either `v{major}` (for example `v1`), which follows the latest release
of that major version, or a full release version (for example `v1.1.0` or
`v2.0.0-rc.1`), whose files never change.

## Resolution

W3ID IRIs resolve to static files published on GitHub Pages via the release workflow.

## GitHub Repository

- <https://github.com/reachhaven/harbour-credentials>

## Contacts

- Carlo van Driesten (GitHub: [@jdsika](https://github.com/jdsika))
