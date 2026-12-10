---
sidebar_position: 5
---
# 5. Basic operators and convolutional neural networks

### 4.1 Basic operators {#41-基础算子}

The definition domain of the function is a set of numbers, and the value domain is also a set of numbers, i.e. **The function is a map of values to values.**。

The definition domain of a general function is the set of functions and the value domain is the set of real numbers, i.e. **The general function is a function to a numerical value.**。

The operator is a function of the set of functions, and the operator is a function of the set of functions. **Map function to function**。

Deep learning is made up of individual computational units, and these units we call **Operator** Operators, &#42;&#42;operators representing the logic of the corresponding layer of computation in the neural network. &#42;&#42;For example: operations on tensors (matrixes) in deep learning, such as linear operations, weighted sums, and mathematical functions.

For activating functions, such as sigmoid functions, conformal functions, etc., we call the operators used as activating functions.



The following demonstration of some basic operators helps to understand what operators are.

For example, the differential operator, which is the transformation of the function y into y^′, is expressed as:
$$
D(y)=y^′
$$
This means that the function y is derived once, and the differential operator D(y) can be derived again:
$$
D(D(y))=y^′′
$$
The following conclusions can be drawn:
$$
D^n (y)=y^((n))
$$
The function y is a function of the time.

![image-20231023145742226](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231023145742226.png)

The sum operator is an example of how operators are used in neural networks. We have learned that neurons receive n inputs x_i, perform some mathematical operations and produce an output y.

![image-20231012112418540](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012112418540.png)

As shown in the diagram above, the sum operator is to receive n inputs, add each input by its weight, and the added value is the total input, pass the total input as a parameter X to the activation function, X=∑_(i=1)^n&#91;x_1+x_2+...+x_n &#93;, and output Y through the activation function.

### 4.2 Neural networks {#42-卷积神经网络}

Neural networks have a network framework composed of many operators, a typical neural network being the wrapped neural network shown in the following figure, with at least one layer consisting of a network of wrapped operators.

![image=](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012112452674.png)

**Neural networks** Convolutional Neural Networks (CNNs) are a special type of artificial neural networks that use mathematical operations called convolutions instead of general matrix multiplication in at least one layer. They are specifically designed for processing pixel data and are used to **Image recognition** and **Processing**。

![image-20231012112503892](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012112503892.png)

A convolutional neural network consists of five main layers:

Data Input Layer

CONV layer

Pooling layer

ReLU layer

Full connection layer / FC layer

### 4.3 Volume product operator {#43-卷积算子}

#### 4.3.1 Why is a roll-up needed? {#431-为什么需要卷积}

In machine learning, input is mainly high-dimensional data, before we used simple linear learners, as shown in the following figure:

![image-20240103165129651](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20240103165129651.png)

The above is **Linear differentiability in all dimensions** In the case of the 1990s, we can classify the sample by simple straight lines or by categorizing the sample. **The sample becomes linearly indivisible.**

![image-20231012112626500](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012112626500.png)



The following figure shows that in 2D we cannot use a straight line to classify the red and blue samples, but we still want to classify two samples, so we map the sample to 3D, as shown in the 3D figure above, the samples that are indivisible in 2D can be separated in 3D by using a plane, so we map the sample from n dimensions to n+1 dimensions or higher by a mapping function, making the original linear indivisible problem linearly divisible, to solve the sample classification.

![image-20231012112646197](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012112646197.png)

So how do we scale up to solve the classification problem?

Assuming H is a characteristic space, if there exists a mapping from low-dimensional space X and high-dimensional space H, the mapping process noted as ∅(x), then there is:

![image-20231012112822616](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012112822616.png)

The function K(x,y) is a function of the functions x, y, z.

![image-20231012112833818](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012112833818.png)

The function K(x,y) is called **Nucleus function** In this case, ∅(x) is called the mapping function of x, ∅(y) is called the mapping function of y, and ∅(x)·∅(y) is the internal product of ∅(x) and ∅(y).

