**Correlation:**

![](https://github.com/sameer999/CSEE-5590-Python/blob/master/ICP5/Documentation/Screenshot%20(172).png)

**K-means clustering:**

Program:

![](https://github.com/sameer999/CSEE-5590-Python/blob/master/ICP5/Documentation/Screenshot%20(173).png)

![](https://github.com/sameer999/CSEE-5590-Python/blob/master/ICP5/Documentation/Screenshot%20(174).png)

Output:

![](https://github.com/sameer999/CSEE-5590-Python/blob/master/ICP5/Documentation/Screenshot%20(175).png)

**Silhouette Score:**

![](https://github.com/sameer999/CSEE-5590-Python/blob/master/ICP5/Documentation/Screenshot%20(176).png)


**Filling the null values:**

1.

If the feature has more null values and it has no (or less) with our target class, then we can ignore that feature while training the model. This helps in building the model more efficiently and also in less time.


2.

We can ignore the records with null values, while training the model. If more number of records have null values, then ignoring such records results in loss of data.


3.

Replacing null values with mean, median, mode etc if the feature values are numeric.

If the feature values are categorical or mixed, then they can be imputed with the most frequent observations.

4.

Using a Machine Learning model, Predicting the missing values can also be done.

In the given dataset Age is strongly correlated with the Target, so replacing the null values with mean is right approach.

**References:**

1.https://www.datacamp.com/community/tutorials/k-means-clustering-python


  





 