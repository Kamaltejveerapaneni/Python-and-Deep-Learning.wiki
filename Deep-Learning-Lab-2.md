**Lab 4 :Deep Learning**<br>
Team ID:- 13<br>
Partner 1: Kamal Tej Veerapaneni Id - 31<br>
Partner 2: Vinay Maturi	Id - 17<br>
[Youtube Link](https://youtu.be/2Y-uJLyzy-Y)<br>

[Github source code link](https://github.com/Kamaltejveerapaneni/Python-and-Deep-Learning/tree/master/Lab%20Assignments/Lab_Assignment_4)<br>



**Introduction:**<br>

In this Lab Assignment we have worked on the following tasks.<br>
1.	Load a New data set (different from class)<br>
2.	Implement the text classification with CNN, RNN/LSTM model <br>
3.	Compare the results of CNN and RNN/LSTM models, for the text classification<br>
4.	Implement the image classification with CNN model<br>


**Question 1:**<br>
Implement the text classification with CNN model, with a new dataset which is not used in the class<br>

**Workflow:** <br>
The result is shown using Tensor board .Here we can see the code along with Loss and Accuracy values <br>
Important to note: Used a different data set known as collections.csv and shown the graph plots<br>


**Code Snippet + Loss and Accuracy Values:**<br>
Batch Size:512<br>
Epoch:20<br>
Optimizer: Adam<br>
Activation Function: relu                         Loss:0.0065 ,Acc:0.9985<br>
![](https://github.com/Kamaltejveerapaneni/Python-and-Deep-Learning/blob/master/Lab%20Assignments/Lab_Assignment_4/documentation/opfirst.PNG)
<br>
**Graphs** <br>
![](https://github.com/Kamaltejveerapaneni/Python-and-Deep-Learning/blob/master/Lab%20Assignments/Lab_Assignment_4/documentation/CNN_Loss.png)
<br>
![](https://github.com/Kamaltejveerapaneni/Python-and-Deep-Learning/blob/master/Lab%20Assignments/Lab_Assignment_4/documentation/CNN_Accuracy.png)
<br>
**Question 2:**<br>
Implement the text classification with RNN/LSTM model, with a new dataset which is not used in the class<br>

**Workflow: **
The result is shown using Tensor board .Here we can see the code along with Loss and Accuracy values<br> 
Important to note: Used a different data set known as collections.csv and shown the graph plots<br>

**Code Snippet + Loss and Accuracy Values:**<br>
Batch Size:512
Epoch:20
Optimizer: Adam
Activation Function: relu                         Loss:0.0919,Acc:0.9662<br>

![](https://github.com/Kamaltejveerapaneni/Python-and-Deep-Learning/blob/master/Lab%20Assignments/Lab_Assignment_4/documentation/second.PNG)
<br>
**Graphs** <br>
![](https://github.com/Kamaltejveerapaneni/Python-and-Deep-Learning/blob/master/Lab%20Assignments/Lab_Assignment_4/documentation/second_loss.png)
<br>
![](https://github.com/Kamaltejveerapaneni/Python-and-Deep-Learning/blob/master/Lab%20Assignments/Lab_Assignment_4/documentation/second_accuracy.png)
<br>
**Question 3:**<br>

Compare the results of CNN and RNN/LSTM models, for the text classification (same dataset for 2 models to compare) and describe, which model is best for the text classification based on your results<br>
          
**Workflow:** 
The result is shown using Tensor board .Here we can see the code along with Loss and Accuracy values <br>
Important to note: Used a different data set known as collections.csv and shown the graph plots<br>

**Code Snippet + Loss and Accuracy Values:**<br>
Batch Size:512<br>
Epoch:20<br>
Optimizer: Adam<br>
Activation Function: relu                         Loss:0.3573 , Acc:0.8525<br>

![](https://github.com/Kamaltejveerapaneni/Python-and-Deep-Learning/blob/master/Lab%20Assignments/Lab_Assignment_4/documentation/third.PNG)
<br>
**Graphs** <br>
![](https://github.com/Kamaltejveerapaneni/Python-and-Deep-Learning/blob/master/Lab%20Assignments/Lab_Assignment_4/documentation/third_loss.png)
<br>
![](https://github.com/Kamaltejveerapaneni/Python-and-Deep-Learning/blob/master/Lab%20Assignments/Lab_Assignment_4/documentation/third_accuracy.png)
<br>



**Question 4:**<br>
Implement the image classification with CNN model, with a new dataset which is not used in the class (E.g. CIFAR 10 dataset)<br>

**Workflow:** <br>
The result is shown using Tensor board .Here we can see the code along with Loss and Accuracy values <br>
Important to note: Used a different data set known as CIFAR-100 <br>
**Code Snippet + Loss Values:**<br>
Epoch:3<br>
Learning rate:0.01<br>
Optimizer: sgd<br>
Activation: relu<br>
Loss:3.9<br>
Accuracy:11.33<br>

![](https://github.com/Kamaltejveerapaneni/Python-and-Deep-Learning/blob/master/Lab%20Assignments/Lab_Assignment_4/documentation/fourth.PNG)

<br>




