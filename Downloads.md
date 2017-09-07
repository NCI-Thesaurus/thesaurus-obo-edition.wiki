## Main ontology 
The NCIt OBO Library edition is available from its ontology IRI:

http://purl.obolibrary.org/obo/ncit.owl

http://purl.obolibrary.org/obo/ncit.obo

This ontology is basically a direct transformation of the standard NCIt content using OBO-style term IRIs and annotation properties. The [[OBO transformation pipeline|OBO modifications]] is under active development, so the ontology content may be in flux for the time being.

## NCIt Plus
This version replaces NCIt terms with direct references to terms from other domain-specific OBO Library ontologies (e.g. cell types, cellular components, anatomy). The current release incorporates [CL](http://obofoundry.org/ontology/cl.html) (cell types) and [Uberon](http://obofoundry.org/ontology/uberon.html) (anatomy).

http://purl.obolibrary.org/obo/ncit/ncit-plus.owl

http://purl.obolibrary.org/obo/ncit/ncit-plus-negations.owl (converts *excludes* properties to logical negations; currently results in some unsatisfiable classes)

## Subsets

#### OncoTree slim
http://purl.obolibrary.org/obo/ncit/ncit-oncotree.ttl

## Bridge axioms
Bridging ontologies consist of OWL axioms that connect NCIt to another ontology (typically through equivalence axioms).

http://purl.obolibrary.org/obo/ncit/ncit-bridge-to-cl.owl

http://purl.obolibrary.org/obo/ncit/ncit-bridge-to-uberon.owl

## SPARQL endpoint
The ontology as well as some accessory RDF graphs are queryable via this SPARQL endpoint: `https://stars-app.renci.org/ncitgraph/sparql`

More information about the SPARQL endpoint is available on its [[wiki page|NCIt graph queries]]. 