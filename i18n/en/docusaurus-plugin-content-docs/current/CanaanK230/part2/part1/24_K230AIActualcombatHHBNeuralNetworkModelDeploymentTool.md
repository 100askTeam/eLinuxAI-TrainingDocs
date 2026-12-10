---
sidebar_position: 24
---

# Deploy neural networks with HHB

## 1. Overview {#1概述}

To deploy the HHB program running on k230 rtt, the following steps are required

- Based on HHB development environment, compile model generates C code
- Compile C code using k230 rtt cross compiler toolchain
- Run executable programs on board

### 1.1 HHB

HHB (Heterogeneous Honey Badger) is a neural network model deployment toolkit for the basal chip platform provided by T-Head. It includes a range of tools needed for deployment, including compilation optimization, performance analysis, process debugging, and results simulation.

Function and characteristics of HHB:

- Models supporting caffe, tensorflow, onnx and tflite corresponding formats
- Support 8/16 Position fixed and 16/32 Data types such as floating-point bytes
- Supports symmetric and asymmetric point quantification, supports channel quantification
- Network architecture that allows model optimization before deployment
- Compile to generate binaries that can be executed on the Swordless SoC platform
- Support for behavior simulation on the host
- Multi-component toolkit for easy secondary development
- Provides both traditional Unix command line and Python interfaces

HHB supports a variety of different business algorithms for speech and visuals, and can import models from different training frameworks such as PyTorch and TensorFlow.

