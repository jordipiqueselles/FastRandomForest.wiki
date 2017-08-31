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

When you call buildclassifier(), the values m_Kvalue (the number of features considered in each node) and m_FeatTree (the number of features considered for each tree) are set to the value passed using setOptions() or the default value if it isn't specified in setOptions(). The default value is `m_Kvalue = (int) log2(n_features) + 5` and `m_FeatTree = (int) sqrt(n_features*2) + 60`. These default values were found using the artificial datasets. We tried to maintain the accuracy and improving the speedup as much as possible for all of the different combinations of number of instances and number of features.

If the default number for m_FeatTree is greater than the total number of features, m_FeatTree is set to m_features and m_Kvalue is set to log2(n_features) + 1 (the same as the Weka implementation or the previous implementations of FRF).

If we want to calculate **feature importance** using the new method, then the algorithm makes sure there will be some trees with a given feature and some others without that feature. We know that the expected number of trees with a feature is `nTrees/(n_features/m_FeatTree)`, so we modify m_FeatTree, if it's necessary, in order to keep the last expression between two boundaries.

`minTrees < nTrees/(n_features/m_FeatTree) < nTrees - minTrees`

Then an object of the class FastRFBagging is created. It will be the one that will create the trees of the forest.

# FastRFBagging

This is the class that actually creates the forest. It first process the dataset and converts it from an Instances object to a DataCache object, because the trees will read the data from a DataCache object. Inside the buildClassifier() method, an array of FastRandomTree is created and added to a threadPool. This allows us to execute the construction of the trees in parallel. When the trees are already built, it takes for each tree, an array of booleans that indicates the inBag instances. Then the OOB error is calculated, also in parallel.

After the construction of the tree it calculates the feature importance and the feature interactions if it was specified in the options.

# DataCache

This class helps us to access the data from the dataset in a more efficient way. 

# FastRandomTree

The calculations for this class start in the run() method. This method creates its own copy of the DataCache object (it only makes a deep copy of the fields that will be modified during the construction of the tree) and makes the first recursive call of the builTree() method.

