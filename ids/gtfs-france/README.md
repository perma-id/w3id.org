# /gtfs-france/

Persistent identifiers for [GTFS France](https://github.com/sparql-generate/gtfs-france), a
benchmark of knowledge graph construction with RML built from the GTFS feeds of the French
National Access Point for transport data.

| Request | Redirects to |
|---|---|
| `https://w3id.org/gtfs-france/` | the results site, <https://sparql-generate.github.io/gtfs-france/> |
| `https://w3id.org/gtfs-france/{index,data,engines,results}.html`, `.../{assets,campaigns,data,figures,maps}/…` | the same path on the results site |
| `https://w3id.org/gtfs-france/2026-11-28/…` | the DCAT and VoID description of the snapshot of 2026-11-28, in Turtle (release v0.1.0) when `text/turtle` is asked for, its page on the site otherwise (303) |
| `https://w3id.org/gtfs-france/<path>` | the file or folder `<path>` of the repository on GitHub; the raw file for clients that do not ask for HTML |

## Maintainer

- Maxime Lefrançois, GitHub: [@maximelefrancois86](https://github.com/maximelefrancois86), ORCID: <https://orcid.org/0000-0001-9814-8991>
