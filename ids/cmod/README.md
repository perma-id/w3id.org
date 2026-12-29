# cMod – Chronological Model Ontology Suite

Persistent identifiers for the cMod ontology modules **OCP**, **OCCP**, **OULD**, and **AMO**, plus the suite catalogue.

## Content negotiation

Requests to `https://w3id.org/cmod/…` are handled by `ids/cmod/.htaccess` in [perma-id/w3id.org](https://github.com/perma-id/w3id.org). Rules use the HTTP `Accept` header and redirect (303) to RDF serializations or HTML documentation on **GitHub Pages** (default branch, repository root).

| IRI (examples) | Typical `Accept` | GitHub Pages target |
|---|---|---|
| `https://w3id.org/cmod/` | `text/html` | [cMod/docs/index.html](https://digitalizeme.github.io/cMod/docs/index.html) |
| `https://w3id.org/cmod/` | `text/turtle` | [cMod/catalog.ttl](https://digitalizeme.github.io/cMod/catalog.ttl) |
| `https://w3id.org/cmod/ocp` (also `/1.0`, trailing slash) | RDF types | [OCP/docs/ontology.*](https://digitalizeme.github.io/OCP/docs/) |
| `https://w3id.org/cmod/occp` | RDF / HTML | [OCCP/docs/](https://digitalizeme.github.io/OCCP/docs/) |
| `https://w3id.org/cmod/ould` | RDF / HTML | [OULD/docs/](https://digitalizeme.github.io/OULD/docs/) |
| `https://w3id.org/cmod/amo` | RDF / HTML | [AMO/docs/](https://digitalizeme.github.io/AMO/docs/) |
| `https://w3id.org/cmod/{module}/shapes` (and `/1.0`) | `text/html` | `{Module}/docs/shapes/index.html` |
| shapes IRIs | RDF `Accept` | `{Module}/SHACL/*_SHACL-Shapes.ttl` |
| `https://w3id.org/cmod/agent/albrecht-vaatz` | any | [ORCID](https://orcid.org/0009-0008-9255-2107) |
| `https://w3id.org/cmod/{ocp,occp,ould,amo}/distribution/ttl` | any | `{Module}/TBOX/{Module}_TBOX.ttl` |
| `https://w3id.org/cmod/OCCP_Alignments` | HTML and Turtle | [OCCP/Alignments/index.html](https://digitalizeme.github.io/OCCP/Alignments/index.html) (fragments are not sent to the server; the landing page links both Turtle alignments) |

Module landing pages: [OCP](https://digitalizeme.github.io/OCP/), [OCCP](https://digitalizeme.github.io/OCCP/), [OULD](https://digitalizeme.github.io/OULD/), [AMO](https://digitalizeme.github.io/AMO/), suite [cMod](https://digitalizeme.github.io/cMod/).

Source trees for Pages live in the public GitHub repositories under the `DigitalizeMe` organisation (full publication packages, not flat root TTL files).

## Identifier list

- Suite: https://w3id.org/cmod/
- OCP: https://w3id.org/cmod/ocp
- OCCP: https://w3id.org/cmod/occp
- OULD: https://w3id.org/cmod/ould
- AMO: https://w3id.org/cmod/amo

Related publications:

- https://doi.org/10.17868/strath.00093261
- https://doi.org/10.35490/ec3.2025.330

## Administration

This space is administered by:

- Albrecht Vaatz
- ORCID: https://orcid.org/0009-0008-9255-2107
- GitHub username: DigitalizeMe
- Email: albrecht.vaatz@mailbox.tu-dresden.de

Suite repository: https://github.com/DigitalizeMe/cMod
