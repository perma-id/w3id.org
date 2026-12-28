# /valor

Permanent addresses for the entries of the **Valor Ecclesiasticus** of 1535, the survey of church incomes in England and Wales, part of the Parochiae project.

- `/valor/inst/<id>`: one entry (rectory, vicarage, chapel, chantry, prebend, college, hospital, religious house)
- `/valor/data`: the whole table (CSV)
- `/valor/house/`, `poss/`, `ret/`, `site/`, `unit/`, `parish/` and `ns` lead to the page of the survey
- Content negotiation: programs that ask for `application/json` or `application/ld+json` get a JSON file of the printed page, in which each entry stands under its id. Everyone else gets the page of the survey, opened at the entry. A `.json` or `.html` ending chooses directly.

Site: https://docuracy.github.io/parochiae/

Maintainer: Stephen Gadd (GitHub: docuracy)
