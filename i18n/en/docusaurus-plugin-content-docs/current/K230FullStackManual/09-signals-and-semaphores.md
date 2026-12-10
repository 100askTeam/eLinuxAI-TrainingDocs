---
sidebar_position: 10
title: "Signals and semaphores"
description: "K230 Embedded AI Full-Stack Development Handbook: Signals and semaphores"
toc_max_heading_level: 3
---

# Signals and semaphores

> Adapted from the K230 Development Manual, version 1.0 (November 30, 2024). The text, tables, sample code, and figures come from the original manual.

Signals and signal quantities have nothing to do with each other. The reason we put them in the same chapter is simply because many people would confuse them, so we just explain them together.

The signal is essentially a soft interrupt, a thread-level simulation of the interrupt mechanism:

1.  Threads execute their own functions regularly
2.  Other threads or interrupt service signals to thread
3.  The current execution of the thread is interrupted, the thread switches to execute a signal processing function, and after executing the signal processing function, continues running the code before

If you want to use the signal, you need to be in **rtconfig.h** In RT&#92;_USING&#92;_SIGNALS&#42;&#42;.

And signals, like queues and mailboxes, are used to convey information:

1.  Queue: transmitting data of all sizes
2.  Mailbox: transmits multiple 32-bit data
3.  Signal quantity: transmits 1 numerical value

Message queues and mailboxes are used to transmit multiple data, but sometimes we only need to transmit the status, which is represented by a numerical value, such as:

1.  Seller: 1 package made, number of packages plus 1
2.  Buyer: purchased 1 package, number of packages less 1
3.  I've taken this parking space, one less.
4.  I'm driving away, parking space plus one.

In this case we only need to maintain one value, using signals more efficiently and saving memory.

This chapter covers the following:

1.  Working mechanism of signals
2.  How to use signals
3.  Working mechanism of signal quantity
4.  How to use signal volume

## Characteristics of the signal {#信号的特性}

### Working mechanism of signals {#信号的工作机制}

The sender and receiver of the signal are threads: threads send signals to threads, and interrupts are not supported for sending signals to threads.

There are three types of processing of received signals by threads:

1.  Category I: Similar to interrupt processing, for signals to be processed, threads can specify a processing function, which processes the signal
2.  Category II: ignoring a signal and not processing it
3.  Category III: Processing of the signal, using the default system mode
4.  How do you use these processing methods? It is to install the signal processing functions:

```text
rt_signal_install(SIGUSR1, my_signal_handler);  /* Installing our own processing functions on the signal SIGUSR1*/rt_signal_install(SIGUSR1, SIG_IGN);            /* 不处理信号SIGUSR1 */rt_signal_install(SIGUSR1, SIG_DFL);            /* 给信号SIGUSR1安装默认的处理函数,只是打印 */
```

RT-Thread defines signal sets according to the POSIX standard, most of which are used by the system, and user programs can only use SIGUSR1(10) and SIGUSR2(12).

Assuming there are two threads, thread 1 receiving signals and thread 2 sending signals, use as follows:

1.  Thread 1 first installs the signal and sets the way it is processed, then unblocks

```text
/* Install signals, custom processing functions */rt_signal_install(SIGUSR1, my_signal_handler);	/* 解除阻塞 */rt_signal_unmask(SIGUSR1);
```

1.  Thread 2 sends signals, triggering thread 1 to process

```text
rt_thread_kill(thread1, SIGUSR1); //Send signal SIGUSR1 to linear 1
```

-   Thread 1 if received signal in suspended state
-   Thread 1 is awakened
-   Thread 1 calls signal processing function first
-   Code before running again
-   Thread 1 if it receives a signal in the ready state
-   When thread 1 is run again, call the signal processing function first
-   Code before running again
-   Thread 2 sends a signal to itself: rt&#92;_thread&#92;_kill(thread2, SIGUSR1)
-   Calling signal processing functions directly within rt&#92;_thread&#92;_kill()

## Signal function {#信号函数}

When signals are used, they need to be installed, shielded/enabled, transmitted and waited.

![K230 Embedded AI Full Stack Development Guide - 099](../../../../../docs/K230FullStackManual/images/image-099.png)

### Installation {#安装}

If a thread needs to process a signal, it must be installed in the current thread.

The function prototype for the signal installation is as follows:

```text
/* Installs a signal and returns the installation result. * This function has two parameters, one for the signal value and the other for the handling method of the signal value * signo: signal value (SIGUSR1 or SIGUSR2) * handler: handling method (SIG_IGN, SIG_DFL, custom handling function) * return value: success returns the handler value, failure returns SIG_ERR */rt_sighandler_t rt_signal_install(int signo, rt_sighandler_t handler);
```

