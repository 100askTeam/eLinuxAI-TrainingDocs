---
sidebar_position: 6
title: "Thread management"
description: "K230 Embedded AI Full-Stack Development Handbook: Thread management"
toc_max_heading_level: 3
---

# Thread management

> Adapted from the K230 Development Manual, version 1.0 (November 30, 2024). The text, tables, sample code, and figures come from the original manual.

In this chapter, the following will be addressed:

1 RT-Thread how to allocate CPU time per thread

How to choose a thread to run

How to use the thread priority

What is the purpose of the thread?

How to make a bridge

How to use the thread parameters

How to change the thread priority

How to Delete a Thread

How to make a stack

10. Use the idle thread

## Basic concepts {#基本概念}

In the operating system concept, processes are the entities that allocate resources, and threads are the executing entities. All threads in a process share the same resources, and each process needs at least one thread to run in the process address space, performing kernel or user-defined tasks.

RT-Thread Smart threads can be divided into two categories:

The kernel threads are the ones that run in the kernel address space, and do not have a corresponding user state process, so they cannot access the user address space. They are used to perform kernel-specific tasks, or to be compatible with all application code from the original RT-Thread.

User threads: All user threads belong to a user process and share resources owned by the process, such as the user state and kernel state address space of the process. Threads between different processes cannot directly access each other.

The kernel threads and user threads are shown in the following diagram:

![K230 Embedded AI Full Stack Development Guide - 061](../../../../../docs/K230FullStackManual/images/image-061.jpg)

All processes can only be created in user mode, and access kernel resources through system calls. Unless otherwise stated, the following refers to user-mode processes. The kernel threads run only in the kernel address space, and generally do not access data in the user address space.

Whether user threads or kernel threads, they can be created using the same set of interface functions.

## Thread creation and deletion {#线程创建与删除}

### Composition of threads {#线程的组成}

In RT-Thread, threads are the most basic scheduling unit in RT-Thread, represented by the rt&#92;_thread structure.

rt&#92;_thread describes the running environment in which a thread is executed, and also describes the priority level of the thread.

There are two types of threads in the system, system threads and user threads

The system thread is created by the RT-Thread kernel.

User threads are created by user applications.

Both threads allocate thread objects from the kernel object container, as shown in the following figure.

