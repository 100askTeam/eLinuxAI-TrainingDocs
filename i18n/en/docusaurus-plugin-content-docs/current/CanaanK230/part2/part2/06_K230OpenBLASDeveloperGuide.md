---
sidebar_position: 6
---

# K230 OpenBLAS development guide

## 1. OpenBLAS Introduction {#1openblas简介}

OpenBLAS is an optimized BLAS calculation library based on the BSD license (open source). BLAS (Basic Linear Algebra Subprograms) is an application programming interface (API) standard for specifying libraries for publishing basic linear algebra operations (such as vector or matrix multiplication), and OpenBLAS is a specific implementation of the BLAS standard. In the SDK, the pre-cross-compiled OpenBLAS library (located in the library directory of the OpenBLAS project) is included. `k230_sdk/src/big/utils/lib/openblas/` The user can use the static library directly to compile their own executable programs.

## 2. Test use case compilation {#2测试用例编译}

Note:

> This section describes how to compile executables using the OpenBLAS static library that is pre-built in the SDK. The SDK already contains several examples of compiling executables based on OpenBLAS implementation (located in `k230_sdk/src/big/utils/examples/openblas/` The present section is based on these examples.

`k230_sdk/src/big/utils/examples/openblas/` The directory structure under path is described as follows:

```
|-- 1_openblas_level1             # OpenBLAS Example 1
|   |-- CMakeLists.txt            # OpenBLAS Example 1 CMake Profile
|   `-- openblas_level1.cpp
|-- 2_openblas_level2
|   |-- CMakeLists.txt
|   `-- openblas_level2.cpp
|-- 3_openblas_level3
|   |-- CMakeLists.txt
|   `-- openblas_level3.cpp
|-- 4_fortran_example
|   |-- CMakeLists.txt
|   `-- openblas_fortran.cpp
|-- CMakeLists.txt               # Overall CMake Profile
|-- build_app.sh                 # Overall compilation script
|-- cmake                        # Default CMaek configuration
|   |-- Riscv64.cmake
|   `-- link.lds
```

First, in `k230_sdk/src/big/utils/examples/openblas/` Run under path `build_app.sh` Documentation:

```
./build_app.sh
```

The following prompt appears in the terminal indicating that the executable has been compiled successfully:

```
Install the project...
-- Install configuration: "Release"
-- Installing: /data/zhanglimin/code_kmodel_export_build_inference_k230/k230_sdk/src/big/utils/examples/openblas/out/bin/1_openblas_level1.elf
-- Installing: /data/zhanglimin/code_kmodel_export_build_inference_k230/k230_sdk/src/big/utils/examples/openblas/out/bin/2_openblas_level2.elf
-- Installing: /data/zhanglimin/code_kmodel_export_build_inference_k230/k230_sdk/src/big/utils/examples/openblas/out/bin/3_openblas_level3.elf
-- Installing: /data/zhanglimin/code_kmodel_export_build_inference_k230/k230_sdk/src/big/utils/examples/openblas/out/bin/4_openblas_fortran.elf
```

Finally, in `k230_sdk/src/big/utils/examples/openblas/out/bin` The folder contains all the compiled elf files:

- `1_openblas_level1.elf`
- `2_openblas_level2.elf`
- `3_openblas_level3.elf`
- `4_openblas_fortran.elf`

## 3. Testing Use Case Run Demonstration {#3测试用例运行演示}

### 3.1 Level_1 Test Case {#31-level_1测试用例}

Examples of operation and output results are as follows:

```
msh /sharefs/bin_openblas>./1_openblas_level1.elf
*********************************************************
This is the result:
4 7 11 14
*********************************************************
This is the reference:
4 7 11 14
{Test PASS}.
```

### 3.2 Level_2 Test Case {#32-level_2测试用例}

Examples of operation and output results are as follows:

```
msh /sharefs/bin_openblas>./2_openblas_level2.elf
*********************************************************
This is the result:
20 40 10 20 30 60
*********************************************************
This is the reference:
20 40 10 20 30 60
{Test PASS}.
```

### 3.3 Level_3 Test Case {#33-level_3测试用例}

Examples of operation and output results are as follows:

```
msh /sharefs/bin_openblas>./3_openblas_level3.elf
*********************************************************
This is the result:
7 10 15 22
*********************************************************
This is the reference:
7 10 15 22
{Test PASS}.
```

### 3.4 Fortran interface test use cases {#34-fortran接口测试用例}

Examples of operation and output results are as follows:

```
msh /sharefs/bin_openblas>./4_openblas_fortran.elf
m=2,n=3,k=4,alpha=1.200000,beta=0.001000,sizeofc=6
This is matrix A

1.000000 2.000000 3.000000 1.000000 2.000000 3.000000 1.000000 2.000000
This is matrix B

1.000000 2.000000 3.000000 1.000000 2.000000 3.000000 1.000000 2.000000 3.000000 1.000000 2.000000 3.000000
*********************************************************
This is the result:
16.801 18.002 18.003 16.801 15.602 22.803
*********************************************************
This is the reference:
16.801 18.002 18.003 16.801 15.602 22.803
{Test PASS}.
```

## 4. OpenBLAS Cross-Compilation {#4openblas交叉编译}

Note:

> Although the SDK includes a pre-cross-compiled OpenBLAS library (located in `k230_sdk/src/big/utils/lib/openblas/` Interested users can also cross-compile OpenBLAS themselves and obtain the OpenBLAS static library adapted for the K230.

### 4.1 OpenBLAS compilation environment {#41-openblas编译环境搭建}

#### 4.1.1 Git code download {#411-git代码下载}

First, use git to get the OpenBLAS repository. Since OpenBLAS comes from Github, slow cloning is normal, please wait:

```
git clone https://github.com/xianyi/OpenBLAS.git
```

There are many versions of OpenBLAS, and because 0.3.21 lacks some features compared to the latest branch, we choose the current latest commit:

```
git checkout e9a911fb9f011c886077e68eab81c48817cdb782
```

#### 4.1.2 Patch package application {#412-patch补丁包应用}

Note:

> The path to the patch package in the SDK is `k230_sdk/src/big/rt-smart/userapps/openblas/`。

First, create a new folder under the root directory of OpenBLAS. `patch` The patch package is copied to the directory `patch` Under Directories, an example of a directory structure for a folder with the right location is shown as follows:

```
├── appveyor.yml
├── azure-pipelines.yml
├── BACKERS.md
├── benchmark
├── cblas.h
...
├── common_lapack.h
├── common_level1.h
├── common_level2.h
├── common_level3.h
├── common_linux.h
├── common_loongarch64.h
├── common_macro.h
|-- patch # Patch package for OpenBLAS
| |-- 0001-****.patch
| |-- 0002-****.patch
| |-- 0003-****.patch
...
| |-- 0009-****.patch
| |-- 0010-****.patch
| |-- 0011-****.patch
...
...
...
├── utest
└── version.h
```

Run the following command in the OpenBLAS root directory to apply the patch:

```
git am ./patch/*.patch
```

### 4.2 OpenBLAS compilation {#42-openblas编译}

Go to the root directory of OpenBLAS and run the following command to compile:

```
# Note: The tool link paths will vary depending on the developer's specific environment, and the path prefixes will vary, and are for reference only.
make TARGET=C908V HOSTCC=gcc BINARY=64 FC=k230_sdk/toolchain/riscv64-linux-musleabi_for_x86_64-pc-linux-gnu/bin/riscv64-unknown-linux-musl-gfortran CC=k230_sdk/toolchain/riscv64-linux-musleabi_for_x86_64-pc-linux-gnu/bin/riscv64-unknownlinux-musl-gcc NOFORTRAN=0 USE_THREAD=0 LIBPREFIX="./libopenblas" LAPACKE="NO_LAPACKE=0" INTERFACE64=0 NO_STATIC=0 NO_SHARED=1 -Wimplicit-functiondeclaration
```

After the compilation is complete, install the compiled library to the specified folder, this example installs to `./install` In the folder:

```
# Note: You can modify the corresponding installation path according to your needs.
make PREFIX=./install NO_STATIC=0 NO_SHARED=1 install
```