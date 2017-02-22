## Name: Sri Harsha Kumar Raja Golla
## Class ID: 10

### A)Write a spark program for the following Machine Learning Task. Create  your  own  dataset  for  Image  Classification  Problem.  Use  the  workflow  as  discussed  in  the Tutorial  4 Session  using  any  classification  algorithm  (e.g.,  Random  Forest,  Naïve  Bayes)  excluding Decision Tree. Report the accuracy and confusion matrix obtained.


Image classification is the process of classifying the images defined in a dataset into thier own categories is called Image Classification. Here we considered a dataset consisting of images from 10 different categories. Considering the system specifications I took 70% images in the training dataset and 30% other different images in the test dataset.

The image classification goes in the below way

Image-->Split Into Various Parts -->Generate Key Distributors -->Creating Histograms -->Creating the Confusion Matrix for images-->Finding the Accuracy of the whole model.

As we have considered a less amount of pictures we have obtained an ACCURACY of 0.32653061224489793

Below are the screenshots of all the stages of the program

### 1)Image Classification Program
[[https://github.com/gshkr123/BigDataAnalytics/blob/master/Lab%20Assignment%204/Documentation/Img%20Cls%20Prgm.png]]

### 2)Dataset
[[https://github.com/gshkr123/BigDataAnalytics/blob/master/Lab%20Assignment%204/Documentation/Dataset.png]]

### 3)Key Descriptors
[[https://github.com/gshkr123/BigDataAnalytics/blob/master/Lab%20Assignment%204/Documentation/key%20descr.png]]

### 4)Histogram's Created
[[https://github.com/gshkr123/BigDataAnalytics/blob/master/Lab%20Assignment%204/Documentation/histogram.png]]

### 5)Confusion Matrices creation
[[https://github.com/gshkr123/BigDataAnalytics/blob/master/Lab%20Assignment%204/Documentation/confu%20matrix.png]]

### 6)Predicting the images
[[https://github.com/gshkr123/BigDataAnalytics/blob/master/Lab%20Assignment%204/Documentation/prediction.png]]

### 7)Accuracy obtained for the model
[[https://github.com/gshkr123/BigDataAnalytics/blob/master/Lab%20Assignment%204/Documentation/Accuracy.png]]
--------------------------------------------------------------------------------------------------------------------------
***

### B)Write a client application using the Spark API to connecting between Spark and your client. Your client can be either Web application or Android application. Refer to Tutorial 5 Spark API tutorial.

Here I have created a web application which uses the data set provided as test and traininig data sets and run the client program with scala that consists of Image classification technique and on the top of it I have used a web page for the users to select their choice of images and predict the class.

Below are the screenshots of the program

###1)Program for Image Class prediction
[[https://github.com/gshkr123/BigDataAnalytics/blob/master/Lab%20Assignemnt%205/Documentation/prediction.png]]

###2)After running the program ie starting the local server we have to input the command in CMD and this gives us the local host
[[https://github.com/gshkr123/BigDataAnalytics/blob/master/Lab%20Assignemnt%205/Documentation/cmd.png]]

###3)Now prediction of a dessert image
[[https://github.com/gshkr123/BigDataAnalytics/blob/master/Lab%20Assignemnt%205/Documentation/Prediction1.png]]

###4)One more prediction now for an orange
[[https://github.com/gshkr123/BigDataAnalytics/blob/master/Lab%20Assignemnt%205/Documentation/prediction2.png]]

And in this way we are able to predict the class of particular images.
-------------------------------------------------------------------------------------------------------------------------
***

###C)Build a simple application to have a conversion using Google Conversation Actions API about the summary you had generated about your video. Refer to Tutorial 5 Conversion Actions API tutorial

The goal of this task is to create a model where we can interact with the Google Assistant which is customized into our own needs. We chose to build an interactive system taking the scenario of our Video Annotation program which we have done in the previous lab. I have created various 
1)Intents,
2)Entities and 
3)A set of questions in the created intents and corresponding Answers.

Below you can find the screenshots of my conversation with the Google Web Simulator along with the intents and entities.

###1)Intents
[[https://github.com/gshkr123/BigDataAnalytics/blob/master/Lab%20Assignemnt%205/Documentation/Intents.png]]

###2)Entities
[[https://github.com/gshkr123/BigDataAnalytics/blob/master/Lab%20Assignemnt%205/Documentation/Entities.png]]

###3)Conversations
[[https://github.com/gshkr123/BigDataAnalytics/blob/master/Lab%20Assignemnt%205/Documentation/Websimu.png]]

[[https://github.com/gshkr123/BigDataAnalytics/blob/master/Lab%20Assignemnt%205/Documentation/Websimu2.png]]
