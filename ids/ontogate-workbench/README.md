# OntoGate Persistent Identifier (`w3id.org`) Redirect Configuration

This directory contains the Apache `.htaccess` content-negotiation rules prepared for registration under `https://w3id.org/ontogate-workbench/` via the W3C Permanent Identifier Community Group repository (`https://github.com/perma-id/w3id.org`).

## Mapped Persistent Identifiers (PURLs)

| Persistent URI | Content Negotiation / Redirect Target | Artifact |
|---|---|---|
| `https://w3id.org/ontogate-workbench` | `303` -> GitHub repository root | Project homepage |
| `https://w3id.org/ontogate-workbench/ns/bitemporal` & `/1.0.0` (`Accept: text/turtle`, `application/x-turtle`, `application/rdf+xml`, `application/ld+json`; or explicit `.ttl`/`.rdf`/`.jsonld`) | `303` -> `vocab/ontogate-bitemporal.{ttl,rdf,jsonld}` (raw RDF serialization via explicit extension or two-tier Apache `mod_rewrite` `Accept` negotiation with `q=0` exclusion, CORS, and `Vary: Accept`; see below) | Formal W3C OWL 2 DL / RDFS Bi-Temporal Vocabulary & `owl:versionIRI` |
| `https://w3id.org/ontogate-workbench/ns/bitemporal` & `/1.0.0` (browser `text/html` or fallback) | `303` -> `docs/ARCHITECTURE.md#5-fair-bi-temporal--provenance-rdf-vocabularies-httpsw3idorgontogate-workbenchns` (rendered GitHub documentation) | Vocabulary documentation & FAIR metadata |
| `https://w3id.org/ontogate-workbench/ns/provenance` & `/1.0.0` (`Accept: text/turtle`, `application/x-turtle`, `application/rdf+xml`, `application/ld+json`; or explicit `.ttl`/`.rdf`/`.jsonld`) | `303` -> `vocab/ontogate-provenance.{ttl,rdf,jsonld}` (raw RDF serialization via explicit extension or two-tier Apache `mod_rewrite` `Accept` negotiation with `q=0` exclusion, CORS, and `Vary: Accept`; see below) | W3C PROV-O extension vocabulary (`resultRevision`) & `owl:versionIRI` |
| `https://w3id.org/ontogate-workbench/ns/provenance` & `/1.0.0` (browser `text/html` or fallback) | `303` -> `docs/ARCHITECTURE.md#5-fair-bi-temporal--provenance-rdf-vocabularies-httpsw3idorgontogate-workbenchns` (rendered GitHub documentation) | Provenance documentation & FAIR metadata |
| `https://w3id.org/ontogate-workbench/spec/ontology-package/0.1/schema.json` *(and `/v1.0`)* | `303` -> `contracts/ontology-package.schema.json` | W3C Ontology Package Manifest JSON Schema (Draft 2020-12) |
| `https://w3id.org/ontogate-workbench/spec/semantic-changeset/0.1/schema.json` *(and `/v0.1`)* | `303` -> `contracts/semantic-changeset.schema.json` | Semantic ChangeSet JSON Schema (Draft 2020-12) |
| `https://w3id.org/ontogate-workbench/contracts/*` | `303` -> `contracts/{platform-api.openapi.yaml,*.schema.json}` | OpenAPI 3.1.0 & JSON Schema contract artifacts |
| `https://w3id.org/ontogate-workbench/packages/{industry-chain,standard-compliance}` | `303` -> `examples/*/ontology-package` | Reference portable W3C ontology packages |

## Content Negotiation Semantics (`mod_rewrite` Two-Tier `q`-Quantization)

Because Apache `mod_rewrite` evaluates stateless regular-expression conditions rather than numerically sorting arbitrary `Accept` quality values, `docs/w3id/.htaccess` implements deterministic **two-tier `q`-value quantization** with strict `q=0` exclusion:

1. **Explicit file extensions take precedence**: Requests ending in `.rdf`, `.jsonld`, or `.ttl` always redirect (`303`) directly to the corresponding raw serialization regardless of `Accept`.
2. **Tier 1 (`q=1` / unparameterized)**:
   - Browser HTML (`text/html` or `application/xhtml+xml` at `q=1`) redirects to the rendered GitHub view when no supported RDF media type is also requested at `q=1`.
   - Supported RDF media types at `q=1` are evaluated in fixed priority order: `application/rdf+xml` → `application/ld+json` → `text/turtle` / `application/x-turtle`.
3. **Tier 2 (`0 < q < 1`) and `q=0` exclusion**:
   - Entries carrying `q=0` / `q=0.0*` (including with preceding parameters such as `charset=utf-8; q=0`) are strictly excluded per RFC 9110 §12.5.1.
   - All remaining fractional weights `0 < q < 1` are quantized into a single secondary tier evaluated in the same fixed RDF priority order (`application/rdf+xml` → `application/ld+json` → `text/turtle` / `application/x-turtle`; `text/html` is evaluated only in Tier 1). Consequently, when a client combines multiple distinct fractional weights in one header (for example `text/turtle; q=0.9, application/rdf+xml; q=0.5`, `application/ld+json; q=0.9, application/rdf+xml; q=0.2`, or `text/html; q=0.9, text/turtle; q=0.5`), the fixed intra-tier priority order governs rather than relative numerical comparison of fractional `q`-values.
4. **Default fallback**: Requests with `Accept: */*`, an omitted `Accept` header, or all RDF media types excluded via `q=0` redirect (`303`) to the rendered GitHub view. Clients requiring an exact serialization regardless of multi-weight `Accept` headers should send a single `q=1` media type or request the explicit `.ttl`, `.rdf`, or `.jsonld` URL.

## Maintainer & Registration Procedure

- **Maintainer**: Zheng Yin (China Academy of Information and Communications Technology (CAICT)) — GitHub `@Lucifer-Excelsior` · Email `yinzheng@caict.ac.cn`
- **Source Repository**: `https://github.com/Lucifer-Excelsior/ontogate-workbench` (release tag `v1.0.2`)
- **Upstream Registration Path**: `ids/ontogate-workbench/.htaccess` and `ids/ontogate-workbench/README.md` in `https://github.com/perma-id/w3id.org` (submitted via PR [`perma-id/w3id.org#7687`](https://github.com/perma-id/w3id.org/pull/7687))
