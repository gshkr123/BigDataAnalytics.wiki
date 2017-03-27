### Name: Sri Harsha Kumar Raja Golla
### Class ID: 10

### Write a TensorFlow program for the following Task. a.Implement a CNN model for image classification for the datasets that you consider relevant to your project. b.Report accuracy and time to build the CNN model. c.Visualizations (Tensor Board): training, loss, weights etc

In machine learning, a convolutional neural network (CNN, or ConvNet) is a type of feed-forward artificial neural network in which the connectivity pattern between its neurons is inspired by the organization of the animal visual cortex. Individual cortical neurons respond to stimuli in a restricted region of space known as the receptive field. The receptive fields of different neurons partially overlap such that they tile the visual field. The response of an individual neuron to stimuli within its receptive field can be approximated mathematically by a convolution operation. Convolutional networks were inspired by biological processes and are variations of multilayer perceptrons designed to use minimal amounts of preprocessing. They have wide applications in image and video recognition, recommender systems and natural language processing.

Here we have considered Caltech 101 dataset and performed our operations in tensorflow. Below are the screenshots of my program

1)Program Code
[[https://github.com/gshkr123/BigDataAnalytics/blob/master/Lab%20Assignment%209/Documentation/code.PNG]]

2)Output with an **accuracy of 91.6%**
[[https://github.com/gshkr123/BigDataAnalytics/blob/master/Lab%20Assignment%209/Documentation/output.PNG]]

3)Tensorboard Graphs
[[https://github.com/gshkr123/BigDataAnalytics/blob/master/Lab%20Assignment%209/Documentation/conv.JPG]]

[[https://github.com/gshkr123/BigDataAnalytics/blob/master/Lab%20Assignment%209/Documentation/conv2.JPG]]

[[https://github.com/gshkr123/BigDataAnalytics/blob/master/Lab%20Assignment%209/Documentation/Graph.JPG]]

**Cross Entropy**
[[https://github.com/gshkr123/BigDataAnalytics/blob/master/Lab%20Assignment%209/Documentation/cr-entr.JPG]]

**Accuracy**
[[https://github.com/gshkr123/BigDataAnalytics/blob/master/Lab%20Assignment%209/Documentation/accu.JPG]]

### Develop a Web-based Application for Visual Question Answering that is relevant to your own project including the following featuresa.Google Conversation APIb.Question answering for imagesc.Connect it to Clarifai API or Spark API

Here we have created our project and generated a .war file. Once the .war file is generated we now deployed our project to heroku. Below are the screenshots of my deployment
[[https://github.com/gshkr123/BigDataAnalytics/blob/master/Lab%20Assignment%209/Documentation/herokudeploy.png]]

[[https://github.com/gshkr123/BigDataAnalytics/blob/master/Lab%20Assignment%209/Documentation/herokudeploy1.png]]

Once we deployed our app to heroku we then give the heroku application link in our api.ai agent and use this to interact and get the results on the local host.
Below are the screenshots of the Conversation API

1)Agent Creation
[[https://github.com/gshkr123/BigDataAnalytics/blob/master/Lab%20Assignment%209/Documentation/api.ai_cars.png]]

2)Adding our heroku link in webhook
[[https://github.com/gshkr123/BigDataAnalytics/blob/master/Lab%20Assignment%209/Documentation/api.ai_cars_webhook.png]]

Now we test our agent using Google Conversation API on web simulator

3)Asking to show cars
[[https://github.com/gshkr123/BigDataAnalytics/blob/master/Lab%20Assignment%209/Documentation/cars_convo.png]]

We get the results as below
[[https://github.com/gshkr123/BigDataAnalytics/blob/master/Lab%20Assignment%209/Documentation/Cars.png]]

4)Asking to show ferrari and bugatti cars
[[https://github.com/gshkr123/BigDataAnalytics/blob/master/Lab%20Assignment%209/Documentation/ferarri%20n%20bugatti_convo.png]]

Showing the ferrari images
[[https://github.com/gshkr123/BigDataAnalytics/blob/master/Lab%20Assignment%209/Documentation/ferrari.png]]

Showing the Bugatti cars
[[https://github.com/gshkr123/BigDataAnalytics/blob/master/Lab%20Assignment%209/Documentation/bugatti.png]]

In this way we can use the conversation api and get the results out of it.
