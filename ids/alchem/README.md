# /alchem/

Permanent identifiers for the ontology and knowledge graph of the ALCHEM Lab
(Hanyang University ERICA, Korea): papers and the facts extracted from them
(materials, computations, values, findings), people, institutions, projects,
grants and material kinds.

`https://w3id.org/alchem/` redirects to <https://alchemlab.hanyang.ac.kr/ontology>.
RDF clients get the static Turtle file that describes the requested IRI; browsers
get the ontology page.

- `https://w3id.org/alchem/ontology`: the ontology, current release
- `https://w3id.org/alchem/ontology/<x.y.z>`: a released version, never changed
- `https://w3id.org/alchem/paper/<code>` and everything under it: one paper's file
  (`<code>` is a permanent six-character code with no meaning, e.g. `paper/j8myyc`,
  assigned once when the paper enters the graph and never changed or reused; the
  paper's number on the site changes when papers are renumbered, the code does not)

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
live at the new address under the same paths (`/ontology/v1/…`,
`/ontology/<x.y.z>/…`).
