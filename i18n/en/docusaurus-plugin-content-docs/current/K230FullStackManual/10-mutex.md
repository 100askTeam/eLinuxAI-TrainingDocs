---
sidebar_position: 11
title: "Mutexes"
description: "K230 Embedded AI Full-Stack Development Handbook: Mutexes"
toc_max_heading_level: 3
---

# Mutexes

> Adapted from the K230 Development Manual, version 1.0 (November 30, 2024). The text, tables, sample code, and figures come from the original manual.

How can they use the toilets? They open the door and lock it, then they open it.

You can, of course, enter and have someone else help you open the door: but fate is in the hands of others.

The queue and signal volume can be used to achieve mutually exclusive access, for example, signal volume:

1.  Signal volume initial value is 1
2.  Mission A wants to go to the toilet, "take" signal is successful, it enters the toilet
3.  Mission B also wants to go to the toilet, "take" signal failed, wait
4.  Task A uses the toilet, "give" signal; task B uses it

This requires two prerequisites:

1.  Mission B is honest, not breaking the door (not giving signals at first).
2.  No bad guys: other tasks don't give signals

As can be seen, using signal volumes can indeed achieve mutually excluding access, but not perfectly.

The mutex can be used to solve this problem, and the name of the mutex is quite nice:

1.  Quantity: values 0, 1
2.  Mutual exclusion: used to achieve mutual exclusion visits

Its core is that whoever locks can only be unlocked by whoever unlocks.

This chapter covers the following:

1.  Why to implement mutual exclusion operations
2.  How to use mutex
3.  Priority reversal, priority inheritance caused by mutex

## Use of mutex {#互斥量的使用场合}

In multithreaded systems, if thread A is using a resource and thread B uses it before it has used it, it can cause problems.

For example, for a serial port, thread A is using it to print, and thread B is printing during the print process, and the client sees the result as information from A and B mixed together.

This phenomenon is common:

1.  Access peripherals: the serial port example just mentioned
2.  Problems caused by read, modify, write operations

 -
For the same variable, such as int a, it is possible to cause problems if two threads write it at the same time.
For the modification of variables, C code has only one statement, for example a=a+8;, and its internal implementation is divided into three steps: read, modify, write.
![K230 Embedded AI Full Stack Development Guide - 105](../../../../../docs/K230FullStackManual/images/image-105.png)
 -
We'd like to get all circuits A and B to perform add&#92;_a, and the end result is 1+8+8=17.
Suppose thread A has finished executing code 1, and is seized by thread B before executing code 2: now R0 of thread A is equal to 1.
Thread B executes the add&#92;_a function, a equal to 9.
Thread A continues running, R0 at code ② remains the pre-captured value 1, and after executing code ②③, a is equal to 9, which does not match the expected 17.

1.  De-atomization access to variables

Modifying variables, setting structures, writing 32-bit variables on a 16-bit machine, these operations are non-atomic. That is, they can be interrupted, and conflicts can occur if the interrupted process has other threads to manipulate these variables.

1.  Function re-entry

A "recallable function" means that it can be called by multiple threads at the same time, by threads and interrupts at the same time, and that it is safe to run.
Each thread maintains its own stack, its own CPU register, and if a function uses only local variables, it is thread-safe.
Once a function uses global variables, static variables, or other externalities, it is not "recallable" and must be stopped by other threads to call it again if the function is being called.

The solution to this problem is that thread A accesses these global variables and function code exclusively, which is the last lock. These global variables and function code must be used exclusively, and they are called critical resources.

The mutex is also known as a mutual exclusion lock, and is used as follows:

1.  The initial value is 1.
2.  Thread A wants to access critical resources, first obtains and occupies the mutex, then starts accessing
3.  Thread B also wants to access critical resources and must also get the mutex first: if the mutex is occupied by someone else, thread B will block
4.  Thread A is used up and releases the mutex; thread B is awakened, acquires and occupies the mutex, and then begins accessing critical resources
5.  Thread B is used, release mutex

&#42;&#42;Note:&#42;&#42; In the case of a mutex occupied by thread A, thread B, thread C, and so on cannot release the mutex. Only thread A, the owner of the signal, can release it.

## mutex function {#互斥量函数}

mutex is a special binary signal quantity.

When using a mutex, you create it, then get it, and release it.

