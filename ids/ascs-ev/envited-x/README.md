# ENVITED-X Simulation Asset Ontologies

ENVITED-X ontologies for describing simulation assets in the automotive domain.

## Homepage

- https://envited-x.net/

## Documentation

Refer to the documentation site for the current ontology catalog, version details, and downloadable artifacts:

- https://ascs-ev.github.io/ontology-management-base/ontologies/

## URL Patterns

- `https://w3id.org/ascs-ev/envited-x/{ontology}/v{version}/` - Ontology namespace (for prefix)
- `https://w3id.org/ascs-ev/envited-x/{ontology}/v{version}` - Ontology IRI (for owl:Ontology)
- `https://w3id.org/ascs-ev/envited-x/{ontology}/v{version}/shapes` - SHACL shapes (also accepts `/shapes/vocabulary` for merged vocabulary shapes)
- `https://w3id.org/ascs-ev/envited-x/{ontology}/v{version}/context` - JSON-LD context
- `https://w3id.org/ascs-ev/envited-x/{ontology}/v{version}/schema` - JSON Schema

`{version}` is a major version (`v6`) or a SemVer version (`v1.1.0-alpha`, `v2.0.0-alpha`). Browser HTML requests for `openlabel/v2*` redirect to `ontologies/classes/openlabel-v2/`.

## Resolution

W3ID IRIs resolve to static files published on GitHub Pages. Use the documentation site for the full catalog and links to each published file.

## GitHub Repository

- https://github.com/ASCS-eV/ontology-management-base

## Contacts

- Carlo van Driesten (GitHub: [@jdsika](https://github.com/jdsika))
