---
sidebar_position: 1
---

# Hello World application

## 1. Overview {#1概述}

This article will explain how to compile a basic hello world program using cross-compiler tools on the PC and run it on big core rt-smart or little core linux.

## 2. Environmental preparedness {#2环境准备}

### 2.1 Hardware environment {#21-硬件环境}

- DshanPI-CanMV K230 Development Board
- Ubuntu PC 20.04
- Typec USB cable &#42;2 at least
- SD card (if booting with SD card or software needs to access SD card)

### 2.2 Software environment {#22-软件环境}

The tool chains are provided in k230_sdk, in the following paths.

- Big core rt-samrt tool chain

```
k230_sdk/toolchain/riscv64-linux-musleabi_for_x86_64-pc-linux-gnu
```



- Little Core Linux Toolchain

```
k230_sdk/toolchain/Xuantie-900-gcc-linux-5.10.4-glibc-x86_64-V2.6.0
```



You can also download the tool chain from the following link

```
wget https://download.rt-thread.org/rt-smart/riscv64/riscv64-unknown-linux-musl-rv64imafdcv-lp64d-20230222.tar.bz2
wget https://occ-oss-prod.oss-cn-hangzhou.aliyuncs.com/resource//1659325511536/Xuantie-900-gcc-linux-5.10.4-glibc-x86_64-V2.6.0-20220715.tar.gz
```



### 2.3 Code writing {#23-代码编写}

Create a C file hello.c on Ubuntu and add the following code

```
#include <stdio.h>
int main (void)
{
    printf("hello world\n");
    return 0;
}
```



Put hello.c in the same directory as k230_sdk

```
canaan@develop:~/work$ ls
hello.c   k230_sdk
```



### 2.4 Compiling executables for little core linux {#24-编译适用于小核linux的可执行程序}

```
k230_sdk/toolchain/Xuantie-900-gcc-linux-5.10.4-glibc-x86_64-V2.6.0/bin/riscv64-unknown-linux-gnu-gcc hello.c -o hello
```



### 2.5 Compiling executables for big core rt-smart {#25-编译适用于大核rt-smart的可执行程序}

```
k230_sdk/toolchain/riscv64-linux-musleabi_for_x86_64-pc-linux-gnu/bin/riscv64-unknown-linux-musl-gcc -o hello.o -c -mcmodel=medany -march=rv64imafdcv -mabi=lp64d hello.c

k230_sdk/toolchain/riscv64-linux-musleabi_for_x86_64-pc-linux-gnu/bin/riscv64-unknown-linux-musl-gcc -o hello.elf -mcmodel=medany -march=rv64imafdcv -mabi=lp64d -T k230_sdk/src/big/mpp/userapps/sample/linker_scripts/riscv64/link.lds  -Lk230_sdk/src/big/rt-smart/userapps/sdk/rt-thread/lib -Wl,--whole-archive -lrtthread -Wl,--no-whole-archive -n --static hello.o -Lk230_sdk/src/big/rt-smart/userapps/sdk/lib/risc-v/rv64 -Lk230_sdk/src/big/rt-smart/userapps/sdk/rt-thread/lib/risc-v/rv64 -Wl,--start-group -lrtthread -Wl,--end-group
```

The first line command parameter is parsed as:

- `-o hello.o`: Specify the output file name as `hello.o`。
- `-c`: compilation only, no linking.
- `-mcmodel=medany`: Specifies the intermediate code model.
- `-march=rv64imafdcv`: Specify target architecture as RISC-V 64-bit, supporting integers, multiplication, atomic operations, floating-point numbers, compression instructions, and vector extensions.
- `-mabi=lp64d`: The binary interface for the specified application is LP64D (64-bit long integer and double-precision floating-point).
- `hello.c`: The input C source file.

The second line command parameter is parsed as:

