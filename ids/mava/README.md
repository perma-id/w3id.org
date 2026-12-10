# mava

Persistent identifier space for the MAVA ontology, which describes structured
video annotations exchanged as `.mediapkg` files.

## Maintainers

- Organization: [Swiss Data Science Center - ORD](https://github.com/sdsc-ordes)
- GitHub: [@sabinem](https://github.com/sabinem)
- GitHub: [@supermaxiste](https://github.com/supermaxiste)

## Redirects

| Request                         | Accept header         | Redirects to                                                  |
| ------------------------------- | --------------------- | ------------------------------------------------------------- |
| `https://w3id.org/mava/…`       | `text/html` (browser) | https://sdsc-ordes.github.io/mava-exchange/mava-ontology.html |
| `https://w3id.org/mava/…`       | `text/turtle` / RDF   | https://sdsc-ordes.github.io/mava-exchange/mava.ttl           |

Term fragments (e.g. `#VideoCorpus`) are resolved by the client after the
redirect.

## Source

https://github.com/sdsc-ordes/mava-exchange