The second parameter can be passed to the function we provide, or it can:

1.  Incoming **SIG\_DFL** The system will call the default handling function &#42;&#42;&#92;_signal&#92;_default&#92;_handler()&#42;&#42;, which just prints
2.  Incoming **SIG\_IGN** ignore: no processing after receiving the signal

### Shield/Enable {#屏蔽使能}

If the signal is shielded, it will not be transmitted to the thread that installs it.

The function prototype for shielding signals is as follows:

```text
void rt_signal_mask(int signo);
```

Several signals can be installed in a thread, and the enable part of the signal is selected according to the need, then this part of the signal is passed to the thread.

Contact shielding, even signaling, function prototypes as follows:

```text
void rt_signal_unmask(int signo);
```

### Sending a signal {#发送信号}

When a thread is required to handle an exception, if the thread has a signal installed, it sends a signal using rt&#92;_thread&#92;_kill():

The function prototype for sending signals is as follows:

```text
/* Sends a signal. * tid: the thread for receiving the signal * sig: the signal value * returns the value: returned successfully RT_EOK, returned wrongly --RT_EINVAL */int rt_thread_kill(rt_thread_t tid, int sig);
```

### Waiting signal {#等待信号}

A thread can wait for a signal from another thread, and the function prototype is as follows:

```text
int rt_signal_wait(const rt_sigset_t *set, rt_siginfo_t *si, rt_int32_t timeout);
```

| Parameters | Description |
| --- | --- |
| set | Input parameters: which signal to wait for, note that it is a pointer, &#42;set equals the number of the signal |
| si | Output parameter: information used to store the waiting signal |
| timeout | Specified waiting time |
| Return | —— |
| RT_EOK | Wait for the signal. |
| -RT_ETIMEOUT | Timeout |
| -RT_EINVAL | Parameter error |

## Characteristics of signal quantity {#信号量的特性}

### Common operation of signal quantity {#信号量的常规操作}

**Note** The signal, the signal volume is absolutely irrelevant.

The name signal quantity is appropriate:

1.  Signals: Notification
2.  Quantity: the amount used to represent resources
3.  Supported actions: "give" gives resources, count values plus 1; "take" gets resources, count values minus 1

Typical scenarios for signal quantities are:

1.  Counting: The producer "gives" the signal amount, so that the count value is added to 1; the consumer first "takes" the signal amount, which is the signal amount received, so that the count value is subtracted from 1.
2.  Resource management: to access a resource, the "take" signal is required first, so that the count value is minus 1; after the resource is used, the "give" signal is required, so that the count value is plus 1.

The "give" and "take" sides of the signal quantity do not need to be the same, and can be used in a producer-consumer context:

-   Producer for lines A, B, consumer for lines C, D
-   Initially, the signal count is zero, so if threads C and D want to get the signal count, there are two results:
-   Blocking: We can't buy anything, we'll wait, we can set an alarm clock (timeout)
-   Instant return failure: varying
-   Threads A and B can produce resources by increasing the signal count by 1 and awakening clients waiting for the resource
-   There are two ways to wake up who? When creating a signal, you can specify a flag parameter
-   RT&#92;_IPC&#92;_FLAG&#92;_PRIO: Indicates that the highest priority waiting thread is being awakened
-   RT&#92;_IPC&#92;_FLAG&#92;_FIFO: indicates the longest waiting thread to wake up

![K230 Embedded AI Full Stack Development Manual - 100](../../../../../docs/K230FullStackManual/images/image-100.png)

### Signal volume compared to queue {#信号量跟队列的对比}

The variances are listed below:

| Queue | Signal quantity |
| --- | --- |
| Can accommodate multiple data, and when creating queues there are two parts of memory: the queue structure, and the space for storing data | Only count values, no other data can be accommodated. When creating signals, only the allocation signal structure is needed |
| Producer: blockable when there is no space for data storage | Producer: No blockage, counts will be successful as long as they do not exceed 0xffff |
| Consumers: blocked when data is not available | Consumers: blocked if not resourced |

## Signal-to-signal function {#信号量函数}

In RT-Thread, use structures **struct rt\_semaphore** To manage signal volume:

```text
struct rt_semaphore{    struct rt_ipc_object parent;                        /**< inherit from ipc_object */    rt_uint16_t          value;                         /**< value of semaphore. */    rt_uint16_t          reserved;                      /**< reserved field */};
```

Members of the House **rt\_uint16\_t value** The value representing the signal volume, up to a maximum of 65535.

When using signals, create/initialize, then acquire resources, and release resources. Using handles **rt\_sem\_t** A signal is a signal.

