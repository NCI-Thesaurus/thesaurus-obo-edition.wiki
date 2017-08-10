A [Blazegraph](https://www.blazegraph.com) RDF triplestore is available for performing graph queries on the NCIt. It can be queried via the Blazegraph web UI here: https://stars-app.renci.org/ncitgraph/#query

Alternatively the SPARQL endpoint (`https://stars-app.renci.org/ncitgraph/sparql`) can be used via any SPARQL tool, for example [YASGUI](http://yasgui.org/short/rkQpjUvPZ), or command-line HTTP tools (`curl` or `wget`).

## Graphs
The data in the triplestore are organized into multiple named graphs.

### Main ontology
**IRI:** `http://purl.obolibrary.org/obo/ncit.owl`

This is simply the RDF serialization of the ontology OWL file.

### Property relationships
**IRI:** `http://github.com/NCI-Thesaurus/thesaurus-obo-edition/expressions`
_This IRI will be changing_

This graph includes "direct" property relationships between classes, for convenient graph queries of domain-specific relationships. For example, in the RDF serialization of OWL, the axiom `Bone_Marrow_Disorder SubClassOf (Disease_Has_Associated_Anatomic_Site some Bone_Marrow)` is translated into 4 RDF triples:

```turtle
Bone_Marrow_Disorder rdfs:subClassOf [a owl:Restriction;
                                        owl:onProperty Disease_Has_Associated_Anatomic_Site;
                                        owl:someValuesFrom Bone_Marrow ] .
```

In this graph these relationships are represented by a single triple:

```turtle
Bone_Marrow_Disorder Disease_Has_Associated_Anatomic_Site Bone_Marrow .
```

Thus this RDF graph is not "valid OWL", but instead provides a simplified view of existential property restrictions; some property characteristics, in particular `InverseOf`, are no longer applicable. Relationships in this graph are not a direct transformation of property restrictions found in the ontology; rather all possible property restrictions are queried using the ELK reasoner and thus SPARQL queries such as the following should provide "complete" results (with regard to ELK's capabilities):

```sparql
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX Disease_Has_Associated_Anatomic_Site: <http://purl.obolibrary.org/obo/NCIT_R100>
PREFIX Bone_Marrow: <http://purl.obolibrary.org/obo/NCIT_C12431>
SELECT * WHERE { 
  ?disease rdfs:subClassOf*/Disease_Has_Associated_Anatomic_Site: Bone_Marrow: . 
  ?disease rdfs:label ?label .
}
```

You can run that query on the [NCIt Blazegraph database](http://yasgui.org/short/rkzNvyKwZ).