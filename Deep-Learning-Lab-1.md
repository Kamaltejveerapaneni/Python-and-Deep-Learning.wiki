**Lab 3 :Deep Learning**<br>
Team ID:- 13<br>
Partner 1: Kamal Tej Veerapaneni   	Id - 31<br>
Partner 2: Vinay Maturi	             Id - 17<br>
**YouTube Link:** https://youtu.be/km6JzkaLBYU<br>

**Introduction:**<br>
In this Lab Assignment we have worked on the following tasks.<br>
	1)Pick a dataset and plot loss and accuracy values<br>
	2)Implement Linear and Logistic regressions<br>
	3)Showing the graphs in tensor board <br>
	4)Changing various features and calculating loss and accuracy<br>
**Question 1:**<br>
1. Implement the Linear Regression with any data set of your choice except the datasets being discussed in the class<br>
a. Show the graph in TensorBoard<br>
b. Plot the loss and then change the below parameter and report your view how the result changes in each case<br>
a.	learning rate<br>
b.	batch size<br>
c.	optimizer<br>
d.	activation function<br>

**Workflow:** <br>
The result is shown using Tensor board .here we can see the code and Loss value for each case required.<br>
Important to note: for linear regression cases, you would need to use mse or mae as the loss,and you could't use softmax as activation (since the output of the model isn't supposed to be probabilities).<br>


**Observations:**<br>
Here we make some observations on loss and accuracy values.Since this question focuses on loss we can see various loss values.As we can observe below when I decrease the batchsize from 128 to 64 with same number of epochs(10) we can see a decrease in loss value form 0.06…to 0.05…<br>
And when we change the optimizer from rms to sgd we can see an increase in loss for epochs=10,batchsize=128<br>
As such many observations can be made which were given below with each feature <br>


