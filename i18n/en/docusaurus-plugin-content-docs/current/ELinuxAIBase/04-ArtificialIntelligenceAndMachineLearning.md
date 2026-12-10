---
sidebar_position: 3
---
# 3. Artificial intelligence and machine learning

Artificial intelligence is a field of science and technology that studies and develops theories, methods, technologies and applications for simulating and extending human intelligence.

Machine learning is based on **Big data** Machine learning is the science of allowing computers to learn and act like humans, improving their learning in an autonomous way by providing them with data and information in the form of observation and interaction with the real world. Machine learning includes deep learning, reinforcement learning, traditional machine learning, and more.

![image-20231012173930678](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012173930678.png)

**Deep learning** It is made up of a simulated human brain, supporting learning from large amounts of data, learning the inherent patterns and representational levels in these samples of data.

**Enhanced learning** It is the construction of an intelligent body that maximizes the chances of reward in a complex environment, guiding better actions through the perception of the reaction to action by the state of the environment, thus maximizing the benefits.

**Traditional machine learning** It is based on some observational (training) samples, using mathematical methods such as statistics, linear algebra, optimization algorithms, learning from existing data and building predictive models, which are then used for predicting and classifying unknown data.

### 1.1 Machine learning {#11-机器学习}

How do we achieve our definition of human-like learning and action? Let’s explain what machine learning is with a linear regression example.

Given some sample values on the X-Y coordinates, find a straight line that can be expressed as **Sample point value** of **Trends** This is the most basic linear regression problem, in which only one autovariable and one cause variable are used, and the relationship between them can be approximated by a straight line.

![image-20231012110025204](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012110025204.png)

The line can be seen as a function y=ax, where a represents the slope of the line. If it is the line we roughly draw and measure its a, then only the x value is needed to deduce the y value.

But this is limited to a small number of sample points, and if there are large numbers of sample data, relying on the human brain to plot trend lines is inaccurate.



Suppose we design a program to resolve the trendline of the sample points, first defining the trendline formula as y=ax, and then doing the following:

1. First, randomly select the value of a, and replace the x value of the sample point with the y' value, the difference e=(y'-y)^2. This way calculate the difference of all sample points, all differences add up to the total error E_1.

2. Then increase or decrease the value of a: a = a + delta, and this interval of increase or decrease is called the step length value. Recalculate the total error E_2.

3. Compare the values of E_1 and E_2. If E_2 is less than E_1, the total error decreases and the step direction is correct. If E_2 is greater than E_1, the total error increases and the step direction is wrong, and the step direction needs to be modified: delta = - delta.

4. Cycle from step 2 until the error change is no longer reduced.


In this cycle, if the error is large, the delta can be increased to reduce the number of cycles; if the error is already small, the delta can be reduced to improve accuracy.

![image-20231130114937183](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231130114937183.png)

For example, if a_1=a_0+step length value, then all sample points are **Recalculation** Derivative **New error** E_2. Compare the values of E_1 and E_2, if E_2 is less than E_1, the total error decreases and the step direction is correct. If E_2 is greater than E_1, the total error increases and the step direction is wrong, and the step direction needs to be modified.

![image-20231129114300422](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231129114300422.png)

For example, if the original step length is -0.6, the next iteration will,

$$
a_2=a_1+1 = a_0-0.6+1=a_0+0.4
$$
If the total error E decreases after the new iteration, the direction of the step length modification is proved correct. Then iterate for a certain step length in the direction of the total error E until the value of the total error E no longer decreases, and a is the parameter of the best-fit function f(x)=ax for the known sample points. 

![image-20231129114740854](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231129114740854.png)

The method of adjusting the parameters according to the trend of error changes, determining the direction of the force (the greater the error step length, the smaller the error step length) and thus obtaining the lowest error is called **Gradient-down method**。



> &#42;&#42;Q:&#42;&#42; Why is it called gradient-down method?

