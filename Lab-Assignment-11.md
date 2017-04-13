### Name: Sri Harsha Kumar Raja Golla
### Class ID: 10

### Q)Write a TensorFlow program for the following Task. 
### a.Generate captions for your own dataset that is not covered in class tutorial using the model provided.
### b.Generate 4 captions for each image. (Beam Search k=4)

The objective of this assignment is to generate captions for our images. For this we are considering a dataset and training the images and obtaining the individual captions out of these images. We are then using this data to generate captions to our dataset.

And for an image we can generate as many captions as possible with the help of a variable called Beam variable. Here as per the guidelines we are generating 4 different captions for every image considered. Each caption consists of a score which tells us about the realtion of the caption to that image.

Below are the screenshots of the program

1) Caption Generator Program
[[https://github.com/gshkr123/BigDataAnalytics/blob/master/Lab%20Assignment%2011/Documentation/Caption%20Generator_Prgm.PNG]]

2) We then run the interface to generate the captions
[[https://github.com/gshkr123/BigDataAnalytics/blob/master/Lab%20Assignment%2011/Documentation/Run_Interface_Prgm.PNG]]

3) Captions generated for the 1st image
[[https://github.com/gshkr123/BigDataAnalytics/blob/master/Lab%20Assignment%2011/Documentation/1stimgcap.PNG]]

4) Captions generated for the 2nd image
[[https://github.com/gshkr123/BigDataAnalytics/blob/master/Lab%20Assignment%2011/Documentation/img2cap.PNG]]

5) Captions generated for the 3rd image
[[https://github.com/gshkr123/BigDataAnalytics/blob/master/Lab%20Assignment%2011/Documentation/img3cap.PNG]]

6) Captions generated for the 4th image
[[https://github.com/gshkr123/BigDataAnalytics/blob/master/Lab%20Assignment%2011/Documentation/img4cap.PNG]]
--------------------------------------------------------------------------------------------------------------------------
### 2Q)Web based Q and A
### a.Develop a web based question and answering system similar to that covered in class. 
### b.Develop Q & A that is related to your project.

This section deals with the interaction of human and the program using the Google Conversation API. This can be achieved by uploading the image classification tensorflow project to heroku and linking it with the web based UI. This way when we ask for a certain class of images the image is then queried in the tensorflow application and then the corresponding images are displayed in the Web UI.

At first we have created a local host and then connected this app with the frontend. Below are the screenshots of the same

1) npm start
[[https://github.com/gshkr123/BigDataAnalytics/blob/master/Lab%20Assignment%2011/Documentation/npm.png]]

2)Heroku deployment
[[https://github.com/gshkr123/BigDataAnalytics/blob/master/Lab%20Assignment%2011/Documentation/Heroku_deploy.png]]

3) Intents created in api.ai for our model
[[https://github.com/gshkr123/BigDataAnalytics/blob/master/Lab%20Assignment%2011/Documentation/intents.png]]

4) Showing cars
[[https://github.com/gshkr123/BigDataAnalytics/blob/master/Lab%20Assignment%2011/Documentation/bikes.png]]

[[https://github.com/gshkr123/BigDataAnalytics/blob/master/Lab%20Assignment%2011/Documentation/image.png]]

5) Showing Bikes
[[https://github.com/gshkr123/BigDataAnalytics/blob/master/Lab%20Assignment%2011/Documentation/bikes.png]]

[[https://github.com/gshkr123/BigDataAnalytics/blob/master/Lab%20Assignment%2011/Documentation/image1.png]]

6) Showing Cycles
[[https://github.com/gshkr123/BigDataAnalytics/blob/master/Lab%20Assignment%2011/Documentation/cycles.png]]

[[https://github.com/gshkr123/BigDataAnalytics/blob/master/Lab%20Assignment%2011/Documentation/image2.png]]

