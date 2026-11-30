# LiGre - Lemma Bank for Ancient Greek

Persistent identifiers for [LiGre](https://github.com/ligre-lod), a Linked Open
Data lemma bank for Ancient Greek modelled with OntoLex-Lemon and the
[LiLa](https://lila-erc.eu/) ontology, developed at Ghent University.

The identifier root redirects (302) to the project page. Other requests under
`https://w3id.org/ligre/` are redirected (303) by what the client asks for:

- browsers (HTML) asking for a resource under `data/` go to its page in the
  [LiGre query interface](https://ligre-lod.github.io/query-interface/);
- all other requests (Turtle, RDF/XML, JSON-LD, ...) go, with their path
  preserved, to `https://ligre.ugent.be/`, which negotiates the RDF format.

For example:

- `https://w3id.org/ligre/` -> `https://ligre-lod.github.io/`
- `https://w3id.org/ligre/data/id/lemma/8`, in a browser ->
  `https://ligre-lod.github.io/query-interface/?iri=https://w3id.org/ligre/data/id/lemma/8`
- `https://w3id.org/ligre/data/id/lemma/8`, as Turtle -> `https://ligre.ugent.be/data/id/lemma/8`

## Contacts

- Paulien Lemay - paulien.lemay@ugent.be - GitHub: [@PaulienLem](https://github.com/PaulienLem)