![image-20231023151325955](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231023151325955.png)

set **Primal space** The vector as a function of **Input vector** And return. **Characteristic space**(Converted data space, possibly high dimension)**The point product of the vector** The function of **For the nuclear function**。

The nucleus function is to find the sample. **Division function** and the resulting sample **Mapping from low-dimensional space to high-dimensional space** The data that is originally indivisible in low-dimensional space is divided in high-dimensional space.

![image=](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012112917565.png)

#### 4.3.2 Image rollover {#432-图像卷积}

For the image roll product, the input is a two-dimensional image I, the core function is K, and since the range of m,n is relatively small, in many neural network libraries a correlated function is implemented as:

![image-20231012113717673](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012113717673.png)

In many machine learning libraries, the interrelated functions are also called the wrap product. So we know that the wrap process is the image-multiplying core function.

Once the roll-up is complete, the pixel sample in the image can be made fractionable in high-dimensional space, i.e. feature values can be extracted.

![image=](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012113725976.png)

The conv layer is used to extract image characteristic information and input it into the neural network using the conv kernel (nuclear function). We can obtain image characteristics at different levels by repeated conv operations, thus reducing noise pollution in the source image. As shown in the figure, the conv layer is computed by a two-dimensional digital matrix conv check against the original image, and the steps are as follows:

1. Covering the nucleus at a certain point in the image;

2. Multiplying the value in the roll core with the value of the corresponding pixel matrix in the image;

3. The product of the results of step 2 is added and the result is the target pixel value in the output image;

4. Repeat the above for all the positions of the image.

