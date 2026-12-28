# /oiml/

Permanent identifiers for the **Organisation Internationale de Métrologie
Légale (OIML)** — the International Organization of Legal Metrology — and the
**OIML SMART** programme for machine-actionable standards.

## Identifiers

| Identifier | Redirects to | Code |
|---|---|---|
| `https://w3id.org/oiml` | https://www.oiml.org | 302 |
| `https://w3id.org/oiml/smart` | https://www.oimlsmart.org | 302 |
| `https://w3id.org/oiml/vocab` | https://vocab.oimlsmart.org/vocab/ (OIML Vocabulary register service) | 302 |
| `https://w3id.org/oiml/ontologies/core/` | OIML Core Ontology | 303 |
| `https://w3id.org/oiml/ontologies/r60/` | OIML R 60 Domain Ontology | 303 |
| `https://w3id.org/oiml/taxonomies/publication-type/` | OIML Publication Type Taxonomy | 303 |

## Content negotiation

Ontology and taxonomy IRIs respond with 303 redirects based on the `Accept`
header:

- RDF media types (`text/turtle`, `application/rdf+xml`, `application/ld+json`,
  `application/n-triples`) → the Turtle serialization, e.g.
  `https://www.oimlsmart.org/ontologies/oiml.ttl`
- Anything else (e.g. browsers) → the human-readable ontology browser at
  `https://www.oimlsmart.org/ontology/`, with term-level deep links such as
  `https://www.oimlsmart.org/ontology/oiml-Standard/`

Terms of the IEC/ISO SMART Core Ontology
(`https://w3id.org/standards/smart/...`) are administered separately by the
IEC/ISO SMART Single Delivery Unit under [`/standards/`](../standards/).

Per-standard instance-data namespaces (e.g. `https://w3id.org/oiml/r60/...`
for OIML R 60 requirements and tests) are reserved and currently redirect to
the OIML home page.

## Contacts

This space is administered by:

- Ronald Tse, ronald.tse@ribose.com, GitHub: [ronaldtse](https://github.com/ronaldtse)
- OIML SMART programme: https://www.oimlsmart.org
