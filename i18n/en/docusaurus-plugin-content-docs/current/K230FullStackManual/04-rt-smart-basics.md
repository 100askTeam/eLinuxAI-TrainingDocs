---
sidebar_position: 5
title: "RT-Smart fundamentals"
description: "K230 Embedded AI Full-Stack Development Handbook: RT-Smart fundamentals"
toc_max_heading_level: 3
---

# RT-Smart fundamentals

> Adapted from the K230 Development Manual, version 1.0 (November 30, 2024). The text, tables, sample code, and figures come from the original manual.

## Hello world! {#第1个hello程序}

This article will explain how to compile a basic hello world program using cross-compiler tools on the PC and run it on big core rt-smart or little core linux.

### **Tool chain** {#工具链}

The tool chain is provided in k230&#92;_sdk, in the following path:

1.  Big core rt-samrt tool chain

```text
k230_sdk/toolchain/riscv64-linux-musleabi_for_x86_64-pc-linux-gnu
```

1.  Little Core Linux Toolchain

```text
k230_sdk/toolchain/Xuantie-900-gcc-linux-5.10.4-glibc-x86_64-V2.6.0
```

The toolchain can also be downloaded at the following link:

```text
wget https://download.rt-thread.org/rt-smart/riscv64/riscv64-unknown-linux-musl-rv64imafdcv-lp64d-20230222.tar.bz2
wget https://occ-oss-prod.oss-cn-hangzhou.aliyuncs.com/resource//1659325511536/Xuantie-900-gcc-linux-5.10.4-glibc-x86_64-V2.6.0-20220715.tar.gz
```

### **Writing code** {#编写代码}

Create a C file hello.c on Ubuntu and add the following code:

```text
#include <stdio.h>
int main (void)
{
printf("hello world\n");
return 0;
}
```

Put hello.c in the same directory as k230&#92;_sdk:

```text
canaan@develop:~/work$ ls
hello.c   k230_sdk
```

### Compiler {#编译程序}

1.  **Compile executable for little core linux**

```text
k230_sdk/toolchain/Xuantie-900-gcc-linux-5.10.4-glibc-x86_64-V2.6.0/bin/riscv64-unknown-linux-gnu-gcc hello.c -o hello
```

1.  **Compile executable for big core rt-smart**

```text
k230_sdk/toolchain/riscv64-linux-musleabi_for_x86_64-pc-linux-gnu/bin/riscv64-unknown-linux-musl-gcc -o hello.o -c -mcmodel=medany -march=rv64imafdcv -mabi=lp64d hello.c
k230_sdk/toolchain/riscv64-linux-musleabi_for_x86_64-pc-linux-gnu/bin/riscv64-unknown-linux-musl-gcc -o hello.elf -mcmodel=medany -march=rv64imafdcv -mabi=lp64d -T k230_sdk/src/big/mpp/userapps/sample/linker_scripts/riscv64/link.lds  -Lk230_sdk/src/big/rt-smart/userapps/sdk/rt-thread/lib -Wl,--whole-archive -lrtthread -Wl,--no-whole-archive -n --static hello.o -Lk230_sdk/src/big/rt-smart/userapps/sdk/lib/risc-v/rv64 -Lk230_sdk/src/big/rt-smart/userapps/sdk/rt-thread/lib/risc-v/rv64 -Wl,--start-group -lrtthread -Wl,--end-group
```

### **Operating procedures** {#运行程序}

Copy the compiled hello and hello.elf to the vfat partition of the SD card (a usable disk letter will be visible on the PC after the SD card is burned) or copy the executable to the /sharefs directory of little core by other means (see the sdk documentation).

1.  After the board is booted, run the test program on the little core side, and enter "root" into the console after the little core is booted.

```text
Welcome to Buildroot
canaan login: root
[root@canaan ~ ]#cd /sharefs
[root@canaan /sharefs ]#./hello
hello world
```

1.  Run test programs on the big core end

```text
msh /sharefs>hello.elf
hello world
```

### **Big Core Software** {#大核程序编译进阶}

Big Core If you use musl-gcc to compile directly, the compilation parameters are more, for beginners is not convenient, and not very well understood, the current sdk provides two ways to compile big core programs, respectively, scones and Makefile, here we introduce scones compilation, Makefile compilation construction is more complex, not rt-smart officially provided compilation, interested readers can refer to&#92;&#96;src/big/mpp/userapps/sampleMakefile structure in &#92;&#96; to compile.

To the "k230&#92;_sdk/src/big/rt-smart/userappsCreate a folder under the directory named hello.

```text
cd k230_sdk/src/big/rt-smart/userapps
mkdir hello
cd hello
```

Create the following three files

1.  hello.c
2.  SConscript

