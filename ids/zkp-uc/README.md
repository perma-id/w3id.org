# /zkp-uc

This [w3id](https://w3id.org/) provides the persistent namespace of the **ZKP-UC profile for ODRL**, `https://w3id.org/zkp-uc/v1/`.

ZKP-UC is an [ODRL 2.2](https://www.w3.org/TR/odrl-model/) profile that marks the constraints of a rule whose compliance must be kept covered by zero-knowledge compliance attestations. It defines the action `zkp:verifyProof` and the left operands `zkp:proofInterval` and `zkp:provedRule`.

| Request | Redirects to |
| --- | --- |
| `https://w3id.org/zkp-uc/v1/` | the specification, or by content negotiation `profile.ttl` (`text/turtle`), `profile.rdf` (`application/rdf+xml`) or `context.jsonld` (`application/ld+json`) |
| `https://w3id.org/zkp-uc/v1/{term}` | the section of the term in the specification, or `profile.ttl` and `profile.rdf` by content negotiation |
| `https://w3id.org/zkp-uc/v1/{file}` | the published file: `index.html`, `profile.ttl`, `profile.jsonld`, `profile.rdf`, `context.jsonld`, `shapes.ttl`, `prof.ttl` |
| `https://w3id.org/zkp-uc/v1/examples/{file}`, `…/examples/patterns/{file}` | an example agreement, or the agreement of a policy pattern |

## Source

<https://github.com/anhelinakovach/zkp-uc-profile>

## Contact

This space is administered by:

**Anhelina Kovach**
- akovach@ikerlan.es
- GitHub: [@anhelinakovach](https://github.com/anhelinakovach)
