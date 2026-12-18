# /care2data

Persistent identifiers for the ontologies and vocabularies published by [Care2Data](https://care2data.com).

`https://w3id.org/care2data/<path>` redirects to `https://care2data.github.io/ns/<path>`.

| Path | Contents |
|---|---|
| `ctx/` | Terms of Care2Data's contextualisation registry: ISO/IEC 11179 metadata elements that extend the SOLICIT ontologies of the European Commission's Joint Research Centre. These identifiers are Care2Data's, not the JRC's. |

Under `ctx/`, an address without a file extension redirects (303) by the `Accept` header: `text/turtle` to the Turtle file, `application/rdf+xml` to the RDF/XML file, and anything else to the HTML page. Every other address redirects (302) to the same path.

## Maintainers

- Gopinath (Care2Data) - GitHub: [@GopinathC2D](https://github.com/GopinathC2D)
