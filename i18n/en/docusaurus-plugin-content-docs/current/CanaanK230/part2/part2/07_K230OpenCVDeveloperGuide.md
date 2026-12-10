---
sidebar_position: 7
---

# K230 OpenCV development guide

## 1. OpenCV Introduction {#1opencv简介}

OpenCV is the full name of the Open Source Computer Vision Library, a cross-platform computer vision library. OpenCV is initiated and co-developed by Intel Corporation, and is released under the BSD license, which allows free use in commercial and research fields. OpenCV can be used to develop real-time image processing, computer vision, and pattern recognition programs. Canaan provides an upgraded OpenCV acceleration library optimized for K230, which significantly reduces the inference time of OpenCV operators compared to the original OpenCV. Examples of comparison are as follows:

| Operator name              | OpenCV K230+ | OpenCV K230+ Upgrade |
| --------------------- | ----------------- | ----------------- |
| Integral graph (inter)     | 34.5ms            | 7.7ms             |
| Warpaffine (warpaffine) | 391.1ms           | 34.7ms            |

Note:

> The above operator inference time was tested under the conditions of K230 big core +1.6GHZ. Computing integral operator: input image is 1280x1080 grayscale; integral type is 32-bit floating point. Warpaffine operator: input image is 1280x1080 grayscale; clockwise rotation 15 degrees, zoom 0.6x; target image is 1280x1080 grayscale.

