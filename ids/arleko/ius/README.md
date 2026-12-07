# /arleko/ius/

Permanent identifiers for AR-LEKO-IUS, an OWL 2 ontology of Argentine case law. This directory sits under the existing `/arleko/` identifier. The parent rules do not capture `/ius/`.

- `https://w3id.org/arleko/ius` redirects to the current ontology.
- `https://w3id.org/arleko/ius/0.5.0` redirects to version 0.5.0, pinned to the git tag `0.5.0`.
- `https://w3id.org/arleko/ius/vocab` and `https://w3id.org/arleko/ius/territory` redirect to the same document.
- `https://w3id.org/arleko/ius/alignments` and `https://w3id.org/arleko/ius/alignments/0.5.0` redirect to the alignment file.
- `https://w3id.org/arleko/ius/shape` and `https://w3id.org/arleko/ius/shape/0.5.0` redirect to the SHACL shapes. The term namespace is `https://w3id.org/arleko/ius/shape#`.
- `https://w3id.org/arleko/ius/imports` redirects to the optional `owl:imports` module.
- `https://w3id.org/arleko/ius/module/ar-b`, `ar-c`, `ar-x` and `supranacional` redirect to the jurisdiction modules. Each module version IRI ends in `/0.5.0`. Each module shape namespace is `.../shape#`.
- `https://w3id.org/arleko/ius/id/{recurso}/{ISO-3166-2}/{año}/{clave}` is the pattern for case-law individuals. This redirect file does not host them. See the documentation page `uris.html`.

Browsers receive GitHub Pages. RDF clients receive jsDelivr, with `303 See Other`. The unversioned IRI follows `main`. The version IRI follows the tag `0.5.0`.

The ontology reuses OWL 2, Dublin Core, SKOS, ORG, PROV-O, FOAF and ADMS. Alignments, loaded separately, relate it to [AR-LEKO](https://w3id.org/arleko), [AR-LEKO-PER](https://w3id.org/arleko/per) and [AR-LEKO-JUR](https://w3id.org/arleko-jur).

Documentation: <https://ar-leko.github.io/ar-leko-ius-ontology/>

Repository: <https://github.com/ar-leko/ar-leko-ius-ontology>

## Contact

- ar-leko
  - GitHub: [@ar-leko](https://github.com/ar-leko)
