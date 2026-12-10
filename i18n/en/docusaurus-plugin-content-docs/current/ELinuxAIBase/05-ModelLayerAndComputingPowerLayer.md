---
sidebar_position: 10
---
# 10. Model and compute layers

### 2.1 Model inference Framework - Naces {#21-模型推理框架-nnaces}

The K510 chip contains a nervous network accelerator KPU, which uses a framework of inference nncase. This section focuses on what is nncase? What is the function of the nncase neural network compiler? How is nncase accelerator?

Now, let's start with the basic concept of the nncase Neural Network Compiler, nncase, a neuronet Compiler designed for the AI accelerator, currently supported by taget.cpu/K210/K510/k230. nncase provides functionality:

- Supports multi-input multi-output networks, supports multi-branch structures
- Static memory allocation, no heap memory required
- Operator consolidation and optimization
- Support float anduint8/int8Quantitative inference
- Support post-training quantification using floating point models and quantified calibration sets
- Flat model, support zero copy load

#### 2.1.1 Detailed description of the inncase function {#211-nncase功能详细介绍}

The network of SQIO can be shown as follows:

![image=](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231216145131029.png)

The web course for multi-input single-output is shown below:

![image=](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231216145516869.png)

The multi-input multi-output network is shown as follows:

![image=](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231216145009061.png)

**Multi-input, multi-output networks** It has multiple inputs and multiple outputs. Such network structures can handle problems with complex relationships and are able to learn and extract useful characteristics from multiple different data sources.

In a multi-input multi-output neural network, each input can be considered as an independent feature, and each output can correspond to a specific task or objective. Such network structures can use the relationships between multiple inputs to learn more complex feature representations, thus better handling problems with multiple related tasks.

Each neuron receives input from other neurons and calculates output based on its weights and deviations. Such network structures can learn to map input to output, thus performing data classification, return, or other tasks.



**Multi-branch structure** By adopting a multi-branched structure, networks can better process complex input information, resulting in more accurate and efficient learning and classification. A multi-branched neural network is usually made up of multiple neurons, organized in different layers.

