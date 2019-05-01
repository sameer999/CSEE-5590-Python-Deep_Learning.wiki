**Team member 1:** Siva Sameer Krishna. Yarlagadda

**class Id:** 44

**Team Member 2:** Sai Nagarjuna. Kolla

**class Id:** 18

**1.**

**Implementing Linear regression using Keras Sequential Model**

Dataset used: crimedata.csv

Contains 500+ records with 14 columns

First 13 columns are taken as features and last column 'medv' as target.

A Keras Sequential model is created with following features and it is evaluated.

train data: 70% & test data: 30%

3 layers with activation functions: 'tanh', 'relu', 'relu'

optimizer: SGD()

learning rate: 0.1

epochs: 25

![](https://github.com/sameer999/CSEE-5590-Python-Deep_Learning/blob/master/Lab-3/Documentation/1_1.JPG)


![](https://github.com/sameer999/CSEE-5590-Python-Deep_Learning/blob/master/Lab-3/Documentation/1_2.JPG)


**1a.**


**Plots for Loss and MAE are visualised on the Tensorboard.**

![](https://github.com/sameer999/CSEE-5590-Python-Deep_Learning/blob/master/Lab-3/Documentation/1_tensorboard1.JPG)


![](https://github.com/sameer999/CSEE-5590-Python-Deep_Learning/blob/master/Lab-3/Documentation/1_tensorboard2.JPG)


**1b.**

**i. when learning rate is changed from 0.1 to 0.01**

**Loss increases** slightly and accuracy decreases slightly.

![](https://github.com/sameer999/CSEE-5590-Python-Deep_Learning/blob/master/Lab-3/Documentation/1_lr_0.01_1.JPG)


![](https://github.com/sameer999/CSEE-5590-Python-Deep_Learning/blob/master/Lab-3/Documentation/1_lr_0.01_2.JPG)


![](https://github.com/sameer999/CSEE-5590-Python-Deep_Learning/blob/master/Lab-3/Documentation/1_lr_0.01_3.JPG)


**ii. when batch size is changed from 256 to 64**

**Accuracy increases** and loss decreases.

![](https://github.com/sameer999/CSEE-5590-Python-Deep_Learning/blob/master/Lab-3/Documentation/1_batch_size_256_1.JPG)


![](https://github.com/sameer999/CSEE-5590-Python-Deep_Learning/blob/master/Lab-3/Documentation/1_batch_size_256_2.JPG)


![](https://github.com/sameer999/CSEE-5590-Python-Deep_Learning/blob/master/Lab-3/Documentation/1_batch_size_256_3.JPG)


**iii. when optimizer is changed Adam to SGD**

**Loss increases** and Accuracy decreases.

![](https://github.com/sameer999/CSEE-5590-Python-Deep_Learning/blob/master/Lab-3/Documentation/1_sgd_1.JPG)


![](https://github.com/sameer999/CSEE-5590-Python-Deep_Learning/blob/master/Lab-3/Documentation/1_sgd_2.JPG)


![](https://github.com/sameer999/CSEE-5590-Python-Deep_Learning/blob/master/Lab-3/Documentation/1_sgd_3.JPG)


**iv. when activation function is changed 'tanh' to 'sigmoid'**

**Accuracy increases** and loss decreases.

![](https://github.com/sameer999/CSEE-5590-Python-Deep_Learning/blob/master/Lab-3/Documentation/1_sigmoid_1.JPG)


![](https://github.com/sameer999/CSEE-5590-Python-Deep_Learning/blob/master/Lab-3/Documentation/1_sigmoid_2.JPG)


![](https://github.com/sameer999/CSEE-5590-Python-Deep_Learning/blob/master/Lab-3/Documentation/1_sigmoid_3.JPG)




**2.**

**Implementing Logistic regression **

Dataset used: heart.csv

Contains 300+ records with 14 columns

First 13 columns are taken as features and last column 'target' as target.

**2a.**

**Data is normalized in the range of [0,1] before fed into the model.**

Then it is converted to categorical values.

A Keras Sequential model is created with following features to implement Logistic regresion and it is evaluated.

train data: 75% & test data: 25%

4 layers with activation functions: 'relu', 'tanh', 'relu', 'softmax'

optimizer: Adam()

learning rate: 0.01

epochs: 100

![](https://github.com/sameer999/CSEE-5590-Python-Deep_Learning/blob/master/Lab-3/Documentation/2.JPG)


**2b.**

**Plots for Loss and Accuracy are displayed on Tensorboard**

![](https://github.com/sameer999/CSEE-5590-Python-Deep_Learning/blob/master/Lab-3/Documentation/2_1.JPG)


![](https://github.com/sameer999/CSEE-5590-Python-Deep_Learning/blob/master/Lab-3/Documentation/2_2.JPG)


**2c.**

**Changing 3 hyper parameters and observing the accuracy**

**i. when activation function is changed from 'softmax' to 'sigmoid'**

**Accuracy increases **and loss decreases.


![](https://github.com/sameer999/CSEE-5590-Python-Deep_Learning/blob/master/Lab-3/Documentation/2_activation_sigmoid_1.JPG)



![](https://github.com/sameer999/CSEE-5590-Python-Deep_Learning/blob/master/Lab-3/Documentation/2_activation_sigmoid_2.JPG)



![](https://github.com/sameer999/CSEE-5590-Python-Deep_Learning/blob/master/Lab-3/Documentation/2_activation_sigmoid_3.JPG)



**ii. when epochs are decreased from 100 to 50**

**Accuracy increases** and loss decreases.


![](https://github.com/sameer999/CSEE-5590-Python-Deep_Learning/blob/master/Lab-3/Documentation/2_epochs_50_1.JPG)


![](https://github.com/sameer999/CSEE-5590-Python-Deep_Learning/blob/master/Lab-3/Documentation/2_epochs_50_2.JPG)


![](https://github.com/sameer999/CSEE-5590-Python-Deep_Learning/blob/master/Lab-3/Documentation/2_epochs_50_3.JPG)


**iii. when optimizer is changed from Adam to SGD**

Accurcacy decreases and **loss increases**.


![](https://github.com/sameer999/CSEE-5590-Python-Deep_Learning/blob/master/Lab-3/Documentation/2_optimizer_sgd_1.JPG)


![](https://github.com/sameer999/CSEE-5590-Python-Deep_Learning/blob/master/Lab-3/Documentation/2_optimizer_sgd_2.JPG)


![](https://github.com/sameer999/CSEE-5590-Python-Deep_Learning/blob/master/Lab-3/Documentation/2_optimizer_sgd_3.JPG)


**3.**

**Build a CNN model to implement Image classification**

Dataset : 10-monkey-species.zip

dataset is unzipped initially into training.zip and validation.zip and finally into images.

![](https://github.com/sameer999/CSEE-5590-Python-Deep_Learning/blob/master/Lab-3/Documentation/3_unzipping.JPG)


Loaded into a dataframe after preprocessing. 

Monkey labels are mapped to individual values.

All the images are grouped according to labels and stored in a dictionary.

Then a model is created by adding a layer with 'softmax' activation function and with 10 hidden layers.

batch size: 8

classes: 10 

optimizer: RMSProp()

epochs: 100

Loss and Accuracy graphs are plotted and accuracy is displayed.

![](https://github.com/sameer999/CSEE-5590-Python-Deep_Learning/blob/master/Lab-3/Documentation/3_accuracy.JPG)


**4.**

**Build a CNN model to implement text classification**

Dataset used: movie review dataset (train.tsv, test.tsv)

After loading the dataset into a dataframe, it is tokenized and stemmed with Snowball-Stemmer by avoiding the stopwords.

Both the processed train and test data is concatenated and stored in a dictionary.

Words are then converted to token-id's before fed into the model.

A CNN model is then created with 3 layers.

activation functions: 'relu', 'relu', 'sigmoid'

optimizer: RMSProp()

batch size: 256 

epochs: 5

Model is evaluated for accuracy and is saved finally.

![](https://github.com/sameer999/CSEE-5590-Python-Deep_Learning/blob/master/Lab-3/Documentation/4_1.JPG)


![](https://github.com/sameer999/CSEE-5590-Python-Deep_Learning/blob/master/Lab-3/Documentation/4_2.JPG)


**5. **

**Build a LSTM model to implement text classification**

Dataset: movie review dataset (train.tsv, test.tsv)

After loading the dataset into a dataframe, it is tokenized and stemmed with Snowball-Stemmer by avoiding the stopwords.

Both the processed train and test data is concatenated and stored in a dictionary.

Words are then converted to token-id's before fed into the model.

A LSTM model is then created by adding a layer with 'sigmoid' activation function.

optimizer: Adam()

batch size: 256 

epochs: 5

Model is evaluated for accuracy and is saved finally.

![](https://github.com/sameer999/CSEE-5590-Python-Deep_Learning/blob/master/Lab-3/Documentation/5_1.JPG)


![](https://github.com/sameer999/CSEE-5590-Python-Deep_Learning/blob/master/Lab-3/Documentation/5_2.JPG)


6.

**CNN is better model** than LSTM to obtain better accuracy for text classification with almost same features (learning rate, epochs, batch size).

As the number of epochs are increased, accuracy also increases.


**References:**

1. www.kaggle.com

2. www.datacamp.com














