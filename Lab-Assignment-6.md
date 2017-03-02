### Name: Sri Harsha Kumar Raja Golla
### Class Id: 10

### 1)Create   your   own   dataset   for   Image   Classification/Object   Detection   Problem.   Handle   fuzzy classification/object  detection  task  using  at  least  two  classification  algorithms  (e.g.,  Decision  Tree, Random Forest, Naïve Bayes). Report the accuracy and confusion matrix obtained.

As a part of the above question I took a video as an input to the program and a couple of my desired objects from the video. Our aim is that once we run the Object detection program it should highlight the objects which we have predefined in the program. 

I have run the Object detection program and below are the screenshots of the same.

* ### Object Detection Program
[[https://github.com/gshkr123/BigDataAnalytics/blob/master/Lab%20Assignment%206/Documentation/prgmobjdet.png]]

* ### Output of Object detection the whole image is provided which has been detected.
[[https://github.com/gshkr123/BigDataAnalytics/blob/master/Lab%20Assignment%206/Documentation/Object%20Detection3.png]]

[[https://github.com/gshkr123/BigDataAnalytics/blob/master/Lab%20Assignment%206/Documentation/Object%20Detection5.png]]

*### A Partial image is given for detection 
[[https://github.com/gshkr123/BigDataAnalytics/blob/master/Lab%20Assignment%206/Documentation/Object%20Detection6.png]]

[[https://github.com/gshkr123/BigDataAnalytics/blob/master/Lab%20Assignment%206/Documentation/Object%20Detection7.png]]

Once we have run this program we have now run the Feature extraction program with the same images and get the features as points in the output file. Once these are generated we can the use the output files to run the Decision tree algorithm and find out the Accuracy and confusion matrix.

Here as our video consists of only one object i.e Lion we were able to produce one text file as output for the same.

Below are the screenshots for the Feature extraction program

* Program screenshot
[[https://github.com/gshkr123/BigDataAnalytics/blob/master/Lab%20Assignment%206/Documentation/prgmfeatextr.png]]

* Screenshots of input and output
[[https://github.com/gshkr123/BigDataAnalytics/blob/master/Lab%20Assignment%206/Documentation/featextrip.png]]

[[https://github.com/gshkr123/BigDataAnalytics/blob/master/Lab%20Assignment%206/Documentation/featextrop.png]]

Now as mentioned earlier we have run the decision tree algorithms i.e random forest and the Decision tree and below are the screenshots for the same.

* ### Using Decision Tree Algorithm
[[https://github.com/gshkr123/BigDataAnalytics/blob/master/Lab%20Assignment%206/Documentation/DTImgClas.png]]

Accuracy and Confusion matrix for only one class Lion is predicted.
[[https://github.com/gshkr123/BigDataAnalytics/blob/master/Lab%20Assignment%206/Documentation/DTAccuracy%26conf.png]]

* ### Using Random Forest Algorithm
[[https://github.com/gshkr123/BigDataAnalytics/blob/master/Lab%20Assignment%206/Documentation/RFImgClas.png]]

Accuracy and Confusion matrix for only one class Lion is predicted.
[[https://github.com/gshkr123/BigDataAnalytics/blob/master/Lab%20Assignment%206/Documentation/RFAccuracy%26conf1.png]]

### 2)Write an Android application  
### a)Image classification (fuzzy) and object detection through the Spark API   
### b)Image classification/object detection using Clarifei API https://www.clarifai.com/api Refer to Tutorial 6 for fuzzy image classification/object detection

I have used the Spark API with annotations and created an Android API which detects the object and gives out the annotations of that particular object as well.

Below are the screenshots of the same.

[[https://github.com/gshkr123/BigDataAnalytics/blob/master/Lab%20Assignment%206/Documentation/Screenshot_20170301-195935.png]]

Now as per the given question we have to implement the same object detection using Clarifai API. I have created another Android App for this. Here we can select our own image from the gallery and pass the same to the Clarifai using the API calls and we can in return get the result. Below are the screenshots for the Clarifai API

[[https://github.com/gshkr123/BigDataAnalytics/blob/master/Lab%20Assignment%206/Documentation/Clarifai3.png]]

[[https://github.com/gshkr123/BigDataAnalytics/blob/master/Lab%20Assignment%206/Documentation/Clarifai1.png]]

[[https://github.com/gshkr123/BigDataAnalytics/blob/master/Lab%20Assignment%206/Documentation/Clariofai2.png]]