In image classification tasks, multi-branched neural networks can be used to extract and process different features of an image, thus obtaining a richer representation of features. Such network structures can learn mapping from input to output, thus achieving image classification and recognition. [Fast-SCNN](https://arxiv.org/pdf/1902.04502.pdf) As shown:

![image-20231216152032938](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231216152032938.png)



**Static memory allocation** In nncase, static memory distribution is used mainly to allocate static data such as model weights and bias. These data are fixed during the program implementation and do not need dynamic distribution at the time of running. By using static memory distribution, nncase ensures that the data remain in a fixed memory position during the program execution, thus improving the stability and reliability of the program. Static memory distribution also increases the efficiency of the model's implementation. As no dynamic memory is required to be distributed at the running time, it reduces the cost of memory allocation and release, thereby increasing the speed of the model's inference.



**Operator combination** Operator merger is an important technique in deep learning compilators, primarily used to optimize the computing and memory access of neural networks. The main purpose of operator merger is to reduce memory access, allowing data to be reused faster. In general, data dependencies between merged operators are required to reduce memory access.

In deep learning compilators, operator merger techniques can be applied to multiple scenarios. For example, multiple volume layers and pool layers can be merged into a large volume layer to reduce memory access and computing expenses. Multiple volume layers and batch unification layers can also be merged into a large volume layer to reduce memory access and computing expenses.

**Operator optimization** This includes not only operator consolidation but also other optimization techniques. For example, constant folding techniques can be used to fold constant values into the model to reduce the model size and computational load. Matrification techniques can also be used to convert some operations in the model into matrix operations to increase computational efficiency. In addition, other optimization techniques such as vectorization, convergence calculation, etc. can be used to further improve the performance and efficiency of the model.



&#42;&#42; Support float anduint8/int8Quantification inference:&#42;&#42; When using float type inference, nncase converts input data and model weights to float type, and then to inference. This inference provides greater precision and flexibility, but also requires more memory and computing resources. When using uint8 or int8 types for inference, nncase converts input data and model weights to corresponding quantitative types, and then to inference. This inference reduces memory occupancy and calculation resource consumption, but may also introduce a certain loss of precision.



&#42;&#42; Quantified after training, using float models and quantitative calibration sets. &#42;&#42; In nncase, quantitative calibration sets are used to calibrate quantitative models to ensure accuracy and stability of quantitative models. Quantified calibration sets are usually made up of a set of float-point models and corresponding quantitative models to compare the performance of quantitative models and float-point models. In the post-training quantification process, nncase converts the float model to a quantitative model, which is then calibrated using a quantitative calibration set. By comparing the properties of quantitative models and float-point models, the parameters of quantitative models can be adjusted to achieve better accuracy and stability.

> Quantitative calibration sets are a set of floating-point models and corresponding quantified models used to calibrate quantitative models. These models run on the same input data and compare their outputs to assess the accuracy and stability of the quantitative model.



**Flat model** The model parameters of the neural network are stored in binary file form and loaded directly into memory. This avoids memory allocation and copying operations during runtime, thus increasing the efficiency of the program execution.



**Zero copy** Loading means loading model parameters from disk to memory without any data copying operation. This reduces the data transfer costs between CPU and memory, further increasing the efficiency of program execution.



#### 2.1.2 Supported neural network frameworks {#212-支持的神经网络框架}

The nncase-supported nervous network framework includes TensorFlow Lite (tflite), ONNX and Caffe.

1. TensorFlowLite (tflite): nncase supports the TensorFlowLite model, which can be loaded and run on embedded devices. Neuronet inference can be operated on various hardware platforms, including CPU, KPU Neuronet Accelerator, by using the tflite model to convert to kmodel.

2. On the other hand, it is not possible for the government to be able to use the Internet as a tool for the development of the Internet. This is an open standard for expressing a deep learning model. The ONNX model allows for interoperating between different in-depth learning frameworks, including TensorFlow, PyTorch and Keras. By converting the ONNX model to kmodel, nncase can load and run different in-depth learning models, thereby expanding their application.

3. Caffe: Caffe is an in-depth learning framework developed by Berkeley Vision and Learning Center. Nncase also supports loading and running the Caffe model. By using the Caffe model to convert to kmodel, nncase can perform computer visual tasks such as image classification, target testing, etc. on embedded devices.

![image-20231216155020588](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231216155020588.png)

### 2.2 Nncase Module - Compiled Model {#22-nncase模块-编译模型}

**Compiler:** It is used to compile neural network models on PC and generate kmodel files. It mainly includes importer, IR, Evaluator, Quantize, Transform optimization, Tiling, Partition, Schedule, Codegen modules.

#### 2.2.1 Importer module {#221-importer模块}

Importer is a tool for loading and converting models. It can import models in different formats. and convert it to a format that nncase can use. In particular, NNcase's Importer can import models from TensorFlowLite, ONNX and Cafe formats. After import, The model will be converted into an internal format that nncase can use. To reason on embedded devices. Using an nncase-based Importer, it is easy to convert a trained model into a format that nncase can use to deploy and run models on embedded equipment. At the same time, Importer also supports the optimization and compression of models to reduce their size and inference time and to improve their performance and efficiency.



#### 2.2.2 IR module {#222-ir模块}

IR for nncase (intermediately) does have two parts: Neutral IR (not related to equipment) imported by Importer and Target IR (relative to equipment).

1. Importer imported Neutral IR (device-independent):
   - This is the first layer of IR for nncase, also known as the non-dependant layer of equipment. It represents the original model imported from external model formats (e.g. TensorFlow Lite, ONNX, etc.).
   - At this level, the structure and computational logic of the model are preserved in their entirety, but are not related to a specific hardware platform. This means that the same Neutral IR can be imported using the same Importer on CPU, GPU, or other types of hardware.
   - This provides nncase with a uniform, generic model expression that can easily support various nervous network frameworks and model formats.
2. Target IR generated by neutral IR lowering conversion (device-related):
   - When the Importer imported Neutral IR is loaded, nncase is converted to the lowerering, which is associated with a specific hardware platform, Target IR.
   - Target IR is the second layer of IR of nncase, also known as the equipment-related layer. At this level, the structure and calculation logic of the model will be optimized and adjusted to the characteristics of the target hardware platform.
   - nncase can perform a series of optimized operations for models, such as algorithm integration, constant folding, memory optimization, etc., through a lowering conversion to improve the performance and efficiency of models.
   - This floor is designed to make... nncase Different hardware platforms can be optimized to achieve efficient neural network inference in different embedded devices.

IR of nncase has achieved a uniform expression of neuronet models and optimization of different hardware platforms at two levels, namely, Neutral IR, imported through Importer, and Target IR, which was converted through Llowering. This makes nncase an efficient and flexible neuronet inference engine that applies to various embedded systems.



#### 2.2.3 Evaluator module {#223-evaluator模块}

The Evaluator module of nncase provides the IR interpretation implementation capability. The Evaluator module can load and implement the IR of nncase to evaluate and extrapolate models.

In Constant Folding and PTQ Calibration scenarios, the Evaluator module can be used to validate and calibrate models. Constant Folding is a technique of folding constant values into models during model training, reducing the size and computational load of the model. PTQ Calibration is a technique of calibrating models to increase their accuracy and stability.

Using the Evaluator module, IR of nncase can be interpreted to evaluate and extrapolate the model. This helps developers to verify the validity and performance of the model and make the necessary adjustments and optimizations.

It is important to note that when using the Evaluator module, it is necessary to ensure the correctness and completeness of the IR in order to avoid errors or anomalies. At the same time, it is necessary to choose the appropriate interpretation implementation and parameter configuration based on the actual situation for optimal performance and efficiency.



#### 2.2.4 Transform module {#224-transform模块}

The Transform module for nncase is used for IR conversions and graph round-the-clock optimization.

In nncase, IR converts a model 's IR from one format to another to allow model inference between different platforms or frames. Transform modules provide conversions that can be converted from the import of Importer 's Neutral IR to Target IR or from Target IR to another format.

In addition to IR transformation, the Transform module supports optimization of the graph's loop. In neural network models, the loop of a graph refers to accessing nodes and edges in the model in a certain order. The loop optimization is a common optimization technique that reduces computing and memory usage, increasing the performance and efficiency of the model.

Transform modules can perform iterative optimizations of model diagrams, such as merging adjacent nodes and eliminating redundant computations. These optimizations can significantly increase the speed and efficiency of model inference, especially in embedded systems.

The Transform module of nncase is used for IR conversions and routing optimization of maps, which can help developers to make the necessary adjustments and optimizations to the model to improve its performance and efficiency.



#### 2.2.5 Quantize module {#225-quantize模块}

The Quantize module of nncase is used for post-training quantification, the Quantification Mark is added to the Quantification Mark for the Quantified tensor, and is interpreted and executed on the basis of the input correction call for Evaluator, the collection of the data range of tensor, the insertion of Quantified/Additional Nodes, and, ultimately, the optimal elimination of unnecessary Q/Additional Nodes, etc.

In nncase, quantification is a process of converting floating point numbers into low-precision integers to reduce the size and volume of the model. Quantize modules provide a post-training quantitative function that allows the model to be quantified after the model training has been completed.

In the Quantize module, the tensor to be quantized is first quantified with a quantization marker for subsequent identification and processing. Then, based on the correction set input, the Evaluator is called for interpretation and data ranges are collected for the tensor.

Finally, the Quantize module optimizes the inserted quantization/dequantization nodes by eliminating unnecessary nodes. This reduces the model's computational and memory usage, increasing the model's performance and efficiency.

Note that when using the Quantize module, it is necessary to ensure the correctness and completeness of the correction set input to avoid errors or anomalies. At the same time, it is necessary to choose the appropriate quantification parameters and configuration based on the actual situation for optimal performance and efficiency.



#### 2.2.6 Tiling module {#226-tiling模块}

The Tiling module of nncase is used to split large blocks to fit the lower storage capacity of NPU.

In deep-learning models, especially on embedded devices, the memory capacity of the NPU (neural network processing unit) is usually limited. To make full use of the NPU’s computing power while avoiding memory overflow, large-scale computing needs to be split.

The tiling module works by splitting large blocks of computing into smaller pieces, and then processing these pieces one by one. This splitting reduces the amount of data required for a single operation, thus reducing memory usage.

However, the selection of Tiling parameters affects time lag and bandwidth. If the Tiling parameters are set incorrectly, they may result in increased computation time or excessive bandwidth consumption. Therefore, when using the Tiling module, it is necessary to choose the appropriate Tiling parameters and configuration based on the actual situation to balance computation efficiency and memory usage.

The nncase Tiling module is used to split large blocks to fit the lower NPU storage capacity. Selecting the right Tiling parameters and configuration is essential to optimize the performance and efficiency of the Depth Learning Model.



#### 2.2.7 Partition module {#227-partition模块}

The Partition module for nncase is used to split the model chart according to ModuleType, and to map each sub-chart after the split to the corresponding RuntimeModule. Different types of RuntimeModule can match different devices (e. g. CPU, K510, etc.).

In nncase, the model map consists of a series of nodes and sides, each of which represents an operation or calculation, while the side represents the transmission of data. The Partition module splits the model map according to ModuleType, and maps different submersibles to different RuntimeModules.

In the process of partitioning, the Partition module considers the computational complexity and data dependencies of the nodes and edges in each subgraph. Each subgraph corresponds to a RuntimeModule, which is a device-related execution unit that can run on different devices.

By dividing the model map into different submaps and mapping them to different RuntimeModules, the Partition module allows parallel computing and distributed execution of the model. Running different RuntimeModules on different devices can make full use of the device's computing resources and parallel processing capacity, increasing the model's inference speed and efficiency.

It is important to note that when using the Partition module, the computational complexity and data dependencies of different subgraphs, as well as the computing power and memory limitations of different devices, must be taken into account. Choosing the appropriate partitioning and configuration parameters can balance the model's computational efficiency and the device's resource utilization to achieve optimal performance and efficiency.



#### 2.2.8 Schedule module {#228-schedule模块}

The Schedule module of nncase produces the order of calculation and assigns Buffer based on the data dependency in the optimized chart.

In deep learning models, computational sequence and buffer allocation are important factors affecting model performance and efficiency. The computational sequence determines the order in which each operation in the model is performed, while buffer allocation determines how data is stored and accessed in memory.

The Schedule module generates a computation sequence based on data dependencies in the optimized graph. It considers data dependencies and computational complexity between nodes to determine the optimal computation sequence. This reduces data dependency conflicts in the computation process, increasing parallelism and efficiency.

After determining the calculation sequence, the Schedule module also needs to allocate Buffers. Buffers are memory areas used to store data and intermediate results in the model. By reasonable Buffer allocation, memory access costs can be reduced, data access speed and efficiency can be increased.

In nncase, the Schedule module allocates one or more Buffer to each node based on the structure and data dependency of the optimized chart. These Buffer can be used to store input, intermediate results and output data for the node. By optimizing Buffer's distribution and management, memory occupancy can be reduced and data access made more efficient.

The Schedule module of nncase produces the order of calculation and assigns Buffer based on the data dependency in the optimized chart to optimize the model ' s calculation process and improve performance and efficiency.



#### 2.2.9 Codegen module {#229-codegen模块}

The Codegen module for nncase will call the codegen method for ModuleType for each submap, and generate the corresponding RuntimeModule.

In nncase, the model is cut into a different sub-graph, each of which corresponds to one RuntimeModule. Each RuntimeModule consists of a series of calculation nodes, each of which corresponds to an operation or calculation.

The Codegen module calls the corresponding codegen method to generate the RuntimeModule based on the ModuleType of each subgraph. Different ModuleTypes may have different computational characteristics and optimization methods, so the corresponding codegen method is needed to generate the RuntimeModule.

In the process of generating RuntimeModules, Codegen modules optimize and adjust the generated code taking into account the characteristics and limitations of the device. For example, for a specific CPU or NPU, Codegen modules may generate corresponding assembly code or intermediate expressions to take full advantage of hardware characteristics.

The resulting RuntimeModule can be compiled and linked to other codes and libraries as part of an enforceable code, and ultimately generate an enforceable file. By dividing model maps into different sub-graphs and generating corresponding RuntimeModule, nncase can achieve parallel calculation and distributed execution of models, increasing the speed and efficiency of model inference.

It is noted that the specific realization and functionality of the Codegen module may vary depending on the different hardware platform and nncase version. It is therefore recommended that, when using the Codegen module, reference be made to relevant documents and examples to understand their specific use methods and requirements.



### 2.3 nncase Module - Logic Model {#23-nncase模块-推理模型}

The nncase Neural Network Compiler Runtme module is integrated into the user application and provides features such as loading kmodel, setting input data, KPU execution and acquiring output data.

- The function of loading kmodel is provided. kmodel is the file format used in nncase to represent a neuronet model. By using the API of the Runtme module, users can load kmodel files in applications and load them into memory. This allows users to reason and calculate using loaded models in applications.


- In the process of inference a neural network model, input data must be passed to the model for calculation. The runtime module provides APIs to set input data, through which users can pass data to the model for inference.


- KPU is the kernel processor used in nncase for neuronet calculations. By using API of the Runteme module, users can call KPU to perform model inference calculations. KPU can make full use of hardware ' s parallel computing capabilities and the ability to efficiently perform neuronet calculations, thereby increasing the speed and efficiency of model inference.


- The functionality to obtain output data is provided. After the model inference is completed, the output data is calculated and stored in memory. By using the API of the Runtime module, users can obtain the output data of the model. This data can be used for subsequent processing or analysis.


The nncase Neural Network Compiler Runtme module provides applications with features such as loading kmodel, setting input data, KPU execution and acquisition of output data, which enable users to easily integrate and run neural network models in their own applications. These functions make nncase an efficient, flexible neural network compiler for applications.

