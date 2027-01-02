# /probity-verdict/

Persistent identifiers for the Probity Verdict vocabulary: the classes, slots, closed terms and mapping sets used to classify incidents of agentic AI systems. The pages are generated from the model and live in https://github.com/probityai/probityai.github.io under probity-verdict/. The rules in `.htaccess` are generated from the same data as the pages, and every identifier the model defines was followed through them to an existing page and entry before this was submitted.

| Identifier | Redirects to |
| --- | --- |
| `https://w3id.org/probity-verdict/` | https://probityai.org/probity-verdict/ |
| `https://w3id.org/probity-verdict/model` | https://probityai.org/probity-verdict/model/ |
| `https://w3id.org/probity-verdict/model/{version}` | `https://probityai.org/probity-verdict/model/{version}/` |
| `https://w3id.org/probity-verdict/model/{version}/{file}`, where `{file}` is `probity-verdict.owl.ttl`, `probity-verdict.skos.ttl`, `probity-verdict.shacl.ttl`, `probity-verdict.linkml.yaml` or `probity-verdict.context.jsonld` | `https://probityai.org/probity-verdict/model/{version}/{file}` |
| `https://w3id.org/probity-verdict/{Name}` (capitalised, a class) | `https://probityai.org/probity-verdict/classes/#{Name}` |
| `https://w3id.org/probity-verdict/{name}` (lower case, a slot) | `https://probityai.org/probity-verdict/properties/#{name}` |
| `https://w3id.org/probity-verdict/term/{Term}` | `https://probityai.org/probity-verdict/term/{Term}/` |
| `https://w3id.org/probity-verdict/term/{Term}/{key}` | `https://probityai.org/probity-verdict/term/{Term}/#{key}` |
| `https://w3id.org/probity-verdict/mappings/{set}` and `.../mappings/hand/{set}` | the page of the same path under `https://probityai.org/probity-verdict/` |
| `https://w3id.org/probity-verdict/mappings/{slot}` | `https://probityai.org/probity-verdict/mappings/#{slot}` |

Classes and slots share one page each, with one anchor per entry, because a class and a slot can differ only in case (Incident and incident) and two directories of those names cannot be checked out together on a case-insensitive file system. A bare name the vocabulary does not define still redirects, to the classes or slots page, which has no entry for it. Any other path answers 404.

A term IRI is written inside records that other people publish, so these identifiers do not change; if the pages move, only the redirect targets here change.

## Contact

Sankalp Gilda, GitHub username: astrogilda
