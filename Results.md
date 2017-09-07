All the executions of the algorithms have been made in a computer with **Intel Core I7 4770S** processor, **16 GB** RAM, **JVM 1.8**, **Weka 3.8** and **Windows 10** (10.0) Enterprise Edition 64 bits OS. The **forest size** has been set to **500**. For each dataset for each algorithm, **5 runs of 10 fold cross-validation** have been executed.

We've tested the algorithm in 45 datasets generated using the RDG1 Weka generator, 45 datasets generated using the Bayes Network Weka generator and 33 real datasets, most of them from the UCI repository. Almost all the datasets have a considerable number of instances or features (or both). That's because we wanted to know which performance FRF_1.0 had on datasets that take a lot of time to build a model. We've based the main conclusions on the real datasets.

The speedup (time Weka / time FRF_1.0) in the real datasets is 1.77 for datasets with less than 1000 attributes and more than 3.54 for the datasets with more than 1000 attributes.

The main conclusion of the results is that FRF_1.0 is faster than its predecessor (FRF_0.99) and RF Weka. The biggest speedup is achieved in datasets where there are lots of attributes. These datasets are also the ones that take more time to train. These are good news, because we have a big improvement in execution time where we need it more.

| Name                            | Time Weka (ms) | Time Weka / Time FRF_1.0 | 
| ------------------------------- | -------------- | ------------------------ |
| gisette_train.arff              | 113693.40      | 2.39                     |
| nomao.arff	                  | 179149.40      | 1.78                     |
| amazon-commerce-reviews.arff	  | 246351.40      | 7.43                     |
| p53_mutants_train.arff	  | 307338.60      | 1.60                     |
| skin-segmentation.arff	  | 460661.20      | 2.38                     |
| dorothea_train.arff	          | 497085.80      | 4.47                     |



The only datasets where FRF_1.0 doesn't win clearly RF Weka are:


| Name                            | Time Weka / Time FRF_1.0 | 
| ------------------------------- | ------------------------ | 
| kdd_ipums_la_97-small.arff      | 1.11                     | 
| kdd_ipums_la_98-small.arff      | 1.03                     |   
| kdd_ipums_la_99-small.arff      | 1.04                     |    
| nursery.arff                    | 0.92                     |

That's because these datasets contain categorical attributes with lots of different values each attribute. This is the case when FRF_1.0 is not faster than RF Weka, because of the **one vs all split** that FRF_1.0 does with the categorical features. If in a future release the one vs all split is changed with a normal split, FRF_1.0 will probably be clearly faster than RF Weka in that type of datasets.

![SpeedUp](https://github.com/jordipiqueselles/FastRandomForest/blob/master/results/speedUp.png)

The accuracy of FRF_1.0 compared to Weka is more or less the same. The small difference in accuracy that we can see could be noise. However, `amazon-commerce-reviews.arff` has a huge increase in accuracy (14.53 points) and `ohscal.wc.arff` has a noticeable decrease in accuracy (-5.26 points). It's not easy to explain why this two datasets have this strange behaviour. Despite this estrange fact, the mean accuracy of the two classifiers is almost the same. The difference is 0.24 points (FRF is slightly better). With this results, we can conclude that picking only a subset of features for each tree in the way that we do doesn't hurt the accuracy.

![Difference in accuracy](https://github.com/jordipiqueselles/FastRandomForest/blob/master/results/difference%20in%20accuracy.png)

Here is the link to the folder with the results in an Excel document:


[https://github.com/jordipiqueselles/FastRandomForest/tree/master/results](https://github.com/jordipiqueselles/FastRandomForest/tree/master/results)