- `-o hello.elf`: Specify the output file name as `hello.elf`。
- `-mcmodel=medany`: Specifies the intermediate code model.
- `-march=rv64imafdcv`: Specify target architecture as RISC-V 64-bit, supporting integers, multiplication, atomic operations, floating-point numbers, compression instructions, and vector extensions.
- `-mabi=lp64d`: The binary interface for the specified application is LP64D (64-bit long integer and double-precision floating-point).
- `-T k230_sdk/src/big/mpp/userapps/sample/linker_scripts/riscv64/link.lds`: Specifies the link script file.
- `-Lk230_sdk/src/big/rt-smart/userapps/sdk/rt-thread/lib`: Specifies the search path for the library file.
- `-Wl,--whole-archive -lrtthread -Wl,--no-whole-archive`: will `rtthread` All object files in the library are included in the link.
- `-n`: Generates a static executable.
- `--static`: Static link to all libraries.
- `hello.o`: The target file for input.
- `-Lk230_sdk/src/big/rt-smart/userapps/sdk/lib/risc-v/rv64` and `-Lk230_sdk/src/big/rt-smart/userapps/sdk/rt-thread/lib/risc-v/rv64`: Specify additional search paths for vault files.
- `-Wl,--start-group -lrtthread -Wl,--end-group`: will `rtthread` The library is included in the link and ensures that the linker handles the dependencies of the library correctly.

First, we will `hello.c` Compiled into target file `hello.o` and then link it to an executable file `hello.elf`。

### 2.6 Operating procedures {#26-运行程序}

Copy the compiled hello and hello.elf to the vfat partition of the SD card (a usable disk letter will be visible on the PC after the SD card is burned) or copy the executable to the /sharefs directory of little core by other means (see the sdk documentation).

- After the board starts, run the test program on the little core side, enter after little core starts `root` Go to the console

```
Welcome to Buildroot
canaan login: root
[root@canaan ~ ]#cd /sharefs
[root@canaan /sharefs ]#./hello
hello world
```



- Run test programs on the big core end

```
msh /sharefs>hello.elf
hello world
```



### 2.7 Big core compilation advances {#27-大核程序编译进阶}

Big Core If you use musl-gcc directly compiled, the compilation parameters are more, for beginners is not convenient, not very well understood, the current sdk provides two ways to compile big core program, respectively, scones and Makefile, here we introduce scones compilation, Makefile compilation structure is more complex, not rt-smart officially provided compilation, interested readers can refer `src/big/mpp/userapps/sample` The Makefile structure is compiled.

to `k230_sdk/src/big/rt-smart/userapps` Create a folder under the directory named hello

```
cd k230_sdk/src/big/rt-smart/userapps
mkdir hello
cd hello
```



Create the following three files

- hello.c
- SConscript

```
# RT-Thread building script for component

from building import *

cwd = GetCurrentDir()
src = Glob('*.c')
CPPPATH = [cwd]

CPPDEFINES = [
    'HAVE_CCONFIG_H',
]
group = DefineGroup('hello', src, depend=[''], CPPPATH=CPPPATH, CPPDEFINES=CPPDEFINES)

Return('group')
```



- SConstruct

```
import os
import sys

# add building.py path
sys.path = sys.path + [os.path.join('..','..','tools')]
from building import *

BuildApplication('hello', 'SConscript', usr_root = '../')
```



Then return to `k230_sdk/src/big/rt-smart/` Directory, configuration environment variables

```
canaan@develop:~/k230_sdk/src/big/rt-smart$ source smart-env.sh riscv64
Arch         => riscv64
CC           => gcc
PREFIX       => riscv64-unknown-linux-musl-
EXEC_PATH    => /home/canaan/k230_sdk/src/big/rt-smart/../../../toolchain/riscv64-linux-musleabi_for_x86_64-pc-linux-gnu/bin
```



Enter `k230_sdk/src/big/rt-smart/userapps` Index, compilation procedure

