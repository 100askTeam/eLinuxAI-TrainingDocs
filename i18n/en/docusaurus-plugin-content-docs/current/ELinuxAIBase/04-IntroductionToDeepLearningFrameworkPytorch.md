---
sidebar_position: 6
---
# 6. Introduction to PyTorch

### 3.1 Deep learning framework brief {#31-深度学习框架简介}

**What is a deep learning framework?**

In the early stages of deep learning, each deep-learning researcher had to write a large amount of duplicate code. To increase efficiency, these researchers wrote this code into a framework and put it online for all researchers to use.

A deep learning framework is an interface, library or tool that allows us to build deep learning models more easily and faster without having to know the details of the underlying algorithms. A deep learning framework uses a pre-built and optimized set of components to define models and provides a clear and concise method for implementing models.

![image-20231023120738079](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231023120738079.png)



The following two examples illustrate the deep learning framework.

Example 1: Deep learning framework is a library, and there are many different brands of libraries on the market, and the library is a set of blocks. This set of blocks contains many components, such as: models, algorithms, etc. That is, these blocks have already implemented the mathematical formulas of the bottom layer for you, you do not have to start from scratch to implement complex mathematical formulas, you only need to worry about how to design the blocks to build the blocks that match your dataset. There are many brands of blocks, such as Python, TensorFlow, Caffe, etc.

The building blocks contain predefined functions such as predefined models, reverse propagation algorithms, gradient drop, and so on, which developers can freely build into neural networks that match their data sets.

![image-20231012143132845](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012143132845.png)

Example 2: Assume the dataset is food, we need to process the food, we need to use pots, shovels, knives and kitchen utensils. Here we need to choose different brands of kitchen utensils, of course, our kitchen utensils have many tools, you just need to match the kitchen utensils, you do not need to start from scratch grinding knives / steel (no need to implement mathematical formulas from scratch). Assume you want to make a dish of sugar vinegar steak, then in the kitchen utensils set offered by different brands, all can implement your dish, it can be made using Pytorch kitchen utensils set, you can also use TensorFlow kitchen utensils set.

![image-20231012143148580](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012143148580.png)

**Why use deep learning frameworks?**

Because using deep learning frameworks lowers the threshold for getting started, you can start without writing code from a complex neural network, and without having to manually implement gradient decrease, forward propagation, reverse propagation, etc., you can add your own model based on a predefined model, build your own network layers, and choose the classificator you need. In short, using deep learning frameworks library is to speed up the building of neural networks, directly using its predefined API, you can build your own neural network model.

![image-20231012143200229](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012143200229.png)

Deep Learning Frameworks Compare

![image-20231229160605428](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231229160605428.png)

### 3.2 Deep Learning Framework - Python {#32-深度学习框架-pytorch}

Because Python is better eco-built and has better detail, the following is a quick start to the deep learning framework, mainly using Python. Open Python website: https://pytorch.org/
![image=](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012143439270.png)

Open the official Python Quick Start link: https://pytorch.org/tutorials/beginner/basics/quickstart_tutorial.html

![image-20231012143450574](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012143450574.png)

### 3.3 Solving the multi-classification problem of clothing images {#33-求解服饰图像多分类问题}

#### 3.3.1 Introduction to multiclassification {#331-多分类问题介绍}

The quick start program is a multi-classification problem solving program, downloaded from the FashionMNIST dataset, which contains black and white images of:

t-shirt, trouser, pullover, dress, coat, sandal, shirt, sneaker, bag, ankle boot.

The objective of the multi-classification problem is to create a model that can classify the following images.

![image-20231012143536029](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012143536029.png)

#### 3.3.2 Process flow chart {#332-程序流程框图}

The flowchart of the procedure is shown below:

![image-20231101154919969](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231101154919969.png)

#### 3.3.3 Source code analysis {#333-程序源码解析}

Source code analysis:

**1. Introducing Python packages**