HHB Open Source Project [TVM](https://github.com/apache/tvm) For infrastructure, rich command line options are added to provide command modes; multi-class quantification algorithms are pre-set to adapt to different platform-supported data types; and output calls SHL C code or directly output executable binary depending on the platform characteristics.

![HHB Frame Structure](../../../../../../../docs/CanaanK230/part2/part1/${images}/p668762.png)

Detailed use method for reference [HHB User Manual](https://www.yuque.com/za4k4z/oxlbxl)

### 1.2 SHL

SHL is a set of neural network library APIs provided by T-HEAD for the Bane CPU platform. It abstracts interfaces to various commonly used network layers and provides a set of optimized binary libraries.

Features of SHL:

- Reference implementation of the C code version.
- Provides assembly optimization implementation for the Bauxite Series CPUs.
- Supports symmetric and asymmetric quantification.
- Supports 8-bit fixed point, 16-bit fixed point and 16-bit floating point data types.
- Compatible with NCHW and NHWC formats.
- Match [HHB](https://www.yuque.com/za4k4z/oxlbxl) Implement code automatic calls.
- Covers different system architectures such as CPU, NPU.
- Additional isomorphic reference implementation.

SHL provides complete interface declarations and reference implementations of the interfaces, which can be used by the device providers to optimize each interface specifically.

Detailed use method for reference [SHL User Manual](https://www.yuque.com/za4k4z/isgz8o/ayilv9)

## 2. HHB compilation model {#2-hhb编译模型}

### 2.1 Environment build {#21-环境搭建}

> Prerequisite: Docker installed on local PC

- Go. [HHB](https://xuantie.t-head.cn/community/download?id=4212696449735004160) Download hhb-2.2.35 docker image

- Unzip/load/start docker image

  ```shell
  tar xzf hhb-2.2.35.docker.tar.gz
  cd hhb-2.2.35.docker/
  docker load < hhb.2.2.35.img.tar
  ./start_hhb.sh
  ```

### 2.2 Compilation model {#22-编译模型}

The current version of the docker image does not integrate the c908 model compilation, here copied from c906 and modified the configuration.

```shell
root@02297217e66d:~# cd /home/example/
root@02297217e66d:/home/example# cp -a c906 c908
root@02297217e66d:/home/example# cd c908/onnx_mobilenetv2/
```

Run.sh - Running

- Change the value of the --board parameter (c906 to c908)
- Add correction set parameter (-cd )
- Add quantification parameter (--quantization-scheme)

The last revised run.sh reads as follows:

```shell
#!/bin/bash -x

hhb -S --model-file mobilenetv2-12.onnx  --data-scale 0.017 --data-mean "124 117 104" --board c908 --input-name "input" --output-name "output" --input-shape "1 3 224 224" --postprocess save_and_top5 --simulate-data persian_cat.jpg -cd persian_cat.jpg   --quantization-scheme "int8_asym_w_sym" --fuse-conv-relu
```

> Note: Different models, compile parameters may differ, which will cause performance data differences. Users need to be based on their own model, deep understanding of the hhb parameters (hhb -h) or consult Pintigo etc.

Run run.sh to start compiling

```shell
root@02297217e66d:/home/example/c908/onnx_mobilenetv2# ./run.sh
+ hhb -S --model-file mobilenetv2-12.onnx --data-scale 0.017 --data-mean '124 117 104' --board c908 --input-name input --output-name output --input-shape '1 3 224 224' --postprocess save_and_top5 --simulate-data persian_cat.jpg -cd persian_cat.jpg --quantization-scheme int8_asym_w_sym --fuse-conv-relu
[2023-06-21 09:02:53] (HHB LOG): Start import model.
[2023-06-21 09:02:55] (HHB LOG): Model import completed!
[2023-06-21 09:02:55] (HHB LOG): Start quantization.
[2023-06-21 09:02:55] (HHB LOG): get calibrate dataset from persian_cat.jpg
[2023-06-21 09:02:55] (HHB LOG): Start optimization.
[2023-06-21 09:02:55] (HHB LOG): Optimization completed!
Calibrating: 100%|###############################################################################################################################################################################################################################| 153/153 [00:14<00:00, 10.66it/s]
[2023-06-21 09:03:10] (HHB LOG): Start conversion to csinn.
[2023-06-21 09:03:10] (HHB LOG): Conversion completed!
[2023-06-21 09:03:10] (HHB LOG): Start operator fusion.
[2023-06-21 09:03:10] (HHB LOG): Operator fusion completed!
[2023-06-21 09:03:10] (HHB LOG): Start operator split.
[2023-06-21 09:03:10] (HHB LOG): Operator split completed!
[2023-06-21 09:03:10] (HHB LOG): Start layout convert.
[2023-06-21 09:03:10] (HHB LOG): Layout convert completed!
[2023-06-21 09:03:10] (HHB LOG): Quantization completed!
[2023-06-21 09:03:14] (HHB LOG): cd hhb_out; qemu-riscv64 -cpu c908v hhb_runtime ./hhb.bm persian_cat.jpg.0.bin
Run graph execution time: 1675.78113ms, FPS=0.60

=== tensor info ===
shape: 1 3 224 224
data pointer: 0x2e0b40

=== tensor info ===
shape: 1 1000
data pointer: 0x325530
The max_value of output: 16.053827
The min_value of output: -8.026914
The mean_value of output: 0.002078
The std_value of output: 11.213154
 ============ top5: ===========
283: 16.053827
281: 14.920615
282: 12.559759
285: 12.182022
287: 11.520982
```

Finally generate hhb_out directory, as follows:

```shell
root@02297217e66d:/home/example/c908/onnx_mobilenetv2# ll hhb_out
total 17940
drwxr-xr-x 2 root root    4096 Jun 21 09:03 ./
drwxr-xr-x 5 root root    4096 Jun 21 09:02 ../
-rw-r--r-- 1 root root 3554304 Jun 21 09:03 hhb.bm
-rwxr-xr-x 1 root root 6140744 Jun 21 09:03 hhb_runtime*
-rw-r--r-- 1 root root  602112 Jun 21 09:03 input.0.bin
-rw-r--r-- 1 root root 2860548 Jun 21 09:03 input.0.tensor
-rw-r--r-- 1 root root    4946 Jun 21 09:03 io.c
-rw-r--r-- 1 root root    1539 Jun 21 09:03 io.h
-rw-r--r-- 1 root root    7410 Jun 21 09:03 main.c
-rw-r--r-- 1 root root   81352 Jun 21 09:03 main.o
-rw-r--r-- 1 root root  112618 Jun 21 09:03 model.c
-rw-r--r-- 1 root root  791576 Jun 21 09:03 model.o
-rw-r--r-- 1 root root 3546112 Jun 21 09:03 model.params
-rw-r--r-- 1 root root  602112 Jun 21 09:03 persian_cat.jpg.0.bin
-rw-r--r-- 1 root root    9534 Jun 21 09:03 persian_cat.jpg.0.bin_output0_1_1000.txt
-rw-r--r-- 1 root root   20086 Jun 21 09:03 process.c
-rw-r--r-- 1 root root    2040 Jun 21 09:03 process.h
```

Copy the hhb_out directory to /mnt and export to PC, then cross-compile again using the k230 rtt toolchain.

```shell
root@02297217e66d:/home/example/c908/onnx_mobilenetv2# cp -a hhb_out/ /mnt/
```

## 3. Demo

### 3.1 Environment build {#31-环境搭建}

> Prerequisite: The user has compiled the docker image according to the k230_sdk documentation

Starting k230 docker image

```shell
cd /path/to/k230_sdk
docker run -u root -it -v $(pwd):$(pwd) -v $(pwd)/toolchain:/opt/toolchain -w $(pwd) k230_docker /bin/bash
```

### 3.2 Compiling demo {#32-编译demo}

We provide a demo of HHB in k230_sdk, so that users can compile an executable program that runs on board by simply copying the C code compiled by HHB.

Related catalogue notes

| Catalogue                                                         | Notes                                                         |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| /path/to/k230_sdk/src/big/utils/examples/hhb                 | Users can modify CMakeLists.txt to add demo                             |
| /path/to/k230_sdk/src/big/utils/libThe directories in the csi-nn2 and hhb-prebuilt-decode | c code dependent precompiler library (csi-nn2/jpeg/png/zlibetc., using musl cross compiler chain compilation) |

Preparation of use cases

The mbv2_onnx_int8 directory is the C code generated by HHB before, the user changes the model compilation parameters, need to update synchronously...

Users can also add new demos based on their own models by modifying CMakeLists.txt.

Start compiling

```shell
root@9d2a450436a7:/home/zhangyang/workspace/k230_sdk# cd src/big/utils/examples/hhb/
root@9d2a450436a7:/home/zhangyang/workspace/k230_sdk/src/big/utils/examples/hhb# ./build_app.sh
```

The final generated executable isout/bin/mbv2_onnx_int8.elf

```shell
root@9d2a450436a7:/home/zhangyang/workspace/k230_sdk/src/big/utils/examples/hhb# ll out/bin/mbv2_onnx_int8.elf 
-rwxr-xr-x 1 root root 1172680 Jun 25 14:37 out/bin/mbv2_onnx_int8.elf*
```

Transfer the file running mbv2_onnx_int8 to the /sharefs directory of nucleus

```shell
[root@canaan /sharefs/k230/mbv2_onnx_int8 ]#ls -l
total 5560
-rw-r--r--    1 sshd     sshd       3554304 Jun 25  2023 hhb.bm
-rwxr-xr-x    1 sshd     sshd       1172680 Jun 25  2023 mbv2_onnx_int8.elf
-rw-r--r--    1 sshd     sshd        359355 Jun 25  2023 persian_cat.jpg
-rw-r--r--    1 sshd     sshd        602112 Jun 25  2023 persian_cat.jpg.0.bin
```

### 3.3 Running demo {#33-运行demo}

- Start k230, on the big core rtt serial port, and run the following command:

```shell
msh />cd /sharefs/k230/mbv2_onnx_int8/

msh /sharefs/k230/mbv2_onnx_int8>./mbv2_onnx_int8.elf hhb.bm persian_cat.jpg.0.bin
Run graph execution time: 64.71648ms, FPS=15.45

=== tensor info ===
shape: 1 3 224 224 
data pointer: 0x300170060

=== tensor info ===
shape: 1 1000 
data pointer: 0x300194c80
The max_value of output: 15.581656
The min_value of output: -8.026914
The mean_value of output: 0.008405
The std_value of output: 11.703238
 ============ top5: ===========
283: 15.581656
281: 14.731747
282: 12.559759
285: 11.709850
287: 11.143245

msh /sharefs/k230/mbv2_onnx_int8>./mbv2_onnx_int8.elf hhb.bm persian_cat.jpg      
Run graph execution time: 64.67589ms, FPS=15.46

=== tensor info ===
shape: 1 3 224 224 
data pointer: 0x300170060

=== tensor info ===
shape: 1 1000 
data pointer: 0x300194c80
The max_value of output: 16.053827
The min_value of output: -8.026914
The mean_value of output: 0.009821
The std_value of output: 12.815542
 ============ top5: ===========
283: 16.053827
281: 15.109484
282: 13.220798
287: 12.087587
285: 11.804284
```