![K230 Embedded AI Full Stack Development Guide - 101](../../../../../docs/K230FullStackManual/images/image-101.png)

### Creation/initialization {#创建初始化}

Before using a signal, a handle is created and obtained; when using a signal, the handle is used to indicate which signal is used.

There are two methods of creating signal volumes: dynamic allocation of memory, static allocation of memory,

1.  Dynamically allocated memory: **rt\_sem\_create()** From the object manager, assign a **semaphore** Object, and initialize the object
2.  Static allocated memory: **rt\_sem\_init()** The signal quantity structure must be allocated in advance.

The following is a prototype of the &#42;&#42;rt&#92;_sem&#92;_create()&#42;&#42; function:

```text
rt_sem_t rt_sem_create(const char *name,                rt_uint32_t value,                rt_uint8_t flag);
```

| Parameters | Description |
| --- | --- |
| name | Signal quantity name |
| value | Initial signal value |
| flag | Signal quantity flag, available as RT_IPC_FLAG_FIFO or RT_IPC_FLAG_PRIO |
| Return value | Signal mass handle: Success, return handle, and later use handle to operate the signal volume RT_NULL: Failed |

The function is called rt&#92;_sem&#92;_init() and is executed as follows:

```text
rt_err_t rt_sem_init(rt_sem_t       sem,                const char     *name,                rt_uint32_t    value,                rt_uint8_t     flag)
```

| Parameters | Description |
| --- | --- |
| sem | Handles of the signal quantity object |
| name | Name of the signal quantity |
| value | Initial value of signal quantity |
| flag | Signal volume flag: RT_IPC_FLAG_FIFO or RT_IPC_FLAG_PRIO |
| Return value | RT_EOK: Success |

### Delete/Detach {#删除脱离}

When a signal is no longer used:

1.  Delete it: **rt\_sem\_delete()** The rt_sem_create() function is used to create a new set of signals.
2.  Get out of it: **rt\_sem\_detach()** The rt_sem_init() function is used to initialize the rt_sem_init() function.

The message queue is a static queue. **rt\_sem\_delete()** The prototype is as follows:

```text
rt_err_t rt_sem_delete(rt_sem_t sem);
```

