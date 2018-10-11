
**LAB ASSGINMENT 2**<br>
Team ID:- 13<br>
Partner 1: **Kamal Tej Veerapaneni**    Id - 31<br>
Partner 2: **Vinay Maturi**	            Id - 17<br>
***

**YouTube Link:** https://youtu.be/xSwrpo3Yhlo 
***


**Introduction:**<br>
In this Lab Assignment we have worked on the following tasks.<br>
	1)Pick a dataset and plot each category that is available along with creating a prediction model and evaluating it<br>
	2)Implement Support Vector Machine Classification<br>
	3)Take an Input file and perform lemmatization, bigram and its frequency…etc <br>
	4)Reporting views on the KNN algorithm and how it changes with K<br>
**Objectives:**<br>
Applying dictionaries, array, and iterations in strings for finding the first non-repeated characters in string.<br>
Looping, splitting and respective methods are used for removing contents from file_1 which are present in also file_2<br>
Creating 2 lists for each class and then using a loop we can remove the members from python class list who are in common with the web development class.<br>
Using various classes, constructors  inheritance and attribute keywords like **kw different sections of the task were completed.<br>
Downloaded the html webpages which contain a table  and parsed it using beautifulsoup library.<br>


**Question 1:**<br>
Pick any dataset from the dataset sheet in the class sheet <br>
a) Plot how many of each category is available in your dataset (you can use seaborn library or matplotlib)<br> 
b)Create one prediction model based on Naïve Bayes Classification and evaluate your model
**Workflow**: <br>
The result is predicted using a NievBayers and the resultant prediction is plotted with all the catagories that are present in the dataset<br>
**Code Snippet:** <br>
![](https://github.com/Kamaltejveerapaneni/Python-and-Deep-Learning/blob/master/Lab%20Assignments/Lab_Assignment_2/Documentation/1_code.PNG)

**Output:** <br>
![](https://github.com/Kamaltejveerapaneni/Python-and-Deep-Learning/blob/master/Lab%20Assignments/Lab_Assignment_2/Documentation/1_output.PNG)


Here we plot some of the categories remaining can be found in **documentation folder**
Plot 1:<br>
![](https://github.com/Kamaltejveerapaneni/Python-and-Deep-Learning/blob/master/Lab%20Assignments/Lab_Assignment_2/Documentation/1_fig_1.png)
<br>
Plot 2:<br>
![](https://github.com/Kamaltejveerapaneni/Python-and-Deep-Learning/blob/master/Lab%20Assignments/Lab_Assignment_2/Documentation/1_fig_4.png)
<br>
**Question 2**:<br>
Implement Support Vector Machine classification:<br>
a)Apply SVC with kernel“poly” degree =4<br>
b)Apply SVC with “rbf”kernel<br>
c)Change gamma and C parameters in the model to see how the result may change<br>
d)Report the accuracy of the model on both models separately andwith which parameters you got better result.<br>

**Workflow:** SVM model is implemented on diabetes dataset by importing it and then by applying SVC with kernel “poly” and “RBF, the results are compared. Fomr the outputs we can say that the RBF model gives more accuracy than  poly model.<br>
<br>
**CODE:** 
![](https://github.com/Kamaltejveerapaneni/Python-and-Deep-Learning/blob/master/Lab%20Assignments/Lab_Assignment_2/Documentation/2_code.PNG)
<br>
**Output:**
![](https://github.com/Kamaltejveerapaneni/Python-and-Deep-Learning/blob/master/Lab%20Assignments/Lab_Assignment_2/Documentation/2_output.PNG)
 

**Question 3:**<br>
Write a program in which take an Input file. Use the simple approach below to summarize a text file:
a. Read a file
b. Apply lemmatization on the words
c. Apply the bigram on the text
d. Calculate the word frequency (bi-gram frequency) of the words (bi-grams)
f. Choose top five bi-grams that have been repeated most
g. Go through the original text that you had in the file
h. Find all the sentences with those most repeated bi-grams
i. Extract those sentences and concatenate
j. Enjoy the summarization
**Workflow:** A file is taken as an input and limmitization is applied to the word present in the text file, then bigrams are generated from the file. The top most repeated bigrams are found and then the respective sentences containing the top bigrams are concatenated.<br>
**CODE:**
![](https://github.com/Kamaltejveerapaneni/Python-and-Deep-Learning/blob/master/Lab%20Assignments/Lab_Assignment_2/Documentation/3_code.PNG)
 
**Output:**<br> 

![](https://github.com/Kamaltejveerapaneni/Python-and-Deep-Learning/blob/master/Lab%20Assignments/Lab_Assignment_2/Documentation/3_output.PNG)


**Question 4:**
<br> 
Report your views on the k nearest neighbor algorithm when we change the K how it will affect the accuracy. Provide a good justification for the changes of the accuracy when we change the amount of K. For example: compare the accuracy when K=1 and K is a big number like 50, why the accuracy will change.<br>
**WorkFlow:**<br>
As the knn gives different accuracies with different k-values.The accuracies are observed as follows. The accuracies completely depends on how the model divides the dataset into trainginset and test set and k values. One of such outputs is as follows.<br>
**Code Snippet:**
![](https://github.com/Kamaltejveerapaneni/Python-and-Deep-Learning/blob/master/Lab%20Assignments/Lab_Assignment_2/Documentation/4_code.PNG) 
<br>

**Output:**
![](https://github.com/Kamaltejveerapaneni/Python-and-Deep-Learning/blob/master/Lab%20Assignments/Lab_Assignment_2/Documentation/4_output.PNG) 
<br>


Thank you..
