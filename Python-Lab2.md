# Python-Lab2

**Team member 1:** Siva Sameer Krishna. Yarlagadda

**class Id:** 44

**Team Member 2:** Sai Nagarjuna. Kolla

**Class Id:** 18

**1.**

Patient dataset is taken and is analyzed for null values with isnull().sum() method. 

Categorical attributes are converted to numeric type.

Comfort column has null values and these nulls are replaced with their respective mean value.

Data is scaled with Standard scalar before classifiers are built.

Data is split into test and training sets and classification techniques are performed to determine comfort level of the patient.

Naive bayes, SVM, KNN classifiers are built and accuracy score is calculated.

KNN classifier gives better accuracy.

**Program:**

![](https://github.com/sameer999/CSEE-5590-Python/blob/master/Lab-2/Documentation/1_1.JPG)

![](https://github.com/sameer999/CSEE-5590-Python/blob/master/Lab-2/Documentation/1_2.JPG)

**Output:**

![](https://github.com/sameer999/CSEE-5590-Python/blob/master/Lab-2/Documentation/1_output.JPG)



**2.**

holiday.csv dataset is loaded and correlation is calculated between all columns.

Since correlation values for all columns with 1st column are greater than 0.6, all those columns are considered for clustering.

Data is pre-processed and normalized with Standard scalar.

K-means clustering is then applied with k=3 obtained from elbow method.

Silhouette score and elbow method graphs are displayed.

**Program:**

![](https://github.com/sameer999/CSEE-5590-Python/blob/master/Lab-2/Documentation/2_1.JPG)

![](https://github.com/sameer999/CSEE-5590-Python/blob/master/Lab-2/Documentation/2_2.JPG)

**Output:**

Elbow method:

![](https://github.com/sameer999/CSEE-5590-Python/blob/master/Lab-2/Documentation/2_o1.JPG)

Clusters:

![](https://github.com/sameer999/CSEE-5590-Python/blob/master/Lab-2/Documentation/2_o2.JPG)

Silhouette score:

![](https://github.com/sameer999/CSEE-5590-Python/blob/master/Lab-2/Documentation/2_o3.JPG)



**3.**

Read the text from given input file and perform text analysis using NLP techniques such as tokenization, lemmatization and n-grams using nltk package.

Text is read from the input file and it is tokenized using the word_tokenize() method.

Lemmatization is applied to each word token obtained above using WordNetLemmatizer().

Trigrams are generated for the word tokens obtained from the tokenization using ngrams() from nltk.util package.

Frequency of the trigrams are calculated with Counter() from Collections package.

Top 10 trigrams are extracted with most_common().

To find the sentences containing the most repeated trigrams, given input is again tokenized into sentences using sent_tokenize() present in nltk package. Each sentence is then validated using the words in top 10 trigrams. Sentences containing the top 10 trigrams are then extracted and concatenated.

**Program:**

![](https://github.com/sameer999/CSEE-5590-Python/blob/master/Lab-2/Documentation/3_1.JPG)

![](https://github.com/sameer999/CSEE-5590-Python/blob/master/Lab-2/Documentation/3_2.JPG)

**Output:**

Word tokens:

![](https://github.com/sameer999/CSEE-5590-Python/blob/master/Lab-2/Documentation/3_wtokens.JPG)

Lemmatized words:

![](https://github.com/sameer999/CSEE-5590-Python/blob/master/Lab-2/Documentation/3_lemmatization.JPG)

Trigrams:

![](https://github.com/sameer999/CSEE-5590-Python/blob/master/Lab-2/Documentation/3_trigrams.JPG)

Top10 trigrams and their frequency:

![](https://github.com/sameer999/CSEE-5590-Python/blob/master/Lab-2/Documentation/3_top10trigrams_1.JPG)

![](https://github.com/sameer999/CSEE-5590-Python/blob/master/Lab-2/Documentation/3_top10trigrams_2.JPG)

Sentence tokens:

![](https://github.com/sameer999/CSEE-5590-Python/blob/master/Lab-2/Documentation/3_sentencetokens.JPG)

Sentences containing the top10 trigrams are extracted and concatenated:

![](https://github.com/sameer999/CSEE-5590-Python/blob/master/Lab-2/Documentation/3_extracrated_sentences_concatenated.JPG)


**4.**

Servo.csv dataset is taken to perform regression.

Categorical attributes are converted to numeric type by map() function.

Correlation is calculated between columns to determine necessary attributes for building the regressor.

Target is 'pgain'.

'vgain' has correlation of 0.8 and remaining attributes have less than 0.5 hence these features are dropped from training set.

Data is split into training and test data.

Train data is then scaled using Standard scaler.

Regression model is created, trained using features and predicted the target values.

Evaluation metrics such as Variance, Mean Square Error are calculated and ploy for actual and predicted values are displayed.

**Program:**

![](https://github.com/sameer999/CSEE-5590-Python/blob/master/Lab-2/Documentation/4_1.JPG)

![](https://github.com/sameer999/CSEE-5590-Python/blob/master/Lab-2/Documentation/4_2.JPG)

**Output:**

Variance and Mean Square Error:

![](https://github.com/sameer999/CSEE-5590-Python/blob/master/Lab-2/Documentation/4_o1.JPG)

![](https://github.com/sameer999/CSEE-5590-Python/blob/master/Lab-2/Documentation/4_o2.JPG)


**References:**

1.[https://www.datacamp.com/courses/multiple-and-logistic-regression](https://www.datacamp.com/courses/multiple-and-logistic-regression)

2.[https://www.datacamp.com/courses/supervised-learning-with-scikit-learn](https://www.datacamp.com/courses/supervised-learning-with-scikit-learn)

3.[https://www.datacamp.com/courses/linear-classifiers-in-python](https://www.datacamp.com/courses/linear-classifiers-in-python)

4.[https://www.datacamp.com/community/tutorials/naive-bayes-scikit-learn](https://www.datacamp.com/community/tutorials/naive-bayes-scikit-learn)










 

