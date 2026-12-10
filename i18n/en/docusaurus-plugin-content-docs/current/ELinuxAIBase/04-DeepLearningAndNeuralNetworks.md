---
sidebar_position: 4
---
# 4. Deep learning and neural networks

### 2.1 In-depth learning {#21-深度学习}

**Deep learning** It is through pre-processing **A lot of it.** and identification of the **Internal law** and **Representation level**。**A typical deep learning model is a neural network .** The most basic component of a neural network is the neuron model.

In a biological neural network, each neuron is connected to other neurons, and the connection between neurons is made through external signals. **Stimulus signal** The brain is a machine, and the brain is a machine. It's a machine. It's a machine. **Neuron** As shown in the figure below, a neuron that receives an external electrical signal can display both excitatory and inhibitor states.

![image-20231012110338954](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012110338954.png)

#### 2.1.1 Artificial neurons {#211-人工神经元}

**Artificial neurons** It's based on biological neurons. **Simulation** The resulting model, in which the neuron can receive n input signals from other neurons, the input signals are connected to the neuron by weighted ω, the total input value of the neuron is compared with the threshold θ, and finally by the **Activation function** Processing **Output**

![image-20231012110517556](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012110517556.png)

Where x_i is the input signal, ω_i is the neuron connection weight, ∑ is the total signal and the input, θ is the threshold, and y is the activation function. If the next neuron is to receive a signal, each received signal must be greater than a certain threshold θ in order to output a signal, which threshold is determined by the neuron itself.

#### 2.1.2 Activation function {#212-激活函数}

**Activation function** Activation Function is a function in artificial neural networks that helps the network learn complex patterns in data.

In neurons, the input is a series of weighted sums that act on another function, which is the function here. **Activation function**。

The following figure shows a neuron without threshold consideration, showing that a neuron can use different activation functions to perform different tasks.

![image-20231012110552325](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012110552325.png)

Question: Why did the neuron threshold disappear here?

Answer: Neural networks **Threshold function** It can also be used as a **Activation function**。

The threshold function is a function that is used to determine the threshold of a function.



The activation function in a neural network, to increase nonlinearity, chooses a threshold value, which is activated when greater than a certain value and outputs zero if it is less than or equal to 0. This is also human intuition, that there should be a threshold for brain cells to be activated or sensitized.

In the following example, a step-jump function can be understood as: when the input does not exceed the threshold point, all outputs are 0. When the input is greater than the threshold point, the output is 5.

![image-20231023143953375](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231023143953375.png)





The following shows a simple activation function, called the Sigmoid function, which can transform continuous real values of input into output between 0 and 1, specifically, if very large negatives, then output is 0; if very large positives, then output is 1.

![image-20231023144012470](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231023144012470.png)

As can be seen from the above diagram, the Sigmoid activation function can compress all real numbers of input into the &#91;0,1&#93; range.



The following diagram shows a neuron using Sigmoid to activate functions.

![image-20231023144034488](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231023144034488.png)

The neuron calculation process is as follows:

1. Input data x_1, x_2,..., x_n for sum operation, and get net value.

2. Pass the net value to the Sigmoid activation function and calculate the y value.

The y value is the output of the neuron.

#### 2.1.3 Realization of artificial neuron models {#213-实现人工神经元模型}

We have learned the structure and composition of a neuron with a sigmod activation function, so we will write a Python program to implement a neuron model using the numpy library. The model structure is shown below, the neuron receives 10 input signals x, weight w, bias b.



![image-20231129184518390](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231129184518390.png)

Flow diagram of the process

![image-20231130121039631](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231130121039631.png)

Python code implementation:

```python
import numpy as np #Import the numpy library

def sigmoid(x):
  return 1 / (1 + np.exp(-x)) #Implementing the sigmod function formula

class Neuron:
  def __init__(self, weights, bias):
    self.weights = weights #Weights of each input
    self.bias = bias #Bias value

  def forward(self, inputs):
    # Weighted sum of inputs and increased bias
    total = np.dot(self.weights, inputs) + self.bias
    return sigmoid(total) #Returns the output of the sigmod activation function

x = np.array([1, 2, 3, 4, 5, 6, 7, 8, 9, 10]) #Input data
weights = np.array([0.9, 0.2, 0.3, 0.4, 0.5, 0.6, 0.7, 0.8, 0.1, 0]) #Weighting parameters
bias = 2 #Bias value
n = Neuron(weights, bias) #Input weights and bias values

print(n.forward(x)) #Print neuron model output results
```



