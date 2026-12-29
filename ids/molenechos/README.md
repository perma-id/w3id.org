# Molenecho's (Belgian Mill Database)

Persistent identifiers for the mills in the Belgian mill database Molenecho's (https://www.molenechos.org/), maintained by Molenecho's vzw.

## Pattern

- `https://w3id.org/molenechos/{id}` redirects to `https://www.molenechos.org/molen.php?nummer={id}`
- `https://w3id.org/molenechos/` redirects to `https://www.molenechos.org/linked-open-data.php`

`{id}` is the database number of the mill in Molenecho's (digits only). Example: `https://w3id.org/molenechos/854`.

The mill pages contain machine-readable data (schema.org JSON-LD) with links (`sameAs`) to Wikidata, Onroerend Erfgoed and other databases.

## Maintainers

- Bert Bulder (Hippo Software), GitHub: [@bertbulder](https://github.com/bertbulder)
- Molenecho's vzw, contact via https://www.molenechos.org/
