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

Plots for Loss and MAE are visualised on the Tensorboard.

![](https://github.com/sameer999/CSEE-5590-Python-Deep_Learning/blob/master/Lab-3/Documentation/1_tensorboard1.JPG)

![](https://github.com/sameer999/CSEE-5590-Python-Deep_Learning/blob/master/Lab-3/Documentation/1_tensorboard2.JPG)

**1b.**

i. when learning rate is changed

![](https://github.com/sameer999/CSEE-5590-Python-Deep_Learning/blob/master/Lab-3/Documentation/1_lr_0.01_1.JPG)

![](https://github.com/sameer999/CSEE-5590-Python-Deep_Learning/blob/master/Lab-3/Documentation/1_lr_0.01_2.JPG)

![](https://github.com/sameer999/CSEE-5590-Python-Deep_Learning/blob/master/Lab-3/Documentation/1_lr_0.01_3.JPG)

ii. when batch size is changed from 256 to 64

![](https://github.com/sameer999/CSEE-5590-Python-Deep_Learning/blob/master/Lab-3/Documentation/1_batch_size_256_1.JPG)

![](https://github.com/sameer999/CSEE-5590-Python-Deep_Learning/blob/master/Lab-3/Documentation/1_batch_size_256_2.JPG)

![](https://github.com/sameer999/CSEE-5590-Python-Deep_Learning/blob/master/Lab-3/Documentation/1_batch_size_256_3.JPG)


iii. when optimizer is changed Adam to SGD

![](https://github.com/sameer999/CSEE-5590-Python-Deep_Learning/blob/master/Lab-3/Documentation/1_sgd_1.JPG)

![](https://github.com/sameer999/CSEE-5590-Python-Deep_Learning/blob/master/Lab-3/Documentation/1_sgd_2.JPG)

![](https://github.com/sameer999/CSEE-5590-Python-Deep_Learning/blob/master/Lab-3/Documentation/1_sgd_3.JPG)

iv. when activation function is changed 'tanh' to 'sigmoid'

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

i. when activation function is changed from 'softmax' to 'sigmoid'

![](https://github.com/sameer999/CSEE-5590-Python-Deep_Learning/blob/master/Lab-3/Documentation/2_activation_sigmoid_1.JPG)

![](https://github.com/sameer999/CSEE-5590-Python-Deep_Learning/blob/master/Lab-3/Documentation/2_activation_sigmoid_2.JPG)

![](https://github.com/sameer999/CSEE-5590-Python-Deep_Learning/blob/master/Lab-3/Documentation/2_activation_sigmoid_3.JPG)

ii. when epochs are decreased from 100 to 50

![](https://github.com/sameer999/CSEE-5590-Python-Deep_Learning/blob/master/Lab-3/Documentation/2_epochs_50_1.JPG)

![](https://github.com/sameer999/CSEE-5590-Python-Deep_Learning/blob/master/Lab-3/Documentation/2_epochs_50_2.JPG)

![](https://github.com/sameer999/CSEE-5590-Python-Deep_Learning/blob/master/Lab-3/Documentation/2_epochs_50_3.JPG)

iii. when optimizer is changed from Adam to SGD

![](https://github.com/sameer999/CSEE-5590-Python-Deep_Learning/blob/master/Lab-3/Documentation/2_optimizer_sgd_1.JPG)

![](https://github.com/sameer999/CSEE-5590-Python-Deep_Learning/blob/master/Lab-3/Documentation/2_optimizer_sgd_2.JPG)

![](https://github.com/sameer999/CSEE-5590-Python-Deep_Learning/blob/master/Lab-3/Documentation/2_optimizer_sgd_3.JPG)











