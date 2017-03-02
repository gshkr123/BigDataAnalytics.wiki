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
[[https://github.com/gshkr123/BigDataAnalytics/blob/master/Lab%20Assignment%206/Documentation/Accuracy%26conf.png]]

* ### Using Random Forest Algorithm
[[https://github.com/gshkr123/BigDataAnalytics/blob/master/Lab%20Assignment%206/Documentation/RFImgClas.png]]

Accuracy and Confusion matrix for only one class Lion is predicted.
[[https://github.com/gshkr123/BigDataAnalytics/blob/master/Lab%20Assignment%206/Documentation/RFAccuracy%26conf.png]]
