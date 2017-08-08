A [Blazegraph](https://www.blazegraph.com) RDF triplestore is available for performing graph queries on the NCIt. It can be queried via the Blazegraph web UI here: https://stars-app.renci.org/ncitgraph/#query

Alternatively the SPARQL endpoint (`https://stars-app.renci.org/ncitgraph/sparql`) can be used via any SPARQL tool, for example [YASGUI](http://yasgui.org/short/rkQpjUvPZ), or command-line HTTP tools (`curl` or `wget`).

## Graphs
The data in the triplestore are organized into multiple named graphs.

### Main ontology
`http://purl.obolibrary.org/obo/ncit.owl`

### Property relationships
`https://stars-app.renci.org/ncitgraph/#explore:kb:<http://github.com/NCI-Thesaurus/thesaurus-obo-edition/expressions`