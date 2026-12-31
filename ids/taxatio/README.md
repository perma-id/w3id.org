# /taxatio

Permanent addresses for the lines of the **Taxatio Ecclesiastica** of 1291, the survey of church incomes in England and Wales made for Pope Nicholas IV, part of the Parochiae project.

- `/taxatio/line/<page>.<line>`: one line of the survey, for example `/taxatio/line/t069.13`
- `/taxatio/data`: the whole table (CSV)
- `/taxatio/church/`, `house/` and `unit/` are kept for churches, religious houses and dioceses, archdeaconries and deaneries; they lead to the page of the survey
- Content negotiation: programs that ask for `application/json` or `application/ld+json` get a JSON file of the printed page, in which each line stands under its id. Everyone else gets the page of the survey, opened at the line. A `.json` or `.html` ending chooses directly.

Site: https://docuracy.github.io/parochiae/

Maintainer: Stephen Gadd (GitHub: docuracy)