![K230 Embedded AI Full Stack Development Guide - 106](../../../../../docs/K230FullStackManual/images/image-106.png)

### Creation/initialization {#创建初始化}

There are two ways to create a mutex: dynamically allocating memory, statically allocating memory,

1.  Dynamically allocating memory: rt&#92;_mutex&#92;_create, allocates a mutex object from the object manager and initializes it
2.  rt&#92;_mutex&#92;_init

The following is a prototype of the &#42;&#42;rt&#92;_mutex&#92;_create()&#42;&#42; function:

```text
rt_mutex_t rt_mutex_create (const char* name, rt_uint8_t flag);
```

| Parameters | Description |
| --- | --- |
| name | mutex name |
| flag | mutex flag, deprecated, all treated as RT_IPC_FLAG_PRIO |
| Return value | RT_NULL: Failed |

The function is called rt&#92;_mutex&#92;_init() and is executed as follows:

```text
rt_err_t rt_mutex_init (rt_mutex_t mutex, const char* name, rt_uint8_t flag);
```

| Parameters | Description |
| --- | --- |
| mutex | The mutex object handle |
| name | Name of the mutex |
| flag | mutex flag, deprecated, all treated as RT_IPC_FLAG_PRIO |
| Return value | RT_EOK: Success |

### Delete/Detach {#删除脱离}

When a mutex is no longer used:

1.  Delete it: **rt\_mutex\_delete()**, only the number of crusts created with &#42;&#42;rt&#92;_mutex&#92;_create()&#42;&#42; can be deleted
2.  Get out of it: **rt\_mutex\_detach()**, only after initialization of the &#42;&#42;rt&#92;_mutex&#92;_init()&#42;&#42;

The function to delete the mutex is rt&#92;_mutex&#92;_delete(), which frees up memory.

```text
rt_err_t rt_mutex_delete (rt_mutex_t mutex);
```