Each thread consists of three parts: a thread control block (rt&#92;_thread structure), a thread stack, and an input function.

![K230 Embedded AI Full Stack Development Guide - 062](../../../../../docs/K230FullStackManual/images/image-062.png)

1.  **Thread control block**

Thread control block by structure "_struct rt\_thread_ The thread control block is a data structure used by the operating system to manage threads.

It stores some information about the thread, such as priority, thread name, thread status, etc., and also contains a linking structure for connections between threads, a collection of thread waiting events, etc.

It is defined in _rtdef.h_ as follows:

```text
/**
* Thread structure
*/
struct rt_thread
{
/* rt object */
char        name[RT_NAME_MAX];                      /* Thread Name */
rt_uint8_t  type;                                   /* Object type */
rt_uint8_t  flags;                                  /* Notation */
rt_list_t   list;                                   /* List of objects */
rt_list_t   tlist;                                  /* List of threads */
/* Stack pointers and input pointers */
void       *sp;                                     /* Stack pointer */
void       *entry;                                  /* Input function pointer*/
void       *parameter;                              /* Parameters */
void       *stack_addr;                             /* Stack address pointer */
rt_uint32_t stack_size;                             /* Stack size*/
/* Error code */
rt_err_t    error;                                  /* Thread error code */
rt_uint8_t  stat;                                   /* Thread state */
/* Priority */
rt_uint8_t  current_priority;                       /* Current priority */
rt_uint8_t  init_priority;                          /* Initial priority */
…………
rt_ubase_t  init_tick;                              /* Thread initialization count */
rt_ubase_t  remaining_tick;                         /* Thread residual count value */
struct rt_timer thread_timer;                       /* Built-in thread timer */
void (*cleanup)(struct rt_thread *tid);             /* Thread exit cleaning function */
rt_uint32_t user_data;                             /* User Private Data*/
};
typedef struct rt_thread *rt_thread_t;
```

1.  **Thread stack**

In bare-metal systems, local variables, subfunction calls or interrupts involved in the stack are required.

In RTOS systems, each thread runs as a normal function call, also involving local variables, subfunction calls, interrupts, and stack use.

Unlike bare-metal systems, RTOSs have multiple threads, each of which is independent and does not interfere with each other, and therefore requires that each thread be allocated separate stack space, the thread stack.

The thread stack can be provided in two ways: static allocation or dynamic allocation. The size of the stack is usually user-defined, and the following provides a static stack with a global array of 512 bytes:

```text
rt_uint32_t test_stack[512];
```

For MCUs with larger resources, a larger thread stack can be appropriately set.

You can also set the stack to a larger one, such as 1K or 2K, at initialization, and check the maximum usage of the current thread stack after logging in with the list&#92;_thread command in the terminal. If usage is greater than 70%, set the thread stack a little higher; if much less than 70%, set the thread stack a little lower.

1.  **Input function**

Input functions are functions that the thread will run, and are designed by the user.

It can be divided into infinite loop mode and sequence execution mode.

Example code for infinite loop mode:

```text
void thread_entry(void* paramenter){    while (1)    {    /* Waiting for the event to happen */    /* 对事件进行服务、进行处理 */    }}
```

When using this mode, it is important to note that a real-time system should not allow one thread to always be at the highest priority and take up CPU space, leaving other threads unexecuted.

Therefore, in this model, a call to the delay function or an active hang-up is required.

This infinite loop mode is designed to keep the thread running on a loop schedule, rather than ending.

Example code for sequence execution mode:

```text
static void thread_entry(void* parameter){    /* Processing business #1 */    …    /* 处理事务 #2 */    …    /* 处理事务 #3 */}
```

When this mode is used, the thread does not loop around and will always be executed at the end.

After execution, the thread will be automatically deleted by the system.

### Create, start threads {#创建启动线程}

RT-Thread provides two ways to create threads:

rt&#92;_thread&#92;_init() - Initializes a thread with the thread name.

rt&#92;_thread&#92;_create() - Creates a thread with the thread name.

Difference: Dynamic threads are those where the system automatically allocates stack space and thread handles from the dynamic memory heap, while static threads are those where the user allocates stack space and thread handles.

The static thread initialization function is as follows:

```text
rt_err_t rt_thread_init(struct rt_thread* thread,          //Thread handle                   const char* name,       // thread name                   void (*entry)(void* parameter),   // input function                   void* parameter,    // input function parameters              void* stack_start,       // thread stack start address                    rt_uint32_t stack_size,        // stack size                   rt_uint8_t priority,    // thread priority                    rt_uint32_t tick);        // thread time slot size
```

Parameter description:

| Parameters | Description |
| --- | --- |
| thread | Thread handle, pointing to the thread control block memory address, passed by the user |
| name | Thread name, maximum length specified by the RT_NAME_MAX macro defined in rtconfig.h |
| entry | Thread input function |
| parameter | Thread input function parameters |
| stack_start | Thread stack start address |
| stack_size | Thread stack size in bytes |
| priority | Thread priority, defined by the RT_THREAD_PRIORITY_MAX macro in rtconfig.h Specifies the priority range assumed to support 256 priority levels, then the range is from 0 to 255, the lower the priority the higher, 0 representing the highest priority |
| tick | The time slot size of the thread, the tick is the clock beat of the operating system when threads with the same priority exist in the system, the time slot size specifies the maximum length of time a thread can run on a schedule when another thread with the same priority runs after the time slot runs |
| Return value | Success: RT_EOK; Failure: RT_ERROR |

The dynamic thread creation function is as follows:

```text
rt_thread_t rt_thread_create(const char* name,              //Thread name                        void (*entry)(void* parameter), //input function                        void* parameter,     //input function parameters                       rt_uint32_t stack_size,         //stack size                        rt_uint8_t priority,   //thread priority                        rt_uint32_t tick);     //thread timeslot size
```

Parameter description:

| Parameters | Description |
| --- | --- |
| name | Thread name, maximum length specified by the RT_NAME_MAX macro defined in rtconfig.h |
| entry | Thread input function |
| parameter | Thread input function parameters |
| stack_size | Thread stack size in bytes |
| priority | Thread priority, defined by the RT_THREAD_PRIORITY_MAX macro in rtconfig.h Specifies the priority range assumed to support 256 priority levels, then the range is from 0 to 255, the lower the priority the higher, 0 representing the highest priority |
| tick | The tick size of the thread is the clock beat of the operating system. When there are threads with the same priority in the system, the tick size specifies the maximum length of time that a thread can run on a schedule. |
| Return value | success: thread, thread handle; failure: RT_NULL |

After the thread is created, it must be started to make it run.

The initiation thread function is as follows:

```text
rt_err_t rt_thread_startup(rt_thread_t thread);
```

Parameter description:

| Parameters | Description |
| --- | --- |
| thread | Thread handle |
| Return value | Success: RT_EOK; Failure: -RT_ERROR |

### Create a thread {#_示例_创建线程}

The code is: _create\_task_

Create two threads using each of the two methods.

Code for thread 1:

```text
/* Input function of thread 1 */static void thread1_entry(void *parameter){	const char *thread_name = "Thread1 run\r\n";		/* 线程1 */	while(1)	{		/* 打印线程1的信息 */		rt_kprintf(thread_name);				/* 延迟一会，让出CPU */
		rt_thread_mdelay(100);
	}}
```

Code for thread 2:

```text
/* Thread 2 input function */static void thread2_entry(void *param){	const char *thread_name = "Thread2 run\r\n";	/* 线程2 */	while(1)	{		/* 打印线程2的信息 */		rt_kprintf(thread_name);				/* 延迟一会，让出CPU */
		rt_thread_mdelay(100);
	}}
```

Main function:

```text
int main(void){	/* Initializes static thread 1, named Thread1, with entry thread1_entry */    rt_thread_init(&thread1,               //线程句柄                    "thread1",              //线程名字                   thread1_entry,          //入口函数                   RT_NULL,                //入口函数参数                   &thread1_stack[0],      //线程栈起始地址                   sizeof(thread1_stack),  //栈大小                   THREAD_PRIORITY,        //线程优先级				   THREAD_TIMESLICE);      //线程时间片大小     	/* 启动线程1 */    rt_thread_startup(&thread1);           			/* 创建动态线程2，名称是thread2，入口是thread2_entry*/    thread2 = rt_thread_create("thread2",          //线程名字                            thread2_entry,     //入口函数							RT_NULL,           //入口函数参数                            THREAD_STACK_SIZE, //栈大小                            THREAD_PRIORITY,   //线程优先级				            THREAD_TIMESLICE); //线程时间片大小    /* 判断创建结果,再启动线程2 */    if (thread2 != RT_NULL)        rt_thread_startup(thread2);
				   	while (1)
    {
    	rt_thread_mdelay(100);
}		
		       return 0;}
```

Take it. **create\_task** Uploading the directory to Ubuntud k230&#92;_sdk/src/big/rt-smart/userappsCompile the following command:

First, go to the "k230&#92;_sdk/src/big/rt-smart/” directory, configure environment variables:

```text
ubuntu@ubuntu2004:~/k230_sdk/src/big/rt-smart$ source smart-env.sh riscv64
Arch         => riscv64CC           => gccPREFIX       => riscv64-unknown-linux-musl-EXEC_PATH    => /home/canaan/k230_sdk/src/big/rt-smart/../../../toolchain/riscv64-linux-musleabi_for_x86_64-pc-linux-gnu/bin
```

Then enter'k230 &#92;&#92;_sdk/src/big/rt-smart/userappsContents, compiler

```text
canaan@develop:~/k230_sdk/src/big/rt-smart/userapps$ scons --directory=create_task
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

The program is not in the **create\_task** Under the folder:

![K230 Embedded AI Full Stack Development Guide - 063](../../../../../docs/K230FullStackManual/images/image-063.png)

We can see an executable program named “test.elf”;

The test.elf file is then pushed to the sharefs directory of the little core linux using ADB, and then the test.elf file appears in the sharefs directory of the big core rt-smart:

```text
sudo abd push test.elf /sharefs 
```

![K230 Embedded AI Full Stack Development Manual - 064](../../../../../docs/K230FullStackManual/images/image-064.png)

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

The results of the operation were as follows:
![K230 Embedded AI Full Stack Development Guide - 065](../../../../../docs/K230FullStackManual/images/image-065.png)

Note:

Thread 1 is static initialization, thread 2 is dynamic initialization.

②Their priority, time slot size is set the same

Since users do not support static thread creation, we use dynamic thread creation for create&#92;_task; if you want to do this, you can go to the file "k230&#92;_sdk&#92;&#92;src&#92;&#92;big&#92;&#92;rt-smart&#92;&#92;kernel&#92;&#92;bsp&#92;&#92;maix3&#92;&#92;applications" and replace the main.c file with the above source code.

### Use the thread parameters {#_示例_使用线程参数}

The code is: create&#92;_task&#92;_use&#92;_params

Multiple threads can use the same function, how do you reflect their differences?

1.  Stack Difference
2.  Different parameters can be passed when creating threads

We create two threads using the same function, and code as follows:

```text
/* Input function of thread */static void thread1_entry(void *parameter){	const char *thread_name = parameter;		/* 线程 */	while(1)	{		/* 打印线程的信息 */		rt_kprintf(thread_name);				/* 延迟一会，让出CPU */
		rt_thread_mdelay(100);	
}}
```

The thread&#92;_name in the above code comes from the parameter parameter, where does parameter come from? passed when creating the thread.

The code is as follows:

1.  The rt&#92;_thread&#92;_init and rt&#92;_thread&#92;_create threads are created separately, with different function parameters passed.
2.  Different threads, different parameters

```text
static const char *thread1_name = "Thread1 run\r\n";static const char *thread2_name = "Thread2 run\r\n";int main(void){	/* Initializes static thread 1, named Thread1, with entry thread1_entry */    rt_thread_init(&thread1,               //线程句柄                    "thread1",              //线程名字                   thread1_entry,          //入口函数                   (void *)thread1_name,   //入口函数参数                   &thread1_stack[0],      //线程栈起始地址                   sizeof(thread1_stack),  //栈大小                   THREAD_PRIORITY,        //线程优先级				   THREAD_TIMESLICE);      //线程时间片大小     	/* 启动线程1 */    rt_thread_startup(&thread1);           			/* 创建动态线程2，名称是thread2，入口也是thread1_entry*/    thread2 = rt_thread_create("thread2",          //线程名字                            thread1_entry,         //入口函数							(void *)thread2_name,  //入口函数参数                            THREAD_STACK_SIZE,     //栈大小                            THREAD_PRIORITY,       //线程优先级				            THREAD_TIMESLICE);     //线程时间片大小    /* 判断创建结果,再启动线程2 */    if (thread2 != RT_NULL)        rt_thread_startup(thread2);		
		   	while (1)
    {
    	rt_thread_mdelay(100);
}
			       return 0;}
```

Upload the "k230" directory of Create&#92;_task &#92;_use &#92;_params to Ubundud_sdk/src/big/rt-smart/userappsThe following commands are used to compile:

First, go to the "k230&#92;_sdk/src/big/rt-smart/” directory, configure environment variables:

```text
ubuntu@ubuntu2004:~/k230_sdk/src/big/rt-smart$ source smart-env.sh riscv64
Arch         => riscv64CC           => gccPREFIX       => riscv64-unknown-linux-musl-EXEC_PATH    => /home/canaan/k230_sdk/src/big/rt-smart/../../../toolchain/riscv64-linux-musleabi_for_x86_64-pc-linux-gnu/bin
```

Then enter'k230 &#92;&#92;_sdk/src/big/rt-smart/userappsContents, compiler

```text
canaan@develop:~/k230_sdk/src/big/rt-smart/userapps$ scons --directory=create_task_use_params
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

The compiled program is in the create&#92;_task&#92;_use&#92;_params folder:

![K230 Embedded AI Full Stack Development Guide - 066](../../../../../docs/K230FullStackManual/images/image-066.png)

We can see an executable program named “test.elf”;

The test.elf file is then pushed to the sharefs directory of the little core linux using ADB, and then the test.elf file appears in the sharefs directory of the big core rt-smart:

```text
sudo abd push test.elf /sharefs 
```

![K230 Embedded AI Full Stack Development Guide - 067](../../../../../docs/K230FullStackManual/images/image-067.png)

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

The results of the operation were as follows:

![K230 Embedded AI Full Stack Development Manual - 068](../../../../../docs/K230FullStackManual/images/image-068.png)

**Note:**

The user does not support static thread creation, so we use dynamic thread creation in create&#92;_task&#92;_use&#92;_params; if you want to do this, you can go to

“k230\_sdk\\src\\big\\rt-smart\\kernel\\bsp\\maix3\\applications”

Under Files, replace main.c with the above source code.

### Deletion of threads {#线程的删除}

There are two ways to create a thread, and there is a corresponding function for deleting a thread:

```text
rt_err_t rt_thread_detach (rt_thread_t thread);   // Remove the thread created with rt_thread_init() rrt_err_t rt_thread_delete (rt_thread_t thread); / / delete the thread created with rt_thread_create()
```

Parameter description:

| Parameters | Description |
| --- | --- |
| thread | Thread handle |
| Return value | Success: RT_EOK; Failure: -RT_ERROR |

### Delete threads {#_示例_删除线程}

The code is: delete&#92;_task

1.  Create a thread using the following methods:
2.  Then delete the threads separately.

The thread creation code is as follows:

```text
/* Initializes static thread 1, named Thread1, with entry thread1_entry */rt_thread_init(&thread1,               //线程句柄                "thread1",              //线程名字               thread1_entry,          //入口函数               (void *)thread1_name,   //入口函数参数               &thread1_stack[0],      //线程栈起始地址               sizeof(thread1_stack),  //栈大小               THREAD_PRIORITY,        //线程优先级				THREAD_TIMESLICE);      //线程时间片大小     /* 启动线程1 */rt_thread_startup(&thread1);           		/* 创建动态线程2，名称是thread2，入口也是thread1_entry*/thread2 = rt_thread_create("thread2",          //线程名字                        thread1_entry,         //入口函数						(void *)thread2_name,  //入口函数参数                        THREAD_STACK_SIZE,     //栈大小                        THREAD_PRIORITY,       //线程优先级				        THREAD_TIMESLICE);     //线程时间片大小/* 判断创建结果,再启动线程2 */if (thread2 != RT_NULL)    rt_thread_startup(thread2);	
线程删除代码如下：
/* Delete thread 1 */result =  rt_thread_detach(&thread1); if(result == RT_EOK)	rt_kprintf("Thread1 exit\r\n");	/* 删除线程2 */result =  rt_thread_delete(thread2); if(result == RT_EOK)	rt_kprintf("Thread2 exit\r\n");
```

Take it. **delete\_task** Uploading the directory to Ubuntud k230&#92;_sdk/src/big/rt-smart/userappsCompile the following command:

First, go to the "k230&#92;_sdk/src/big/rt-smart/” directory, configure environment variables:

```text
ubuntu@ubuntu2004:~/k230_sdk/src/big/rt-smart$ source smart-env.sh riscv64
Arch         => riscv64CC           => gccPREFIX       => riscv64-unknown-linux-musl-EXEC_PATH    => /home/canaan/k230_sdk/src/big/rt-smart/../../../toolchain/riscv64-linux-musleabi_for_x86_64-pc-linux-gnu/bin
```

Then enter'k230 &#92;&#92;_sdk/src/big/rt-smart/userappsContents, compiler

```text
canaan@develop:~/k230_sdk/src/big/rt-smart/userapps$ scons --directory=delete_task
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

The compiled program is in the delete&#92;_task folder:

![K230 Embedded AI Full Stack Development Guide - 069](../../../../../docs/K230FullStackManual/images/image-069.png)

We can see an executable program named “test.elf”;

The test.elf file is then pushed to the sharefs directory of the little core linux using ADB, and then the test.elf file appears in the sharefs directory of the big core rt-smart:

```text
sudo abd push test.elf /sharefs 
```

![K230 Embedded AI Full Stack Development Guide - 070](../../../../../docs/K230FullStackManual/images/image-070.png)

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

The results of the operation were as follows:

![K230 Embedded AI Full Stack Development Guide - 071](../../../../../docs/K230FullStackManual/images/image-071.png)

: Thread diagram:

1.  rt&#92;_thread&#92;_delete is not a real thread deletion, but simply changes the thread state to RT&#92;_THREAD&#92;_CLOSE.
2.  True deletion (releasing the thread control block and thread stack), deleted by the empty thread when the next empty thread is executed
3.  The thread itself should not call rt&#92;_thread&#92;_detach to detach the thread.

&#42;&#42;Note:
&#42;&#42;Derete&#60;unk&#62; because the user does not support static creation threads _task We're all using dynamic creation threads; if we want to get to the top, we can go to " k230 &#92; _sdk &#92;&#92;src&#92;&#92;big&#92;&#92; rt-smart &#92;&#92;kernel&#92;&#92;bsp&#92;&#92; maix3 &#92;&#92;applications' file, will main.c Replace the file with the source code above.

## Thread Priority and Tick {#线程优先级和tick}

### Thread priority {#线程优先级}

The thread priority of RT-Thread is the priority with which threads are scheduled.

Each thread has a priority, and the more important a thread is, the higher the priority should be set, and the greater the chance of being scheduled.

By **rtconfig.h** as defined in **RT\_THREAD\_PRIORITY\_MAX** Macros specify priority ranges.

RT-Thread supports up to 256 thread priorities (0 to 255), with the smaller the number, the higher the priority, and 0 is the highest priority.

In some resource intensive systems, priorities can be set based on the actual situation, for example in the ARM Cortex-M series, which typically uses 32 priorities;

The lowest priority is by default assigned to use in idle threads, which are not usually used by users.

Before learning the movement control method, it is enough to have a basic knowledge of:

RT-Thread ensures that the highest priority, running threads are executed immediately

Rotate execution for threads with the same priority and running

This does not require memory, as we have shown in the example:

The kitchen is on fire, of course, first fire extinguishing.

Feeding and replying to messages are equally important, take turns.

### Time-lapse {#时间片}

For threads with the same priority, they "turn" over execution. How do they turn over? You run for a while, I run for a while.

What's the definition of "a moment"?

People have heartbeats, and the intervals between heartbeats are basically constant.

RT-Thread also has heartbeats, which use timers to produce interrupts at fixed intervals. This is called ticking, for example, every 1ms.

The figures are as follows:

1.  The clock interrupts occur in t1, t2, and t3.
2.  The time between two interrupts is called a time slice or tick period.
3.  The size of the time slot in **rtconfig.h** The default is &#42;&#42;#define RT&#92;_TICK&#92;_PER&#92;_SECOND 1000&#42;&#42;, i.e. 1ms

![K230 Embedded AI Full Stack Development Guide - 072](../../../../../docs/K230FullStackManual/images/image-072.png)

The first thread is the first thread in the threads A and B.

Thread A has a time slot set to 10, and thread B has a time slot set to 5.

When there is no readiness thread with higher priority than A or B, the system switches execution between A and B.

Thread B runs in the 5 time slots t1 to t1+5

Thread A runs for 10 time slots from t1+5 to t1+15

This is repeated as shown in the following figure:

![K230 Embedded AI Full Stack Development Guide - 073](../../../../../docs/K230FullStackManual/images/image-073.png)

### &#92;_examples&#92;_priority experiment {#_示例_优先级实验}

The code is: task&#92;_priority

This program creates three threads:

1.  Thread 1, thread 2: same priority, both 15
2.  Thread 3: highest priority, is 15-1=14

Use the same input function to create threads, but generate different threads by passing different parameters, different priorities:

1.  Thread1 and thread2 have the same priority, both THREAD&#92;_PRIORITY
2.  The priority of thread3 is the highest, THREAD&#92;_PRIORITY-1

The code is as follows:

```text
/* Input function of thread */static void thread_entry(void *parameter){	const char *thread_name = parameter;	volatile rt_uint32_t cnt = 0;		/* 线程 */	while(1)	{		/* 打印线程的信息 */		rt_kprintf(thread_name);				rt_thread_mdelay(100);	}}
```

The main function code is as follows:

```text
static const char *thread1_name = "Thread1 run \r\n";static const char *thread2_name = "Thread2 run \r\n";static const char *thread3_name = "Thread3 run \r\n";int main(void){	/* Create dynamic thread thread1 with priority THREAD_PRIORIT = 15 */    thread1 = rt_thread_create("thread1",          //线程名字                            thread_entry,          //入口函数							(void *)thread1_name,  //入口函数参数                            THREAD_STACK_SIZE,     //栈大小                            THREAD_PRIORITY,       //线程优先级				            THREAD_TIMESLICE);     //线程时间片大小    /* 判断创建结果,再启动线程1 */    if (thread1 != RT_NULL)        rt_thread_startup(thread1);				   	/* 创建动态线程thread2，优先级为 THREAD_PRIORIT = 15 */    thread2 = rt_thread_create("thread2",          //线程名字                            thread_entry,          //入口函数							(void *)thread2_name,  //入口函数参数                            THREAD_STACK_SIZE,     //栈大小                            THREAD_PRIORITY,       //线程优先级				            THREAD_TIMESLICE);     //线程时间片大小    /* 判断创建结果,再启动线程2 */    if (thread2 != RT_NULL)        rt_thread_startup(thread2);					/* 创建动态线程thread3，优先级为 THREAD_PRIORIT-1 = 14 */    thread3 = rt_thread_create("thread3",          //线程名字                            thread_entry,          //入口函数							(void *)thread3_name,  //入口函数参数                            THREAD_STACK_SIZE,     //栈大小                            THREAD_PRIORITY-1,     //线程优先级				            THREAD_TIMESLICE);     //线程时间片大小    /* 判断创建结果,再启动线程3 */    if (thread3 != RT_NULL)        rt_thread_startup(thread3);	
while (1)
{
	 rt_thread_mdelay(100);
}		    return 0;}
```

Take it. **task\_priority** Uploading the directory to Ubuntud k230&#92;_sdk/src/big/rt-smart/userappsCompile the following command:

First, go to the "k230&#92;_sdk/src/big/rt-smart/” directory, configure environment variables:

```text
ubuntu@ubuntu2004:~/k230_sdk/src/big/rt-smart$ source smart-env.sh riscv64
Arch         => riscv64CC           => gccPREFIX       => riscv64-unknown-linux-musl-EXEC_PATH    => /home/canaan/k230_sdk/src/big/rt-smart/../../../toolchain/riscv64-linux-musleabi_for_x86_64-pc-linux-gnu/bin
```

Then enter'k230 &#92;&#92;_sdk/src/big/rt-smart/userappsContents, compiler

```text
canaan@develop:~/k230_sdk/src/big/rt-smart/userapps$ scons --directory=task_priority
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

The program is not in the **task\_priority** Under the folder:

![K230 Embedded AI Full Stack Development Guide - 074](../../../../../docs/K230FullStackManual/images/image-074.png)

We can see an executable program named “test.elf”;

The test.elf file is then pushed to the sharefs directory of the little core linux using ADB, and then the test.elf file appears in the sharefs directory of the big core rt-smart:

```text
sudo abd push test.elf /sharefs 
```

![K230 Embedded AI Full Stack Development Guide - 075](../../../../../docs/K230FullStackManual/images/image-075.png)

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

Operations are shown in the following figure:

1.  Thread 3 is executed with priority until it calls rt&#92;_thread&#92;_delay, giving up CPU use
2.  Thread 1, thread 2: rotation

![K230 Embedded AI Full Stack Development Guide - 076](../../../../../docs/K230FullStackManual/images/image-076.png)

Movement control is shown in the following figure:

![K230 Embedded AI Full Stack Development Guide - 077](../../../../../docs/K230FullStackManual/images/image-077.png)

## Thread state {#线程状态}

The threads are divided into two categories: Running and Not Running.

For non-running states, you can continue to segment, as in the previous RT-Thread&#92;_04&#92;_task&#92;_priority:

-   Task3 executes rt&#92;_thread&#92;_delay: is in non-running state, waits for the delay to end before running again
-   Task1 and Task2 are also in a non-running state during Task3, but they can run at any time
-   These two types of "non-operational" states are different and can be divided into:
-   Hanging state, also known as blocked state: waiting for certain resources
-   Readiness: ready to run
-   There are other states:
-   Initial state: The initial state of the thread when it was created
-   Closed state: Thread exit

### Initial state {#初始状态}

The thread is in the initial state when it is created and before it starts running:

-   Created using rt&#92;_thread&#92;_init() but not called rt&#92;_thread&#92;_startup to set it up
-   The thread is created using rt&#92;_thread&#92;_create() but does not call rt&#92;_thread&#92;_startup to get it ready

### Readiness {#就绪状态}

The thread is fully ready to run at any time: it is only not in its turn: it is in the Ready state.

The thread is ready in the following cases:

-   After we create a thread, we use the rt&#92;_thread&#92;_startup() function to get it into a ready state.
-   It is taken over by a thread with higher priority during its running, when it is in a ready state.
-   It is in the readiness state when it is the turn of a thread with the same priority to run.
-   It is not running because it is waiting for some resources, or it is awakened by another thread or interrupt function, and then it is ready.

### Operating status {#运行状态}

When a thread is running in the ready state, it is in the running state.

### Hanging {#挂起状态}

In the example of daily life, when a mother communicates with a colleague in front of a computer and the colleague does not respond, the mother &apos; s work is stuck, blocked, suspended.

The focus is on: mothers waiting.

In the RT-Thread&#92;_04&#92;_task&#92;_priority experiment, if the rt&#92;_thread&#92;_delay call in thread 3 is annoted, then threads 1 and 2 have no chance of execution at all.

In the actual product, we don't have a thread running all the time, but instead use an "event driven" approach to make it run:

-   The thread waits for an event to occur before it runs.
-   It does not consume CPU resources while waiting for events
-   This thread is suspended while waiting for an event.

In a thread in a suspended state, it can wait for two types of events:

-   Time-related events
-   You can wait a while. I'll wait two minutes.
-   Or you could wait until an absolute time: I waited until 3:00 p.m.
-   Synchronization event: This event is generated by another thread or by interrupting a program
-   Example 1: Thread A waits for thread B to send data to it
-   Example 2: Thread A waits for the user to press a key
-   There are many sources of synchronization events (these concepts will be discussed in detail later):
-   Signal quantity (semaphores)
-   mutex (mutexe)
-   Event (event)

Timeout can be added when waiting for a synchronization event. For example, for waiting data in the queue, the timeout is set to 10ms:

-   Data arrives within 10ms: successful return
-   10ms, no data: timeout returns

### Closed state {#关闭状态}

When the thread ends, it will be in a closed state:

-   Can be exited from normal operational state to shutdown state
-   or by thread delete function to the closed state
-   rt&#92;_err&#92;_t rt&#92;_thread&#92;_detach() - Use to remove threads created by rt&#92;_thread&#92;_init()
-   rt&#92;_err&#92;_t rt&#92;_thread&#92;_delete() , used to delete threads created by rt&#92;_thread&#92;_create()

When entering a closed state, resources occupied by threads (such as the stack) are not released immediately, but wait until idle processes are running to be cleared.

### Complete state transformation diagram {#完整的状态转换图}

![K230 Embedded AI Full Stack Development Guide - 078](../../../../../docs/K230FullStackManual/images/image-078.png)

## Delay function {#delay函数}

### Two Delay functions {#两个delay函数}

There are three Delay functions:

-   rt&#92;_thread&#92;_delay(): The current thread will block CPU resources by the system clock rate
-   rt&#92;_thread&#92;_mdelay(): The delay in milliseconds that the current thread will block CPU resources
-   rt&#92;_hw&#92;_us&#92;_delay(): This function is "dead wait for specified time" and is used to delay the current thread.

The prototypes of these three functions are as follows:

```text
rt_err_t rt_thread_delay(rt_tick_t tick);rt_err_t rt_thread_mdelay(rt_int32_t ms);void rt_hw_us_delay(rt_uint32_t us);
```

System clock beat is the minimum accuracy of RT-Thread timer

1 OS Tick = 1/RTThe value of the RT&#92;_TICK&#92;_PER&#92;_SECOND is defined in the rtconfig.h file.

**rt\_thread\_mdela** The clock is a clock that is used to measure time. **rt\_thread\_mdelay** Better transplantability .

In practical applications, the first two delay functions can suspend the current thread and leave the CPU.

### Example &#92;&#92;_Delay {#_示例_delay}

The code for this section is: **taskdelay**。

This program creates two threads:

-   Task1：
-   High priority
-   Set the flag variable to 1 and then call **rt\_thread\_mdelay()**or**rt\_hw\_us\_delay()**;
-   rt&#92;_thread&#92;_mdelay() will give up CPU
-   rt&#92;_hw&#92;_us&#92;_delay() does not give up CPU
-   Task2：
-   Low priority
-   Set the variable flag to 0

The main function code is as follows:

```text
int main(void){	/* Create dynamic thread thread1 with priority THREAD_PRIORIT-1 = 14 */    thread1 = rt_thread_create("thread1",          //线程名字                            thread1_entry,         //入口函数							(void *)thread1_name,  //入口函数参数                            THREAD_STACK_SIZE,     //栈大小                            THREAD_PRIORITY-1,     //线程优先级				            THREAD_TIMESLICE);     //线程时间片大小    /* 判断创建结果,再启动线程1 */    if (thread1 != RT_NULL)        rt_thread_startup(thread1);				   	/* 创建动态线程thread2，优先级为 THREAD_PRIORIT = 15 */    thread2 = rt_thread_create("thread2",          //线程名字                            thread2_entry,         //入口函数							(void *)thread2_name,  //入口函数参数                            THREAD_STACK_SIZE,     //栈大小                            THREAD_PRIORITY,       //线程优先级				            THREAD_TIMESLICE);     //线程时间片大小    /* 判断创建结果,再启动线程2 */    if (thread2 != RT_NULL)        rt_thread_startup(thread2);	
		while (1)
    {
    	rt_thread_mdelay(100);
}	
    return 0;}
```

The thread1 code uses the condition switch to select the delay function, changing &#42;&#42;#if 1&#42;&#42; to &#42;&#42;#if 0&#42;&#42; to use rt&#92;_hw&#92;_us&#92;_delay,
The code is as follows:

```text
/* Input function of thread 1 */static void thread1_entry(void *parameter){	const char *thread_name = parameter;		/* 线程1 */	while(1)	{		/* 打印线程的信息 */		rt_kprintf(thread_name);				flag = 1;##if 1				rt_thread_mdelay(50);##else				/* 使用忙等待模拟延时，不直接让出CPU */
		rt_uint32_t delay = 50000;
		 while(delay--);##endif		}}
Thread2的代码如下：
/* Input function of thread 2 */static void thread2_entry(void *parameter){	const char *thread_name = parameter;		/* 线程1 */	while(1)	{		/* 打印线程的信息 */		rt_kprintf(thread_name);				flag = 0;
rt_thread_mdelay(50);	}}
```

Take it. **taskdelay** Uploading the directory to Ubuntud k230&#92;_sdk/src/big/rt-smart/userappsCompile the following command:

First, go to the "k230&#92;_sdk/src/big/rt-smart/” directory, configure environment variables:

```text
ubuntu@ubuntu2004:~/k230_sdk/src/big/rt-smart$ source smart-env.sh riscv64
Arch         => riscv64CC           => gccPREFIX       => riscv64-unknown-linux-musl-EXEC_PATH    => /home/canaan/k230_sdk/src/big/rt-smart/../../../toolchain/riscv64-linux-musleabi_for_x86_64-pc-linux-gnu/bin
```

Then enter'k230 &#92;&#92;_sdk/src/big/rt-smart/userappsContents, compiler

```text
canaan@develop:~/k230_sdk/src/big/rt-smart/userapps$ scons --directory=taskdelay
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

The program is not in the **taskdelay** Under the folder:

![K230 Embedded AI Full Stack Development Guide - 079](../../../../../docs/K230FullStackManual/images/image-079.png)

We can see an executable program named “test.elf”;

The test.elf file is then pushed to the sharefs directory of the little core linux using ADB, and then the test.elf file appears in the sharefs directory of the big core rt-smart:

```text
sudo abd push test.elf /sharefs 
```

![K230 Embedded AI Full Stack Development Manual - 080](../../../../../docs/K230FullStackManual/images/image-080.png)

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

Operations are shown in the following figure:

![K230 Embedded AI Full Stack Development Guide - 081](../../../../../docs/K230FullStackManual/images/image-081.png)
The level changes occur only when &#42;&#42;rt&#92;_thread&#92;_mdelay()&#42;&#42; is used;

Use **delay** Thread 1 will always be in CPU use, thread 2 cannot be executed and there is no power level change.

---

Copyright Shenzhen 100ASK Technology Co., Ltd.
Unauthorized copying, reproduction, modification, or distribution of this manual may result in legal action.
