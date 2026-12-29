# LiGre - Lemma Bank for Ancient Greek

Persistent identifiers for [LiGre](https://github.com/ligre-lod), a Linked Open
Data lemma bank for Ancient Greek modelled with OntoLex-Lemon and the
[LiLa](https://lila-erc.eu/) ontology, developed at Ghent University.

The identifier root redirects (302) to the project page. Other requests under
`https://w3id.org/ligre/` are redirected (303) by what the client asks for:

- browsers (HTML) asking for a resource under `data/` go to its page on the
  [LiGre website](https://ligre-lod.github.io/ligre_lemmabank/);
- all other requests go to the static Turtle file that describes the resource.
  Every lemma has its own file, and the resources of a corpus are in a file per
  text.

For example:

- `https://w3id.org/ligre/` -> `https://ligre-lod.github.io/`
- `https://w3id.org/ligre/sparql` -> `https://ligre-lod.github.io/sparql/`
- `https://w3id.org/ligre/data/id/lemma/15308`, in a browser ->
  `https://ligre-lod.github.io/ligre_lemmabank/?iri=https://w3id.org/ligre/data/id/lemma/15308`
- `https://w3id.org/ligre/data/id/lemma/15308`, for other clients ->
  `https://ligre-lod.github.io/ligre_lemmabank/lemma/15308.ttl`

## Contacts

- Paulien Lemay - paulien.lemay@ugent.be - GitHub: [@PaulienLem](https://github.com/PaulienLem)
