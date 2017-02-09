## Name: Sri Harsha Kumar Raja Golla
## Class ID: 10

###1 a)Implement to build a linear regression model for selected two parameters for chimpanzee’s daily movement, activities and interaction. Define your own datasets.

## Linear Regression: 
Linear regression is an approach for modeling the relationship between a scalar dependent variable y and one or more explanatory variables (or independent variables) denoted X.

Here in our case we have keenly observed the data and according to the need of the situation we chose 2 important paramenters namely **"Location"** and **"Activity"** such that we can run a linear regression on this data to find out the importance and relation between these parameters that could help us in acheiving our goals. We have taken a data set consisting of various random values associated with the location and activities of the Chimpanzees. Here we have partitioned the data into training(95%) and testing(5%) data sets. Our goal is to find a model with the least training error which states that the model is near to accurate.

Below we can find the screeenshots of the input provided to the program and the output obtained.

###Program Screenshot
[[https://github.com/gshkr123/BigDataAnalytics/blob/master/Lab%20Assignment%203/Documentation/LinReg%20prog.png]]

### Program Input 
[[https://github.com/gshkr123/BigDataAnalytics/blob/master/Lab%20Assignment%203/Documentation/LinReg%20input2.png]]

### Program output
[[https://github.com/gshkr123/BigDataAnalytics/blob/master/Lab%20Assignment%203/Documentation/LinReg%20output.PNG]]

###1 b)Implement K-Means clustering for the clusters of the chimpanzee’s activities. Define your own data sets. 

## kMeans Clustering:
k-means clustering is a method of vector quantization, originally from signal processing, that is popular for cluster analysis in data mining. k-means clustering aims to partition n observations into k clusters in which each observation belongs to the cluster with the nearest mean, serving as a prototype of the cluster. This results in a partitioning of the data space into Voronoi cells.

Here in this problem we have taken a randon data set consisting of a set of values and provided the same as an input to the program. Below are the screenshots of the input provided and the training error calculated for the values.

###Program
[[https://github.com/gshkr123/BigDataAnalytics/blob/master/Lab%20Assignment%203/Documentation/kMeans%20Program.png]]

###Program Input Values
[[https://github.com/gshkr123/BigDataAnalytics/blob/master/Lab%20Assignment%203/Documentation/KMeans%20Input1.png]]

###Program Output Values
[[https://github.com/gshkr123/BigDataAnalytics/blob/master/Lab%20Assignment%203/Documentation/KMeans%20Output.PNG]]

###2.Build a simple application to give the summary of a video by using Clarifai API. Using OpenImg Library to the key-frame images from the clarifai API

##Video Annotation:
The goal of this is to create annotations for every main frame that is generated from an input video using the Keyframe detection alogrithm. It is a 2 step process

###Input Video--->Key Frame Detection(Key frames generated)---->KeyFrames given as Input to Clarifai APi ---> Annotations Generated.

We have run a program to detect the keyframes and then provided the same to the clarifai api to produce the annotations.Below are the screenshots of the input and output.

###Program
[[https://github.com/gshkr123/BigDataAnalytics/blob/master/Lab%20Assignment%203/Documentation/Vid%20Anno%20Prgm.png]]

###Video Sample Input
[[https://github.com/gshkr123/BigDataAnalytics/blob/master/Lab%20Assignment%203/Documentation/Video%20Annotation%20Input.png]]

###Key Frames generated
[[https://github.com/gshkr123/BigDataAnalytics/blob/master/Lab%20Assignment%203/Documentation/KeyFrameDetectionOutput.png]]

###MainFrames generated
[[https://github.com/gshkr123/BigDataAnalytics/blob/master/Lab%20Assignment%203/Documentation/mainFrames.png]]

###Annotations created for all the mainframes
[[https://github.com/gshkr123/BigDataAnalytics/blob/master/Lab%20Assignment%203/Documentation/Video%20Annotation%20Output.png]]

###Summary of the annotations:
I have taken a video clip from a cartoon series and given as an input. From the annotations obtained I have summarized the video annotation in the below mentioned lines.

***"A woman with religious outfit has entered an indoor location of a church where a guy with a overcoat and another woman were present. The guy and the woman in the church have seen the lady coming in and were in a mood that the lady was in a fasionable religious attire".*** 




