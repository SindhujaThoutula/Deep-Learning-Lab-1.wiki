**LAB 1 DEEP LEARNING**

**NAME : SINDHUJA THOUTULA**

**CLASS ID : "48"**

**STUDENT ID : 16245916**

**TASK**

1.Implement the Logistic regression with new data set which is not used in class

2.Show the graph in TensorBoard

3.Change the hyperparameter and compare the result

**INTRODUCTION :**

“Tensorflow” which is one of the Python Libraries is widely implemented by the users to perform the numerical computations that are being created by Google. 
It plays the vital role of being a key library that can be helpful in creating the Deep Learning library models directly.
The foremost usage of Tensorflow is the “Computation of Graphs”.

**OBJECTIVES :**

The aim of this task is to perform the acitivity of Logistic Regression through the tensorflow library with any data set considered, to evaluate and quote about the graph obtained in the tensorboard and furthermore to make few changes to the hyperparameters and to compute the results thereby. 

**APPROACH:**

Tried developing the code for the calculation of Logistic Regression by considering the mnist dataset (one of the datasets considered from the library of  Tensorflow ) through the usage of  “Tensorflow” library. 
Also, used the graph visualization commands to attain the graph in the tensorboard of the Logistic Regression calculated through the above step. 
Later, the parameters are being changed to calculate even more results  in different ways.

**WORKFLOW:**

The dataset is read first which contains the images of the written digits “0-9”.
A vector is created for each picture. (784 featured).
The parameters are initialized where the values of learning rate, training epochs and batch size, display step are considered. 
The graph inputs are considered and then the model weights and bias are set and the model is constructed using the prediction function and the error is minimized and after the looping, the average loss is calculated and then the accuracy is calculated. 
By adjusting the hypoparameters we can even change the accuracy and loss values.

**Code :**

![](https://github.com/SindhujaThoutula/Deep-Learning-Lab-1/blob/master/Document/A.PNG)

![](https://github.com/SindhujaThoutula/Deep-Learning-Lab-1/blob/master/Document/B.PNG)

![](https://github.com/SindhujaThoutula/Deep-Learning-Lab-1/blob/master/Document/C.PNG)

**Code Execution Screenshots :** 

![](https://github.com/SindhujaThoutula/Deep-Learning-Lab-1/blob/master/Document/ASS1.PNG)

![](https://github.com/SindhujaThoutula/Deep-Learning-Lab-1/blob/master/Document/ASS2.PNG)

**Code Output Obtained :** 

![](https://github.com/SindhujaThoutula/Deep-Learning-Lab-1/blob/master/Document/O.PNG)

![](https://github.com/SindhujaThoutula/Deep-Learning-Lab-1/blob/master/Document/O2.PNG)

From the above output it is noted as the Accuracy value is “0.9134”.

**DATASETS:**

Considered the “mnist” dataset from the Tensorflow library to attain the Logistic Regression. 

**PARAMETERS:**

I have considered the parameters to be the learning rate, the training epochs, the batch size and the display step. 
The values considered of them are as follows : 

•Learning_rate 

•Training_epochs

•Batch_size 

•Display_step

**EVALUATION:**

**GRAPHS OBTAINED IN TENSORBOARD :**

When parameters are considered as :

Learning rate = 0.01

Training epochs = 25

Batch size = 100

Logs_path = 1, the graphs are obtained as follows for the accuracy and loss in tensorboard. 

![](https://github.com/SindhujaThoutula/Deep-Learning-Lab-1/blob/master/Document/Sindhu1.PNG)

![](https://github.com/SindhujaThoutula/Deep-Learning-Lab-1/blob/master/Document/Sindhu2.PNG)

![](https://github.com/SindhujaThoutula/Deep-Learning-Lab-1/blob/master/Document/Sindhu3.PNG)

Accuracy obtained : 0.9134

**GRAPH OBTAINED AFTER CHANGING THE HYPERPARAMETERS :** 

After changed Hypoparameters are considered : 

Learning_rate= 0.9

Training_epochs=50

Batch_size=100

Logs_path= 10.

The graphs are obtained as below in tensorboard where the accuracy appears to be growing gradually while the loss gets decreased on the increase of the batchsize and by increasing the learning rate and adjusting it to the value where the accuracy becomes maximum and the size gets adjust to give the value “0”.

![](https://github.com/SindhujaThoutula/Deep-Learning-Lab-1/blob/master/Document/Sindhu4.PNG)

![](https://github.com/SindhujaThoutula/Deep-Learning-Lab-1/blob/master/Document/Sindhu5.PNG)

![](https://github.com/SindhujaThoutula/Deep-Learning-Lab-1/blob/master/Document/Sindhu6.PNG)

![](https://github.com/SindhujaThoutula/Deep-Learning-Lab-1/blob/master/Document/Sindhu7.PNG)

Accuracy obtained : 0.9213

**CONCLUSIONS:**

Hence from the above performed programming,  it can be concluded that using Tensorflow, it is a kind of easy and perfect to calculate Logistic Regression, also by adjusting the parameter values we can calculate and stop the epochs where they become minimum while calculating the graph and also the hyperparameters are changed to attain the results better way through which the accuracy can be improved and the loss can be minimized. 

Accuracy calculated at first instance : 0.9134

Accuracy calculated after changing the hypoparameter : 0.9213

This way, if we continue to change, we can attain Higher accuracy and adjust the echos where the value becomes null.

**REFERENCES :** 

http://ebook.pldworld.com/_eBook/Packt%20Publishing%20Limited/9781786468574-GETTING_STARTED_WITH_TENSORFLOW.pdf

https://web.stanford.edu/class/cs20si/2017/lectures/notes_03.pdfv

https://www.tensorflow.org/programmers_guide/summaries_and_tensorboard

www.stackoverflow.com

www.tensorflow.com

www.deeplearning/tensorflow.com

www.udacity.com

www.deeplearningbook.org

**SOURCE CODE :**

https://github.com/SindhujaThoutula/Deep-Learning-Lab-1/tree/master/Source


