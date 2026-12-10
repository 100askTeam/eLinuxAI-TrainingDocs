---
sidebar_position: 4
---
# The nncase_runtime module

## 1. Overview {#1-概述}

This document introduces the CanMV nncase_runtime module, which guides developers to use MicroPython to call KPU and AI2D modules.

## 2. Functional introduction {#2-功能介绍}

### 2.1. Import library {#21-导入库}

```
import nncase_runtime as nn
import ulab.numpy as np
```



### 2.2. KPU initialization {#22-kpu初始化}

Initialized Model inference Module

```
kpu = nn.kpu()
```



### 2.3. AI2D initialization {#23-ai2d初始化}

Initialized image processing module

```
ai2d = nn.ai2d()
```



### 2.4. Reading Model {#24-读取模型}

There are two ways to read the model, one through the file path and the other through binary data.

```
# File path
model = nn.load_model('test.kmodel')

# Binary data
with open("test.kmodel", "rb") as f:
    data = f.read()
    kpu.load_kmodel(data)
```



### 2.5. Using KPUs for inference alone {#25-单独使用kpu进行推理}

#### 2.5.1. Setting Model Inputs {#251-设置模型输入}

Before starting model inference, the corresponding model input data needs to be set

```
data = np.zeros((1,3,320,320),dtype=np.uint8)
kpu_input = nn.from_numpy(data)
kpu.set_input_tensor(0, kpu_input)

# Multiple inputs in the model
kpu.set_input_tensor(1, kpu_input_1)
kpu.set_input_tensor(2, kpu_input_2)
```



#### 2.5.2. Executing inference and obtaining the result of inference {#252-执行推理并获取推理结果}

```
kpu.run()

result = kpu.get_output_tensor(i) # Returns the i-th output tensor
data = result.to_numpy() # Convert output tensor to numpy object
```



### 2.6. Using AI2D+KPU for inference {#26-使用ai2dkpu进行推理}

AI2D preprocesses the data acquired by the camera and then uses the KPU to reason. For configuration of input devices such as the camera, see [AI Demo Sample](https://www.kendryte.com/k230_canmv/main/zh/userguide/nncase_runtime_使用说明.html#../example/AI_Demo示例说明.md#14-nncase使用ai2d) This is the only way to use AI2D+KPU.

#### 2.6.1. Configuration of AI2D parameters {#261-配置ai2d参数}

AI2D features include: `crop`，`shift`，`pad`，`resize`，`affine` The parameters can be configured according to the actual needs, and the functions that are not used do not need to be configured. [AI demo Multi-model example analysis](https://www.kendryte.com/k230_canmv/main/zh/userguide/nncase_runtime_使用说明.html#../example/AI_Demo示例说明.md#三ai-demo多模型示例解析)。

```
# Basic configuration: input, output layout, input, output dtype
ai2d.set_dtype(nncase_runtime.ai2d_format.NCHW_FMT,
               nncase_runtime.ai2d_format.NCHW_FMT, 
               np.uint8, np.uint8)
             
# Function configuration, with pad and resize examples
ai2d.set_pad_param(True, [0,0,0,0,1,1,2,2], 0, [127,127,127])
ai2d.set_resize_param(True, nn.interp_method.tf_bilinear, nn.interp_mode.half_pixel)

# Execute configuration, you need to configure input, output shape
ai2d_builder = ai2d.build([1,3,224,224], [1,3,256,256])
```



#### 2.6.2. AI2D+KPU inference {#262-ai2dkpu推理}

```
data = np.zeros((1,3,224,224),dtype=np.uint8)
ai2d_input = nn.from_numpy(data)

# Get the input tensor of KPU
kpu_input = kpu.get_input_tensor(0)

# Set the input tensor of the KPU to the output of ai2d
ai2d_builder.run(ai2d_input, kpu_input)
kpu.run()

# Get the output tensor of KPU
result = kpu.get_output_tensor(i) # Returns the i-th output tensor
data = result.to_numpy() # Convert output tensor to numpy object
```



### 2.7. Freeing up memory {#27-释放内存}

If you have defined `global` variables, it is necessary to ensure that all `global` The reference count of the variable is zero, otherwise memory cannot be released when the program exits. Or call once at the program start `gc.collect()` This allows the memory that was not released by the previous program due to an exceptional exit to be released.

```
import nncase_runtime as nn
import gc

del kpu
del ai2d
del ai2d_builder

# tensor = nn.from_numpy()
del tensor

# input_tensor = kpu.get_input_tensor(i)
del input_tensor

# output_tensor = kpu.get_output_tensor(i)
del output_tensor

gc.collect()
nn.shrink_memory_pool()
```