# Repository for redirecting to ontologies and linked data of the HORIZON-IA HACID project

## About

We use w3id.org to obtain persistent URIs for the network of ontologies and corresponding linked data produced in the context of the EU-funded HORIZON-IA [HACID project](https://www.hacid-project.eu/) (Hybrid Human Artificial Collective Intelligence in Open-Ended Domains).

The overall knowledge graph is developed by the [Institute of Cognitive Sciences and Technologies](https://www.istc.cnr.it/en) of the National Research Council of Italy (CNR).

Some redirect rules will refer to the [GitHub repository of the project](https://github.com/hacid-project); others will point to a server hosted by CNR.

## Ontologies (`/hacid/onto/`)

The ontologies are served, in RDF/XML or as HTML documentation (LODE), from the GitHub repositories of the project:
the top-level (`/hacid/onto/top-level`) and the core modules (`/hacid/onto/core/...`) from
[hacid-ontologies](https://github.com/hacid-project/hacid-ontologies), the medical diagnostics ontology
(`/hacid/onto/mdx`) from [medical-knowledge-graph](https://github.com/hacid-project/medical-knowledge-graph).

Two modules continue outside the HACID network: the data module (`/hacid/onto/data`) as
[VDS](https://w3id.org/vds) and CCSO (`/hacid/onto/ccso`) as [CliSO](https://w3id.org/cliso). Their IRIs keep
resolving: their version IRIs (`data/1.0/`, `ccso/2.0/`, `ccso/2.1/`) to those versions in
[knowledge-graph](https://github.com/hacid-project/knowledge-graph), where they were developed; the ontologies and
their terms to bridges that declare each old term deprecated and equivalent to its new one (RDF/XML or Turtle), or
else to the new ontology.

## Contacts

+ **Andrea Giovanni Nuzzolese** (CNR-ISTC)
  + GitHub: [anuzzolese](https://github.com/anuzzolese)
  + email: [andreagiovanni.nuzzolese@cnr.it](mailto:andreagiovanni.nuzzolese@cnr.it)
+ **Alessandro Russo** (CNR-ISTC)
  + GitHub: [alessandro-russo](https://github.com/alessandro-russo)
  + email: [alessandro.russo@cnr.it](mailto:alessandro.russo@cnr.it)
+ **Vito Trianni** (CNR-ISTC)
  + GitHub: [vito-trianni](https://github.com/vito-trianni)
  + email: [vito.trianni@cnr.it](mailto:vito.trianni@cnr.it)
+ **Miguel Ceriani** (CNR-ISTC)
  + GitHub: [miguel76](https://github.com/miguel76)
  + email: [miguel.ceriani@cnr.it](miguel.ceriani@cnr.it)
