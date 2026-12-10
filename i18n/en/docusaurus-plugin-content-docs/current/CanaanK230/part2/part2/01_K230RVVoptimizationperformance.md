---
sidebar_position: 1
---

# K230 RVV performance optimization

## 1. Overview {#1-概述}

The rapid development of AI in recent years has resulted in a wide variety of neural network models, with new operators constantly emerging. But AI chips have much longer iteration cycles than AI models, and most of these new operators cannot be directly accelerated by AI chips, while some of the old operators are not suitable for acceleration by AI chips. This means that CPU performance is a factor in the final performance of model deployment, and RVV extensions are an important means of improving RISC-V CPU performance. The big core of the bauxite C908 dual-core processor used in K230 has the RVV1.0 extension characteristics, which can significantly improve the performance of CPU operator inference.

K230 is used for model inference `.kmodel` Model of format, `.kmodel` Yeo-joo [nncase](https://github.com/kendryte/nncase) Yes, I am. `ONNX` and `TFLite` The model is compiled in a model format that applies to the development boards produced by the company and its associated partner. Nncase supports the current common neuronet algorithm, but some of the algorithms cannot be accelerated by K230 and can only be deduced using CPU.

## 2. RVV application scenarios {#2-rvv应用场景}

The most widely used neural networks in research `Transformer` Model structure and `CNN` There are significant differences, many based on `CNN` Designed AI chips can not be completely correct `Transformer` The following are the results of the experiment: `Transformer` in `Decoder` The model executes the operators with RVV optimization enabled and without RVV optimization enabled.

### 2.1 Not enabled RVV optimization {#21-未开启rvv优化}

| stackvm tensor op | count | time consumption(ms) | percentage(%) |
| ----------------- | ----- | -------------------- | ------------- |
| softmax           | 5     | 1749.61              | 88.6574       |
| where             | 4     | 199.432              | 10.1058       |
| EXTCALL           | 65    | 16.099               | 0.815779      |
| layer_norm        | 7     | 5.81                 | 0.294408      |
| gather            | 2     | 0.393                | 0.0199144     |
| STLOCAL           | 212   | 0.391                | 0.019813      |
| LDC_I4            | 241   | 0.388                | 0.019661      |
| reduce_arg        | 1     | 0.336                | 0.017026      |
| reshape           | 26    | 0.281                | 0.014239      |
| LDLOCAL           | 149   | 0.26                 | 0.0131749     |
| LDNULL            | 106   | 0.166                | 0.00841166    |
| LDTENSOR          | 29    | 0.103                | 0.00521929    |
| LEA_GP            | 58    | 0.097                | 0.00491525    |
| LDDATATYPE        | 29    | 0.07                 | 0.00354709    |
| LDARG             | 5     | 0.008                | 0.000405381   |
| RET               | 1     | 0.004                | 0.000202691   |
| LDTUPLE           | 1     | 0.003                | 0.000152018   |
| total             | 941   | 1973.45              | 100           |

### 2.2 Enable RVV optimization {#22-开启rvv优化}

| stackvm tensor op | count | time consumption(ms) | percentage(%) |
| ----------------- | ----- | -------------------- | ------------- |
| softmax           | 5     | 25.722               | 55.6175       |
| EXTCALL           | 65    | 16.179               | 34.9831       |
| layer_norm        | 7     | 0.967                | 2.0909        |
| where             | 4     | 0.912                | 1.97198       |
| gather            | 2     | 0.39                 | 0.84328       |
| LDC_I4            | 241   | 0.386                | 0.834631      |
| STLOCAL           | 212   | 0.379                | 0.819495      |
| reduce_arg        | 1     | 0.34                 | 0.735167      |
| LDLOCAL           | 149   | 0.259                | 0.560024      |
| reshape           | 26    | 0.243                | 0.525428      |
| LDNULL            | 106   | 0.17                 | 0.367583      |
| LEA_GP            | 58    | 0.103                | 0.222712      |
| LDTENSOR          | 29    | 0.103                | 0.222712      |
| LDDATATYPE        | 29    | 0.076                | 0.164331      |
| LDARG             | 5     | 0.011                | 0.0237848     |
| RET               | 1     | 0.005                | 0.0108113     |
| LDTUPLE           | 1     | 0.003                | 0.00648677    |
| total             | 941   | 46.248               | 100           |

### 2.3 Performance analysis and description {#23-性能分析及说明}

In the above model inference, the K230 KPU module does not support the `softmax`、`layer_norm`、`where`、`gather`，`reduce_arg`，`reshape` Hardware acceleration of inference, which requires the use of C908 for inference, has been completed for the `softmax`、`layer_norm`、`where` The RVV optimization, performance improvements are obvious.

The following is a graph of the proportions of each operator in the model inference time before and after using RVV optimization.

![image-20240719162322440](../../../../../../../docs/CanaanK230/part2/part2/${images}/image-20240719162322440.png)

![image-20240719162343905](../../../../../../../docs/CanaanK230/part2/part2/${images}/image-20240719162343905.png)

The following is a performance comparison of the associated operators before and after using RVV optimization.

![RVV](../../../../../../../docs/CanaanK230/part2/part2/${images}/RVV_optimize_performance.jpg)

As can be seen from the above comparison, the inference performance of the CPU algorithm can be greatly enhanced with the RVV optimization, reducing the inference time of the entire model (1973 &#62; 46 ms, RVV takes most of the time with the optimization. `softmax` Operator time reduced to 25ms, `layer_norm` Operator time reduced to 0.97ms, `where` The operator time was reduced to 0.91ms, and the inference time for the entire model was reduced by 97.6 per cent, which has high application value in actual model deployment.

### 2.4 RVV optimization examples {#24-rvv优化示例}

#### 2.4.1 RVV code {#241-rvv代码}

Please refer to the specific implementation `nncase` in [layer_norm](https://github.com/kendryte/nncase/blob/master/src/Native/src/kernels/stackvm/optimized/riscv64/layer_norm.cpp) The RV and V extensions are not available in the RV and V extensions.

`layer_norm` The formula for calculating the index is as follows:

```
y= (x−E[x])/sqrt(Var[x]+ϵ)∗γ+β
```

The entire calculation process is detailed `layernorm_impl` The function, for the code to be more readable, the process splits the RVV optimization code into three parts:

1. Calculation `E[x]` Please refer to the following page. `get_mean` Function.
2. Calculation `Var[x]` Please refer to the following page. `get_var` Function.
3. The layer_norm is calculated according to the above formula, see `layer_norm_update1` Function.

Since multiplication takes less time than division, formula conversions are made in step 3 calculations, using the following formula: `rsqrt` Substitution `sqrt` The division is replaced by multiplication.

#### 2.4.2 Core code description {#242-核心代码说明}

The following are the results: `get_mean` The core code in the description of this code implements a loop load sum of a1-array, the sum is stored in v0 and the final average is stored in ret. It uses the vector load of RVV, vector accumulation instructions to achieve the sum, thus increasing computing performance.

```
"vle32.v v8, (a1);"   // 加载a1地址处的32bit向量到v8寄存器
"sub a0,a0, t0;"      // a0 -= t0,用于循环控制计数
"slli t1, t0, 2;"     // t1 = t0 << 2,因为每个float32是4字节,所以地址增加4*t0
"vfredsum.vs v0,v8,v0;"  // v0 += v8,向量累加求和到v0

"add a1, a1, t1;"      // a1 += t1,更新加载地址
"bnez a0, XXXXXX%=;"   // 如果a0!=0,跳转至循环开始地址
"vfmv.f.s f0, v0;"     // 把v0向量累加结果移动到f0
"fcvt.s.w f1, %[avl];"  // 将avl转换为float保存到f1 
"fdiv.s %[ret], f0, f1;" // ret = f0/f1,即求平均值
```

#### 2.4.3 Adding RVV Operator Processes {#243-添加rvv算子流程}

All paths in this procedure are relative to [nncase](https://github.com/kendryte/nncase) As a root directory

1. Function statement:src/Native/src/kernels/stackvm/optimized/opt_ops.h
2. Operator implementation:
   - General optimization src/Native/src/kernels/stackvm/optimized
   - x86 optimization src/Native/src/kernels/stackvm/optimized/x86_64
   - RVV optimization src/Native/src/kernels/stackvm/optimized/riscv64
3. Logic calls:src/Native/src/kernels/stackvm/tensor_ops.cpp
4. Modify CMakeLists:src/Native/src/kernels/stackvm/optimized/CMakeLists.txt
   - General optimization: 15 lines added source file name
   - Platform-specific optimization: 44 lines added source file name

### 2.5 tips

If you encounter operators that do not support RVV optimization yet, and need to be supported, please contact us at [nncase Tissue and PR](https://github.com/kendryte/nncase/issues)。