When a signal is deleted, if there are threads waiting for the signal, the kernel wakes them up (the thread returns -RT&#92;_ERROR), then releases the memory used by the signal, and finally deletes the signal object.

Designation of signals is the detachment of signal objects from the kernel object manager. The prototype is as follows:

```text
rt_err_t rt_sem_detach(rt_sem_t sem);
```

When a signal is disconnected, if there are threads waiting for the signal, the kernel wakes them first (thread returns -RT&#92;_ERROR).

### Acquisition/release {#获取释放}

RT-Thread has two functions to acquire signal quantity and one to release signal quantity:

1.  rt&#92;_sem&#92;_take() Gets the signal volume
2.  rt&#92;_sem&#92;_trytake() No waiting, try to get signal quantity
3.  rt&#92;_sem&#92;_release() Releases the signal amount

When using &#42;&#42;rt&#92;_sem&#92;_take()&#42;&#42; to get signals, if the signal value is greater than 0, the thread will get signals, the signal value minus 1; when the signal value is equal to 0, the thread will wait according to the timeout parameter and return an error (-RT&#92;_ETIMEOUT) after timeout.

Use &#42;&#42;rt&#92;_sem&#92;_trytake()**When a signal quantity is obtained, the value of the signal quantity is greater than 0, the thread will obtain the signal quantity, the signal quantity value minus 1; when the signal quantity value is equal to 0, the thread will return directly, and** rt&#92;_sem&#92;_take(sem, RT&#92;_WAITING&#92;_NO)&#42;&#42; works the same way, i.e. it does not wait.

Use &#42;&#42;rt&#92;_sem&#92;_release()&#42;&#42; to release the signal:

-   If there are threads waiting for this signal, this function does not accumulate the value of the signal, but wakes the waiting thread directly
-   Who is awakened when multiple threads are waiting for the same signal?
-   The creation of signals is specified by the parameter RT&#92;_IPC&#92;_FLAG&#92;_PRIO: indicates that the highest priority waiting thread is awakened
-   The creation of signals is specified by the parameter RT&#92;_IPC&#92;_FLAG&#92;_FIFO: indicates the waiting thread with the longest wait time to wake up
-   If no thread is waiting for this signal, this function accumulates the value of the signal.

The function prototype for obtaining the signal quantity is as follows:

```text
rt_err_t rt_sem_take (rt_sem_t sem, rt_int32_t time);
```

The parameters are described as follows:

| Parameters | Description |
| --- | --- |
| sem | Handles of the signal quantity object |
| time | Timeout time, in OS ticks |
| Return value | RT_EOK: Successful signal volume acquisition - RT_ETIMEOUT: Timeout of signal volume acquisition - RT_ERROR: Error in signal volume acquisition |

The prototype function without waiting to acquire signal quantity is as follows:

```text
rt_err_t rt_sem_trytake(rt_sem_t sem);
```

The parameters are described as follows:

| Parameters | Description |
| --- | --- |
| sem | Handle of signal quantity |
| Return value | RT_EOK: Successful signal acquisition - RT_ETIMEOUT: Timeout of signal acquisition |

The function prototype for the release of signal quantity is as follows:

```text
rt_err_t rt_sem_release(rt_sem_t sem);
```

The parameters are described as follows:

| Parameters | Description |
| --- | --- |
| sem | Handle of signal quantity |
| Return value | RT_TRUE: Released the signal successfully and awakened a waiting threadRT_EOK: Released the signal successfully-RT_EFULL: The signal value has reached the limit0xffff |

## Basic Use of Signal Quantity {#_示例_信号量的基本使用}

The code for this section is: **semaphore**。

The program creates a signal quantity with an initial counter value of 0;

Then two threads are created: one for releasing the signal and the other for acquiring the signal.

In the main function, the signal quantity is dynamically created:

```text
/* Create a dynamic signal quantity with an initial value of 0 */dynamic_sem = rt_sem_create("dsem", 0, RT_IPC_FLAG_FIFO);if(dynamic_sem == RT_NULL){    rt_kprintf("rt_sem_create error.\n");    return -1;}
```

The amount of signal released by thread 1 at intervals of time:

```text
/* Input function of thread 1 */static void thread1_entry(void *parameter){	const char *thread_name = parameter;		/* 打印线程的信息 */	rt_kprintf(thread_name);		while(1)	{			if(rt_sem_release(dynamic_sem) == RT_EOK) //释放信号量		{
count++;  // Add rrt_kprintf ("rt_sem_release: count=%d\n", count);}rt_thread_mdelay(500;}
```

Thread 2 constantly acquires signals, and when signals are zero, it will hang and wait until there is a signal resource available:

```text
/* Input function of thread 2 */static void thread2_entry(void *parameter){	const char *thread_name = parameter;		/* 打印线程的信息 */	rt_kprintf(thread_name);		while(1)	{				if(rt_sem_take(dynamic_sem, RT_WAITING_FOREVER) == RT_EOK) //获取信号量(不超时退出)		{			rt_kprintf("rt_sem_take: count=%d\n", count);		}		else		{			rt_kprintf("rt_sem_take: errot\n");			rt_sem_delete(dynamic_sem);			return;		}		rt_thread_mdelay(100);	}}
```

Take it. **semaphore** Uploading the directory to Ubuntud k230&#92;_sdk/src/big/rt-smart/userappsCompile the following command:

First, go to the "k230&#92;_sdk/src/big/rt-smart/” directory, configure environment variables:

```text
ubuntu@ubuntu2004:~/k230_sdk/src/big/rt-smart$ source smart-env.sh riscv64
Arch         => riscv64CC           => gccPREFIX       => riscv64-unknown-linux-musl-EXEC_PATH    => /home/canaan/k230_sdk/src/big/rt-smart/../../../toolchain/riscv64-linux-musleabi_for_x86_64-pc-linux-gnu/bin
```

Then enter'k230 &#92;&#92;_sdk/src/big/rt-smart/userappsContents, compiler

```text
canaan@develop:~/k230_sdk/src/big/rt-smart/userapps$ scons --directory=semaphore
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

The program is not in the **semaphore** Under the folder:

![K230 Embedded AI Full Stack Development Guide - 102](../../../../../docs/K230FullStackManual/images/image-102.png)

We can see an executable program named “test.elf”;

The test.elf file is then pushed to the sharefs directory of the little core linux using ADB, and then the test.elf file appears in the sharefs directory of the big core rt-smart:

```text
sudo abd push test.elf /sharefs 
```

![K230 Embedded AI Full Stack Development Guide - 103](../../../../../docs/K230FullStackManual/images/image-103.png)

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

The results of the operation are shown in the following figure:

![K230 Embedded AI Full Stack Development Guide - 104](../../../../../docs/K230FullStackManual/images/image-104.png)

Thread 1 releases a signal with a signal value of 1, and then thread 2 receives a signal with a signal value of 0.

Thread 2 will be suspended when it acquires signal again, and will be awakened immediately when thread 1 releases signal, at which point the signal value will remain zero.

---

Copyright Shenzhen 100ASK Technology Co., Ltd.
Unauthorized copying, reproduction, modification, or distribution of this manual may result in legal action.