```text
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

1.  SConstruct

```text
import os
import sys
# add building.py path
sys.path = sys.path + [os.path.join('..','..','tools')]
from building import *
BuildApplication('hello', 'SConscript', usr_root = '../')
```

Then go back to'k230&#60;unk&#62;_sdk/src/big/rt-smart/” directory, configuration environment variables

```text
canaan@develop:~/k230_sdk/src/big/rt-smart$ source smart-env.sh riscv64
Arch         => riscv64
CC           => gcc
PREFIX       => riscv64-unknown-linux-musl-
EXEC_PATH    => /home/canaan/k230_sdk/src/big/rt-smart/../../../toolchain/riscv64-linux-musleabi_for_x86_64-pc-linux-gnu/bin
```

Enter'k230 &#92;&#92;_sdk/src/big/rt-smart/userappsContents, compiler

```text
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

```text
canaan@develop:~/k230_sdk/src/big/rt-smart/userapps$ ls hello/
build  cconfig.h  hello.c  hello.elf  SConscript  SConstruct
```

The hello.elf file is then pushed to little core linux using ADB, and then big core rt-smart runs the program through /sharefs.

Note: When using ADB, you must install ADB in advance, see &#42;&#42; "3.4 Development Board File Transfer" &#42;&#42; section for details!

## System startup process {#系统启动流程}

### **System startup process** {#系统启动流程-1}

rt-smart is a small and beautiful operating system, and we have the ability to understand its boot process from the first power-on command. This is useful for understanding the operating system and solving everyday technical problems.

The rt-smart website has the following start-up flowchart:

![K230 Embedded AI Full Stack Development Manual - 053](../../../../../docs/K230FullStackManual/images/image-053.png)

The documents and functions involved in the start-up process are as follows:

1.  System initiation of the first directive

Source: src&#92;big&#92;rt-smart&#92;kernel&#92;bsp&#92;maix3&#92;c908&#92;startup&#92;_gcc.S

Role: Enables floating-point unit, sets Physical Memory Protection (PMP), sets cache, interrupt controller, etc.

Then call 'primary&#60;unk&#62; _cpu &#92; _entry.

1.  The first C function of the system starts

Source: src&#92;big&#92;rt-smart&#92;kernel&#92;bsp&#92;maix3&#92;board&#92;board.c

The function is "primary&#92;_cpu&#92;_entry", and the code is as follows:

```text
//C input of BSP
void primary_cpu_entry(void)
{
extern void entry(void);
//Initialized BSS
init_bss();
//Shutdown interrupt
rt_hw_interrupt_disable();
rt_assert_set_hook(__rt_assert_handler);
//Start the RT-Thread Smart kernel
entry();
}
```

The functions are as follows: initialize BSS, close interrupt, and then call the entry function for further processing.

1.  System input function

Source: src&#92;tig&#92;rt-smart&#92;kernel&#92;rt-thread&#92;sr&#92;components.c

The function is "entry", and the code is as follows:

```text
int entry(void)
{
rtthread_startup();
return 0;
}
```

In the “rtthread&#92;_startup” function, the functions called are as follows:

```text
rtthread_startup
rt_hw_interrupt_disable
    rt_hw_mmu_map_init
    rt_page_init
    rt_hw_mmu_kernel_map_init
    rt_hw_mmu_switch
    rt_system_heap_init
    rt_components_board_init  // Calls the function described by "INIT_BOARD_EXPORT"
rt_hw_board_init
rt_show_version
rt_system_timer_init
rt_system_scheduler_init
rt_system_signal_init
rt_application_init
rt_system_timer_thread_init
rt_thread_idle_init
rt_system_scheduler_start
```

1.  Start the main thread

Source: src&#92;tig&#92;rt-smart&#92;kernel&#92;rt-thread&#92;sr&#92;components.c

The function is “rt&#92;_application&#92;_init”, and the code is as follows:

```text
void rt_application_init(void)
{
rt_thread_t tid;
#ifdef RT_USING_HEAP
tid = rt_thread_create("main", main_thread_entry, RT_NULL,
                           RT_MAIN_THREAD_STACK_SIZE, RT_MAIN_THREAD_PRIORITY, 20);
RT_ASSERT(tid != RT_NULL);
#else
rt_err_t result;
tid = &main_thread;
result = rt_thread_init(tid, "main", main_thread_entry, RT_NULL,
                            main_stack, sizeof(main_stack), RT_MAIN_THREAD_PRIORITY, 20);
RT_ASSERT(result == RT_EOK);
/* if not define RT_USING_HEAP, using to eliminate the warning */
(void)result;
#endif
rt_thread_startup(tid);
}
```

It creates a main thread, and when rt-smart starts, it runs the main function in the main thread:

