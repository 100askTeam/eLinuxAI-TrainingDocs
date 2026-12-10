---
sidebar_position: 8
---
# 8. Edge deployment

### 6.1 Deploying hardwareGPU/FPGA/ASIC {#61-部署硬件gpufpgaasic}

As artificial intelligence developed, 21 began the century, so did the demand for algorithms. The system of artificial intelligence is based on layers, technological layers and applications, the bottom of which is the base layer of algorithmic processing chips, which need to be used to improve the most basic algorithms, and the traditional generic CPU processor is not sufficiently calibrated, mainly from its own sources.GPU/FPGA/ASICWaiting for the computing power that AI chips provide, we will discuss these three different AI chips.

#### 6.1.1 Graphical processing module GPU {#611-图形处理单元gpu}

&#42;&#42; Graphical processing unit (GPU)&#42;&#42; actually evolved from the central processor (CPU) and was originally designed for parallel calculations of 3D graphic rendering. In the early years of the computer, CPU was required to calculate graphic applications, such as rendering 2D and 3D images, animation videos, etc., but with the proliferation of more graphic-intensive applications, it put a lot of pressure on CPU, resulting in a decline in the performance of the entire computer, to help CPU reduce pressure and to move image-related applications out, so GPU was brought into operation to implement graphic-related calculations quickly and in parallel.

The GPU usually consists of multiple processors, each with a shared memory, plus multiple processors and corresponding registers to support massive parallel processing, with each core focused on high-efficiency computing. The CPU can be considered as the overseer of the entire system, coordinating general computing tasks, while the GPU performs more specialized tasks (usually mathematical tasks).

![image-20240109170331571](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20240109170331571.png)

> Note: The closer the cache is to the core, the faster it is.

In some embedded devices, such as mobile phones and set-top boxes, GPUs are also independent, and can smoothly render 3D graphics and video. In advertising devices, GPUs can quickly display content on the display screen. Modern GPUs have adapted to a wider range of tasks than the originally designed graphics tasks, because GPUs are now more programmable than in the past, and GPUs can now be used for machine learning/training deep learning neural networks/image recognition/video games/video editing content creation.

Parallel computing is a type of computing in which a particular calculation is broken down into smaller independent calculations that can be performed simultaneously, and the results are then reassembled or synchronized. This means that a larger computing task is broken down into multiple tasks, the number of which depends on the number of cores, the units on the hardware core being the processor units in the GPU, which usually have thousands of cores.

![image=](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20240109180720802.png)

If the computing supports parallel computing tasks, we can use parallel programming methods and GPUs to accelerate our computing.



We take the GPU Rendering 3D model, which can be composed of many small triangles, as shown in the figure below:

![3D mesh-triangles with different resolution (3D Modelling for... | Download  Scientific Diagram](http://photos.100ask.net/eLinuxAI-TrainingDocs/3D-mesh-triangles-with-different-resolution-3D-Modelling-for-programmers-Available-at-1704885612230-3.png)

You can imagine that if you want to make the rabbit move like in the video, you need to calculate the coordinates of three corners of each small triangle, assuming that each corner is represented by X, Y, and Z coordinates. To make a triangle to form a model, as shown in the figure below, you need to create coordinates for three vertices, and of course if your model is made up of one square, it may be four vertices. Our discussion in this section focuses on models that are made up of triangles, where three vertices can be shared between triangles, so if you have a model with 1000 triangles, you may not need 3000 vertices to make the model.

![image=](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20240111101219767.png)
​Q returning to our beginning, if we want to move the rabbit, we need to pan/rotate/scale each triangle, which is called transformation.

In real 3D graphs, the best way to express XYZ coordinates in a mathematical way is to use **Vector** The simplest way to express the vector is to use a matrix operation, which is to multiply the original coordinates by a 3&#42;3 matrix, for example:

$$
\left[\begin{matrix}
    X \\
    Y \\
    Z \\
   \end{matrix} \right] 
*
\left[\begin{matrix}
    S_x & 0 & 0 \\
    0 & S_y & 0 \\
    0 & 0 & S_z \\
   \end{matrix} \right]  
   = 
   \left[\begin{matrix}
    X*S_x \\
    Y*S_y \\
    Z*S_z \\
   \end{matrix} \right]
$$
You can see that each row of the matrix has different attribute values, and you can move/scale/rotate this small triangle by multiplying it with a specific predefined matrix. So to make it easy to transform so many small triangles, the GPU needs to be very good at matrix computing, and support a large number of matrix operations. 

![image-20240119112106644](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20240119112106644.png)

From the above diagram, we see that we need to load these matrix data into memory, and after loading, the GPU simultaneously accesses memory and transports a large amount of matrix block data. The core processes the current matrix block data, it gets more blocks from system memory, so the GPU is never free. The GPU gets a matrix block and then passes it to the GPU for calculation, and then uses a colorer to fill each small triangle with color, which is done by the GPU renderer.

![image-20240112111131687](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20240112111131687.png)

If the GPU takes part of the data from the large matrix and part of the data from the small matrix for the large matrix operation, we will use the example of two large matrices multiplied to see how the GPU optimizes the calculation.

![image-20240112150428598](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20240112150428598.png)

We can do this. `4*4` Matrix blocks, split into `2*2` The product of the two matrixes is the result of the two matrixes. `2*2` The C matrix is a matrix that is divided into blocks, and the blocks are multiplied by the block matrix to obtain the product of the blocks. We will focus on how the C matrix is parallelized on the GPU.

![image-20240112164709464](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20240112164709464.png)

C11's block matrix elements are calculated first, we can take the sub-form A11, B11 from the L2 cache and put it in the L1 cache, the SM-1 core calculates the data obtained, puts the product results into the shared memory SMEM, removes A12 and A21 from the L2 cache, puts SM cores in the L1 cache, calculates the data obtained, and places the product results in the shared memory. Finally, two multiplier results from the shared memory can be obtained and the complete C11 can be obtained. At the same time, we can use other SM core parallel calculations of these arrays, and ultimately calculate the data of the different blocks in the matrix, so we can get the data from the entire C matrix.

We use more memory bandwidth to extract data blocks from the system to the cache in GPU, using multiple processors to process them in parallel. So, for the multiplication of large matrices, we need to know some super-parameters, which is how many blocks are taken each time. How many cores are needed to process them, and what core is used to process them?

![image-20240112170049703](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20240112170049703.png)

The CUDA can be used to determine these hyperparameters, and if we need to accelerate our matrix operations with the GPU, CUDA can do it.

> CUDA is NVIDIA's parallel computing platform and programming model for general purpose computing on graphics processing units (GPUs). With CUDA, developers can take advantage of the powerful performance of GPUs to dramatically accelerate computing applications.
>
> In GPU-accelerated applications, the serial part of the workload runs on the CPU, which is optimized for single-thread performance, while the compute-intensive part of the application runs parallelly on thousands of GPU cores. With CUDA, developers program in mainstream languages such as C, C++, Fortran, Python, and MATLAB, and express parallelism through extensions in the form of a few basic keywords.



So, back to our question, why do we often need GPU devices in deep learning?

Because many of the calculations performed in the neural network can easily be broken down into several smaller independent computing tasks. For example, the volume operation we learned earlier:

![0_zADmyHH92LZPdnmj](http://photos.100ask.net/eLinuxAI-TrainingDocs/0_zADmyHH92LZPdnmj.gif)

We know from the accumulation process we learned earlier that each of our operations is independent of the other, so we can find that each accumulation calculation does not depend on the results of other calculations, so all these independent accumulation calculations can be performed in parallel on the GPU, and the entire output channel can be generated after the entire calculation is completed, so we can use parallel computing to accelerate accumulation operations on the GPU. 

<img src="http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20240109191628601.png" alt="image-20240109191628601"  />

 

#### 6.1.2 Field programmable door array FPGA {#612-现场可编程门阵列fpga}

A field-programmable gate array (FPGA) is a semiconductor integrated circuit based on a configurable logic block (CLB) matrix connected through a programmable interconnect.FPGAs can be reprogrammed after manufacture to suit the required application or function requirements.The logic units of the chips in an FPGA can be changed by programming, as can the connections of the logic units.

The basic structure of FPGAs includes a programmable input-output unit, configurable logic block, digital clock management module, embedded block RAM, wiring resources, embedded dedicated hard core, and base layer embedded function units.VHDL/VerilogWait. 

I will show you how to accelerate a neural network on an FPGA by using a simple neural network as an example, as shown in the following figure:

![image=](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20240112190402789.png)

The neural network is a logical circuit that is designed to be used to generate a logical function.

![image=](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20240112195651921.png)

As you can see, we mainly implemented four neurons in the hidden layer and output layer, so let's see how to implement the logic circuit of a single neuron in the FPGA as shown below:

![image=](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20240113123309692.png)



For a neuron, we have three input signals x_1, x_2, x_3, the input signal weights w_1, w_2, w_3, and we multiply them by two; The product of the results is added and the bias value is added. The final input signal is passed to the ROM, where we store the sigmoid activation function in the ROM (read-only memory), and the final value is output after the activation function in the ROM has been processed. We use VHDL to design the logic circuits on the FPGA based on the original neuron model. For neural networks, the logic circuitry of the FPGA can be designed so that we map the structure of the neural network to the structure of the hardware. As shown in the following figure:

![image=](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20240113142434040.png)

Let's look at the advantages and disadvantages of FPGA.

**Advantages:**

- **Accelerated deep learning inference:** FPGAs can hardware-accelerate deep learning inference tasks, increasing model performance and efficiency. Deep learning models often require large amounts of computing resources, and FPGAs’ parallel computing capabilities make them ideal for accelerating inference tasks.

- &#42;&#42;Flexibility and programmability:&#42;&#42;FPGAs are programmable, allowing users to design and implement custom hardware accelerators for specific needs. This flexibility makes FPGAs suitable for a wide range of AI applications, including image recognition, speech processing and natural language processing.
- **Low power consumption:** FPGAs tend to have lower power consumption than traditional general-purpose processors. This is important for AI technologies in resource-constrained environments, such as embedded systems and mobile devices.
- **Real-time processing:** FPGAs can provide real-time performance for applications that require instant response, such as autonomous driving, smart cameras and IoT devices.
- **Accelerated algorithm and model optimization:** Using the parallelism and hardware acceleration capabilities of FPGAs, AI algorithms and models can be optimized, training and inference processes accelerated and overall performance improved.

**Disadvantages:**

- **Complexity:** FPGAs are relatively complex to design and program, requiring specialized hardware design and programming skills.

- **Cost:** FPGAs are generally relatively expensive, especially high-performance and large-scale FPGAs. This may be a barrier to FPGA adoption in some projects and applications, especially where budgets are limited.

- **Power consumption fluctuations:** Although FPGAs have a lower power consumption compared to some general-purpose processors, in some cases, due to the programmability and flexibility of FPGAs, their power consumption may be difficult to estimate accurately, resulting in power consumption fluctuations.

- **Relatively fixed hardware resources:** FPGAs have limited hardware resources, and are usually relatively fixed. This may lead to insufficient resources when dealing with some large-scale or complex AI tasks.
- &#42;&#42;Compilation use:&#42;&#42; Tool chains are of uneven quality and take longer to compile.

#### 6.1.3 Dedicated integrated circuit ASIC {#613-专用集成电路asic}

The integrated circuit is a 12-pin circuit. **Specific tasks** Or apply custom-designed integrated circuits (ICs). Unlike FPGA boards, which can be programmed after manufacture to meet a variety of use case requirements, ASIC designs are customised early in the design process to meet specific needs. The two main ASIC design approaches are gate array and fully custom. ASICs are designed by IC designers to design logic circuits for specific circuit requirements, and after completion of the design, generate a design grid that is delivered to the chip manufacturer flowsheet. After the flowsheet, the internal logic circuit is fixed and the function of the chip is fixed. Typically, ASIC chips are used for communications (communication chips)/automotive electronics (motor chips)/aerospace (navigation/flight control chips) etc.

In the field of deep learning, ASICs specifically designed for deep learning tasks are called deep learning integrated circuits. **Hardware accelerator** The circuitry structure and functions of deep learning ASICs are specifically optimized to meet the computing requirements of deep learning tasks. This hardware optimization can provide high-parallel computing, support for specific network architectures, and hardware acceleration for other deep learning operations.

The most marked of ASIC is Google TPU, a specialized hardware accelerator designed by Google for machine learning and in-depth learning missions. TPU is designed to provide high-performance and high-efficiency hardware to accelerate machine learning loads on Google Cloud platforms. And it is well compatible with the TensorFlow framework, allowing the full performance advantage of TPU in training and deployment models on TensorFlow.

Currently, the ASIC manufacturers in Japan and abroad are: Google/Intel/AMD, etc. abroad, and Huawei/Toshiba/Reis Micro/Horizon/Cyanogen/Gigan/Bitcontinent/Cheewon, etc. in Japan.

In deep learning ASIC designs, some hardware accelerators use similar to **Pulse array** The ASIC is a system of computers that uses a systolic array to perform highly parallel computing. It is a system that uses multiple small computing cores to perform operations such as matrix multiplication in parallel to increase performance. For this ASIC, the computing unit consists mainly of a PE array of computing units, usually arranged in a regular two- or three-dimensional arrangement to form a compact grid structure. This helps achieve highly parallel computing. As shown in the following figure:

![image=](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20240115154813379.png)

I will show how pulse arrays accelerate matrix operations in an example of two matrices multiplied.
$$
C=A*B=
\left[\begin{matrix}
    a_{11} & a_{12} & a_{13} \\
    a_{21} & a_{22} & a_{23} \\
    a_{31} & a_{32} & a_{33} \\
   \end{matrix} \right]
   *
   \left[\begin{matrix}
    b_{11} & b_{12} & b_{13}\\
    b_{21} & b_{22} & b_{23} \\
    b_{31} & b_{32} & b_{33} \\
   \end{matrix} \right]
   \\
  C_{11}= a_{11}* b_{11} + a_{12}*b_{21} + a_{13}*b_{31}\\
  C_{12}= a_{11}* b_{12} + a_{12}*b_{22} + a_{13}*b_{32}\\
  C_{13}= a_{11}* b_{13} + a_{12}*b_{23} + a_{13}*b_{33}\\
  ...\\
 C_{33}= a_{31}* b_{13} + a_{32}*b_{32} + a_{33}*b_{33}\\
 C=A*B=\left[\begin{matrix}
    c_{11} & c_{12} & c_{13}\\
    c_{21} & c_{22} & c_{23} \\
    c_{31} & c_{32} & c_{33} \\
   \end{matrix} \right]
$$
We first look at how many operations are needed if we need to multiply two matrices, and we can see that we have to multiply and add 5 times for one element of a matrix C, c11, and there are 9 elements in the matrix C. This means that 45 operations are needed. Then, if we use an ASIC chip and the computing unit in the pulse array, we can see how to optimize matrix multiplication.

![image-20240115172200704](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20240115172200704.png)

![image=](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20240115172728808.png)

The following is a description of the calculation process for the pulse array shown in the figure above:

- Place the matrix A in the array PE of the computing unit and place the matrix B at the input position.

- Move the input data one column to the right, transfer the data from matrix B to the PE array of the computing unit and multiply the elements in the unit.
- Move the input data one column to the right and perform the matrix multiplication operation again. Move the result of the previous calculation one row down and add the elements of the calculation unit.
- Repeat the data move to the right for the multiplication result and down for the addition result until all data are calculated.

We can see that if we use a pulse array to perform matrix multiplication, we can quickly reduce the computational steps and time required. We can put the entire output matrix C into the output by the above method. We can see that our matrix A is the same size as the pulse array, so that the multiplication results work properly. For general matrix multiplication (the size may not match the array), we can match the array size by blocking or filling.

> forsigmod/RELUSuch as activating functions, functions that cannot be realized by pulse arrays can be realized by other hardware units.

### 6.2 Embedded model deployment {#62-嵌入式模型部署}

The zero-to-final embedded model deployment process is preparing data sets, data preprocessing, data annotation, algorithm selection, training, parameter adjustment, model generation, and edge deployment.

① Prepare data sets include text data, image data, audio data, etc., image data includes digital data set, face data set, human figure data set, road data set, etc.

② Data preprocessing, mainly for checking, modifying, and deleting data in the data set that is not applicable to the model. Common methods are: feature scaling, missing value processing, anomalous value processing, data conversion, etc.

3. Data marking: for image data, the target object is framed and its position in the image is exported. For audio data, the timeline is marked with phonograms or specific words, etc.

④Select algorithm, we need to choose according to the data set algorithms such as: text detection algorithm, classification algorithm, etc.; image target detection algorithm, face detection algorithm, figure detection algorithm, etc., audio speech recognition algorithm, speech synthesis algorithm, etc.

(5) Models are generated after training, and the model or parameters are modified after evaluation until the model achieves optimum performance.

(6) Model deployment, using the neural network processing unit in the AI chip to reason the model.

### 6.3 Embedded AI chips {#63-嵌入式ai芯片}

The current mainstream approach to embedded AI chips is to embed AI modules into custom SOCs, allowing chip architectures to be optimized for specific computing applications. **Polynuclear isomers** The system is based on a multi-core architecture.

The K510 by Canaan contains a three-core RISC-V processor and the KPU universal neural network engine; 

The V853 of Toshiba contains Arm Cortex-A7@1GHz, E907@600MHz and NPU neural network processors;

Jetson nano by Infineon Technologies, Inc., with a four-core Arm Cortex-A57 core and 28-core Maxwell architecture GPU graphics processor;

The following is a diagram of the K510 chip architecture, which can be seen from the red box that the chip is a CPU+ASIC architecture.

![image=](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231016172502276.png)

The following is a diagram of the architecture of the Toshiba V853 chip, which can be seen from the red box as a CPU+ASIC architecture.

![image=](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20240122105121968.png)

### 6.4 Edge deployment process {#64-边缘部署流程}

**Edge deployment** The process includes **Model conversion**、**Quantum compression**、**Packaging**。

#### 6.4.1 Model conversion {#641-模型转换}

**Model conversion** Because many open-source algorithms now require their own model formats, the mainstream practice is to convert the original model into an onx or caffe format, and then into the format required by the AI chip.

For example, for the yolov5 target detection algorithm, the model format conversion process for the K510 of Canaan is: **pt->onnx->kmodel** ；

Model format conversion process for the V853 chip of Toshiba: **pt->onnx->nbg**。

The model format conversion process for Jetson Nano of Invensys is as follows: **pt->onnx->tensorRT** 。

PyTorch stores models in PT format. ONNX (Open Neural Network Exchange) lets you move models between frameworks. Canaan's KPU uses Kmodel, VeriSilicon's NPU uses NBG, and NVIDIA uses TensorRT.

![image-20231208153014570](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231208153014570.png)

#### 6.4.2 Quantified compression {#642-量化压缩}

To reduce the model, we often use quantitative compression, it is because in the volumetric neural networks to pursue better accuracy, often use float-32, which leads to parameters, computing, memory consumption becomes large, to reduce model storage and memory consumption, compression parameters, speed so that it can be deployed to less resources embedded devices, need to convert into integer.

![image=](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012142832401.png)

The model &apos; s accuracy will decrease as the resource consumption is reduced, but the loss of quantified accuracy will need to be reduced to an acceptable level if the quantified model is to be made usable on the ground, while ensuring the speed, resource utilization and energy consumption of the deployment.

![image=](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231012142904510.png)

Asymmetric models are those that do not have zero as a center point, but have the middle value of all parameters as a center point, and map the proportions of all parameters in the whole model to a range of 0-255.

Symmetrical mode is centered on 0 and maps all parameters in the whole model to a range of 0-255 in proportion.

> References: [Neural Network Quantification White Paper](https://arxiv.org/abs/2106.08295)

#### 6.4.3 Packaging {#643-打包封装}

**Packaging** Model Files, Models, and Models **Pre-treatment** and **Post-processing**、**Model inference** Wait for the packaging. **Embedded devices** in **Applications** Use.

Before we understand preprocessing and postprocessing, let us look at the inputs and outputs of the model.

![image=](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20231023113941196.png)

The input of the model is sound/image/text, and after model inference, the output data is also the content of the output determined by the model itself, which can be parameters of the function, tensor characteristic vectors, formatted text.

#### 6.4.4 Edge-side inference {#644-端侧推理}

①**Pre-treatment** The model is a model of the world, and the world is a model of the model. **Multidimensional Matrices (Tensor)**The data are collected by the embedded device, but the data is generally** Image formats**、**Audio formats** and **Text formatting** The data are collected in a format that is compatible with the input requirements of the model, if the data are to be pushed into the model for inference. **Conversion** Multidimensional matrix or data input directly into model without processing.

Model inference is &#96;means that the converted multi-dimensional matrix operates on a model that is converted to a specific format, and the output multi-dimensional matrix meets the needs of precision, performance, etc. For example, the converted model of Jetson nano in Inverda uses the TensorRT engine for inference; the converted K510 model in Canaan uses the nncase framework for inference. The converted V853 model in Chicorp uses the VIPLite engine for inference.

③**Post-processing** The result of the inference (**Parameters/Multidimensional Matrices/Formatted Text** The processor is used to process or decode the data and convert it into image, audio or text features, etc., which are output by the embedded device to external devices.

![image-20240122114752401](http://photos.100ask.net/eLinuxAI-TrainingDocs/image-20240122114752401.png)

