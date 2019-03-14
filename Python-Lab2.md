# Python-Lab2

**Team member 1:** Siva Sameer Krishna. Yarlagadda

**class Id:** 44

**Team Member 2:** Sai Nagarjuna. Kolla

**Class Id:** 18

**1.**

Patient dataset is taken and is analyzed for null values with isnull().sum(). 

Comfort column has null vlaues and these nulls are replaced with mean.

Data is scaled with Standard scalar before classifiers are built.

Data is split into test and training sets and clasification techniques are performed to determine comfort level of the patient.

Naive bayes, SVM, KNN classifiers are built and accuracy score is calculated.

**Program:**

![](https://github.com/sameer999/CSEE-5590-Python/blob/master/Lab-2/Documentation/1_1.JPG)

![](https://github.com/sameer999/CSEE-5590-Python/blob/master/Lab-2/Documentation/1_2.JPG)

**Output:**

![](https://github.com/sameer999/CSEE-5590-Python/blob/master/Lab-2/Documentation/1_output.JPG)



**3.**

Read the given input file and perform text analysis using NLP techniques such as tokenization, lemmatization and n-grams using nltk package.

Input text is read from the file and it is tokenized using the word_tokenize() method.

Lemmatization is applied to each word token obtained above using WordNetLemmatizer().

Trigrams are generated for the word tokens obtained from the tokenization using ngrams() from nltk.util package.

Frequency of the trigrams are calculated with Counter() from Collections package.

Top 10 trigrams are extracted with most_common().

To find the sentences containing the most repeated trigrams, given input is tokenized into sentences using sent_tokenize() present in nltk package. Each sentence is then validated using the words in top 10 trigrams. Sentences containing the top 10 trigrams are then extracted and concatenated.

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




 

