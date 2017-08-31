In this section we will explain the main classes that are involved in the training of a **Random Forest** and the interaction they have between them.

# FastRandomForest

This is the "root" class of the forest. When you want to create a random forest you will create an instance of FastRandomForest, pass different options and then build the classifier.

```Java
FastRandomForest fastRandomForest = new FastRandomForest();
fastRandomForest.setOptions(stringArrayOptions);
fastRandomForest.buildClassifier();
```
The valid options are:

bla, bla, bla...

When you call buildclassifier(), the values m_Kvalue (the number of features considered in each node) and m_FeatTree (the number of features considered for each tree) are set to the value passed using setOptions() or the default value if it isn't specified in setOptions(). The default value is _m_Kvalue = (int) log2(n_features) + 5_ and _m_FeatTree = (int) sqrt(n_features*2) + 60_. These default values were found using the artificial datasets. We tried to maintain the accuracy and improving the speedup as much as possible for all of the different combinations of number of instances and number of features.

If the default number for m_FeatTree is greater than the total number of features, m_FeatTree is set to m_features and m_Kvalue is set to log2(n_features) + 1 (the same as the Weka implementation or the previous implementations of FRF).

If we want to calculate **feature importance** using the new method, then the algorithm makes sure there will be some trees with a given feature and some others without that feature. We know that the expected number of trees with a feature is `nTrees/(n_features/m_FeatTree)`, so we modify m_FeatTree, if it's necessary, in order to keep the last expression between two boundaries.

`minTrees < nTrees/(n_features/m_FeatTree) < nTrees - minTrees`

Then an object of the class FastRFBagging is created. It will be the one that will create the trees of the forest.

# FastRFBagging