```
canaan@develop:~/k230_sdk/src/big/rt-smart/userapps$ scons --directory=hello
scons: Entering directory `/home/canaan/k230_sdk/src/big/rt-smart/userapps/hello'
scons: Reading SConscript files ...
scons: done reading SConscript files.
scons: Building targets ...
scons: building associated VariantDir targets: build/hello
CC build/hello/hello.o
LINK hello.elf
/home/canaan/k230_sdk/toolchain/riscv64-linux-musleabi_for_x86_64-pc-linux-gnu/bin/../lib/gcc/riscv64-unknown-linux-musl/12.0.1/../../../../riscv64-unknown-linux-musl/bin/ld: warning: hello.elf has a LOAD segment with RWX permissions
scons: done building targets.
```



Compiled program in the hello folder

```
canaan@develop:~/k230_sdk/src/big/rt-smart/userapps$ ls hello/
build  cconfig.h  hello.c  hello.elf  SConscript  SConstruct
```



The hello.elf file can then be copied to little core linux, and then big core rt-smart can run the program through /sharefs.



### 2.8 Compile file parsing {#28-编译文件解析}

#### 2.8.1 SConscript

The script for building the RT-Thread component. It uses a script called `building` The modules to define the build process.

1. **Import the module**：

   ```python
   from building import *
   ```

   This line of code is imported `building` All content in the module.

2. **Get current directory**：

   ```python
   cwd = GetCurrentDir()
   ```

   This line of code gets the path to the current working directory and stores it in the variable `cwd` In.

3. **Get all `.c` Documents**：

   ```python
   src = Glob('*.c')
   ```

   This line of code is used `Glob` The function gets all extensions in the current directory as `.c` source files and store them in variables `src` In.

4. **Define Include Path**：

   ```python
   CPPPATH = [cwd]
   ```

   This line of code adds the current working directory to the list of paths contained `CPPPATH` In.

5. **Define a preprocessor macro**：

   ```python
   CPPDEFINES = [
       'HAVE_CCONFIG_H',
   ]
   ```

   This line of code defines a preprocessor macro `HAVE_CCONFIG_H` and save it in a list `CPPDEFINES` In.

6. **Define a building kit**：

   ```python
   group = DefineGroup('hello', src, depend=[''], CPPPATH=CPPPATH, CPPDEFINES=CPPDEFINES)
   ```

   This line of code is used `DefineGroup` The function defines a name `hello` The set includes the following:

   - `src`: List of source documents.
   - `depend`: List of dependencies, here empty.
   - `CPPPATH`: Contains a list of paths.
   - `CPPDEFINES`: Preprocessor macro list.

7. **Return to build kit**：

   ```python
   Return('group')
   ```

   This line of code returns the defined build group `group`。

The purpose of this script is to define a name `hello` build kit containing all the current catalog `.c` The file, and specifies some paths containing paths and preprocessor macros.

 

#### 2.8.2 SConstruct

Scripts for building applications

1. **Import the module**：

   ```python
   import os
   import sys
   ```

   The two lines of code are imported `os` and `sys` Modules, for interaction with the operating system and for operating the Python interpreter environment.

2. **Add `building.py` Path of the**：

   ```python
   # add building.py path
   sys.path = sys.path + [os.path.join('..','..','tools')]
   ```

   This line of code will `building.py` The path of the directory is added to `sys.path` In. `os.path.join('..','..','tools')` Generate relative paths `../../tools`, indicating two levels up from the current directory, then enter `tools` Contents.

3. **from `building` Module Imports All Content**：

   ```python
   from building import *
   ```

   This line of code from `building` Import all content in the module.

4. **Build an application**：

   ```python
   BuildApplication('hello', 'SConscript', usr_root = '../')
   ```

   This line of code calls `BuildApplication` The function to build the name `hello` The parameters are explained as follows:

   - `'hello'`: Name of the application.
   - `'SConscript'` The name of the build script file.
   - `usr_root = '../'` The path to the user root directory, here relative path `../` The current directory is the parent directory of the current directory.

This script is used to set up the build environment and call `BuildApplication` The function to construct a name `hello` Applications.

​              