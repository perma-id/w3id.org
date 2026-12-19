# /fair-bc250-mg/

Persistent identifiers for **FAIR BC250 MG**: the water bodies and drainage
lines of Minas Gerais (Brazil) from the IBGE BC250 2025 hydrography layers,
published as Linked Data with an application ontology, an ET-EDGV 3.0
hydrography ontology and a DCAT catalogue.

Source repository: <https://github.com/Adauto-jeroboao/fair-bc250-mg>

## Redirects

All targets are files of the source repository served from
`raw.githubusercontent.com`, except the human-readable pages: the current
version from the `main` branch, a version IRI from its release tag.

| Identifier | `Accept` | Target |
| --- | --- | --- |
| `/` | any | repository page (302) |
| `/ontology` | `text/turtle`, or no match | `ontology/wbmg.ttl` (303) |
| | `application/rdf+xml` | `ontology/wbmg.owl` (303) |
| | `text/html` | `docs/term-mapping.md` (303) |
| `/ontology/<x.y.z>` (version IRI) | `text/turtle`, or no match | `ontology/wbmg.ttl` at tag `v<x.y.z>` (303) |
| | `application/rdf+xml` | `ontology/wbmg.owl` at tag `v<x.y.z>` (303) |
| | `text/html` | `docs/term-mapping.md` at tag `v<x.y.z>` (303) |
| `/edgv/0.2.0`, `/edgv/0.2.1` (version IRIs) | `text/turtle`, or no match | `ontology/edgv-hidrografia.ttl` at tag `v0.5.3`, `v0.5.4` (303) |
| | `application/rdf+xml` | `ontology/edgv-hidrografia.owl` at the same tag (303) |
| | `text/html` | `docs/term-mapping.md` at the same tag (303) |
| `/edgv`, `/edgv/...`, `/scn/...` | `text/turtle`, or no match | `ontology/edgv-hidrografia.ttl` (303) |
| | `application/rdf+xml` | `ontology/edgv-hidrografia.owl` (303) |
| | `text/html` | `docs/term-mapping.md` (303) |
| `/waterbody/<id>`, `/drainage/<id>`, `/feature/<id>`, `/geometry/<id>`, `/drainage-geometry/<id>`, `/feature-geometry/<id>` | `text/turtle`, or no match | `data/processed/waterbodies_mg.ttl` (303) |
| | `text/html` | repository page (303) |
| `/catalog`, `/contact`, `/dataset/<slug>`, `/agent/<slug>`, `/service/<slug>`, `/distribution/<slug>` (not listed below) | `text/turtle`, or no match | `metadata/catalog.ttl` (303) |
| | `text/html` | repository page (303) |
| `/distribution/waterbodies-mg-ttl` | any | `data/processed/waterbodies_mg.ttl` (302) |
| `/distribution/waterbodies-mg-sample-ttl` | any | `data/processed/waterbodies_mg_sample.ttl` (302) |
| `/distribution/original-massa-dagua-gml` | any | `data/original/CCAR_BC250_2025_hid_massa_dagua_a.gml` (302) |
| `/distribution/original-trecho-drenagem-geojson` | any | `data/original/CCAR_BC250_2025_hid_trecho_drenagem_l_mg.geojson` (302) |
| `/distribution/wbmg-ttl`, `/distribution/wbmg-owl` | any | `ontology/wbmg.ttl`, `ontology/wbmg.owl` (302) |
| `/distribution/edgv-hidrografia-ttl`, `/distribution/edgv-hidrografia-owl` | any | `ontology/edgv-hidrografia.ttl`, `ontology/edgv-hidrografia.owl` (302) |
| `/distribution/waterbodies-mg-zenodo`, `/distribution/ontologies-zenodo` | any | <https://doi.org/10.5281/zenodo.25374962> (302) |

Hash IRIs such as `/ontology#WaterBody` resolve through `/ontology`, because
the fragment is never sent to the server.

## Status codes

- **303 See Other** for every identifier that names a thing (an ontology, an
  ontology term, a water body, a catalogue record) and is answered with a
  document that describes it.
- **302 Found** for the namespace root and for the distribution identifiers
  that stand for a downloadable file: these are used as `dcat:downloadURL`, so
  they redirect to the file itself regardless of `Accept`.
- No 301, so a target can still be changed later.

## Maintainer

- GitHub username: [Adauto-jeroboao](https://github.com/Adauto-jeroboao)
