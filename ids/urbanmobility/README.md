# /urbanmobility/

Permanent identifiers for the Urban-Mobility-Ontology, an OWL ontology for
urban mobility and public transport with a focus on Demand-Responsive
Transport (DRT).

`https://w3id.org/urbanmobility/` redirects to
<https://nourelhoudaelgadi.github.io/UrbanMobility-Ontology/>.

- Documentation: <https://nourelhoudaelgadi.github.io/UrbanMobility-Ontology/>
- Source: <https://github.com/NourelhoudaElGadi/UrbanMobility-Ontology>

## Identifiers

| IRI | Module |
| --- | --- |
| `https://w3id.org/urbanmobility/drt` | DRT core |
| `https://w3id.org/urbanmobility/gtfs` | GTFS service |
| `https://w3id.org/urbanmobility/infrastructure` | Urban infrastructure |
| `https://w3id.org/urbanmobility/event` | Events and impacts |

Terms are hash IRIs, for example
`https://w3id.org/urbanmobility/drt#Reservation`. The version IRIs of the
current release, for example `https://w3id.org/urbanmobility/drt/1.1.0`, are
redirected like the module IRIs.

## Redirections

Targets are relative to
<https://nourelhoudaelgadi.github.io/UrbanMobility-Ontology/>.

| Request | Status | Target |
| --- | --- | --- |
| `/urbanmobility/` | 302 | home page of the documentation |
| module or version IRI with `Accept: text/turtle` | 303 | `ontology/<module>.ttl` |
| module or version IRI with `Accept: application/rdf+xml` | 303 | `ontology/<module>.rdf` |
| module or version IRI without an `Accept` header (for example Owlready2) | 303 | `ontology/<module>.rdf` |
| module or version IRI, any other request (browser, `*/*`) | 303 | `<module>.html` |
| `/urbanmobility/<module>.ttl` or `/urbanmobility/<module>.rdf` | 302 | `ontology/<module>.ttl` or `ontology/<module>.rdf` |

## Contacts

- Nourelhouda El Gadi (maintainer)
  - GitHub: [@NourelhoudaElGadi](https://github.com/NourelhoudaElGadi)
  - ORCID: <https://orcid.org/0009-0000-4334-4557>

- Esma Talhi
  - ORCID: <https://orcid.org/0000-0002-7792-8953>

- Alain Bouju
  - ORCID: <https://orcid.org/0000-0002-1599-9326>
