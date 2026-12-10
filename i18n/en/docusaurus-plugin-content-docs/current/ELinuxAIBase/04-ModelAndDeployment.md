---
sidebar_position: 7
---
# 7. Models and deployment

### 5.1 Models {#51-模型}

We have network structure, so here we need to continue to introduce a concept **Model** 。

What is a model? In artificial intelligence, **Model** It's a good thing. **Function** The function is given to the machine by our large amount of data, and the machine finds a function that satisfies our data by continuous iteration, and can predict the result of the new data based on this function. By using the basic algorithms described above, we create a machine learning system based on the data. **Model** The process.

![image=](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012141452664.png)

Model = parameters + structure + algorithm.

What are parameters? As we mentioned above, the weights and bias we pass from the input layer to the implicit layer in the neural network are parameters, which are the trainable parameters in the model.

![image=](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012141519081.png)

What is architecture? Architecture is an important component of the model, as it creates two differently structured neural networks, and the same dataset using different structures will produce different prediction functions.

![image=](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012141530725.png)

What is an algorithm? The target function stored in the model we create, and the method of solving that target function is called an algorithm. For example, in solving a loss function in machine learning, there are: least squares, Newtonian, Newtonian damping, etc. Selection of activating functions: Sigmoid function, hyperbolic activating function, ReLU activating function, etc. These are the algorithms that you need to choose for your dataset.

![image=](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012141946623.png)

### 5.2 Deployment of the model {#52-模型的部署}

The model divides deployments into cloud and edge deployments.

**Cloud Deployment** Engine library trained mainly in central server, **Edge deployment** Data processing and model inference are performed in the host device, the model is generated and packaged into the SDK package, and then compiled and integrated into the embedded device.

In the previous years, embedded devices could only use CPUs to perform simple AI tasks or send data to cloud servers, which received applications, used data to infer server-side models, and returned the data to the embedded device for further processing.

With the development of chip technology, the increased computing power of embedded devices has made it possible to deploy models into embedded devices without the need to send data to the cloud to run the model; embedded devices capture data, directly run the model for inference, and then return the inference results as part of a task. Acquired data can also be temporarily stored in the device, which is then sent to the cloud for storage.

**Data acquisition and analysis inference in embedded AI are local** This reduces the cost of data transmission and ensures the security of data and the timeliness of inference decisions. So, to ensure timeliness, our models need to reason on designated devices.