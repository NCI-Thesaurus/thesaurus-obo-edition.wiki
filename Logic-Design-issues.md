## Delegation to external hierarchies
NCIt includes sub-ontologies for many domains besides cancer: anatomical structures, cell types, biological processes, etc. These domains are also modeled by various OBO Library ontologies. The [principles of the OBO Foundry](http://obofoundry.org/principles/fp-010-collaboration.html) promote orthogonality and reuse, in order to build on previous work and maximize interoperability. To leverage work done by other OBO Library ontologies, the NCIt OBO Edition build pipeline generates a version of NCIt which replaces the anatomy and cell type hierarchies with axioms from Uberon and Cell Ontology: [NCIt Plus](http://purl.obolibrary.org/obo/ncit/ncit-plus.owl). In NCIt Plus, logical definitions (e.g. of neoplasms) directly reference terms from these external ontologies.

For each release, the build pipeline produces a comparison of the neoplasm hierarchy from the "standard" OBO edition and the "Plus" OBO edition. For [this release](http://purl.obolibrary.org/obo/ncit/releases/2017-09-06/ncit.owl), only one change in the neoplasm hierarchy results from the Uberon and CL integration, an addition of this axiom:

```
'Sympathetic Paraganglioma' SubClassOf 'Neoplasm of the Diffuse Neuroendocrine System'
```

which ultimately derives from an axiom in CL, not present in NCIt, which states:

```
'chromaffin cell' SubClassOf 'amine precursor uptake and decarboxylation cell'
```

In general the adoption of domain axioms from Uberon and Cell Ontology in place of current NCIt content seems to cause little or no disruption to the existing neoplasm hierarchy, and may uncover some missing classifications. Additional work remains to be done in integrating other overlapping domains, such as cellular components and biological process (from Gene Ontology).

## "Excludes" properties
NCIt includes various object properties including the term "excludes", e.g.: `Disease_Excludes_Abnormal_Cell`, `Disease_Excludes_Primary_Anatomic_Site`. These typically (always?) have a corresponding "positive" property: `Disease_Has_Abnormal_Cell`, `Disease_Has_Primary_Anatomic_Site`. However, the use of "excludes" properties in existential property restrictions leads to unexpected logical inferences. For example `Adenocarcinoma` has this logical definition:

```
Carcinoma and 'Glandular Cell Neoplasm' and (Disease_Has_Abnormal_Cell some 'Adenocarcinoma Cell') and (Disease_Excludes_Abnormal_Cell some 'Malignant Squamous Cell')
```

`Disease_Excludes_Abnormal_Cell some 'Malignant Squamous Cell'` implies `Disease_Excludes_Abnormal_Cell some 'Malignant Epithelial Cell'`, since `'Malignant Squamous Cell'` is a subclass of `'Malignant Epithelial Cell'`.

However, `Disease_Has_Abnormal_Cell some 'Adenocarcinoma Cell'` implies `Disease_Has_Abnormal_Cell some 'Malignant Epithelial Cell'`.

The consequences of this design can be seen in [this graphstore query](http://yasgui.org/short/H1ZDbn5oZ) for diseases which both *have* and *exclude* `Malignant Epithelial Cell`. The classification hierarchy produced by "excludes" relations is the inverse of the desired hierarchy.

A similar issue is seen with [modeling of absence in phenotype ontologies](https://github.com/obophenotype/upheno/wiki/Modeling-of-Absence). However this case seems like a more clear cut call for logical negation.

### Possible approach

It would be more logically consistent to replace "excludes" properties with the corresponding "positive" properties within negations, as in this possible definition for `Adenocarcinoma`:

```
Carcinoma and 'Glandular Cell Neoplasm' and (Disease_Has_Abnormal_Cell some 'Adenocarcinoma Cell') and (not (Disease_Has_Abnormal_Cell some 'Malignant Squamous Cell'))
```

Demonstration axioms like these are available for both the [standard NCIt OBO Edition](http://purl.obolibrary.org/obo/ncit/ncit-negations.owl) and [NCIt Plus](http://purl.obolibrary.org/obo/ncit/ncit-plus-negations.owl).

The downside to this is that these expressions are not fully supported by OWL EL and so couldn't be classified using ELK (a fast OWL reasoner which can handle large ontologies like NCIt). However, ELK is able to identify resultant unsatisfiable classes in many cases. Disjointness axioms, which are supported by ELK, could additionally be added:

```
Adenocarcinoma DisjointWith (Disease_Has_Abnormal_Cell some 'Malignant Squamous Cell')
```

While these wouldn't support classification, they would provide some desired logical constraints. The new [Sequoia reasoner](https://www.cs.ox.ac.uk/isg/tools/Sequoia/), which supports almost all of OWL DL, may be able to fully classify an NCIt containing these negations. However, that reasoner isn't yet available in a release easily integrated into other software.

## Neoplastic Status annotations
Many neoplasm terms within NCIt are annotated with a value for the [Neoplastic_Status](http://purl.obolibrary.org/obo/NCIT_P363) annotation property. Possible values are text literals such as "Benign", "Malignant", "Precancerous", "Uncertain Malignant Potential", and "Undetermined". Moving this information into logical axioms would better support consistency checking via a reasoner, since presumably a cancer cannot be both benign and malignant. It would also support compositional definitions based on neoplastic status.

The OBO Edition makefile pipeline includes a target which generates an [ontology containing subclass axioms](http://purl.obolibrary.org/obo/ncit/ncit-benign-malignant.ttl) generated from these neoplastic status annotations, such as:

```turtle
Neuroblastoma SubClassOf (has_property some Malignant)
```

`has_property` is a placeholder object property used only for this testing. The ontology also includes a disjointness axiom:

```turtle
(has_property some Benign) DisjointWith (has_property some Malignant)
```

This ontology can be imported into the main ontology in order to check the satisfiability of NCIt classes when these axioms are included. Testing with the ELK reasoner within Protégé (using [this release](http://purl.obolibrary.org/obo/ncit/releases/2017-09-06/ncit.owl)) reveals 3741 unsatisfiable classes. For example, here is Protégé's explanation for unsatisfiability of `Urothelial Carcinoma`:

![Explanation for unsatisfiable class](https://github.com/NCI-Thesaurus/thesaurus-obo-edition/raw/master/docs/urothelial_carcinoma_explanation.png)

If the neoplastic status does not hold from superclass to subclass, it may indicate that the relationship of carcinomas to neoplasms should be modeled as a *derived from* relationship rather than *is_a*.