```python
import torch  #Introducing the python package, which contains the data structure of tensors (multidimensional matrices) and the corresponding mathematical operations
from torch import nn #Introduced the nn package in Python, which pre-defines network layers such as volume layer, pool layer, activation functions and loss functions.
from torch.utils.data import DataLoader #The package is used primarily for loading data sets and for dividing the data sets.
from torchvision import datasets #The package is primarily used to introduce the dataset module, which includes predefined common data sets and can be used to build custom data sets.
from torchvision.transforms import ToTensor #The package is primarily used to convert objects of the N-dimensional array type in PIL images or numpy to tensors, and supports scaling of corresponding values.
```

**2. Download training data set**

```python
# Download training data from open datasets.
training_data = datasets.FashionMNIST(
	root=“data”,	#Path to dataset storage, in data folder under current directory
	train=True,		#Describe the dataset as a training dataset
	download=True,	#Whether you need a network download
	transform=ToTensor(), #Quickly switch downloaded data sets to python-ready tensors (multidimensional matrices)
)
```

![image-20231012143801588](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012143801588.png)

**3. Download the test data set**

```python
# Download test data from open datasets.
test_data = datasets.FashionMNIST(
	root="data",	#数据集存放路径，当前目录下的data文件夹下
	train=False,	#Mark the dataset as a test dataset
	download=True,	 #Whether you need a network download
	transform=ToTensor(),	#Quickly switch downloaded data sets to python-ready tensors (multidimensional matrices)
)
```

![image-20231012143903090](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012143903090.png)

**4. Load data sets**

```python
batch_size = 64 #Set batch size (batch: number of reads per read)
# Create data loaders.
train_dataloader = DataLoader(training_data, batch_size=batch_size) #Load training set
test_dataloader = DataLoader(test_data, batch_size=batch_size) #Load test set
#Returns a batch of 64 data and tags each time as an iterator.

for X, y in test_dataloader:
	print(f"Shape of X [N, C, H, W]: {X.shape}") #X为转换后的tensor数据
	print(f"Shape of y: {y.shape} {y.dtype}") # y为标签， y.dtype表示数据元素的数据类型

	break
```

X &#91;N, C, H, W&#93;: batchsize, channel, height, weight. Batchsize is the batch size we set to 64, which means 64 images at a time; channel 1 represents the number of channels, grayscale 1, color 3; height and width are the size of the single image 28&#42;28 pixels.

5. Designated loading equipment

```python
# Get cpu, gpu or mps device for training.
device = (
    “cuda”
    if torch.cuda.is_available()	#Determine whether the system supports CUDA
    else “mps”
    if torch.backends.mps.is_available()	#Determine whether your system supports MPS
    else "cpu"
    )
print(f"Using {device} device")

```

 **CUDA** A parallel computing platform and programming model invented by NVIDIA. It dramatically increases computing performance by leveraging the processing power of a graphics processor (GPU).