In addition, the SDK includes a pre-cross-compiled upgraded version of the OpenCV acceleration library (located in `k230_sdk/src/big/utils/lib/opencv/` The user can use the static library directly to compile their own executable programs.

## 2. Testing Use Case Compilation Examples {#2测试用例编译示例}

This section describes how to compile executables using the OpenCV static library that is pre-built in the SDK. The SDK already contains several compilation examples of executables based on OpenCV implementations (located in the OpenCV library). `k230_sdk/src/big/utils/examples/opencv/` This section is based on these examples. The directory structure under this path is described as follows:

```
|-- 1_opencv_calcHist              # OpenCV Example 1
|   |-- CMakeLists.txt             # OpenCV Example 1 CMake Profile
|   `-- opencv_calcHist.cpp        # OpenCV Example 1 Source Code
|-- 2_opencv_threshold             # OpenCV Example 2
|   |-- CMakeLists.txt             # OpenCV Example 2 CMake Configuration File
|   `-- opencv_threshold.cpp       # OpenCV Example 2 Source Code
|-- 3_opencv_findContours
|   |-- CMakeLists.txt
|   `-- opencv_findContours.cpp
|-- 4_opencv_features2d
|   |-- CMakeLists.txt
|   `-- opencv_features2d.cpp
|-- 5_opencv_objdetect
|   |-- CMakeLists.txt
|   `-- opencv_objdetect.cpp
|-- CMakeLists.txt               # Overall CMake Profile
|-- build_app.sh                 # Overall compilation script
|-- cmake                        # Default CMaek configuration
|   |-- Riscv64.cmake
|   `-- link.lds
`-- resources                    # All input images and data required for OpenCV examples
    |-- 1.bmp
    ...
    |-- a.jpg
```

First, operation. `build_app.sh` Documentation:

```
./build_app.sh
```

The following prompt appears in the terminal indicating that the executable has been compiled successfully:

```
Install the project...
-- Install configuration: "Release"
-- Installing: /data/zhanglimin/code_kmodel_export_build_inference_k230/k230_sdk/src/big/utils/examples/opencv/out/bin/1_opencv_calcHist.elf
-- Installing: /data/zhanglimin/code_kmodel_export_build_inference_k230/k230_sdk/src/big/utils/examples/opencv/out/bin/2_opencv_threshold.elf
-- Installing: /data/zhanglimin/code_kmodel_export_build_inference_k230/k230_sdk/src/big/utils/examples/opencv/out/bin/3_opencv_findContours.elf
-- Installing: /data/zhanglimin/code_kmodel_export_build_inference_k230/k230_sdk/src/big/utils/examples/opencv/out/bin/4_opencv_features2d.elf
-- Installing: /data/zhanglimin/code_kmodel_export_build_inference_k230/k230_sdk/src/big/utils/examples/opencv/out/bin/5_opencv_objdetect.elf
```

Finally, in `k230_sdk/src/big/utils/examples/opencv/out/bin` The folder contains all the compiled elf files:

- `1_opencv_calcHist.elf`
- `2_opencv_threshold.elf`
- `3_opencv_findContours.elf`
- `4_opencv_features2d.elf`
- `5_opencv_objdetect.elf`

## 3. Testing Use Case Running Examples {#3测试用例运行示例}

Note:

> The input image data required for all test case runs is located in the SDK `k230_sdk/src/big/utils/examples/opencv/resources` Down the path.

### 3.1 opencv_calcHist

`1_opencv_calcHist` The test use case operates as follows:

```
msh /sharefs/bin_opencv>./1_opencv_calcHist.elf
```

`1_opencv_calcHist` Examples of the results of the test use cases are as follows:

![test_opencv_calcHist](../../../../../../../docs/CanaanK230/part2/part2/${images}/test_opencv_calcHist.png)

The left is the original image, and the right is pixel histogram information of three channels.

### 3.2 opencv_threshold

`2_opencv_threshold` The test use case operates as follows:

```
msh /sharefs/bin_opencv>./2_opencv_threshold.elf
```

`2_opencv_threshold` Examples of the results of the test use cases are as follows: ![test_opencv_threshold](../../../../../../../docs/CanaanK230/part2/part2/${images}/test_opencv_threshold.png)

The left is the original image and the right is the threshold-based image.

### 3.3 opencv_findContours

`3_opencv_findContours` The test use case operates as follows:

```
msh /sharefs/bin_opencv>./3_opencv_findContours.elf
```

`3_opencv_findContours` Examples of the results of the test use cases are as follows: ![test_opencv_findContours](../../../../../../../docs/CanaanK230/part2/part2/${images}/test_opencv_findContours.png)

The left is the original image and the right is the processed profile information map.

### 3.4 opencv_features2d

`4_opencv_features2d` The test use case operates as follows:

```
msh /sharefs/bin_opencv>./4_opencv_features2d.elf
```

`4_opencv_features2d` Examples of the results of the test use cases are as follows: ![test_opencv_features2d](../../../../../../../docs/CanaanK230/part2/part2/${images}/test_opencv_features2d.png) The left is the original image and the right is the resulting graph of the processed feature extraction.

### 3.5 opencv_objdetect

`5_opencv_objdetect` The test use case operates as follows:

```
msh /sharefs/bin_opencv>./5_opencv_objdetect.elf
```

`5_opencv_objdetect` Examples of the results of the test use cases are as follows: ![test_opencv_objdetect](../../../../../../../docs/CanaanK230/part2/part2/${images}/test_opencv_objdetect.png)

The left side of the image is the original image and the right side is the target detection result of the eyes and face.

## 4. Cross-compiling and using the original OpenCV library {#4原始版本opencv库的交叉编译及使用}

Note:

> Chapters 1-3 are based on the K230 accelerated OpenCV library provided by Canaan. If users want to use the native OpenCV library for application development, they can refer to this section: first, cross-compile the static library of the original OpenCV; then, compile an executable based on the static library of the original OpenCV.

### 4.1 Download OpenCV source code {#41-下载opencv源码}

First, get the OpenCV repository from Github. Since OpenCV comes from Github, cloning speed is slow, so please wait:

```
git clone https://github.com/opencv/opencv.git
```

OpenCV has many versions, and here we will use the latest version 4.6.0:

```
# Switch to v4.6.0 branch
git checkout tags/4.6.0 -b v4.6.0-branch
```

### 4.2 Applying patch packages {#42-应用patch补丁包}

The path to the patch package in the SDK is: `k230_sdk/src/big/rt-smart/userapps/opencv/v4.6.0`。

First, create a new folder under the OpenCV root directory. `patch` folder and put the patch package in `patch` The following is an example of a directory structure that is well placed in the folder:

```
|-- 3rdparty
|-- patch # Patch package for opencv
| |-- 0001-****.patch
| |-- 0002-****.patch
| |-- 0003-****.patch
...
| |-- 0011-****.patch
| |-- 0017-****.patch
| |-- 0018-****.patch
|-- CMakeLists.txt
...
|-- include
|-- modules
|-- platforms
|-- samples
```

Then, in the OpenCV root directory, run the following command to apply the patch:

```
git am ./patch/*.patch
```

The following is an example of the OpenCV directory structure after the patch is installed:

```
|-- 3rdparty
|-- patch
|-- CMakeLists.txt
...
|-- apps
|-- build.sh
|-- cmake
|-- data
|-- doc
|-- include
|-- modules
|-- platforms
| |-- android
...
| |-- rt_smart
| | `-- riscv64-gcc.toolchain.cmake # rt_smart platform compilation profile
| |-- scripts
| |-- semihosting
| |-- wince
| |-- winpack_dldt
| `-- winrt
|-- samples
`-- version
```

### 4.3 Cross-compiling OpenCV static library {#43-交叉编译opencv静态库}

First, inspection. `build.sh` Whether the tool link path in the file is correct:

```
# Note: `toolchain_path` will vary depending on the developer's specific environment, path prefixes will vary, and is for reference only.
toolchain_path=~/.tools/gnu_gcc/riscv64-linux-musleabi_for_x86_64-pc-linux-gnu/bin
c_compiler=${toolchain_path}/riscv64-unknown-linux-musl-gcc
cxx_compiler=${toolchain_path}/riscv64-unknown-linux-musl-g++

cmake .. -G "Unix Makefiles" -DCMAKE_TOOLCHAIN_FILE="../platforms/rt_smart/riscv64-rvv-gcc.toolchain.cmake" \
-DCMAKE_C_COMPILER=$c_compiler \
-DCMAKE_CXX_COMPILER=$cxx_compiler
```

Then, create a folder `build` In `build` The following commands can be executed in the directory:

```
source ../build.sh
make -j$(nproc)
make install
```

In the compilation process, if no warning message appears on the terminal, it indicates that the compilation was successful and the compiled output is in the `build/install` In the, which contains the static library files of the original version of OpenCV.

### 4.4 Compiling executable programs {#44-编译可执行程序}

This subsection shows how to compile an executable based on the original OpenCV library by modifying the test use case in section 2. First, copy the original OpenCV library to a directory called "/usr/lib/opencv/" and then copy the library to the directory "/usr/lib/opencv/". `k230_sdk/src/big/utils/lib/` The folder is not available. `opencv_rtt` Then, remove the accelerated OpenCV library and softlink the original version of the OpenCV library:

```
cd k230_sdk/src/big/utils/lib/opencv_rtt
rm opencv
ln -s opencv_rtt opencv
```

Then, modify the individual sample folders (e.g. `1_opencv_calcHist` The Folder `CMakeLists.txt` File, modify the linked static library content, remove the linked static library content `csi_cv` Links to the archive:

```
# The accelerated version of OpenCV library, using the following link settings
target_link_libraries(${bin} opencv_imgcodecs opencv_imgproc opencv_core libjpeg-turbo libopenjp2 libpng libtiff libwebp zlib csi_cv)
# The original OpenCV library, replaced by the following link settings
target_link_libraries(${bin} opencv_imgcodecs opencv_imgproc opencv_core libjpeg-turbo libopenjp2 libpng libtiff libwebp zlib)
```

Finally, the remaining steps (such as compiling and running the program) are consistent with the accelerated version of OpenCV.