### 2.2 Sensory machine {#22-感知机}

#### 2.2.1 Sensory machine model {#221-感知机模型}

**Sensory machine** The perceptron is a simple binary linear classifier, which simply allows two simple samples to be classified. It is similar to the neuron model we mentioned, but also consists of two layers of neurons, and the perceptron also receives external signals or signals from other neurons through the input layer and passes them to the output layer, which is the M-P neuron (artificial neuron) we introduced at the beginning.

The following figure shows a sensor that receives two input signals and outputs one signal, as shown in the figure below.

![image-20231012111008179](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012111008179.png)

Like artificial neurons, sensors can receive multiple inputs and output a single signal. But for sensors, the output signal is only 0 or 1.

Unlike neurons with Sigmoid activation functions, sensory machines use sign activation functions, as shown below:

![image-20231023144107289](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231023144107289.png)

If, for a sensor that receives two input signals and outputs one signal, the activation function can be:

![image-20231023144125069](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231023144125069.png)

Where ω_1, ω_2 is the weighted value; x_1, x_1 is the input signal; b is the bias value; f(x) is the output signal.

> &#42;&#42;Note:&#42;&#42; Increasing the bias parameter increases the fitability of the neural network, improves the model accuracy and increases the network freedom.

#### 2.2.2 Iris II classification problem {#222-鸢尾花二分类问题}

The 2-classification problem, perhaps the most widely applied machine learning problem, refers to the fact that all data can be labeled only two ways, positive or negative.

Now we use the sensory machine algorithm to deal with a classic iris classification problem, where two irises, mountain iris and colored iris, are concentrated in an iris dataset, as shown in the following figure:

