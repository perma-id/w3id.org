# /alchem/

Permanent identifiers for the ontology of the ALCHEM Lab knowledge graph
(Hanyang University ERICA, Korea): its classes, properties and vocabularies,
and its released versions. The lab's data (papers and the facts extracted from
them, people, institutions) are named under the lab's own domain,
`https://alchemlab.hanyang.ac.kr/id/`, and are not redirected here.

`https://w3id.org/alchem/` redirects to <https://alchemlab.hanyang.ac.kr/ontology>.
RDF clients get the ontology as a static Turtle file; browsers get the ontology page.

- `https://w3id.org/alchem/ontology`: the ontology, current release
- `https://w3id.org/alchem/ontology/<x.y.z>`: a released version, never changed
- `https://w3id.org/alchem/<Term>` (classes, properties, enumeration values) and
  `vocab/`, `term/`, `element/`, `role/`, `roles/` names: the ontology

Documentation and downloads: <https://alchemlab.hanyang.ac.kr/ontology>

## Contacts

- Byung-Hyun Kim (maintainer)
  - ALCHEM Lab, Department of Energy and Bio Sciences,
    Hanyang University ERICA, Ansan, Korea
  - <bhkim00@hanyang.ac.kr>
  - GitHub: [@bhkim00bk-alchem](https://github.com/bhkim00bk-alchem)
- ALCHEM Lab (institutional contact)
  - <https://alchemlab.hanyang.ac.kr>

## Succession

If the maintainer can no longer look after this space, the ALCHEM Lab names a
new maintainer, who opens a pull request here adding themselves to the contacts
above, with the current maintainer's approval in the pull request where possible.

## When the site moves

The identifiers stay the same; only the targets change. Update the host in
every `RewriteRule` of `.htaccess` in one pull request, after the files are
live at the new address under the same paths (`/ontology/v1/ontology.ttl`,
`/ontology/<x.y.z>/ontology.ttl`).
