# /ivhb/

Permanent identifiers for the IVHB ontology: Swiss harmonised building terms (IVHB, Annex 1),
Zurich building-law (PBG) rules and the IFC properties used for automated building-permit checks.

| Identifier | Content |
|---|---|
| `https://w3id.org/ivhb` | core ontology; terms are hash IRIs `https://w3id.org/ivhb#<Term>` |
| `https://w3id.org/ivhb/<namespace>#<Term>` | page of that namespace with all its terms |
| `https://w3id.org/ivhb/<namespace>/<term>` | slash namespaces: the same page, anchor `<term>` |
| `https://w3id.org/ivhb/modul/<name>` | one module (file) of the ontology |
| `https://w3id.org/ivhb/<name>` | namespace or module page `<name>` |
| `https://w3id.org/ivhb/<x.y>/...` | version x.y of the above |

Redirects are `303 See Other`. Format by `Accept` header: `text/turtle` gives Turtle,
`application/ld+json` gives JSON-LD, anything else gives HTML. `...<name>.ttl|.jsonld|.html` gives that file.
The rules name no module and no namespace, so the files of the ontology can be reorganised without changing them.

Target: static files on GitHub Pages, <https://bimaec.github.io/ivhb/> (`latest/` and one folder per version).

The identifiers are not official publications of the IVHB bodies, the Canton of Zurich or SIA.

## Maintainers

| Name | GitHub |
|---|---|
| Liane Keller | @DPPIP3 |
| David Müller | @BIMAEC |

Contact: GitHub issues of the repository <https://github.com/BIMAEC/ivhb>.
