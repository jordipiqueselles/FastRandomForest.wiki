All the executions of the algorithms have been made in a computer with **Intel Core I7 4770S** processor, **16 GB** RAM, **JVM 1.8**, **Weka 3.8** and **Windows 10** (10.0) Enterprise Edition 64 bits OS. The **forest size** has been set to **500**. For each dataset for each algorithm, **5 runs of 10 fold cross-validation** have been executed.

We've tested the algorithm in 45 datasets generated using the RDG1 Weka generator, 45 datasets generated using the Bayes Network Weka generator and 36 real datasets, most of them from the UCI repository. Almost all the datasets have a considerable number of instances or features (or both). That's because we wanted to know the which performance FRF_1.0 had on datasets that take a lot of time to build a model. We've based the main conclusions on the real datasets.

The speedup (time Weka / time FRF_1.0) in the real datasets is 1.6 for datasets with less than 1000 attributes and more than 4 for the datasets with more than 1000 attributes.

The main conclusion of the results is that FRF_1.0 is faster than its predecessor (FRF_0.99) and RF Weka. The biggest speedup is achieved in datasets where there are lots of attributes. These datasets are also the ones that take more time to train. These are good news, because we have a big improvement in execution time where we need it more.

| Name                            | Time Weka (ms) | Time Weka / Time FRF_1.0 | 
| ------------------------------- | -------------- | ------------------------ |
| gisette_train.arff              | 113693.40      | 2.69                     |
| nomao.arff	                  | 179149.40      | 1.70                     |
| amazon-commerce-reviews.arff	  | 246351.40      | 9.08                     |
| p53_mutants_train.arff	  | 307338.60      | 1.79                     |
| skin-segmentation.arff	  | 460661.20      | 2.57                     |
| dorothea_train.arff	          | 497085.80      | 5.35                     |



The only datasets where RF Weka is clearly faster than FRF_1.0 are:


| Name                            | Time Weka / Time FRF_1.0 | 
| ------------------------------- | ------------------------ | 
| kdd_ipums_la_97-small.arff      | 0.45                     | 
| kdd_ipums_la_98-small.arff      | 0.59                     |   
| kdd_ipums_la_99-small.arff      | 0.80                     |    

That's because these datasets contain only categorical attributes with lots of different values each attribute. This is the case when FRF_1.0 can be slower than RF Weka, because of the **one vs all split** that FRF_1.0 does with the categorical features. If in a future release the one vs all split is change with a normal split, FRF_1.0 will probably be faster than RF Weka in that type of datasets.

The accuracy of FRF_1.0 compared to Weka is more or less the same. The small difference in accuracy that we can see could be noise. However, there's 3 outliers. The mean difference of accuracy between FRF_1.0 and Weka for the real datasets is ___, so we can conclude that picking only a subset of features for each tree in the way that we do doesn't hurt the accuracy.

Here is the link to the folder with the results in CSV format:


[https://github.com/jordipiqueselles/FastRandomForest/tree/master/results](https://github.com/jordipiqueselles/FastRandomForest/tree/master/results)