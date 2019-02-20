# 1. Implementing Naive Bayesian classifier

Iris dataset is imported from local file system using a default function read_csv() in pandas. 

Data is divided into Training data(80%) and testing data(20%) using train_test_split().

Classifier is created by using GaussianNB().

**Using Cross validation:**

Classifier is then trained by feeding it with training data.

Predict the class label by using Features of testing data.

**Evaluating the model on testing part:**

This predicted value is then compared with known class label and evaluation parameters like accuracy, precision, recall are determined to calculate how the model works.

**Program:**

![](https://github.com/sameer999/CSEE-5590-Python/blob/master/ICP4/Documentation/Screenshot%20(166).png)

**Output:**

![](https://github.com/sameer999/CSEE-5590-Python/blob/master/ICP4/Documentation/Screenshot%20(167).png)




# ****2. Linear SVM****

Iris dataset is imported from 'datasets' which is present in sklearn library.

Data is divided into Training data(80%) and testing data(20%) using train_test_split().

Linear SVM Classifier is created by using SVC(kernel = 'linear').

Classifier is then trained by feeding it with training data.

Predict the class label by using Features of testing data.

This predicted value is then compared with known class label and evaluation parameters like accuracy, precision, recall are determined to calculate how the model works.

**Linear SVM** has the **better accuracy** with 0.9666666666666667 than Naive bayes classifier(0.9333333333333333).

Linear SVM works better for this dataset.

**Program:**

![](https://github.com/sameer999/CSEE-5590-Python/blob/master/ICP4/Documentation/Screenshot%20(168).png)

**output:**

![](https://github.com/sameer999/CSEE-5590-Python/blob/master/ICP4/Documentation/Screenshot%20(169).png)




# 3.SVM with RBF(radial basis function) kernel 

Iris dataset is imported from 'datasets' which is present in sklearn library.

Data is divided into Training data(80%) and testing data(20%) using train_test_split().

Linear SVM Classifier is created by using SVC(kernel = 'rbf').

Classifier is then trained by feeding it with training data.

Predict the class label by using Features of testing data.

This predicted value is then compared with known class label and evaluation parameters like accuracy, precision, recall are determined to calculate how the model works.

**RBF kernel SVM** has the **better accuracy** with 1 since it maps the samples into **multi dimensional space**.

**Program:**

![](https://github.com/sameer999/CSEE-5590-Python/blob/master/ICP4/Documentation/Screenshot%20(170).png)

**Output:**

![](https://github.com/sameer999/CSEE-5590-Python/blob/master/ICP4/Documentation/Screenshot%20(171).png)

# References:

1. https://www.datacamp.com/community/tutorials/naive-bayes-scikit-learn

2. https://www.datacamp.com/community/tutorials/svm-classification-scikit-learn-python

3. https://stackabuse.com/implementing-svm-and-kernel-svm-with-pythons-scikit-learn



