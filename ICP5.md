Filling the null values:

1.

If the feature has more null values and it has no (or less) with our target class, then we can ignore that feature while training the model. This helps in building the model more efficiently and also in less time.


2.

We can ignore the records with null values, while training the model. If more number of records have null values, then ignoring such records results in loss of data.


3.

Replacing null values with mean, median, mode etc if the feature values are numeric.

If the feature values are categorical or mixed, then they can be imputed with the most frequent observations.

4.

Using a Machine Learning model, Predicting the missing values can also be done.




 