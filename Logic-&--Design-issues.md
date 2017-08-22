## "Excludes" properties
NCIt includes various object properties including the term "excludes", e.g.: `Disease_Excludes_Abnormal_Cell`, `Disease_Excludes_Primary_Anatomic_Site`. These typically (always?) have a corresponding "positive" property: `Disease_Has_Abnormal_Cell`, `Disease_Has_Primary_Anatomic_Site`. However, the use of "excludes" properties in existential property restrictions leads to unexpected logical inferences. For example `Adenocarcinoma` has this logical definition:

```
Carcinoma and 'Glandular Cell Neoplasm' and (Disease_Has_Abnormal_Cell some 'Adenocarcinoma Cell') and (Disease_Excludes_Abnormal_Cell some 'Malignant Squamous Cell')
```

`Disease_Excludes_Abnormal_Cell some 'Malignant Squamous Cell'` implies `Disease_Excludes_Abnormal_Cell some 'Malignant Epithelial Cell'`, since `'Malignant Squamous Cell'` is a subclass of `'Malignant Epithelial Cell'`.

However, `Disease_Has_Abnormal_Cell some 'Adenocarcinoma Cell'` implies `Disease_Has_Abnormal_Cell some 'Malignant Epithelial Cell'`.

The consequences of this design can be seen in [this graphstore query](http://yasgui.org/short/rkFIfy9u-) for diseases which both *have* and *exclude* `Malignant Epithelial Cell`.

### Solution

It would be more logically consistent to use the "positive" properties within negations, as in this possible definition for `Adenocarcinoma`:

```
Carcinoma and 'Glandular Cell Neoplasm' and (Disease_Has_Abnormal_Cell some 'Adenocarcinoma Cell') and (not (Disease_Has_Abnormal_Cell some 'Malignant Squamous Cell'))
```