![Iris-Dataset-Classification](http://photos.100ask.net/eLinuxAI-TrainingDocs/Iris-Dataset-Classification.png)

Now prepare the data sets for the mountain iris and the colored iris, which store the Sepal length/width and Petal length/width of the two irises. Draw the two iris data samples in coordinate systems, with the longitudinal coordinates X for the sepal length and Y for the petal length, as shown in the figure:

![image-20231227185330209](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231227185330209.png)

The red sample in the above diagram represents a mountain iris sample, and the blue sample represents a colored iris sample. So now I want to find a straight line that divides the red sample point (negative sample) from the blue sample point (positive sample), which is a two-classification problem.

#### 2.2.3 Realization of sensory machine models {#223-实现感知机模型}

Assuming a linear function y=ωx+b, we now need to find the appropriate ω and b values to obtain a linear function that can completely distinguish positive and negative samples. We use the sensor model to find the weights and bias values in the model and thus find the ω and b values of the linear function. We then design a python program to implement the sensor model, the box diagram is shown below:

![image-20231201181955009](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231201181955009.png)



Python code:

1. Import dependency libraries, such as numpy, pandas, matplotlib, etc.

2. Read iris data set using pandas library;

3. Get data set centralized get the length of the petal and petal length as input data X.

4. Draw the iris dataset sample points on a coordinate system with the length of the petal as horizontal x coordinates and the length of the petal as vertical y coordinates.

![image-20231227185435322](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231227185435322.png)

5. Get the category name from the iris dataset, set the category name mountain iris to -1 and the category name color iris to 1.

6. Create sensor model input learning rate and iteration number.

7. Fitting sensor model to obtain weights and bias.

8. Chart the changes in classification errors during iterations.

![image-20231204154300466](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231204154300466.png)

9. Drawing a linear function in a coordinate system.

![image-20231204154312747](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231204154312747.png)

Before we start the code analysis, we need to explain the weight update and bias update.
$$
\text{weight update}：w=w + \alpha (y^i-h_\theta(x^i))x_j^i\\
\text{bias update}：b = b + \alpha(y^i-h_\theta(x^i))
$$
Assuming that we have positive (1) and negative (0) objectives, and that we use a sensor to classify, assuming that the correct category of a point is positive, y=1, the algorithm judges it to be negative, y=0, as shown in the following diagram:

![image-20231228150211153](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231228150211153.png)

The blue sample point in the above diagram is misclassified, and we can see from this blue example that:
$$
x_1w_1+x_2w_2+b<0
$$
The sensor output value is 0, so the blue dots are classified as negative (0), and the correct blue dots are classified as positive (1), so we should update by increasing the weight and bias so that the sensor output value is greater than 0 to classify correctly. So we have
$$
w=w + \alpha (y^i-h_\theta(x^i))x_j^i\\
$$
The updated weighting shifts negative values like the original classification errors to positive values.



We will now analyze the sensor solution to iris II classification code.

```python
# Import Dependencies Library
import numpy as np
import pandas as pd
from matplotlib import pyplot as plt

# Creating a sensor object
class Perceptron(object):
    #Start learning speed and number of iterations.
    def __init__(self, Learn_Rate=0.5, Iterations=10):
        self.learn_rate = Learn_Rate #Learning rate
        self.Iterations = Iterations #Number of iterations
        self.errors = []
        self.weights = np.zeros(1 + x.shape[1]) #Initialization bias and weighting [0,0,0]
    
    # Determine the fitting methodology for model training.
    def fit(self, x, y):
        self.weights = np.zeros(1 + x.shape[1]) #Get initialization weights
        for i in range(self.Iterations): #Cyclic iteration
            error = 0
            #xi: Input parameters
            #target: true value
            #zip(x, y)Taking iterable objects as parameters, packaging the corresponding elements of the object into a single subset, and then returning an object made up of those subsets, has the benefit of saving a lot of memory.
            for xi, target in zip(x, y):
                loss =  (target - self.predict(xi)) # Calculated difference = (actual value - predicted value)
                self.weights[1:] += self.learn_rate * loss * xi #Update weights
                self.weights[0] += self.learn_rate * loss #Update bias
                error += int(self.learn_rate * loss != 0) #Number of record classification errors
            self.errors.append(error) #Adds an element to the end of the error list
            print("echo:{},error:{}".format(i,error))
        return self.weights[1:],self.weights[0]
    
    # Network input method, for adding together given matrix inputs and their corresponding weights
    def net_input(self, x):
        return np.dot(x, self.weights[1:]) + self.weights[0]
    
    # Prediction methods for predicting data input classifications
    def predict(self, x):
        return np.where(self.net_input(x) >= 0.0, 1, 0) #Activation function equivalent to sensor

# Data retrieval and preparation
print("Loading dataset...")
y = pd.read_csv("./iris.data", header=None) #读取鸢尾花数据集 
#Dataset variables: petal length, petal width, petal length, petal width, category name
x = y.iloc[0:100, [0, 2]].values #Get the length of the petal and the petal length
plt.scatter(x[:50, 0], x[:50, 1], color='red',label ="Iris-setosa") #绘制山鸢尾样本点
plt.scatter(x[50:100, 0], x[50:100, 1], color='blue', label = "Iris-versicolor") #绘制变色鸢尾样本点
plt.xlabel('sepal_length') #增加x轴标签
plt.ylabel('petal_length') #增加y轴标签
plt.legend() #Add symbols to the image, add label values of sample points and straight lines to the image
print("Load dataset Succeed!!!")
plt.show() #Display all open graphics, i.e. open a window to display images

y = y.iloc[0:100, 4].values #Get the category name of iris
y = np.where(y == 'Iris-setosa', 0, 1) #当y等于Iris-setosa成立时where方法返回-1，当条件不成立时where返回1

# Model training and evaluation
Classifier = Perceptron(Learn_Rate=0.01, Iterations=10) #Create sensor model input learning rate and iteration number
print("Start fitting network...")
w,b = Classifier.fit(x, y) #Fitting model
print("fitting network succeed!!!")
print("weights:{},b:{}".format(w,b))
plt.plot(range(1, len(Classifier.errors) + 1), Classifier.errors, marker='o') #绘制迭代过程中分类错误数变化
plt.xlabel('Epochs')
plt.ylabel('Number of misclassifications')
plt.show()

#Plotting a Classification Linear Function
plt.scatter(x[:50, 0], x[:50, 1], color='red',label ="Iris-setosa") #绘制山鸢尾样本点
plt.scatter(x[50:100, 0], x[50:100, 1], color='blue', label = "Iris-versicolor") #绘制变色鸢尾样本点
plt.plot(x[:, 0], (w[0]*x[:, 0] + b)/(-w[1]),color='green') #绘制分类直线  w0*x0+w1*x1+b=0 => x1=(w0*x0+b)/(w1)
plt.xlabel('sepal_length') #增加x轴标签
plt.ylabel('sepal_width') #增加y轴标签
plt.legend()
plt.show()
```

### 2.3 Multilayer neural networks {#23-多层神经网络}

#### 2.3.1 XOR problems {#231-xor问题}

Why do we learn multilayered neural networks before we learn multilayered neural networks?

![image-20231023145310199](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231023145310199.png)

A single-layer single-node neural network can fit a straight line y=ax+b, solve the linear return problem and the linear divisible problem.

If the problem cannot be solved by a straight line, then a single-layer single-node neural network is not applicable. For example, the classic XOR problem:

Assuming that the following red-blue sample points need to be classified, the distribution of red-blue sample data is shown as follows:

![image-20231204170522146](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231204170522146.png)

By looking at the diagram, it is clear that we cannot categorize the red-blue sample data in the diagram by drawing a straight line through a sensor model, as in the previous subsection. This classification problem cannot be solved because the straight line is not placed anywhere. As shown below:

![image-20231204170538567](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231204170538567.png)

How, then, do we solve this XOR problem? We need to introduce more fit-able multilayer neural networks to solve some nonlinear problems, which can be solved by multilayer sensors (combining simple functions to achieve more complex tasks).

The following demonstrates how to build a multi-layer sensor model, first dividing the red-blue samples by the coefficients in the coordinate system:

![image-20231204173113639](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231204173113639.png)

We can find that the red sample points are in the 1st and 3rd quadrant, and the blue sample points are in the 2nd and 4th quadrant, so that the x and y values of the red sample are positive, and the x and y values of the blue sample are negative.

![image-20231204173949243](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231204173949243.png)

The green sensor classifier, primarily determines whether the sample is in the positive or negative interval on the y-axis.

The purple sensor classifier, primarily determines whether the sample is in the positive or negative interval on the x-axis.

After obtaining the classificator results from the two sensor classificators above, compare the two results for consistency, consistent for positive samples and inconsistent for negative samples.



Classify positive predictions as a positive sample; classify negative predictions as a negative sample.

![image-20231204174357795](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231204174357795.png)

From the diagram above, we can see that the results of the red sample points 2 and 3 are positive, and the results of the blue sample points 1 and 4 are negative. This shows that we can solve the XOR problem using multilayered neural networks.

#### 2.3.2 Multilayer network composition {#232-多层网络组成}

A multilayer neural network is an artificial neural network with a middle layer. What is the middle layer? It is shown below as a neural network with two input layers and one output layer:

![image-20231023145328096](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231023145328096.png)

As shown in the figure above, there is a middle layer network at the input and output layers, and the roles in this network structure are described below:

Input layer: data is inputted into the network without processing directly into the implicit layer.

The implicit layer (hidden layer): Sums the output data of the input layer and uses activation functions to operate on the input total data.

Output layer: Sums the data output from the implicit layer and outputs directly after the sum.

> Note: In multilayer neural networks, the output layer may contain or may not contain an activation function.



The common multilayer neural networks shown in the diagram below, where each layer neuron is fully connected to the next layer, and neurons are not allowed to connect within the layer, nor are they allowed to connect across layers, can also be called **All connected neural networks.**

![image-20231023145353389](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231023145353389.png)

Multilayer neural networks employ a unidirectional multilayer structure. Each layer contains several neurons. In such a neural network, each neuron can receive signals from neurons in the previous layer and produce outputs to the next layer. The layer 0 is called the 0 layer. **Input layer** The last floor is called **Output layer** The other middle layer is called **Implicit layer**(or hidden layer, hidden layer). Hidden layers can be one or multiple.



### 2.4 Direction of diffusion of parameters {#24-参数的传播方向}

When we know the composition of these neurons, we need to know how the parameters are transmitted, in what direction, and how we should update the weights.

We trained to find the right weights for parameters, so the direction of the parameter propagation is important.

Direction of diffusion of parameters: **Forward transmission**、**Reverse propagation**

![image-20231018170856555](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231018170856555.png)



### 2.5 Forward and reverse transmission {#25-前向传播和反向传播}

**Forward transmission** The neural network is a system of computers that are connected to each other by a network of communications. **Output of the upper layer** As **Next layer input**, and calculates the output of the lower layer in order to run to the output layer. Here is a simple example that you can easily understand. Assume that the input signal is x_1, x_2, x_3. The nervous network structure is as follows:

![image-20231016155903908](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231016155903908.png)

From the above diagram it can be seen that node f_1(x) is connected to input signals x_1,x_2,x_3, and nodes f_5(x) and f_6(x) are connected to nodes f_1(x), f_2(x), f_3(x), f_4(x) respectively.

**Input data** x_1, x_2, x_3 pass through the implicit layer nodes f_1(x)...f_6(x), and finally output to the output layer y_1.



**Reverse propagation algorithm** Also known as **Error reverse propagation algorithm** error BackPropagation **BP** Algorithm &#42;&#42;. Many neural networks now use BP algorithm, especially for multilayer pre-feedback neural networks, so the general BP network refers to BP algorithm &#42;&#42; multilayer pre-feedback neural networks.



Assume the dataset is D=\{(x_1,x_2 ), (x_3,x_4) ,... , (x_n,x_n+1)&#125; , here I give the simplest model example, with one layer of input layer, one layer of implicit layer h_1,h_2, one layer of output layer y_1, activating functions a_1,a_2,a_3.

The neural network is a computer program that is used to process information from a neural network. The input layer is the input layer, and the output layer is the output layer.

![image-20231012111726443](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012111726443.png)

For the implicit layer:

![image-20231019093933443](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231019093933443.png)

For the output layer:

![image-20231019093945902](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231019093945902.png)

The above process is positive propagation, and we measure the predicted results using the square loss function, which has the following error values:

![image-20231019094245382](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231019094245382.png)

Gradient solved by gradient decrease and chain law.

For the output layer, solve the gradient value:

![image-20231019094253134](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231019094253134.png)

Updated weights and bias values are:

![image-20231019094303567](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231019094303567.png)

![image-20231019094319925](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231019094319925.png)

For the implicit layer![image-20231019094345202](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231019094345202.png)

![image-20231019094408439](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231019094408439.png)

Updated weights and bias values are:

![image-20231019094418478](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231019094418478.png)

The same applies to other aspects of the implicit layer, without giving any examples here.

The so-called **Reverse propagation** It's a monster. **Positively diffused results of calculations**，**Reverse transmission** Give it to me. **Initialization parameters** So, **Changing weight values** After training again, check if the expected values match the expected results, and if not, continue changing the weights until the obtained weight training results meet the expected goals.

The steps for reverse dissemination are as follows:

1. Initialization parameters such as initialization weight ω and bias value b

Positive propagation, calculating the output of each neuron

3. Calculating error values by loss function

The gradient of each neuron is solved by gradient decrease and chain law.

Update the network parameters.

The steps above show that the role of reverse propagation is primarily to update weights and improve the performance of the model fitted for training.

### 2.6. loss function {#26-损失函数}

We discussed earlier that we need to train to keep updating the weight values, so here comes the question, how do we judge that the weights we get match the network requirements of our data?

Here, we need to introduce a criterion for determining whether our updated network model can correctly predict targets.

This criterion is called **loss function** The loss function is the measure of the predicted value of the model f(x) and the true value Y **Extent of variance** The loss function of the operational function, which is a non-negative real-value function, is usually expressed as L(Y, f(x)), and the smaller the loss function, the better the model robustness. It can be used to evaluate the extent to which the model &apos; s predicted values differ from the true values.

![image-20231012111833680](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012111833680.png)

The value calculated by the loss function is called the loss value, **Value of loss** is **predicted value** and **actual value** of **Margin** The smaller the loss value, the better the model generally performs. As shown in the figure above, we iterate to find the lowest point of the loss value.



Because different models also require different loss functions. Commonly used loss functions are absolute error, square difference, log logarithmic loss function, etc.

The following is a function image of two common loss functions, absolute error loss function and log logarithmic loss function.

![image-20231016162928212](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231016162928212.png)



What is the absolute error function? It is a function based on y-axis symmetry, expressed as:

![image-20231016162951329](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231016162951329.png)

It describes the absolute sum of the difference between the target value and the projected value, representing the average error margin of the projection, without taking into account directional issues.



Assume now, for example, that in the solution of the linear regression problem (solution of the trendline of the sample points), we predict a sample point of (1,2) and the actual sample point is (1,4).

$$
L_1=|4-2 |=2
$$
The above formula is for solving the absolute error of a sample point, i.e. the absolute value of (square of actual value - square of predicted value).

$$
L=(L_1+L_2+…+L_n)/n
$$
Absolute errors are obtained by performing the above operations on all predicted and actual sampling points, and the total absolute error is obtained by adding all absolute errors and dividing them by the total number of sampling points.

