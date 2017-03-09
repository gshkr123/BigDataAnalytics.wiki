## Name: Sri Harsha Kumar Raja Golla
## Class ID:10

### Write a TensorFlow program for the following Task. 
### a.Implement linear regression for dataset that is not covered in class (e.g. Boston Dataset -https://archive.ics.uci.edu/ml/datasets/Housing).
### b.Plot training cost using Matplotlib in python. c.Implement cross-validation (Optional)

Our goal of this assignment is to generate a linear regression model using one of the existing data sets. Here in my case I have opted the Boston data set and built a model based on this data set.

Overview of Boston dataset

   Concerns housing values in suburbs of Boston.
   * Number of Instances: 506
   * Number of Attributes: 13 continuous attributes (including "class"
                         attribute "MEDV"), 1 binary-valued attribute.
   * Attribute Information:

    1. CRIM      per capita crime rate by town
    2. ZN        proportion of residential land zoned for lots over 
                 25,000 sq.ft.
    3. INDUS     proportion of non-retail business acres per town
    4. CHAS      Charles River dummy variable (= 1 if tract bounds 
                 river; 0 otherwise)
    5. NOX       nitric oxides concentration (parts per 10 million)
    6. RM        average number of rooms per dwelling
    7. AGE       proportion of owner-occupied units built prior to 1940
    8. DIS       weighted distances to five Boston employment centres
    9. RAD       index of accessibility to radial highways
    10. TAX      full-value property-tax rate per $10,000
    11. PTRATIO  pupil-teacher ratio by town
    12. B        1000(Bk - 0.63)^2 where Bk is the proportion of blacks 
                 by town
    13. LSTAT    % lower status of the population
    14. MEDV     Median value of owner-occupied homes in $1000's

So now we have imported various libraries we needed for implementing the Linear regression model which are 
       * matplotlib
       * sklearn
       * pandas

After we import these libraries we can now retreive the boston data and start building our model. I have then split the data into testing and training sets and calculated the training and testing errors.

Below are the screenshots of the program

1) Program Screenshot
[[https://github.com/gshkr123/BigDataAnalytics/blob/master/Lab%20Assignment%207/Documentation/Capture.PNG]]

2)Once we run the program we obtain the below output
[[https://github.com/gshkr123/BigDataAnalytics/blob/master/Lab%20Assignment%207/Documentation/Output1.PNG]]

[[https://github.com/gshkr123/BigDataAnalytics/blob/master/Lab%20Assignment%207/Documentation/Output2.PNG]]

3)Representation of Plot (Price of House Vs No. of rooms per dwelling)
[[https://github.com/gshkr123/BigDataAnalytics/blob/master/Lab%20Assignment%207/Documentation/Graph.PNG]]

In this way we have calculated the testing cost, training cost, weights, bias and MSE are as below

Training cost= 36.2497 W= 3.35098 b= -2.07693 
Testing... (Mean square loss Comparison)
Testing cost= 1.42109e-14
Absolute mean square loss difference: 36.2497


