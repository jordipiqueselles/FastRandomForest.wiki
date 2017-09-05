* Tune the default values for **m_Kvalue** (number of features considered in a node) and **m_numFeatTree** (number of features considered in a tree).

* Ability to support numerical class (**regression tree**)

* Change the one vs all split used for categorical attributes to a "normal" split, the one that have many sons as 
different values has the categorical attribute. This should improve the execution time in datasets like 
**kdd_ipums_la_97-small.arff**, where there's only categorical attributes with lots of different values.

* Test accurately the functions used to calculate **feature importance** and **feature interaction**.