```text
/* the system main thread */
void main_thread_entry(void *parameter)
{
extern int main(void);
extern int $Super$$main(void);
#ifdef RT_USING_COMPONENTS_INIT
/* RT-Thread components initialization */
rt_components_init();
#endif
#ifdef RT_USING_SMP
rt_hw_secondary_cpu_up();
#endif
/* invoke system main function */
#if defined(__CC_ARM) || defined(__CLANG_ARM)
$Super$$main(); /* for ARMCC. */
#elif defined(__ICCARM__) || defined(__GNUC__)
main();
#endif
}
```

1.  Main thread

The main thread has an input function called "main&#92;_thread&#92;_entry", which is not just a call to the main function.

```text
main_thread_entry
rt_components_init // Calling drivers (using the function described in INIT_DEVICE_EXPORT)
// Calling all types of APPs (using the function described in INIT_APP_EXPORT)
main
```

1.  main function

Source code: src&#92;&#92;big&#92;&#92;rt-smart&#92;&#92;kernel&#92;&#92;bsp&#92;&#92;maix3&#92;&#92;applications&#92;&#92;main.c

Role: Launching the first process &quot; /bin/init.sh"This also means that we can modify the /bin/init.sh"Add in the programs that need to run automatically.

The code is as follows:

```text
#ifndef RT_SHELL_PATH
#define RT_SHELL_PATH "/bin/init.sh"
#endif
int main(void)
{
int result;
struct statfs buffer;
printf("RT-SMART Hello RISC-V.\n");
char path[64];
strcpy(path, RT_SHELL_PATH);
strrchr(path, '/')[0] = 0;
if(!strcmp(path, "/sdcard") || !strcmp(path, "/sharefs"))
{
    while(dfs_statfs(path, &buffer) != 0)
    {
        rt_thread_delay(RT_TICK_PER_SECOND);
    }
}
msh_exec(RT_SHELL_PATH, strlen(RT_SHELL_PATH)+1);
return 0;
}
```

### **The beginning of the thread** {#tshell线程的启动}

In rt-smart, there are various functions described using "INIT&#92;_APP&#92;_EXPORT", for example, the following code in "src&#92;&#92;big&#92;&#92;rt-smart&#92;&#92;kernel&#92;&#92;rt-thread&#92;&#92;components&#92;&#92;finsh&#92;&#92;shell.c":

```text
INIT_APP_EXPORT(finsh_system_init);
```

Calling "rt&#92;_components&#92;_init" in the main thread is to call "the function described by INIT&#92;_APP&#92;_EXPORT", for example, "finsh&#92;_system&#92;_init".

In the "finsh&#92;_system&#92;_init" function, it creates a thread: the shell thread.

In the shell thread, we can enter and execute all kinds of commands.

### **Start the app in the shell thread** {#在tshell线程里启动app}

When we enter the command on the command line, the process is:

The tshell thread takes this command (which is a string) and tries to find the nested command, then calls the function corresponding to the command.

For example, the "ls" command, which is an embedded command, is coded in src&#92;&#92;big&#92;&#92;rt-smart&#92;&#92;kernel&#92;&#92;rt-thread&#92;&#92;components&#92;&#92;finsh&#92;&#92;msh&#92;_file.c, as follows:

![K230 Embedded AI Full Stack Development Guide - 054](../../../../../docs/K230FullStackManual/images/image-054.png)

When executing the ls command, the shell thread directly calls the "cmd&#92;_ls" function.

If the file system is not configured to run the program, the program will be executed by the user.

The code is in the "&#92;_msh&#92;_exec&#92;_lwp" function of "src&#92;&#92;big&#92;&#92;rt-smart&#92;&#92;kernel&#92;&#92;rt-thread&#92;&#92;components&#92;&#92;finsh&#92;&#92;msh.c".

The function "&#92;_msh&#92;_exec&#92;_lwp" tries to find the executable in the following directory:

a. Catalogue of work

b. /bin directory

c. Directories specified by the PATH environment variable

If found, the exec interface is used to create and run the process.

## Process and Memory Management Module {#进程与内存管理单元}

### **rt-smart and the general RTOS** {#rt-smart跟一般rtos的不同}

In embedded systems, the MCU (Microcontroller Unit) and MPU (Microprocessor Unit) are two common computing units, which differ in function, design, and application scenario.

Simply put, MCU is a single machine, a chip that is integrated into external devices such as processors, memory, Flash, GPIO modules. Compared to MPU, MCU, it is weak and simple to develop. On MCU, it usually runs a nudity machine program and can run an operating system, such as FreeRTOS, RT-Thread.

MPUs are more powerful, and can generally connect larger memory and flash. Of course, some MPUs also integrate memory and flash into one chip. From a software development perspective, the main difference between MPUs and MCUs is that MPUs have a MMU (Memory Management Unit), while MCUs do not have MMUs.