When deleting a mutex, if there are threads waiting for the mutex, the kernel will first wake those threads (thread returns -RT&#92;_ERROR), then release the memory used by the mutex, and finally delete the mutex object.

Unmutexing is the process of removing the mutex object from the kernel object manager.

```text
rt_err_t rt_mutex_detach (rt_mutex_t mutex);
```

When a mutex is disconnected, if there are threads waiting for the mutex, the kernel wakes them first (thread returns -RT&#92;_ERROR).

### Acquisition/release {#获取释放}

The mutex can only be held by one thread at a time.

RT-Thread has two functions to get mutex and one to release mutex:

1.  rt&#92;_mutex&#92;_take() Gets the mutex
2.  rt&#92;_mutex&#92;_trytake() - Try to get the mutex without waiting
3.  rt&#92;_mutex&#92;_release() Releases the mutex

If the mutex is not held by another thread, use &#42;&#42;rt&#92;_sem&#92;_take()&#42;&#42; to get the mutex.

If the mutex is already held by another thread, using &#42;&#42;rt&#92;_sem&#92;_take()&#42;&#42; to get the mutex hangs until the other thread releases or the wait timeout expires.

If the mutex is not held by another thread, use &#42;&#42;rt&#92;_mutex&#92;_trytake()&#42;&#42; to get the mutex.

If the mutex is already held by another thread, use &#42;&#42;rt&#92;_mutex&#92;_trytake()&#42;&#42; to return a failure directly, without waiting.

When a thread completes a mutually excluding access to a resource, the mutex should be released as soon as possible using &#42;&#42;rt&#92;_sem&#92;_release()&#42;&#42; so that other threads can obtain the mutex in time.

**Note** The mutex is not released by other threads.

The function prototype for obtaining mutex is as follows:

```text
rt_err_t rt_mutex_take (rt_mutex_t mutex, rt_int32_t time);
```

The parameters are described as follows:

| Parameters | Description |
| --- | --- |
| sem | The mutex object handle |
| time | Timeout time, in OS ticks |
| Return value | RT_EOK: successfully obtaining mutex -RT_ETIMEOUT: obtaining mutex timeout -RT_ERROR: error obtaining mutex |

The following is a prototype of a function that tries to get the mutex without waiting:

```text
rt_err_t rt_mutex_trytake(rt_mutex_t mutex);
```

The parameters are described as follows:

| Parameters | Description |
| --- | --- |
| sem | Handle of mutex |
| Return value | RT_EOK: Successful mutex acquisition - RT_ETIMEOUT: Timeout of mutex acquisition |

The function prototype for releasing mutex is as follows:

```text
rt_err_t rt_mutex_release(rt_mutex_t mutex);
```

The parameters are described as follows:

| Parameters | Description |
| --- | --- |
| sem | Handle of mutex |
| Return value | RT_EOK: Released mutex successfully |

## &#92;_example&#92;_mutex Basic Use {#_示例_互斥量基本使用}

The code for this section is: **mutex** 。

The following features are available when using mutex:

1.  Cannot use mutex in ISR
2.  This program creates two send threads: intentionally send a large number of characters. Two experiments can be done:
3.  The mutex is used to show that the strings printed by thread 1 and thread 2 are not mixed.
4.  The thread that successfully takes the mutex is the owner of the mutex and can only release the mutex by it; other threads cannot release successfully
5.  Together.
6.  No mutex: strings printed by thread 1 and thread 2 are mixed together

The main function is the same as the main function.

```text
/* Creating a dynamic mutex */dynamic_mutex = rt_mutex_create("dmutex", RT_IPC_FLAG_FIFO);if (dynamic_mutex == RT_NULL){    rt_kprintf("rt_mutex_create error.\n");    return -1;}
```

The functions of the sending thread are as follows:

```text
/* Input function of thread 1 */static void thread1_entry(void *parameter){	static rt_uint32_t i = 0;	const char *thread_name = parameter;		/* 打印线程的信息 */	rt_kprintf(thread_name);		while(1)	{			##ifdef USE_MUTEX	rt_mutex_take(dynamic_mutex, RT_WAITING_FOREVER);			for(i=0;i<20;i++)		rt_kprintf("thread1 USE_MUTEX: i=%d\n", i);		rt_thread_mdelay(10);
	rt_mutex_release(dynamic_mutex);	##else	for(i=0;i<20;i++)		rt_kprintf("thread1 NO_USE_MUTEX: i=%d\n", i);		
rt_thread_mdelay(10);	##endif	}}
```

You can do two experiments: by defining macros **USE\_MUTEX** Switching whether to use mutex

1.  Not used: experimental phenomena as shown above, printed information from thread 1 and thread 2 is not mixed, thread 1 prints 0-4, before 19, interrupted by thread 2;
2.  Use: experimental phenomena as shown in the figure below, thread 1 and thread 2 print 0 to 19 in succession, without interrupting each other in the process;

Take it. **mutex** Uploading the directory to Ubuntud k230&#92;_sdk/src/big/rt-smart/userappsCompile the following command:

First, go to the "k230&#92;_sdk/src/big/rt-smart/” directory, configure environment variables:

```text
ubuntu@ubuntu2004:~/k230_sdk/src/big/rt-smart$ source smart-env.sh riscv64
Arch         => riscv64CC           => gccPREFIX       => riscv64-unknown-linux-musl-EXEC_PATH    => /home/canaan/k230_sdk/src/big/rt-smart/../../../toolchain/riscv64-linux-musleabi_for_x86_64-pc-linux-gnu/bin
```

Then enter'k230 &#92;&#92;_sdk/src/big/rt-smart/userappsContents, compiler

```text
canaan@develop:~/k230_sdk/src/big/rt-smart/userapps$ scons --directory=mutex
scons: Entering directory `/home/canaan/k230_sdk/src/big/rt-smart/userapps/test'
scons: Reading SConscript files ...
scons: done reading SConscript files.
scons: Building targets ...
scons: building associated VariantDir targets: build/create_task
CC build/test/test.o
LINK test.elf
/home/canaan/k230_sdk/toolchain/riscv64-linux-musleabi_for_x86_64-pc-linux-gnu/bin/../lib/gcc/riscv64-unknown-linux-musl/12.0.1/../../../../riscv64-unknown-linux-musl/bin/ld: warning: hello.elf has a LOAD segment with RWX permissions
scons: done building targets.
```

The program is not in the **mutex** Under the folder:

![K230 Embedded AI Full Stack Development Guide - 107](../../../../../docs/K230FullStackManual/images/image-107.png)

We can see an executable program named “test.elf”;

The test.elf file is then pushed to the sharefs directory of the little core linux using ADB, and then the test.elf file appears in the sharefs directory of the big core rt-smart:

```text
sudo abd push test.elf /sharefs 
```

![K230 Embedded AI Full Stack Development Guide - 108](../../../../../docs/K230FullStackManual/images/image-108.png)

We then look at whether there are test.elfs in the tectonic table under the big core rt-smart, where the little core content is shared with the big core, and if so, the following command running procedure:

```text
msh />cd sharefs
msh /sharefs>ls
Directory /sharefs:
.                                       <DIR>
..                                      <DIR>
app                                     <DIR>
test.elf                                297152
msh /sharefs>test.elf
```

The results of the procedure are shown in the following figure:

![K230 Embedded AI Full Stack Development Guide - 109](../../../../../docs/K230FullStackManual/images/image-109.png)
![K230 Embedded AI Full Stack Development Guide - 110](../../../../../docs/K230FullStackManual/images/image-110.png)

## &#92;_Examples&#92;_Priority reversal and inheritance {#_示例_优先级反转和继承}

This section demonstrates the program to prevent priority reversal characteristics, coded as mutex&#92;_inversion.

If thread A and thread B are both trying to use serial ports, then thread A has lower priority:

1.  Thread A gets the serial port mutex
2.  Thread B also wants to use the serial port, it will block and wait for A to release the mutex
3.  The high priority thread B is delayed by the low priority thread A, this is called priority inversion.

If it involves three threads,LPThread/MPThread/HPThread(Low/Medium/High priority threads) can make the consequences of "priority reversal" worse, for example:

1.  LPThread first gets mutex
2.  MPThread does not require mutually exclusive resources, has higher priority than LPThread, and cannot run when MPThread is running
3.  HPThread has highest priority, it is running to get mutex, and it is suspended
4.  MPThread causes LPThread to fail, not to release mutex, and HPThread with the highest priority to fail

In RT-Thread, priority inheritance can largely solve the problem of priority reversal.

-   LPThread first gets mutex
-   MPThread does not require mutually exclusive resources, has higher priority than LPThread, and cannot run when MPThread is running
-   HPThread also requires this mutually exclusive resource
-   But it can't get the mutex, it hangs.
-   It also raises the priority of LPThread, which inherits the priority of HPThread.
-   LPThread is the highest priority thread, it runs
-   When LPThread is finished, release the mutex, restore the original priority, and wake HPThread
-   HPThread gets mutex to continue execution

The main function creates three threads:LPThread/MPThread/HPThread(low/medium/high priority thread) coded as follows:

```text
int main(void){	/* Creating a dynamic mutex */    dynamic_mutex = rt_mutex_create("dmutex", RT_IPC_FLAG_FIFO);    if (dynamic_mutex == RT_NULL)    {        rt_kprintf("rt_mutex_create error.\n");        return -1;    }		/* 创建动态线程LPThread，优先级为 THREAD_PRIORIT = 15 */    LPThread = rt_thread_create("LPThread",         //线程名字                            lpthread_entry,          //入口函数							(void *)lpthread_name,  //入口函数参数                            THREAD_STACK_SIZE,      //栈大小                            THREAD_PRIORITY,        //线程优先级				            THREAD_TIMESLICE);      //线程时间片大小    /* 判断创建结果,再启动线程1 */    if (LPThread != RT_NULL)        rt_thread_startup(LPThread);			/* 创建动态线程MPThread，优先级为 THREAD_PRIORIT-1 = 14 */    MPThread = rt_thread_create("MPThread",         //线程名字                            mpthread_entry,         //入口函数							(void *)mpthread_name,  //入口函数参数                            THREAD_STACK_SIZE,     //栈大小                            THREAD_PRIORITY-1,     //线程优先级				            THREAD_TIMESLICE);     //线程时间片大小    /* 判断创建结果,再启动线程2 */    if (MPThread != RT_NULL)        rt_thread_startup(MPThread);				/* 创建动态线程HPThread，优先级为 THREAD_PRIORIT-2 = 13 */    HPThread = rt_thread_create("HPThread",         //线程名字                            hpthread_entry,         //入口函数							(void *)hpthread_name,  //入口函数参数                            THREAD_STACK_SIZE,     //栈大小                            THREAD_PRIORITY-2,     //线程优先级				            THREAD_TIMESLICE);     //线程时间片大小									/* 判断创建结果,再启动线程3 */    if (HPThread != RT_NULL)        rt_thread_startup(HPThread);		    return 0;}
```

Take it. **mutex\_inversion** Uploading the directory to Ubuntud k230&#92;_sdk/src/big/rt-smart/userappsCompile the following command:

First, go to the "k230&#92;_sdk/src/big/rt-smart/” directory, configure environment variables:

```text
ubuntu@ubuntu2004:~/k230_sdk/src/big/rt-smart$ source smart-env.sh riscv64
Arch         => riscv64CC           => gccPREFIX       => riscv64-unknown-linux-musl-EXEC_PATH    => /home/canaan/k230_sdk/src/big/rt-smart/../../../toolchain/riscv64-linux-musleabi_for_x86_64-pc-linux-gnu/bin
```

Then enter'k230 &#92;&#92;_sdk/src/big/rt-smart/userappsContents, compiler

```text
canaan@develop:~/k230_sdk/src/big/rt-smart/userapps$ scons --directory=mutex_inverison
scons: Entering directory `/home/canaan/k230_sdk/src/big/rt-smart/userapps/test'
scons: Reading SConscript files ...
scons: done reading SConscript files.
scons: Building targets ...
scons: building associated VariantDir targets: build/create_task
CC build/test/test.o
LINK test.elf
/home/canaan/k230_sdk/toolchain/riscv64-linux-musleabi_for_x86_64-pc-linux-gnu/bin/../lib/gcc/riscv64-unknown-linux-musl/12.0.1/../../../../riscv64-unknown-linux-musl/bin/ld: warning: hello.elf has a LOAD segment with RWX permissions
scons: done building targets.
```

The program is not in the **mutex\_inversion** Under the folder:

![K230 Embedded AI Full Stack Development Guide - 111](../../../../../docs/K230FullStackManual/images/image-111.png)

We can see an executable program named “test.elf”;

The test.elf file is then pushed to the sharefs directory of the little core linux using ADB, and then the test.elf file appears in the sharefs directory of the big core rt-smart:

```text
sudo abd push test.elf /sharefs 
```

![K230 Embedded AI Full Stack Development Guide - 112](../../../../../docs/K230FullStackManual/images/image-112.png)

We then look at whether there are test.elfs in the tectonic table under the big core rt-smart, where the little core content is shared with the big core, and if so, the following command running procedure:

```text
msh />cd sharefs
msh /sharefs>ls
Directory /sharefs:
.                                       <DIR>
..                                      <DIR>
app                                     <DIR>
test.elf                                297152
msh /sharefs>test.elf
```

The results of the procedure are shown in the following figure:

![K230 Embedded AI Full Stack Development Guide - 113](../../../../../docs/K230FullStackManual/images/image-113.png)

The code for these three threads is shown in the following figure:

![K230 Embedded AI Full Stack Development Guide - 114](../../../../../docs/K230FullStackManual/images/image-114.png)

The code runs as shown in the following diagram:

-   A: The highest priority thread HPThread runs first, and it calls &#42;&#42;rt&#92;_thread&#92;_mdelay(3)&#42;&#42; to sleep after setting the HPThreadflag.
-   B: MPThread becomes a high priority ready thread, and it calls &#42;&#42;rt&#92;_thread&#92;_mdelay(1)&#42;&#42; to sleep after setting the MPThreadflag.
-   C:LPThread becomes a ready thread with the highest priority, it sets LPThreadflag, gets mutex, prints
-   D: MPThread hibernates for 1ms, it becomes a high priority standby thread, and it is still running: LPThread is captured and cannot run
-   E: HPThread sleeps for 2ms, it becomes a high priority ready thread, it sets the HPThreadflag, then:
-   Trying to get mutex , failed .
-   The priority of the mutex holder LPThread is raised
-   F: LPThread becomes a high priority readiness thread, it can continue running, and it releases mutex when:
-   Wake up HPThread thread
-   Your own priority is reduced to the original value
-   G: HPThread has become a ready thread with the highest priority, it successfully mutexed and runs

![K230 Embedded AI Full Stack Development Guide - 115](../../../../../docs/K230FullStackManual/images/image-115.png)

---

Copyright Shenzhen 100ASK Technology Co., Ltd.
Unauthorized copying, reproduction, modification, or distribution of this manual may result in legal action.
