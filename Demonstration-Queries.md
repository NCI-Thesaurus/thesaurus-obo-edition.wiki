This resource can be mined for interesting knowledge. Below are some examples, click on a question to run it in YASGUI:

## Find regimens containing specific components
### [What regimens include Declopramide?](http://yasgui.org/short/rkmxllIYW)
```sparql
prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#>
prefix Declopramide: <http://purl.obolibrary.org/obo/NCIT_C1772>
prefix ChemotherapyRegimenHasComponent: <http://purl.obolibrary.org/obo/NCIT_R123>
select distinct ?regimen ?regimen_label where {
?regimen rdfs:subClassOf* /ChemotherapyRegimenHasComponent: Declopramide: .
?regimen rdfs:label ?regimen_label .
}
```
### [What regimens include cisplatin?](http://yasgui.org/short/SyGtkxUtZ)
```sparql
prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#>
prefix Cisplatin: <http://purl.obolibrary.org/obo/NCIT_C376>
prefix ChemotherapyRegimenHasComponent: <http://purl.obolibrary.org/obo/NCIT_R123>
select distinct ?regimen ?regimen_label where {
?regimen rdfs:subClassOf* /ChemotherapyRegimenHasComponent: Cisplatin: .
?regimen rdfs:label ?regimen_label .
}
```
### [What regimens include Doxorubicin?](http://yasgui.org/short/B15XegLK-)
```sparql
prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#>
Prefix Doxorubicin: <http://purl.obolibrary.org/obo/NCIT_C456>
prefix ChemotherapyRegimenHasComponent: <http://purl.obolibrary.org/obo/NCIT_R123>
select distinct ?regimen ?regimen_label where {
?regimen rdfs:subClassOf* /ChemotherapyRegimenHasComponent: Doxorubicin: .
?regimen rdfs:label ?regimen_label .
}
```
### [What regimens include Leucovorin Calcium?](http://yasgui.org/short/ryI8exIKZ)
```sparql
prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#>
Prefix LeucovorinCalcium: <http://purl.obolibrary.org/obo/NCIT_C607>
prefix ChemotherapyRegimenHasComponent: <http://purl.obolibrary.org/obo/NCIT_R123>
select distinct ?regimen ?regimen_label where {
?regimen rdfs:subClassOf* /ChemotherapyRegimenHasComponent: LeucovorinCalcium: .
?regimen rdfs:label ?regimen_label .
}
```
### [What regimens include Dexamethasone?](http://yasgui.org/short/r1fAee8Yb)
```sparql
prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#>
prefix Dexamethasone: <http://purl.obolibrary.org/obo/NCIT_C422>
prefix ChemotherapyRegimenHasComponent: <http://purl.obolibrary.org/obo/NCIT_R123>
select distinct ?regimen ?regimen_label where {
?regimen rdfs:subClassOf* /ChemotherapyRegimenHasComponent: Dexamethasone: .
?regimen rdfs:label ?regimen_label .
}
```
## Find regimens specific to a particular disease
### [What regimens are accepted for use with Breast Carcinoma?](http://yasgui.org/short/HkQHbgLFZ)
```sparql
prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#>
Prefix BreastCancer: <http://purl.obolibrary.org/obo/NCIT_C4872>
prefix RegimenHasAcceptedUseForDisease: <http://purl.obolibrary.org/obo/NCIT_R172>
select distinct ?regimen ?regimen_label where {
?regimen rdfs:subClassOf* /RegimenHasAcceptedUseForDisease: BreastCancer: .
?regimen rdfs:label ?regimen_label .
}
```
## Find a regimen specific to a disease, and that has a particular component
### [What regimens are accepted for use with Breast Carcinoma and contain doxorubicin?](http://yasgui.org/short/SyPfuYEOb)
```sparql
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX Disease_Has_Associated_Anatomic_Site: <http://purl.obolibrary.org/obo/NCIT_R100>
PREFIX BreastCarcinoma: <http://purl.obolibrary.org/obo/NCIT_C4872>
PREFIX Doxorubicin: <http://purl.obolibrary.org/obo/NCIT_C456>
PREFIX RegimenHasAcceptedUseForDisease: <http://purl.obolibrary.org/obo/NCIT_R172>
PREFIX ChemotherapyRegimenHasComponent: <http://purl.obolibrary.org/obo/NCIT_R123>
SELECT DISTINCT ?regimen ?label 
FROM <http://purl.obolibrary.org/obo/ncit.owl>
FROM <http://github.com/NCI-Thesaurus/thesaurus-obo-edition/property-graph-redundant>
WHERE { 
  ?regimen RegimenHasAcceptedUseForDisease: BreastCarcinoma: .
  ?regimen ChemotherapyRegimenHasComponent: Doxorubicin: .
  ?regimen rdfs:label ?label .
}
```
## Genetic-based queries
### [What are the oncogenes?](http://yasgui.org/short/Byr_fxUtb)
```sparql
prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#>
prefix oncogene: <http://purl.obolibrary.org/obo/NCIT_C19540>
Select distinct ?oncogene ?oncogene_label where {
?oncogene rdfs:subClassOf* oncogene: .
?oncogene rdfs:label ?oncogene_label .
}
```
### [What are the gene fusions?](http://yasgui.org/short/HJ9TGg8K-)
```sparql
prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#>
prefix FusionGene: <http://purl.obolibrary.org/obo/NCIT_C28510>
Select distinct ?fusion ?fusion_label where {
?fusion rdfs:subClassOf* FusionGene: .
?fusion rdfs:label ?fusion_label .
}
```
### [What are the genetic abnormalities in ETV6?](http://yasgui.org/short/ryMzXe8Kb)
```sparql
prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#>
prefix ETV6: <http://purl.obolibrary.org/obo/NCIT_C18312>
prefix MolecularAbnormalityInvolvesGene: <http://purl.obolibrary.org/obo/NCIT_R177>
select distinct ?abnormality ?abnormality_label where {
?abnormality rdfs:subClassOf* /MolecularAbnormalityInvolvesGene: ETV6: .
?abnormality rdfs:label ?abnormality_label .
}
```
### [What genes are involved in non-small cell lung cancer pathways?](http://yasgui.org/short/Bknr7g8Yb)
```sparql
prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#>
prefix NSCLCPathway: <http://purl.obolibrary.org/obo/NCIT_C91445>
prefix GeneIsElementInPathway: <http://purl.obolibrary.org/obo/NCIT_R130>
select distinct ?gene ?gene_label where {
?gene rdfs:subClassOf* /GeneIsElementInPathway: NSCLCPathway: .
?gene rdfs:label ?gene_label .
}
```
### [What diseases map to the HBB gene?](http://yasgui.org/short/BJcamlIKW)
```sparql
prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#>
prefix HBBGene: <http://purl.obolibrary.org/obo/NCIT_C84951>
prefix DiseaseMappedToGene: <http://purl.obolibrary.org/obo/NCIT_R176>
select distinct ?disease ?disease_label where {
?disease rdfs:subClassOf* /DiseaseMappedToGene: HBBGene: .
?disease rdfs:label ?disease_label .
}
```
