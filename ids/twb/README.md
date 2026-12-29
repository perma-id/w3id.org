# TWB — Thin-Walled Blueprint

An OWL ontology of a building described as zero-thickness surfaces on the reference planes of its
walls, floors and roofs, with construction knowledge (recipes, joint details, requirements)
attached where it belongs. The ontology, its shapes and the JSON-LD contexts are published at
[twb.dk](https://twb.dk/docs/data-model/).

## Redirects

TWB is modular, as SEAS is: one namespace (`https://w3id.org/twb#`), each module an ontology of its
own at `https://w3id.org/twb/{module}`, and `https://w3id.org/twb` importing them all. A browser
(`text/html`) is sent to the data model page, and anything else gets Turtle. A term's IRI keeps its
fragment through the redirect (`https://w3id.org/twb#Surface`), and the page has a row for each term at that fragment.

| w3id | Browser | Otherwise |
| --- | --- | --- |
| `https://w3id.org/twb` | `https://twb.dk/docs/data-model/` | `https://twb.dk/ontology/twb.ttl` — TWB as a whole |
| `https://w3id.org/twb/{module}` (core, construction, detailing, requirements, profile, decision, derivation, housefile, doc, change, access, finish, qto, device, electrical, hvac, sensor, rendering, rf, freeform, paving, fence, structure, drawn, maintenance, furnishing, cost, drywall, planning, prefab, shapes, align) | `https://twb.dk/docs/data-model/#modul-{module}` | `https://twb.dk/ontology/twb-{module}.ttl` |
| `https://w3id.org/twb/{name}.ttl` | always the Turtle | |
| `https://w3id.org/twb/context/{n}.jsonld` | `https://twb.dk/context/{n}.jsonld` — the JSON-LD context of the house file, version `n` | |
| `https://w3id.org/twb/context/{file}/{n}.jsonld` | `https://twb.dk/context/{file}/{n}.jsonld` — the context of a file kept beside it (furnishing, sensors, rendering, rf, maintenance, requirements) | |

## Contact

* Mads Holten Rasmussen — GitHub: [@MadsHolten](https://github.com/MadsHolten)