&#42;&#42;A:&#42;&#42; In our linear regression model, we need to determine the adjustment of step length based on error, calculated by the mean square error function (loss function) as follows:
$$
Cost\text{loss function}:\frac{\sum_{i=1}^n (y^`- y^i)^2}{n} \text{or}\frac{\sum_{i=1}^n (y^`- y^i)^2}{2n}
$$
If we want to calculate the minimum value of the mean square error formula, then to obtain the minimum value of the function, in mathematical methods, we think of inducing and find the residence of the second order bias function. The following shows the results of inducing the mean square error function J(w):
$$
\frac{\partial J(w)}{\partial w}=[\frac{\sum_{i=1}^n (y^`- y^i)^2}{2n}]'\\
=\frac{\sum_{i=1}^n (wx^i - y^i)}{n}x^i
$$
The iterative process of quotient weight w is determined by the direction of the negative gradient (the direction of decreasing error) of the weight w change at each iteration, so that the value of the target function (error function) gradually decreases after each iteration.
$$
w=w-\alpha *\frac{\partial J(w)}{\partial w}\\
\text{where}\alpha\text{is the learning rate}，\frac{\partial J(w)}{\partial w}\text{is the partial derivative of the error function}
$$
Each iteration modifies the weight w value so that it moves along the opposite direction of the partial derivative at the α learning rate.

The loss value Cost in the graph is the error value. Suppose we have a large loss at the point of initial a, and we want to reduce the loss value, we need to move down along the gradient direction of the function (the direction of the function) until we find the lowest point of the loss value (i.e., find the lowest error value).

![image-20231017171103307](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231017171103307.png)

If the number of sample points is large, the iteration process is very intensive, and the computer needs to constantly calculate, analyze, try and error, adjust, and recalculate on a large number of sample points. This process is called the iterative calculation. **Training** The linear regression solution training process is shown in the figure:

![image-20231018110134031](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231018110134031.png)



In the regression analysis, as shown in the figure, the goal of training is to find parameters of a function that describes the patterns between sample points in a large number of sample points. **Machine learning**。

### 1.2 Modeling and fitting {#12-模型和拟合}

Learning from the linear regressions ahead, we know that models need to be built in line with data sets, simple data sets need to be adapted to simple models, and complex data sets need to be adapted to complex models.

![image-20231204143139868](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231204143139868.png)

By observing the two data sets above, we can find that the return line of sample data set 1 can be obtained by building a simple linear model of y=ax+b; sample data set 2 is more complex, and if we use directly the simple linear model of y=ax+b, the return line of sample data set 2 cannot be fitted, we call it **Not fit** In this case, a more complex model, such as y=ax^2, is needed to regression fit the sample dataset.

![image-20231204144750918](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231204144750918.png)

As can be seen from the above figure, the complexity of the model needs to correspond to the complexity of the data set and if complex data are used, there may be inadequacies in using simple models.

![image-20231204150512680](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231204150512680.png)

If the results of machine learning are not fitted high enough, the results vary greatly, called **Not fit** The highest powers can be added, but if too many are added, the correctness rate may decline instead of rising, a phenomenon called the "decrease in accuracy". **Overadaptation** Overfitting to obtain high-precision fitting results makes the model too complex, resulting in unreasonable model parameters, poor performance and predictive power.

![image-20231204150851516](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231204150851516.png)

### 1.3 Linear regression models {#13-线性回归模型}

#### 1.3.1 Realizing simple linear regression {#131-实现简单线性回归}

Assume that some sample point data are provided, for example: &#91;1, 3.5&#93;, &#91;2, 4.7&#93;, &#91;3, 5.3&#93;, &#91;4, 7.1&#93;, &#91;5, 9.6&#93;, &#91;6, 13.5&#93;, &#91;7, 16.2&#93;, &#91;8, 19.4&#93;, &#91;9, 23.2&#93;, &#91;10, 33.8&#93;, and that the location of the sample point in the image is as shown in the following figure:

![image-20231127113825130](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231127113825130.png)

Preconstruct a linear function y=wx, where w is the weight, without taking into account the bias value. Using this line, draw a linear return line to such a base point, where the weight update formula is as follows:
$$
\text{weight update}:w=w-\alpha \frac{1}{m} \times  \sum_{i=1}^m (h_\theta(x^i) - y^i)x_j^i\\
\text{loss function}:cost=\frac{1}{2m} \sum_{i=1}^m (h_\theta(x^i) - y^i)^2
$$



Based on these sample points we build a Python implementation, which performs linear regression predictions for the sample points. The code flowchart is shown below:

![image-20231127112144094](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231127112144094.png)

The code flow is:
 	1. Import the numpy package, which is an array processing package that provides tools for processing n-dimensional arrays, i.e. provides matrix computing capabilities.
 	2. Import matplotlib, which supports Python's 2D visualization drawing library for creating static, animated and interactive visualizations.
 	3. Call the weighted function to calculate the w value in the linear function y = wx.
             	1. Determine whether the number of iterations is met.
             	2. Using weighted values w instead of x values to calculate the predicted value h
             	3. Calculate the difference between predicted value h and true value y
             	4. Solve gradient value
             	5. Update weighting valuesw
             	6. Calculating the loss value
             	7. When the number of iterations is not reached, continue to step 2. When the number of iterations is reached, return the weight value.

4. Use the new weights to predict data.
5. Draw the sample point and return line on the coordinate axis.

#### 1.3.2 Simple linear return code parsing {#132-简单线性回归代码解析}

**Import extension packs to support matrix computations and visualization**

Import of the numpy package, an array processing package that provides tools for processing n-dimensional arrays, i.e. provides matrix computing capabilities.

Import matplotlib, which supports Python's 2D visualization drawing library for creating static, animated and interactive visualizations.

```python
import numpy as np
import matplotlib.pyplot as plt
```

**Initialized sample point data**

Use multidimensional arrays to store sample point data and obtain row and column numbers of the array

```python
#Sample point data
x = np.array([[1, 3.5], [2, 4.7], [3, 5.3], [4, 7.1],[5, 9.6],
              [6, 13.5], [7, 16.2], [8, 19.4],[9, 23.2], [10, 33.8]])
m, n = np.shape(x) #Number of rows and columns to obtain sample point data m: row 10 n: column 2
print("x样本点数据的行数m和列数n:",m,n)
```

**Get x and y values of sample points**

Create a multidimensional array of 10 rows and 2 columns, and set it to 0. The first column of each row stores the x value of the sample point data, and the result is stored in x_data.

The y value of the sample point data is stored in y_data.

```python
x_data = np.zeros((m, n)) #Create a new 10-row, 2-column matrix, and set all values to zero
x_data[:, :-1] = x[:, :-1] #Gets all rows and columns in the sample point data except the last column, i.e. x in the sample point data
y_data = x[:, -1] #Get all rows and last column of sample point data, -1 represents last column, i.e. y in sample point data
```

**Initialization weight value**

Create a weighted matrix, the matrix being &#91;1,0&#93;.

```python
m, n = np.shape(x_data) #Get x rows and columns in sample point data m:row 10 n:column 2
theta = np.array([1,0]).reshape(2) #Create a weighted matrix with initial weights of [1,0]
```

**Definition of weight functions**

Since we have defined the function of the straight line as y=wx, where w is the weight. This function is used mainly to solve the weight w value, where the weight update formula and loss function are implemented, two formulas shown below:
$$
\text{weight update}:w=w-\alpha \frac{1}{m} \times  \sum_{i=1}^m (h_\theta(x^i) - y^i)x_j^i\\
\text{loss function}:cost=\frac{1}{2m} \sum_{i=1}^m (h_\theta(x^i) - y^i)^2
$$

```python
#Weighted function
#iter: number of iterations x: horizontal coordinates y: vertical coordinates w: weight alpha: learning rate
def gradientDescent(iter, x, y, w, alpha):
    x_train = x.transpose() #swap the two matrix dimensions
    for i in range(0, iter):
        pre = np.dot(x, w) #Matrix multiplication
        loss = (pre - y) #Difference between predicted and actual values
        
        #weight update
        gradient = np.dot(x_train, loss) / m #Solving gradient
        w = w - alpha * gradient #Update weights
		
        #Using the loss function to solve the loss value
        cost = (1.0 / (2 * m)) * np.sum(np.square((np.dot(x, w)) - y))
        print("第{}次梯度下降损失值为: {}".format(i,round(cost,2)))
    return w
```

1. swap the two matrix dimensions

```python
x_train = x.transpose()
```

$$
\left|\begin{matrix}
    1 & 0\\
    2 & 0\\
    3 & 0\\
    4 & 0\\
    5 & 0\\
    6 & 0\\
    7 & 0\\
    8 & 0\\
    9 & 0\\
    10 & 0\\
   \end{matrix} \right|
\text{swap the two matrix dimensions}，\text{the transpose is}\left|\begin{matrix}
    1 & 2 & 3 & 4 & 5 & 6 & 7 & 8 & 9 & 10\\
    0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 \\
   \end{matrix} \right|
$$

2. Calculation of predicted values

```python
pre = np.dot(x, w) #Matrix multiplication
```

Assuming that the calculation is first performed, x is the x value of the sample point, w weighted at &#91;1,1&#93;, calculated as follows:
$$
\left|\begin{matrix}
    1 & 0\\
    2 & 0\\
    3 & 0\\
    4 & 0\\
    5 & 0\\
    6 & 0\\
    7 & 0\\
    8 & 0\\
    9 & 0\\
    10 & 0\\
   \end{matrix} \right|*\left|\begin{matrix}
    1\\
    0
   \end{matrix} \right|=\left|\begin{matrix}
    1\\
    2\\
    3\\
    4\\
    5\\
    6\\
    7\\
    8\\
    9\\
    10\\
   \end{matrix} \right|
$$
3. Calculating margins

The difference is equal to the projected value minus the actual value, calculated by the h(x)-y part of the weighted update formula, which is as follows:
$$
\text{weight update}:w=w-\alpha \frac{1}{m} \times  \sum_{i=1}^m (h_\theta(x^i) - y^i)x_j^i \\
loss = (h_\theta(x^i) - y^i)
$$


```python
loss = (pre - y) #Difference between predicted and actual values
```

The calculation process is as follows:
$$
loss=\left|\begin{matrix}
    1\\
    2\\
    3\\
    4\\
    5\\
    6\\
    7\\
    8\\
    9\\
    10\\
   \end{matrix} \right|-
   \left|\begin{matrix}
    3.5\\
    4.7\\
    5.3\\
    7.1\\
    9.6\\
    13.5\\
    16.2\\
    19.4\\
    23.2\\
    33.8\\
   \end{matrix} \right|=
      \left|\begin{matrix}
    -2.5\\
    -2.7\\
    -2.3\\
    -3.1\\
    -4.6\\
    -7.5\\
    -9.2\\
    -11.4\\
    -14.2\\
    -23.8\\
   \end{matrix} \right|
$$
4. Weighting Update

The gradient value is calculated by multiplying the difference by the x value of the sample point and dividing by the number of sample points, using the formula:
$$
\text{weight update}:w=w-\alpha \frac{1}{m} \times  \sum_{i=1}^m (h_\theta(x^i) - y^i)x_j^i \\
\text{gradient}：gradient=\frac{1}{m} \times  loss \cdot x_j^i
$$


```
gradient = np.dot(x_train, loss) / m #Solving gradient
```

The calculation process is as follows:


$$
gradient =\left|\begin{matrix}
    1 & 2 & 3 & 4 & 5 & 6 & 7 & 8 & 9 & 10\\
    0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 \\
   \end{matrix} \right|*\left|\begin{matrix}
    -2.5\\
    -2.7\\
    -2.3\\
    -3.1\\
    -4.6\\
    -7.5\\
    -9.2\\
    -11.4\\
    -14.2\\
    -23.8\\
   \end{matrix} \right| \div 10 = \left|\begin{matrix}
   	-616.6\\
    0\\
   \end{matrix} \right| \div 10=\left|\begin{matrix}
   	-61.66\\
    0\\
   \end{matrix} \right|
$$
Calculate new weights

The new weight equals the original weight minus gradient value multiplied by learning rate, calculated as shown in the following figure:
$$
\text{weight update}:w=w-\alpha \frac{1}{m} \times  \sum_{i=1}^m (h_\theta(x^i) - y^i)x_j^i \\
\text{weight calculation}：w = w - \alpha \times gradient
$$

```python
w = w - alpha * gradient #Update weights
```

The calculation process is as follows:
$$
w=\left|\begin{matrix}
   	1\\
    0\\
   \end{matrix} \right| - 0.01\cdot \left|\begin{matrix}
   	-61.66\\
    0\\
   \end{matrix} \right| = \left|\begin{matrix}
   	1.6166\\
    0\\
   \end{matrix} \right|
$$
5. Calculation of loss value

The loss function is formulated as follows:
$$
\text{loss function}:cost=\frac{1}{2m} \sum_{i=1}^m (h_\theta(x^i) - y^i)^2
$$

```python
cost = (1.0 / (2 * m)) * np.sum(np.square((np.dot(x, w)) - y))
```

This program directly implements the loss function, and the program is quite complex, we look at the program directly from here to the outside.

From the bottom layer of brackets:

```python
np.dot(x, w)
```

The function of the program is to multiply the weight by the x value of the sample point to obtain a predicted value.
$$
h_\theta(x^i) =\left|\begin{matrix}
    1 & 0\\
    2 & 0\\
    3 & 0\\
    4 & 0\\
    5 & 0\\
    6 & 0\\
    7 & 0\\
    8 & 0\\
    9 & 0\\
    10 & 0\\
   \end{matrix} \right|*
\left|\begin{matrix}
   	1.6166\\
   	0\\
   \end{matrix} \right| = \left|\begin{matrix}
    1.6166 \\
    3.2332 \\
    4.8498 \\
    6.4664 \\
    8.083 \\
    9.6996 \\
    11.3162 \\
    12.9328 \\
    14.5494 \\
    16. 166\\
   \end{matrix} \right|
$$

```
(np.dot(x, w)) - y)
```

The function of the program is to find the difference between the predicted value and the actual value.
$$
(h_\theta(x^i) - y^i) = \left|\begin{matrix}
    1.6166 \\
    3.2332 \\
    4.8498 \\
    6.4664 \\
    8.083 \\
    9.6996 \\
    11.3162 \\
    12.9328 \\
    14.5494 \\
    16. 166\\
   \end{matrix} \right|-\left|\begin{matrix}
    3.5\\
    4.7\\
    5.3\\
    7.1\\
    9.6\\
    13.5\\
    16.2\\
    19.4\\
    23.2\\
    33.8\\
   \end{matrix} \right|= \left|\begin{matrix} -1.8834  \\-1.4668 \\ -0.4502 \\ -0.6336  \\-1.517\\   -3.8004\\  -4.8838 \\ -6.4672\\
  -8.6506 \\-17.634  \end{matrix} \right|
$$

```python
np.square((np.dot(x, w)) - y)
```

The function is used to square the difference. The code implements the formula part as follows:
$$
(h_\theta(x^i) - y^i)^2 =\left|\begin{matrix} -1.8834  \\-1.4668 \\ -0.4502 \\ -0.6336  \\-1.517\\   -3.8004\\  -4.8838 \\ -6.4672\\
  -8.6506 \\-17.634  \end{matrix} \right|^2 =\left|\begin{matrix}  3.54719556 \\ 2.15150224 \\0
  .20268004 \\0.40144896\\
 2.30128900 \\14.4430402\\ 23.85150244 \\41.8246758\\
 74.8328804 \\310.957956\end{matrix} \right|
$$

```python
np.sum(np.square((np.dot(x, w)) - y))
```

$$
3.54719556 + 2.15150224 +
0.20268004 +0.40144896+\\
 2.30128900 +14.4430402+ 23.85150244 +41.8246758+
 74.8328804 +310.957956 =474.514170
$$

The function of the program is to sum the elements of the matrix in brackets, i.e. to add each element in the matrix to each other and thus to obtain a number.

```python
(1.0 / (2 * m)) * np.sum(np.square((np.dot(x, w)) - y))
```

The program is not a library.1/2mMultiply with the later calculated number and the code implementation formula part is:
$$
\frac{1}{2m} \sum_{i=1}^m (h_\theta(x^i) - y^i)^2 =\frac{1}{2*10}*474.514170 =\frac{1}{20}*474.514170= 23.7257085
$$

**Get new weights**

Call the weight function to obtain a new weight. Use the new weight to calculate the predicted value and print the output value of the new weight.

```python
result = gradientDescent(1000, x_data, y_data, theta, 0.01) #Calling the Solver Weight Function
y_pre = np.dot(x_data, result) #Solve predictions using new weights
print("线性回归模型 w: ", result)
```

**Drawing Visualization Images**

The plt tool in the matplotlib package plots the coordinate system and plots the values of the sample points in the coordinate system, represented by green dots; draws a linear return line in the coordinate system, represented by red lines; and uses a window to display the drawn image.

```python
plt.scatter(x[:, 0], x[:, 1], color='g',label ="Points") #在XY坐标轴上绘制样本点，样本点的颜色为绿色，标签值为Points
plt.plot(x[:, 0], y_pre, color='r',label ="Linear Regression") #在XY坐标轴上绘制线性回归直线，颜色为红色
plt.xlabel('x') #横坐标的标签
plt.ylabel('y') #纵坐标的标签
plt.legend() #Add symbols to the image, add label values of sample points and straight lines to the image
plt.show() #Display all open graphics, i.e. open a window to display images
```

**Summary**

The program mainly leads you to solve linear regression using the numpy library in python, manually achieves a simplest linear regression model, learns the concepts of training in machine learning, loss function, gradient, etc., and learns how to add to and multiply the matrix in the python program. If you do not understand the formula, you can look at the linear regression formula extrapolation.

#### 1.3.3 Sklearn implements a house price forecasting model {#133-sklearn实现房价预测模型}

​Q Here, in reference to the classic Boston house price forecasting problem, suppose you are a property manager, and now you need to answer a customer’s question based on the data you have on hand. The customer will ask you how much space they want to buy, and you need to offer them a price based on that space.

To solve this problem, we need to build a regression model and train it with real-estate data that can predict average prices based on the size of houses in the current area. Here, local real-estate market data is collected, the regression model is trained using the open-source machine-learning library Scikit-learn, and the training results are linearly reverted and predicted.

The following is a scatter graph of 100 real estate data samples, with the horizontal coordinates representing the house area and the vertical coordinates representing the house price.

![image-20231128113410833](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231128113410833.png)

Use the form of a table to store real estate data samples in `HousePrice.csv` Under the table file, use pandas to read sample data under the table file, use the linear regression model built into the Scikit-learn library, and use the `HousePrice.csv` The data in the document is trained and, after training, a return line is drawn on a scatter graph of the real estate data sample. The procedure flowchart is shown below:

![image-20231128120658372](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231128120658372.png)

The code flow is:
   	1. Import the numpy package, which is an array processing package that provides tools for processing n-dimensional arrays, i.e. provides matrix computing capabilities.
   	2. Import matplotlib, which supports Python's 2D visualization drawing library for creating static, animated and interactive visualizations.
   	3. Import pandas package, a data analysis support library that provides powerful data processing and analysis tools to support data import, cleanup, conversion and analysis.
   	4. Import the sklearn package, an open source machine learning library based on NumPy, SciPy and matplotlib that supports a variety of machine learning models, including classification, regression, clustering and dedimensionalization.
   	5. Using pandas library to read CSV file and extract property sample data from table file, including house size and selling price.
   	6. Split data set, will1/4data set as a test data set, and the remaining data set as a3/4The data set of the 2000-2005 survey was divided into training data sets for the construction of linear regression models.
   	7. The linear regression model is constructed using the LinearRegression function built into sklearn, with the training dataset passed as parameters and trained to obtain the weights and bias values of the linear model, i.e. w and b in the function y=wx+b.
   	8. The trained linear model is used to feed data from the test data set into the forecasts and to obtain the forecast value.
   	9. Using the matplotlib tool, the sample points and return lines are plotted on the coordinate axis.

#### 1.3.4 Sklearn House Price Forecast Code Analysis {#134-sklearn房价预测代码解析}

**Import of extension packages to support matrix operations, visualization,**

- Import of the numpy package, an array processing package that provides tools for processing n-dimensional arrays, i.e. provides matrix computing capabilities.


- Import matplotlib, which supports Python's 2D visualization drawing library for creating static, animated and interactive visualizations.

- Import pandas package, which is a data analysis support library that provides powerful data processing and analysis tools to support data import, cleanup, conversion and analysis. We mainly use the package to read property data from files.

- Import the sklearn package, an open source machine learning library based on NumPy, SciPy, and matplotlib that supports a variety of machine learning models, including classification, regression, clustering, and dedimensionalization. We mainly use the predefined linear regression models in the package to help us split data sets and train property data in the file.

```python
import numpy as np
import matplotlib.pyplot as plt
import pandas as pd

from sklearn.model_selection import train_test_split
from sklearn.linear_model import LinearRegression
```

**Read samples from data files**

The dataset file is read using the pandas read_csv function, which returns a reader object that goes through each row of the csv file and returns each row as a list.

(a) Reads a row or column of data using the pandas library &apos; s iloc function, takes all data in the data set except for the first column, converts all data to numpy data and stores it in X; takes all data in the last column of the data set, converts all data to numpy data and stores it in Y;

```python
dataset = pd.read_csv('HousePrice.csv') #读取csv文件，即读取数据集文件
X = dataset.iloc[ : ,   : 1 ].values #Gets all rows in the sample point data and x in the sample point data except for column 1
Y = dataset.iloc[ : , 1 ].values #Get all rows and column 1 of the sample point data, where 1 represents the first column, i.e. y in the sample point data
```

**Split data set**

The train_test_split function in the sklearn library can be used to split the sample data into training data sets and test data sets, `X` For data entry, `Y` For results data, `test_size = 1/4` For splitting a quarter of the data out as a test dataset.

```python
#Split data sets into training data sets X_train, Y_train and test data sets X_test, Y_test
X_train, X_test, Y_train, Y_test = train_test_split( X, Y, test_size = 1/4) 
```

**Creating a linear regression model with sklearn**

Create a linear regression of the general least squares using the LinearRegression function in the sklearn library, and pass it to the training dataset using the fit method to fit the linear model, where the formula for the weighted update and loss functions is consistent with the linear regression we manually constructed in the previous subsection. The formula is shown as follows:
$$
\text{weight update}:w=w-\alpha \frac{1}{m} \times  \sum_{i=1}^m (h_\theta(x^i) - y^i)x_j^i\\
\text{loss function}:cost=\frac{1}{2m} \sum_{i=1}^m (h_\theta(x^i) - y^i)^2
$$

```python
model = LinearRegression() #Creating a linear regression model
model = model.fit(X_train, Y_train) #Training fit linear models
print("****************************")
print("House Price Prediction Done!")
print("model Regression coefficient:",model.coef_) #打印输出权重
print("model Regression intercep",model.intercept_) #打印输出偏置
```

**Predict new data with trained models**

Test-concentrated data are fed into the trained linear regression model for prediction and print out real and predicted data.

```python
Y_pred = model.predict(X_test) #Model forecasting
print("测试集中的真实值:",Y_test)
print("测试集中的预测值:",Y_pred)
```

**Drawing Visualization Charts**

The plt tool in the matplotlib package plots the coordinate system and plots the values of the sample points in the coordinate system, represented by green dots; draws a linear return line in the coordinate system, represented by red lines; and uses a window to display the drawn image.

```python
plt.scatter(X , Y, color = 'green') #在坐标轴上绘制样本点，颜色为绿色
plt.plot(X , model.predict(X), color ='red') #在坐标轴上绘制回归直线，颜色为为红色
plt.xlabel('Size/m^2') #横坐标的标签
plt.ylabel('Price/w') #纵坐标的标签
plt.show() #Display all open graphics, i.e. open a window to display images
```

**Summary**

The program reads the dataset table file using pandas library, reads the property sample data, creates a model file using the regression algorithm in the Sklearn library, and then trains the linear regression model that matches the property dataset by transferring the property sample data. We use predefined linear regression models to quickly help us solve linear regression problems without having to implement mathematical formulas from scratch, and only need to focus on whether the trained model meets our goals.