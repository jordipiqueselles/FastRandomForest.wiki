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