![0_zADmyHH92LZPdnmj](http://photos.100ask.net/eLinuxAI-TrainingDocs/0_zADmyHH92LZPdnmj.gif)

#### 4.3.3 Bulk and correlation {#433-卷积与互相关}

The image is then converted into a graphical representation of the image. **Interrelated functions**。

We take a 3×3 roll core, and after the original image passes through a roll core, we output a value, which is the relationship between the "middle pixel" in the source image and the surrounding pixel ring. That is, the roll core helps us find the relationship between the two: the one is the effect of the surrounding pixel on the middle pixel; the other is the effect of the middle pixel on the surrounding pixel.

- Consider how surrounding pixels affect the current middle pixel point.
- The current middle pixel point is tested and selected against the surrounding pixels.

​	![image-20231206104125185](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231206104125185.png)

#### 4.3.4 Volume processing images {#434-卷积处理图像}

So let's see which one is the one we used before to extract the feature value.

Effect of surrounding pixels on middle pixels: We use image blur as an example to show how surrounding pixels affect the middle pixels. We implement a simple average blur using the OpenCV library.

```python
#Importing OpenCV Modules
import cv2 as cv
#Reads images from the current directory, supporting common formats such as bmp, jpg, png, tiff
img = cv.imread("test.jpg")
#Create an input window for displaying images
cv.namedWindow("input")
#Displaying the input image in the input window
cv.imshow("input",img)
#Image average blur processing, using 3*3 volume nucleus processing, resulting image stored in blur
blur = cv.blur(img, (3,3), 0)
#Create an Output window for displaying images
cv.namedWindow("Output")
#Displaying the input image in the Output window
cv.imshow("Output",blur)
#The created window remains displayed until any key on the keyboard is pressed
cv.waitKey(0) 
#Release window
cv.destroyAllWindows()
```

Input and average blurred images as shown below:

![image=](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231206145303420.png)

The average blur is a blurring technique that uses a medium-value blur to blur the image. The image is blurred by the mean value blur, which is a method of blurring the image. The image is blurred by the mean value blur, which is a method of blurring the image.

We don't understand the vagueness of the equation here, we look at the pixels of the image. First we need to be clear. **The essence of image blurring is to treat points in the image that differ greatly from their surroundings, adjusting their pixel values to values close to those of the surrounding points.**。

Mean blurring: after each pixel point takes the average value of the surrounding pixels, if the middle value is greater than the average value, the middle value is reduced; if the middle value is less than the average value, the middle value is increased. The smoothing effect is shown in numerical values, and in the image as **Blur** The effect of the

![image-20231206153354846](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231206153354846.png)

If the central pixel and surrounding pixels are represented in coordinates, they can be represented as follows:

![image-20231206165034101](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231206165034101.png)

The index of the matrix is the index of the matrix.

1. Covering the nucleus of the convoluted nucleus at a certain point in the image, and uniformizing the convoluted nucleus as follows:
$$
k =\frac{1}{9}\left|\begin{matrix}
    1 & 1 & 1\\
    1 & 1 & 1\\
    1 & 1 & 1\\
   \end{matrix} \right|
$$
2. Multiplying the value in the roll core with the value of the corresponding pixel matrix in the image;

3. The product of the results of step 2 is added to obtain the target pixel value in the output image;

4. Repeat the above for all the positions of the image.

So we'll look at the average blurring process by enlarging the input image and the average blurred output image.

![image-20231206171316143](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231206171316143.png)

We know from the above diagram the RGB value in the yellow box of the input image and the RGB value in the yellow box of the output image, both yellow boxes are the same position in the image. The calculation process is as follows:

- For better display, we calculate the RGB channels separately, so the original image RGB values for the roll-up nucleus cover positions are:
  $$
  R=\left|\begin{matrix}
      146 & 132 & 118\\
      130 & 119 & 112\\
      124 & 115 & 111\\
     \end{matrix} \right|,G=\left|\begin{matrix}
      75 & 60 & 49\\
      59 & 47 & 43\\
      53 & 43 & 42\\
     \end{matrix} \right|,B=\left|\begin{matrix}
      57 & 45 & 33\\
      41 & 32 & 27\\
      35 & 28 & 26\\
     \end{matrix} \right|
  $$

- Multiply the values of the three RGB channels by the volume core k

$$
R_1=R*k=\left|\begin{matrix}
    146 & 132 & 118\\
    130 & 119 & 112\\
    124 & 115 & 111\\
   \end{matrix} \right|*\frac{1}{9}\left|\begin{matrix}
    1 & 1 & 1\\
    1 & 1 & 1\\
    1 & 1 & 1\\
   \end{matrix} \right|=\frac{1}{9}\left|\begin{matrix}
    146 & 132 & 118\\
    130 & 119 & 112\\
    124 & 115 & 111\\
   \end{matrix} \right|,
   \\G_1=G*k=\left|\begin{matrix}
    75 & 60 & 49\\
    59 & 47 & 43\\
    53 & 43 & 42\\
   \end{matrix} \right|*\frac{1}{9}\left|\begin{matrix}
    1 & 1 & 1\\
    1 & 1 & 1\\
    1 & 1 & 1\\
   \end{matrix} \right|=\frac{1}{9}\left|\begin{matrix}
    75 & 60 & 49\\
    59 & 47 & 43\\
    53 & 43 & 42\\
   \end{matrix} \right|,
   \\B_1=B*k=\left|\begin{matrix}
    57 & 45 & 33\\
    41 & 32 & 27\\
    35 & 28 & 26\\
   \end{matrix} \right|*\frac{1}{9}\left|\begin{matrix}
    1 & 1 & 1\\
    1 & 1 & 1\\
    1 & 1 & 1\\
   \end{matrix} \right|=\frac{1}{9}\left|\begin{matrix}
    57 & 45 & 33\\
    41 & 32 & 27\\
    35 & 28 & 26\\
   \end{matrix} \right|
$$

- The resulting product is then added to the value obtained as the target pixel value in the output image

$$
R_2=\frac{1}{9}(146+132+118+130+119+112+124+115+111)=123\\
G_2=\frac{1}{9}(75+60+49+59+47+43+53+43+42)=52\\
B_2=\frac{1}{9}(57+45+33+41+32+27+35+28+26)=36
$$

- Target pixel RGB value is:

$$
RGB=\left|\begin{matrix}
    123\\
    52\\
    36\\
   \end{matrix} \right|
$$

We compare the RGB displayed in the image with the one we calculate. Thus, the rollover operation in image processing can be used to consider the effect of surrounding pixels on the middle pixel, calculating the value of the middle pixel based on the value of the surrounding pixels, thus achieving the effect of blurring the image and reducing image noise.

#### 4.3.5 Volume Extraction Image Features {#435-卷积提取图像特征}

 We learned that the rollover of the surrounding pixels to the middle pixels can be used to process some images, but how does the rollover work for feature extraction?

The following example is from the book How do WNTs work? by Charles Crouspeyre.

Suppose I now need to identify whether X or O is in the black and white image below, because X and O are in different positions in the image, if it is possible for our human eye to judge whether X and O are in the corresponding image.

![image-20231207103718251](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231207103718251.png)

If a computer is to judge two images of X in which X is in a different position, if it uses the traditional method of comparing the values of elements in the images, the computer can conclude that the two images are not consistent and cannot judge whether X is in the image.

![image-20231207145746419](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231207145746419.png)

So we need to use the convolutional neural network to process these images, to know whether the incoming image is X or O. How does the convolution in the convolutional neural network process these images?

Before we begin, let us look at what the two images have in common, and we can see that they both have some local features that are the same, as shown in the red and yellow blue boxes in the following figure:

![image-20231207150829993](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231207150829993.png)

As you can see, these local features are similar, and based on these local features we create three 3&#42;3 roll nuclei as shown below:

![image-20231207151729656](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231207151729656.png)

This feature can be seen to correspond to the feature in image X, as shown in the following figure:

![image-20231207153453472](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231207153453472.png)

The first layer of the layer is the layer of the first layer, and the second layer is the layer of the second layer.

![image-20231207160316259](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231207160316259.png)

Continue using the same roll-up core as in the above figure, calculate the position of the green box in the figure below, and output the roll-up result in the yellow box on the right of the figure below.

![image-20231207160859688](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231207160859688.png)

The resulting image matrix is shown in the figure below:

![image-20231207204024107](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231207204024107.png)

We can see a phenomenon that after this nucleus is rolled, the rolled result image is characterized by a diagonal line from left top to right bottom that matches the diagonal line of X in the image from left to right down, so we can see that all high values in the result image are on this diagonal line, and that diagonal line matches the rolled nucleus better than anywhere else.

The results of the three volumes are shown below, as follows:

![image-20231207203923997](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231207203923997.png)

![image-20231207173702260](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231207173702260.png)

![image-20231207173725410](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231207173725410.png)

Using the middle X-nucleus and the nucleus from the slope up, we roll up the nucleus so that the location of the feature appears in the roll-up and the desired feature is consistent, i.e., we can extract the value of the feature X from the original image. Then we process the image and extract the feature in the neural network using a stack of roll-up checks, which is called a "roll-up" process. **Volume layer**。

![image-20231207203848001](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231207203848001.png)

We can see another pattern in the figure above, assuming that the input image is X, the volume core is w, and the result is b, so the volume output is Y, and there are:
$$
Y=X\star w + b，\text{where}\star\text{denotes convolution}
$$
The coil nucleus W and the bias b in the above formula are learnable parameters, i.e., parameters that can be changed by training.

#### 4.3.6 One-dimensional and two-dimensional volume products {#436-一维卷积和二维卷积}

We already know what volumes do, so how can we use the Python deep learning framework to achieve volume operations?

**One-dimensional roll-over implementation**

The following is an example of a python implementation that shows the resulting matrix of a one-dimensional tensor after one-dimensional wrapping.

```python
import torch
from torch import nn
#Set the rollover function, input channel 1, output channel 1, core function size 3, step length 3, offset 0
conv1 = nn.Conv1d(in_channels=1,out_channels=1,kernel_size=3,stride=3,bias=0)
input = torch.Tensor([[1,2,3,4,5,6,7,8,9]])
print(input)
nn.init.constant_(conv1.weight, 1)#核函数参数设置为1
print(conv1)
output = conv1(input)
print(output)
```

Output results:

```c++
输出信息为：
tensor([[1., 2., 3., 4., 5., 6., 7., 8., 9.]])
Conv1d(1, 1, kernel_size=(3,), stride=(3,), bias=False)
tensor([[ 6., 15., 24.]], grad_fn=<SqueezeBackward1>)
```

![image-20231012115738375](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012115738375.png)



**Two-dimensional roll-up implementation**

The following is an example of a python implementation that shows the resulting matrix of a two-dimensional tensor by a two-dimensional roll-up product.

```python
import torch
from torch import nn
#Set the rollover function, input channel 1, output channel 1, core function size 3, step length 1, offset 0
conv2 = nn.Conv2d(in_channels=1,out_channels=1,kernel_size=3,stride=1,bias=0)
input = torch.Tensor([[[1,1,0,0,1,1],[0,0,1,0,1,0],[0,1,1,1,0,0],[0,1,0,0,1,1],[1,0,1,1,0,0],[1,1,1,0,0,1]]])
print(input)
nn.init.constant_(conv2.weight, 1)#核函数参数设置为1
print(conv2)
output = conv2(input)
print(output)
```

Output results:

```
tensor([[[1., 1., 0., 0., 1., 1.],
         [0., 0., 1., 0., 1., 0.],
         [0., 1., 1., 1., 0., 0.],
         [0., 1., 0., 0., 1., 1.],
         [1., 0., 1., 1., 0., 0.],
         [1., 1., 1., 0., 0., 1.]]])
Conv2d(1, 1, kernel_size=(3, 3), stride=(1, 1), bias=False)
tensor([[[5., 5., 5., 4.],
         [4., 5., 5., 4.],
         [5., 6., 5., 4.],
         [6., 5., 4., 4.]]], grad_fn=<SqueezeBackward1>)
```

**Two-dimensional roll-over implementation process**

![image-20231012120509052](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012120509052.png)





### 4.4 Pool strata {#44-池化层}

#### 4.4.1 Maximum pooling and mean pooling {#441-最大池化与均值池化}

Pooling, also known as the lower sampling layer, is a pooled layer with a pooled nucleus that is only the maximum and average values of the corresponding location. The difference between pooling and pooling operations is mainly in the matrix calculation pattern. Its main function is to maintain feature invariance, including shift, rotation and scale. **Decrease** The 100th Anniversary of the **Redundancy of information** of **Sensitivity**，**Extraction**- Yeah. **Important characteristic values**。



Each pooling layer operation is on input image data, using the output of the elements in a fixed shape window, where the operation has maximum pooling and average pooling.

**Maximum pooling** In two-dimensional maximization, the window begins from the upper left corner of the input array and slides down in the order of left to right and top to bottom. When the maximization window slides to a position, the maximum value of the input sub-array in the window is the element at the corresponding position in the output array.

**Pooling of mean values** The pooled feature map is a local sense of the pooled feature map, where when the pooled average window slides to a certain position and returns to its set average, the average value of the input sub-array in the window is the element of the corresponding position in the output array.

![image-20231012141255392](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012141255392.png)

![Pooling layer - akashnotes](http://photos.100ask.net/eLinuxAI-TrainingDocs/pooling.gif)

#### 4.4.2 Maximizing pooling in a volume network {#442-卷积网络中的最大池化}

We return to the example in 3.3.5, where we have extracted, by volume, the characterization value of X from the original image, as shown in the figure below:

![image-20231207203751958](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231207203751958.png) We then perform the Max Pooling operation on the volume-extracted feature images, as shown in the following figure:

![image-20231207203723353](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231207203723353.png)

We can see that after maximizing the pool we get a smaller image, but the image still preserves the feature values extracted from this volume on the diagonal of the feature image. `7*7`, which is reduced to `4*4` The image of the character is half the size of the original.

> A little thought: if our image is larger and has a higher resolution, then after the roll-up operation extracts features, the image size is still very large, so this is very unfavorable to us deploy in some embedded devices, this image pixels reduced, and also save features is very useful.

If you want to look for a feature in an image, it may move a point to the left or right, or rotate a point, but the feature can still be extracted, and all the images that have been rolled up can be maximized pooled to obtain a smaller feature image after the roll-up.

![image-20231207200844817](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231207200844817.png)

![image-20231207200859160](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231207200859160.png)

### 4.5 RELU incentive layer {#45-relu-激励层}

#### 4.5.1 Linear rectification activation function {#451-线性整流激活函数}

The RELU excitement layer, also known as the nonlinear activation layer, uses a linear correction activation function that can retain values greater than zero, i.e. retain the best values of the characteristics and discard the values of the characteristics less than zero.

The function formula for the Rectified Linear Unit is shown below:

![image-20231023161240386](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231023161240386.png)

The relu function image is:

![image-20231023161257783](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231023161257783.png)

The main advantages of ReLU activation function are:

Convolutional layers and deep learning. These widely used activation functions introduce nonlinearity so a network can fit more complex relationships.

The function is a function of the function set, and is a function of the function set.

A significant advantage of the rectifier function is that it can output a true zero value.

#### 4.5.2 RELU layers in a volume network {#452-卷积网络中的relu层}

The IQRELU function, because its derivative is positive and constantly 1, avoids the problem of gradient disappearing with increasing network layers, so we can use it as an activation function at any location in the network layer. Returning to the example in 4.3.5, where we have extracted the characteristic values of X from the original image after we have wrapped them, we treat the wrapped-up extracted characteristic values with the RELU activation function, as shown in the following figure:

![image-20231207204226998](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231207204226998.png)

The RELU activation function is a function that passes through all negative pixels in the image and turns all negative values to 0. When the function is activated once, an image that is very similar to the original one is obtained.

![image-20231208095606456](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231208095606456.png)



We now use the volume layer, RELU layer and pool layer overlapping to obtain the structure shown below:

![image-20231208100500887](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231208100500887.png)

We use the above diagram to understand, image input volume, output volume result, passed to the RELU layer for processing, RELU layer output results, passed to Pooling layer pooling operation, and finally output. Multilayer network law is one layer output as the input of the next layer. So we again stacking the network, create more layers volume layer, RELU layer, pooling layer, as shown below, deep stacking the network layer.

![image-20231208102532736](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231208102532736.png)

Of course, if your image is large, you can also stack it into a network of more layers. Each time the image passes through the volume layers, a feature image is obtained, and as the volume layers and pool layers increase in number, the feature image becomes smaller and smaller.

### 4.6 Full connection layer {#46--全连接层}

#### 4.6.1 Core formula for all connection layers {#461-全连接层核心公式}

Full connection layer is connecting each node to all nodes in the upper layer to synthesize features extracted from the front end layer, and **Accept input of image feature values** The training is completed and the input characteristic values can be used **Classification**。

The core formula for total connection is:
$$
f(x)=W∙x+b
$$
 Where: x is the input matrix of the full connection layer, W is the weighting factor, and b is the bias.

#### 4.6.2 Full connection layer in a cluster network {#462-卷积网络中的全连接层}

In a condensed neural network, the last layer of the network needs to be used to the full connective layer after the characterization of the layer, RELU layer, and the pool layer. Using the 4.5.2 feature image, which is stacked in depth, the complete connectivity process is as follows:

![image-20231208111158753](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231208111158753.png)

The image features, now filtered multiple times and significantly reduced in size, are decomposed and rearranged, put into a list, and the results are calculated. The totally connected image can be understood as each of the feature values being a person, the character values were originally arranged in a square array, and now they are picked out one by one and arranged in a row.

When we enter an image containing X, each person gets more votes for category X, meaning they prefer the image to be X.

When we enter an image containing O, each person gets more votes for category O, meaning they prefer the image to be O.

If we have trained to get the appropriate weighting and bias in the whole connection, and if our network has a new input image, then at this point the vote is re-voted based on the pooled RELU results, as shown below:

![image-20231208113533171](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231208113533171.png)

We vote again on X and O, and finally we can judge whether the input image is X or O by looking at which vote has the highest number of votes.

Of course, we can also overlay many layers, like with bulk, pooling, and RELU, similar to the following:

![image=](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231016171637233.png)

So our neural network can be designed as shown in the following diagram, where we have aggregation, pooling, RELU, and then two layers of full connection layers, and finally vote output probabilities of X and O.

![image-20231208114118584](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231208114118584.png)

#### 4.6.3 Distributed feature mapping {#463--分布式特征映射}

Full connection layer utilization **Distributed feature** The value of the **Mapping** to **Sample marking space** The steps are summarized as follows:

(The whole connection layer is **Combine the attribute representations together and output as a value**）

Assume that the following is a simple diagram of a network detecting human faces and cats, which shows a full connected neural network, where features are integrated into a value, the larger of which proves that the detected image contains a human face or a cat, regardless of its position in the image.

![image-20231023151909147](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231023151909147.png)

If operations such as volume layer, pool layer, and activation functions are mapping raw data to the hidden feature space (feature extraction + selection process), the all-connection layer is mapping learned feature representations to the sample's markup space. In other words, it is integrating features together (highly refined features) for easy delivery to the final classifier or return.

### 4.7 Training and hyperparameters {#47-训练与超参数}

We've learned about the layers of a convolutional neural network, pool layers, and all-connect layers, and now we'll look at their role in the whole convolutional neural network.

![image-20231023151955130](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231023151955130.png)

In the previous chapter, we discussed how to extract features and output them in a convolutional neural network using convolution, pooling, RELU, and full connection. This requires appropriate weights and bias values, which are found through training. How do we update parameters in training? Here we need to use the reverse propagation algorithm that we learned earlier, which uses the predictions of the final output of the full connection layer to calculate errors to determine the adjustment and change of the network.
$$
Error = (predict\quad value) -(actual\quad value)\\
\text{Error} = (\text{predicted value}) - (\text{actual value})
$$
For example, if we obtain the predicted probabilities X and O in 3.6.3 as 0.93 and 0.35 respectively, and we know that the correct values of X and O should be 1 and 0, then we have the following table:

|      | predict value | actual value | Error |
| ---- | ------------- | ------------ | ----- |
| X    | 0.93          | 1            | 0.07  |
| O    | 0.35          | 0            | 0.35  |
|      |               | Total        | 0.42  |

The gradient down method is used to obtain the lowest error as shown below:

![image=](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231208143546142.png)

 In the course of continuous training, adjust the parameters of the volume core, the total connection weight, and so on, and see how the error changes, the amount of adjustment depending on how much error there is; the greater the error, the greater the adjustment, and the smaller the error, the smaller the adjustment. Like a ball on a mountain looking for its way down, the ball wants to go down the slope, along the gradient, to the bottom, because the bottom is where the error is smallest.

​	**Hyperparameters are parameters that set values before the network starts learning.** Let's look at the hyperparameters in the convolutional neural network:

- Convolution

  - Number of nuclei
  - Volume nucleus size

- Pooling

  - Pooling window size
  - Pooling step length

- Full Connection Layer

  - Number of neurons in the hidden layer

  

The following is an interactive node-connection visualization website of a roll-up neural network: https://adamharley.com/nn_vis/

![image-20231025165457487](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231025165457487.png)