Multiprocess services (**MPS** CUDA API is another binary-compatible implementation of CUDA application programming interface, transparently supporting collaborative multi-process CUDA applications

**6. Define the model**

In order to define a model, create a new one from the existing one. [nn.Module](https://pytorch.org/docs/stable/generated/torch.nn.Module.html) Inherited classes, in the NeuralNetwork class, use the __init__ function to define the network layer, and use the forward function to define how data is forwarded through the network.

```python
# Define model
class NeuralNetwork(nn.Module):
    def __init__(self):
        super().__init__()
        self.flatten = nn.Flatten()
        self.linear_relu_stack = nn.Sequential(
            nn.Linear(28*28, 512),
            nn.ReLU(),
            nn.Linear(512, 512),
            nn.ReLU(),
            nn.Linear(512, 10)
        )
    #Parameter Direction of propagation: forward propagation
    def forward(self, x): 
        x = self.flatten(x)
        logits = self.linear_relu_stack(x)
        return logits
model = NeuralNetwork().to(device)
print(model)

```

nn.Flatten(): Flatten a continuous dimension range to a tensor.

nn.Sequential: an ordered container, the neural network modules will be added to the calculation diagram in the order in which they are passed to the constructor, and an ordered dictionary with the neural network module as an element can also be passed as a parameter.

![image-20231229171212035](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231229171212035.png)

**6.1 Linear layer studies**

Linear is the linear layer; ReLU is the activation function. The function of Linear is defined as:

```python
torch.nn.Linear(
	in_features, #Sample size per input 
	out_features, #Sample size per output
	bias=True, #If set to False, the layer adds bias. Default: True 
	device=None, 
	dtype=None
)
```

Linear linear layer is one that performs a linear transformation of the input, the function defined as:

$$
y=xA^T+b
$$
Where x is the input, A^T is the weight, A^T is the transposition matrix of A, and b is the bias...

```python
import torch
from torch import nn
model = nn.Linear(2,1) #Number of input features 2, number of output features 1
print(model)
input = torch.Tensor([[100,200],[300,400]]) #Enter a 2×2 matrix
print(input)
print(input.size())
output = model(input)
print(output)
print(output.size())
for param in model.parameters():
print(param)
```

The results of the operation of this paragraph procedure:

```
Linear(in_features=2, out_features=1, bias=True)
tensor([[100., 200.],    [300., 400.]])
torch.Size([2, 2])
tensor([[47.2638],    [99.8806]], grad_fn=<AddmmBackward0>)
torch.Size([2, 1])
Parameter containing:
tensor([[0.0527, 0.2103]], requires_grad=True)
Parameter containing:
tensor([-0.0788], requires_grad=True)
```

The model is created by torch.nn **Linear layer module**,input created 2x2 matrix by Torch.Tensor, output is after input matrix passed linear layers **Results matrix**。

The model function created has an input character number of 2 and an output character number of 1. The bias is set to True, i.e. it uses a bias value. The input matrix is &#91;(100&200@300&400)&#93;, the output matrix is &#91;(47.2638@99.8806)&#93;, the weighted matrix A is &#91;8(0.0527&0.2103)&#93;, the bias value is -&#91;0.0788&#93;



Mathematical derivation of linear layers:

![image-20231229171308398](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231229171308398.png)

Where b was originally -&#91;0.0788&#93;, due to the broadcast mechanism, it is transformed to b=&#91;(-0.0788@-0.0788)&#93;

The final calculated y value is &#91;(47.2512@99.8512)&#93;, and the program calculated &#91;(47.2638@99.8806)&#93;

There is a certain error, that is, computers use binary represent decimal, in the matrix operations, tail number storage occurs in the case of insertion, similar to rounding we learned as a child, insertion will cause binary stored value greater than the true value or less than the true value, which will cause computers in the calculation of floating point errors. 



**7. Loss functions and optimizers**

For training models, an additional 100-person staff is required. **loss function** And one. **Optimizer object** The optimizer object can save the current state and update the parameters based on the gradient calculated. **Cross-entropic loss function** The optimizer is used by torch.optim.SGD **Random gradient decrease**。

```python
loss_fn = nn.CrossEntropyLoss() #Loss functions using cross entropy loss functions
optimizer = torch.optim.SGD(model.parameters(), lr=1e-3) #Neural network optimizer, mainly to optimize our neural network, so that he in our training process faster, saving time for neural network training.
```

Cross-entropic loss functions are used to measure the difference between target and predicted values. **Gap** and deep learning is often used to solve problems **Multiclassification**。

![image-20231019114932698](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231019114932698.png)

Random gradient drop used in **Reverse propagation** in **Update** The gradient value in the model. The gradient value is shown by the red arrows in the figure.



Torch.Optim.SGD() is a function **Random gradient decrease function** The parameters are: **Weighting** and **Bias** The parameters of model.parameters(), the learning rate lr. gradient drop is generally divided into **Bulk gradient decrease** and **Random gradient decrease** where the batch gradient decrease is used when updating parameters **All samples** To update the gradient, random gradients are those where the gradient is solved without using the whole sample, but only randomly selected **One sample** The gradient is equal to the gradient of the

Decrease in mass gradient:

![image-20231012145026967](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012145026967.png)

Random gradient decrease:

![image-20231012145048678](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012145048678.png)

> **How to understand the two formulas:**
>
> 1. Batch gradient decrease: error values of all actual samples and predicted samples are calculated each time.
>
> 2. Random gradient decrease: each time an actual sample is randomly selected, the error values are calculated from the actual sample and the predicted sample.

![image-20231019115408021](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231019115408021.png)

**8.Define training functions**

In the training cycle, the model predicts the trained data set, uses reverse propagation to predict errors and updates the model parameters, while checking the model performance against the tested data set to ensure that the training is in the right direction.

```python
def train(dataloader, model, loss_fn, optimizer):
    size = len(dataloader.dataset) #Length of data set
    model.train() #Set the model to training mode
    for batch, (X, y) in enumerate(dataloader):
        X, y = X.to(device), y.to(device) #Specific data loaded to specific device
        # Compute prediction error
        pred = model(X) #Using the model to solve predictions
        loss = loss_fn(pred, y) #Solving the loss function of predicted values and true values
        # Backpropagation
        loss.backward() #Reverse propagation calculates current gradient
        optimizer.step() #Update network parameters based on gradient
        optimizer.zero_grad() #Gradient clear zero
        if batch % 100 == 0:
            # loss.item()is the high precision value for extracting the loss value, (batch + 1) * len(X) is the data location for calculating the current training
            loss, current = loss.item(), (batch + 1) * len(X)
            print(f"loss: {loss:>7f}  [{current:>5d}/{size:>5d}]")
```

**9.Define Test Function**

The test function does not reverse compute the gradient, only uses the model to solve the predicted loss value and calculates its model loss value and accuracy.

```python
def test(dataloader, model, loss_fn):
    size = len(dataloader.dataset) #Length of data set
    num_batches = len(dataloader)  #Batch size
    model.eval() #Set the model to test mode
    test_loss, correct = 0, 0 
    with torch.no_grad(): #No inverse gradient calculated
        for X, y in dataloader:
            X, y = X.to(device), y.to(device) #Specific data loaded to specific device
            pred = model(X) #Using the model to solve predictions
            test_loss += loss_fn(pred, y).item()  #Calculation of model losses
            correct += (pred.argmax(1) == y).type(torch.float).sum().item() #Calculation of model accuracy
    test_loss /= num_batches
    correct /= size
    print(f"Test Error: \n Accuracy: {(100*correct):>0.1f}%, Avg loss: {test_loss:>8f} \n")
```

**10. Training modules**

We set the iteration number to 5, and for every call to the training model function, we call the test model function to test the accuracy and loss values of the model. When the iteration is completed five times, save the iterated model file as 'model.pth'

```python
epochs = 5 #Set the number of iterations
for t in range(epochs):
    print(f“Epoch {t+1}\n-------------------------------”)
    train(train_dataloader, model, loss_fn, optimizer) #Calling Training Model Function
    test(test_dataloader, model, loss_fn) #Calling Test Model Function
print("Done!")
```

The results of the above operation show that after continuous iteration, accuracy is increasing and losses are decreasing. This suggests that external optimization of the model is possible.

```python
torch.save(model.state_dict(), “model.pth”)  #Save the model, save as model.pth in the current directory
print("Saved PyTorch Model State to model.pth")
```

**Model training process diagram**

![image-20231012145706903](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012145706903.png)

**11.Pytorch Testing with Trained Models**

Load the model file just trained, set the model to test mode, use the model to load the test set of images, compare the returned results with the real values and see if they are consistent.

```python
model = NeuralNetwork().to(device)
model.load_state_dict(torch.load("model.pth"))
classes = [
    “T-shirt/top”,
    “Trouser”,
    “Pullover”,
    “Dress”,
    “Coat”,
    “Sandal”,
    “Shirt”,
    “Sneaker”,
    “Bag”,
    “Ankle boot”,
]
model.eval() #Set the model to test mode
x, y = test_data[0][0], test_data[0][1] #Set Test Data and Label Values
with torch.no_grad():
    x = x.to(device) #Specific data loaded to specific device
    pred = model(x) # #Using the model to solve predictive values
    predicted, actual = classes[pred[0].argmax(0)], classes[y] #View predicted and true values
    print(f'Predicted: "{predicted}", Actual: "{actual}"')
```

Pytorch Training Test Model Complete Flow Chart

![image-20231012145922650](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012145922650.png)
