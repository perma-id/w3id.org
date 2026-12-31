# Paraska archival records

The identifier root `https://w3id.org/teka-data/` redirects to the Paraska search site.

A record identifier has the form `/{archive}/recordsets/{id}` under this root. `FOND-`, `INV-` and `FILE-` identify fonds, inventories and files. Each record URI redirects with HTTP 303 to its HTML card or to a description of that record from the public RDF graph.

Use `Accept: text/turtle`, `application/ld+json` or `application/rdf+xml` to request RDF. Requests without a supported RDF media type go to HTML. If a client accepts several supported RDF formats, the rules prefer Turtle, then JSON-LD, then RDF/XML.

Example identifier `https://w3id.org/teka-data/tsdavo/recordsets/FOND-21912`.

Collection identifiers use `/collections/COLL-{number}`, without an archive segment. For example, `https://w3id.org/teka-data/collections/COLL-1` redirects with HTTP 303 to the collection's HTML page in Paraska. Collection identifiers do not offer RDF content negotiation; access to the destination follows the site's collection access policy.

## Protected collection resources

Descriptions (`/{archive}/descriptions/DOC-{n}` and `REC-{n}`), copies (`/{archive}/instantiations/INST-{n}`), and documents (`/{archive}/recordsets/FILE-{n}-d{n}`) redirect with HTTP 303 to protected Paraska destinations. Browser requests go to HTML; machine requests negotiate Turtle, N-Triples, JSON-LD or RDF/XML at the protected RDF endpoint. Authentication and collection permissions are checked by Paraska; private RDF is never redirected to the public endpoint. RDF/XML is currently unsupported and returns 406 at the destination. Existing recordset and collection rules are unchanged.

## Maintainers

- Roman Ravve (GitHub [@ravve](https://github.com/ravve))
- Illia (GitHub [@hryhorillia](https://github.com/hryhorillia))
