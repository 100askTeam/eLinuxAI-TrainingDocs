---
sidebar_position: 2
---
# 2. Development fundamentals

This chapter helps users to familiarize themselves with the basic bottom-up tool for the development of K230 software, provides a brief introduction to K230_SDK and nncase, and helps users to familiarize themselves with the process of setting up SDK environments, image-writing burners, and kmodel conversions.

## 2.1 K230 SDK

### 2.1.1. K230 SDK Introduction {#211-k230-sdk-简介}

The K230 SDK is a software development kit for the K230 development board, containing the source code, toolchain and other related resources needed to develop a Linux&RT-smart dual-core isotopic system. Source URL: [kendryte/k230_sdk: (github.com)](https://github.com/kendryte/k230_sdk) or [kendryte/k230_sdk: (gitee.com)](https://gitee.com/kendryte/k230_sdk)。

![SDK](../../../../../../docs/CanaanK230/part4/${images}/sdk_layer.png)

The K230 SDK software architecture hierarchy is shown in the following diagram:

![K230 SDK Software Architecture Layer](../../../../../../docs/CanaanK230/part4/${images}/sdk_struct_layer.png)



## 2.2. nncase Introduction {#22-nncase简介}

### 2.2.1. nncase Introduction {#221-nncase介绍}

`nncase` The neural network compiler for AI accelerators, used for `Kendryte` Model files needed for the series chip generation inference `.kmodel` and provide the modeling inference needed . `runtime lib`。

The course includes the following main elements:

1. Use `nncase` Complete model compilation and generation `kmodel`。
2. Run on PC and development board `kmodel` inference.

#### 2.2.1.1. Description of the original model {#2211-原始模型说明}

`nncase` Current support `tflite`、`onnx` Models of formats, support for more formats is ongoing.

> Tips：
>
> 1. For TensorFlow `pb` Model, please refer to the official documentation to convert it to `tflite` Format. Note that you do not set the quantization option, and output the floating point model directly. If the model contains the quantize and dequantize operators, it is a quantized model, which is not currently supported.
> 2. For PyTorch. `pth` The model is used to `torch.export.onnx` Interface export `onnx` Format.

#### 2.2.1.2. Compilation parameters description {#2212-编译参数说明}

Before you build your model, you need to know the following key information:

1. `KPU` Inference uses fixed-point operations. Therefore, when compiling a model, you must configure quantize-related parameters to convert the model from floating-point to fixed-point. See for more details. `nncase` The PTQTensorOptions description in the documentation.
2. `nncase` Support for integrating the preprocessing layer into the model, which can reduce the preprocessing expense of inference. Related parameters and illustrations `nncase` The CompileOptions section of the document.

#### 2.2.1.3. Compile script instructions {#2213-编译脚本说明}

Ben. [Jupyter notebook：(github.com)](https://github.com/kendryte/nncase/blob/master/examples/user_guide/k230_simulate-ZH.ipynb) or [Jupyter notebook：(gitee.com)](https://gitee.com/kendryte/nncase/blob/master/examples/user_guide/k230_simulate-ZH.ipynb) A step-by-step description of the process using nncase to compile and deduce kmodel, nottebook covers:

- Parameter Configuration: explains how to correctly configure the compiler parameters to meet actual deployment needs;

- (a) Obtaining model information: describing methods for obtaining key data such as network structure, layer information, etc. from the original model;

- Setting up correction set data: describes how to prepare sample correction set data, including both single input and multi-input model scenarios, for use in the quantitative calibration process;

- Setting the inference data format: explains how to configure input data during inference deployment to support different demand scenarios;

- Configuring Multi-Input Models: Introduction to Multi-Input Models, how to set the shape of each input correctly, data format, etc.

- PC Emulator inference: How to Use Emulator inference on PC `kmodel` This is a key step in validating the compilation effect;

- Comparison of inference results: Verify the correctness of the kmodel by comparing inference results with different frameworks (TensorFlow, PyTorch, etc.);

  The above steps systematically describe the entire process of model compilation, both for beginners learning from scratch and as a reference guide for experienced users.