**Code Snippet + Loss Values:**<br>
Batch Size:128<br>
Epoch:10<br>
Optimizer: rmsprop<br>
Activation Function: relu   <br>                          Loss:0.0659
 ![](https://github.com/Kamaltejveerapaneni/Python-and-Deep-Learning/blob/master/Lab%20Assignments/Lab_Assignment_3/documentation/linear/lin-10-128-rms.png)
<br>

![](https://github.com/Kamaltejveerapaneni/Python-and-Deep-Learning/blob/master/Lab%20Assignments/Lab_Assignment_3/documentation/linear/10-128.png)
Graph Link for tensor board:<br>

 ![](https://github.com/Kamaltejveerapaneni/Python-and-Deep-Learning/blob/master/Lab%20Assignments/Lab_Assignment_3/documentation/linear/tensor.png)
<br>

Batch Size:128<br>
Epoch:30<br>
Optimizer: rmsprop<br>
Activation Function: relu<br>

 ![](https://github.com/Kamaltejveerapaneni/Python-and-Deep-Learning/blob/master/Lab%20Assignments/Lab_Assignment_3/documentation/linear/lin-30-128.png)
Batch Size: 64<br>
Epoch: 10<br>
Optimizer: rms prop<br>
Activation Function: relu<br><br>
 
![](https://github.com/Kamaltejveerapaneni/Python-and-Deep-Learning/blob/master/Lab%20Assignments/Lab_Assignment_3/documentation/linear/lin-10-64-rms.png)
<br>
![](https://github.com/Kamaltejveerapaneni/Python-and-Deep-Learning/blob/master/Lab%20Assignments/Lab_Assignment_3/documentation/linear/10-64.png)

Batch Size:64<br>
Epoch:30<br>
Optimizer:rms prop<br>
Activation Function:relu<br>
 

![](https://github.com/Kamaltejveerapaneni/Python-and-Deep-Learning/blob/master/Lab%20Assignments/Lab_Assignment_3/documentation/linear/lin-30-64.png)

Batch Size:64<br>
Epoch:10<br>
Optimizer:sgd<br>
Activation Function:relu<br><br>
 
![](https://github.com/Kamaltejveerapaneni/Python-and-Deep-Learning/blob/master/Lab%20Assignments/Lab_Assignment_3/documentation/linear/lin-10-64-sgd.png)
Batch Size:64<br>
Epoch:30<br>
Optimizer:sgd<br>
Activation Function:relu<br><br>
![](https://github.com/Kamaltejveerapaneni/Python-and-Deep-Learning/blob/master/Lab%20Assignments/Lab_Assignment_3/documentation/linear/lin-30-64-sgd.png)
Batch Size:64<br>
Epoch:10<br>
Optimizer:sgd<br>
Activation Function: sigmoid<br><br>
 ![](https://github.com/Kamaltejveerapaneni/Python-and-Deep-Learning/blob/master/Lab%20Assignments/Lab_Assignment_3/documentation/linear/10-64-sgd-sigmoid.png)

Batch Size:30<br>
Epoch:64<br>
Optimizer: sgd<br>
Activation Function: sigmoid<br><br>

 ![](https://github.com/Kamaltejveerapaneni/Python-and-Deep-Learning/blob/master/Lab%20Assignments/Lab_Assignment_3/documentation/linear/30-64-sgd-sigmoid.png)
**Question 2:**<br>
 Implement *Logistic Regression with any data set of your choice.<br>

a. Show the graph in TensorBoard<br>
b. Show the Loss in TensorBoard<br>
c. use score=model.evaluate(x_text,y_test) and then print(‘test accuracy’, score[1]) to print the accuracy<br>
d. Change three hyperparameter and report how the accuracy changes<br>
Workflow: Dataset is taken (mnist) graph and loss are shown in tensor board<br>
along with accuracy and the outputs on how accuracy changes by changing hyper parameters is shown<br>
Observations:<br>
Here we make some observations on loss and accuracy values..As we can see below when I decrease the batchsize from 128 to 50 with same number of epochs(10) we can see a decrease in loss value form 0.38…to 0.32… and accuracy increases from 0.90 to 0.91<br>
And when we change the optimizer from sgd to rmsprop we can see an decrease in loss from 0.38 to 0.27  and accuracy increases from 0.90 to 0.93 for epochs=10,batchsize=128<br>
As such all the observations that can be made which were given below with each feature 

**Loss and Accuracy Values:**<br>
Batch Size:128<br>
Epoch:10<br>
Optimizer:SGD<br>
Activation Function:softmax<br><br>

![](https://github.com/Kamaltejveerapaneni/Python-and-Deep-Learning/blob/master/Lab%20Assignments/Lab_Assignment_3/documentation/Log/Log-10-128.png)
<br>

**Graph Link for tensor board:**<br>
![](https://github.com/Kamaltejveerapaneni/Python-and-Deep-Learning/blob/master/Lab%20Assignments/Lab_Assignment_3/documentation/Log/output%2010-128.png)

**Loss and Accuracy Values:**<br>
Batch Size:50<br>
Epoch:10<br>
Optimizer:SGD<br>
Activation Function:softmax<br>
![](https://github.com/Kamaltejveerapaneni/Python-and-Deep-Learning/blob/master/Lab%20Assignments/Lab_Assignment_3/documentation/Log/10-50-log.png)
 
**Graph Link for tensor board:**<br>
 
![](https://github.com/Kamaltejveerapaneni/Python-and-Deep-Learning/blob/master/Lab%20Assignments/Lab_Assignment_3/documentation/Log/10-50.PNG)
**Loss and Accuracy Values:**<br>

Batch Size:128<br>
Epoch:20<br>
Optimizer:SGD<br>
Activation Function:softmax<br><br>

![](https://github.com/Kamaltejveerapaneni/Python-and-Deep-Learning/blob/master/Lab%20Assignments/Lab_Assignment_3/documentation/Log/20-128.png)

**Loss and Accuracy Values:** <br>
Batch Size:128<br>
Epoch:10<br>
Optimizer:RMS prop<br>
Activation Function:softmax<br><br>
 ![](https://github.com/Kamaltejveerapaneni/Python-and-Deep-Learning/blob/master/Lab%20Assignments/Lab_Assignment_3/documentation/Log/Log-rmsprop.png)