MMU is a memory management hardware that allows the operating system to extend physical memory to a larger address space, implement virtual memory, virtual address to physical address conversion, and memory protection. MPU supports multitasking through MMU, allowing multiple programs to run simultaneously, each with its own memory space and execution environment.

With the MMU, we can achieve multi-processing, inter-process isolation, process and kernel isolation, etc. rt-smart is an RTOS that can perform the MMU function, compared to traditional RTOS, it supports: process, memory isolation, memory permission management. Make programs more robust: in traditional RTOS, if one task fails, the entire system crashes; in rt-smart, a process crash does not affect other processes or the whole system.

The so-called processes are referred to in terminology as "managers of resources". Simply put, when we run a program, we read it into memory—allocate memory, and when it runs it opens disk files, opens drivers, and these are "resources". When this program runs, there is usually at least one loop—it is a thread. Threads are called "basic units of scheduling" and can be simply considered as an execution process, a loop. A program can create multiple threads, which means that it can have multiple execution processes and loops. So: We can create multiple threads in a process, which share the process' resources. For example, if process A defines the global variable g&#92;_val and creates threads t1 and t2, then threads t1 and t2 can access g&#92;_val—it belongs to process A (the process is the resource manager), not to a thread. Threads t1 and t2 can run simultaneously, you can run them or I can not — threads are the smallest unit of scheduling.

### **Process isolation** {#进程隔离}

The following program, if it is started in the background twice, creates two processes, supposedly processes A and B:

```text
#include <stdio.h>
int main(int argc, char **argv)
{
int a = 0 ;
    
while (1)
{
    printf("a's address = 0x%x, a' value = %d\n", &a, a++);
    sleep(1);
}
    
return 0;
}
```

The output message is: 100ASK.

The two processes print the same address of variable a, but after running for a while the value of variable a differs. Same address, different value: how to explain this phenomenon?

The physical address of the memory is P1, and the physical address of the memory is P2.

② Address is the same: this is a virtual address, assumed to be V. When running process A, this virtual address V corresponds to physical address P1; when running process B, this virtual address V corresponds to physical address P2.

![K230 Embedded AI Full Stack Development Guide - 055](../../../../../docs/K230FullStackManual/images/image-055.png)

This is the concept of process isolation: Process A and B have their own physical memory, and Process A cannot access and corrupt the data of Process B.

### **Process and kernel isolation** {#进程和内核隔离}

In traditional RTOS, there is no strict boundary between user programs and the kernel (including drivers): user programs can also read and write directly to hardware registers. If the person writing the user program does not understand the hardware, mishandling can lead to major problems. Therefore, operating systems running on hardware with MMUs usually support user state, kernel state isolation, or process and kernel isolation: user programs cannot directly read and write to hardware registers, user programs cannot read kernel variables, and user programs cannot directly execute kernel functions.

![K230 Embedded AI Full Stack Development Guide - 056](../../../../../docs/K230FullStackManual/images/image-056.png)

### **Process and kernel interactions** {#进程和内核的交互}

The process cannot directly call kernel functions, but it triggers exceptions through "system calls", which cause the kernel's exception-handling functions to be executed, and the exception-handling functions to call other kernel functions.

![K230 Embedded AI Full Stack Development Manual - 057](../../../../../docs/K230FullStackManual/images/image-057.png)

Ignore complex call processes, can be simply considered APP callsopen/read/write/ioctl/pollThe system calls the interface when the kernel is in sys&#92;_open/sys\_read/sys\_write/sys\_ioctl/sysThe functions such as &#92;_poll are called.

Note that the buffer addresses passed to the kernel by the APP are not directly usable in the kernel, for example:

![K230 Embedded AI Full Stack Development Manual - 058](../../../../../docs/K230FullStackManual/images/image-058.png)

### **How the process calls the driver** {#进程如何调用驱动程序}

Drivers can be considered part of the kernel when they are executed, so the process accessing drivers is also called through the system call:open/read/write/ioctl/pollThe driver also provides the correspondingopen/read/write/ioctl/pollFunctions, which exist in a rt&#92;_device structure:

![K230 Embedded AI Full Stack Development Guide - 059](../../../../../docs/K230FullStackManual/images/image-059.png)

Therefore, the APP can call the driver if it finds the rt&#92;_device structure of the specified drive. This is achieved by calling the open function and indirectly calling sys&#92;_open. The process is as follows:

![K230 Embedded AI Full Stack Development Manual - 060](../../../../../docs/K230FullStackManual/images/image-060.png)

---

Copyright Shenzhen 100ASK Technology Co., Ltd.
Unauthorized copying, reproduction, modification, or distribution of this manual may result in legal action.
