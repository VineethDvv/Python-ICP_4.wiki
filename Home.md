# Python Deep Learning ICP 4
***
## Name       : VINEETH DUDIPALLI
## CLASS ID   : 11

1 . Implementing Naïve Bayes method using scikit-learn library Use iris dataset available in https://umkc.box.com/s/pm3cebmhxpnczi6h87k2lwwiwdvtxyk8Use cross validation to create training and testing part Evaluate the model on testing part

**Objective**: The objective of the first question is to implement Naive Bayes using the scikit-learn by using iris dataset.

**Approach**: We will select the data first on which we will be doing operations, after selecting the data we will divide some data for testing and remaining for training. We will fit the train data in the required model and with which we will be testing our accuracy score with left over data, that is test data.

**Parameters**: We will be dealing with so many parameters like data set samples and data set samples and features. Some of the other are test size which passed to tell how much of data is divided for testing and random state which will fix the state in which data is processed.

**Conclusion**: Therefore the trained data model will be tested with testing data which will show the accuracy of the model.   
 

Code-

![](https://github.com/VineethDvv/Python-ICP_4/blob/master/screenshots/task_1%20Code_1.PNG)
![](https://github.com/VineethDvv/Python-ICP_4/blob/master/screenshots/task_1%20Code_2.PNG)

Output-

![](https://github.com/VineethDvv/Python-ICP_4/blob/master/screenshots/task_1%20output.PNG)

2. Implement linear SVM method using scikit library Use the samedataset above Which algorithm you got better accuracy? Can you justify why?

**Objective**: To compare the linear SVM method using scikit library with pervious one that is Naive Bayes.

**Approach**: The approach is similar to the previous one, we divide the data for testing and training and when we define the model for it we will be fit the data using SVM linear method and find the accuracy.

**Parameters**: The parametrs are similar to the previous method, the difference is we send the linear as a parameter for this one and rbf as a parameter to next question.

**Conclusion**: By seeing the outputs of the previous question and present question we can make out that linear SVM and Naive Bayes has got the same accuracy( i.e 0.9666666666666667)

 
Code-

![](https://github.com/VineethDvv/Python-ICP_4/blob/master/screenshots/task_2%20code_1.PNG)
![](https://github.com/VineethDvv/Python-ICP_4/blob/master/screenshots/task_2%20code_2.PNG)

Output-

![](https://github.com/VineethDvv/Python-ICP_4/blob/master/screenshots/task_2%20output.PNG)


3. use the SVM with RBF kernel on the same dataset. How the result changed?

**Objective**: In this we will try fitting the same data set on SVM and RBF kernel dataset, then observe the result.

**Approach**: The approach is similar to previous models, here we will do two times for two models this SVM with linear once and SVM with RBF kernel once.

**Parameters** : Similar to the previous one, in SVC function we pass linear for linear SVM and rbf for rbf kernell.  

**Conclusion** : From the output of the third question we can observe that the accuracy of the linear SVM(0.966) is higher than the accuracy of the rbf kernell(0.9)

Code-

![](https://github.com/VineethDvv/Python-ICP_4/blob/master/screenshots/task_3%20code_1.PNG)
![](https://github.com/VineethDvv/Python-ICP_4/blob/master/screenshots/task_3%20code_2.PNG)

Output-

![](https://github.com/VineethDvv/Python-ICP_4/blob/master/screenshots/task_3%20output.PNG)
