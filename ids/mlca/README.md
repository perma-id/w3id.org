# /mlca/ — Medieval London Customs Accounts

Permanent identifiers for entities in the Medieval London Customs Accounts
digital humanities project.

## Maintainer

- **Stephen Gadd** — <https://github.com/docuracy>

## Homepage

<https://ihr-digital.github.io/london-customs-accounts-1380-1560/>

## URI patterns

| Pattern | Entity type | Example |
|---------|-------------|---------|
| `/mlca/{lading-id}` | Lading record | `/mlca/4-11-B-0001` |
| `/mlca/{lading-id}-{seq}` | Cargo within a lading | `/mlca/4-11-B-0001-0001` |
| `/mlca/{lading-id}-{seq}{letter}` | Cargo added after the numbering was issued | `/mlca/2-8-A-0224-0001A` |
| `/mlca/glossary/{term}` | Commodity glossary term | `/mlca/glossary/cloth` |
| `/mlca/context` | JSON-LD context document | `/mlca/context` |

A lading identifier may end in a letter suffix (for example `-A`).

## Content negotiation

- `Accept: application/ld+json` or `application/json` → 303 redirect to
  static JSON(-LD) files on GitHub Pages (`application/json` Content-Type).
- Default → 303 redirect to an HTML entity resolver page.

