[Document](https://github.com/Harshilpatel134/cs5590_python_deep_learning/tree/master/DL_LAB_1/Document)
<br>
[Scource](https://github.com/Harshilpatel134/cs5590_python_deep_learning/tree/master/DL_LAB_1/Scource)
***
 this program is to train the machine so it can identify the hand written number(single digits)
i am using logistic regression on MNIST dataset using tensorflow.
***
[code](https://github.com/Harshilpatel134/cs5590_python_deep_learning/blob/master/DL_LAB_1/Scource/labt1.py)
***
***
## data initialization
![](https://github.com/Harshilpatel134/cs5590_python_deep_learning/blob/master/DL_LAB_1/Document/data.PNG)
## output
![](https://github.com/Harshilpatel134/cs5590_python_deep_learning/blob/master/DL_LAB_1/Document/ouput.PNG)
![](https://github.com/Harshilpatel134/cs5590_python_deep_learning/blob/master/DL_LAB_1/Document/acu.PNG)
## tensorborad graph
![](https://github.com/Harshilpatel134/cs5590_python_deep_learning/blob/master/DL_LAB_1/Document/graph.PNG)

***
Introduction

Logistic regression on MNIST dataset using tensorflow. MNIST dataset contain handwritten number. we will use logistic regression on this dataset to train the machine and then predict the output with test data. here the data will be image of size 28*28 which is converted into gray scale. we are using small size image as we will have the data which is important to train machine as well as we will reduce the time required to train the machine.

Objectives

Objective of this program is to train the machine so it can identify the hand written number(single digits).

Approaches/Methods

We will be using logistic regression to train the machine.
Model:
pred = tf.nn.softmax(tf.matmul(x, W) + b)
softmax method will perform the following operation on it.
softmax = tf.exp(logits) / tf.reduce_sum(tf.exp(logits), dim)
dim – it tell the dimension on which softmax would be performed on. The default value to this argument is -1.
Logits – it is a non empty tensor.it can be only from this types—float64,float32,half.









Workflow

1.import data from tensorflow library example
the data is releated to hand writen numbers
2. setting up the parameters
3.creating placeholder for input
1.  mnist data image of shape 28*28=784
2. the result 0-9 digits recognition
4. Set model weights
5. Construct model
 	tf.nn.softmax(tf.matmul(x, W) + b)

6. Minimize error using cross entropy
7. Gradient Descent with learning rate .01 
8.Initialize the variables (i.e. assign their default value)
9. Start training
1. Run the initializer
2. Training cycle
3.Loop over all batches (batch size=100)
4. Run optimization op (backprop) and cost op (to get loss value)
5. Compute average loss
6. Display logs per epoch step
10. Test model
11. Calculate accuracy







Datasets

MNIST dataset contain handwritten number. we will use logistic regression on this dataset to train the machine and then predict the output with test data. here the data will be image of size 28*28 which is converted into gray scale.

Here the data contain training set of 60000 example.
And test set of 10000 example.

*************************************************************************
Test_x=t10k-images-idx3-ubyte.gz --- it contain test set images of size 1648 kbytes.
test_y=t10k-labels-idx1-ubyte.gz ----  it contain  test set labels of size 4 kbytes.
*************************************************************************
Train_x=train-images-idx3-ubyte.gz ---  it contain training set images of size 9912 kbytes.
train_y=train-labels-idx1-ubyte.gz ---it contain  training set labels of size 28 kbytes.


data initialization:
 

Parameters

We are using learning rate at  0.01. 
We are using the training loops equal to 25.
We will be using a batch size of 100.
We will display each epoch.







Evaluation & Discussion

Graphs:
 

Output:

 



Accuracy:

 

Conclusion

We are getting a accuracy of 0.91 which is not consider  very good.as human normally has an accuracy of 0.95-0.96 so if we can get the accuracy more than 0.97 the model we are using is best.to get a accuracy around .97 we can go for Convolutional nets.
