---
sidebar_position: 12
title: "Event sets"
description: "K230 Embedded AI Full-Stack Development Handbook: Event sets"
toc_max_heading_level: 3
---

# Event sets

> Adapted from the K230 Development Manual, version 1.0 (November 30, 2024). The text, tables, sample code, and figures come from the original manual.

Schools organise autumn trips, and the group leaders are waiting for:

1.  I'm here.
2.  I'm here.
3.  I'm here.
4.  The leader said: &quot; All right, everyone is here, let &apos; s go! &quot;

The next day, when Aoki returned to submit a report, the team leader was anxiously waiting: Zhang, Li, and Wang were to write it first.

In this everyday scenario:

1.  Departure: Wait for the three people to come together, they're "with" relationships.
2.  Report: Just wait for any of these three people, they're "or" relationship

In RT-Thread, event groups can be used to resolve these problems.

This chapter covers the following:

1.  Concepts and Operations of Event Sets
2.  The advantages and disadvantages of event sets
3.  How to set, wait, and clear event concentration bits
4.  Use event collections to synchronize multiple tasks

## Event Set Concept and Operation {#事件集概念与操作}

### Concept of a set of events {#事件集的概念}

The set of events can simply be considered to be an integer:

1.  Each represents an event
2.  The meaning of each bit event is determined by the programmer, for example: Bit0 indicates whether the serial port is ready, Bit1 indicates whether a key is pressed.
3.  These digits, value 1 indicates that an event occurred, value 0 indicates that no event occurred
4.  One or more threads, ISR can write these bits; one or more threads, ISR can read these bits
5.  Wait for any of the bits, or wait for multiple bits

![K230 Embedded AI Full Stack Development Guide - 116](../../../../../docs/K230FullStackManual/images/image-116.png)

Threads can wait for events to occur:

1.  Any of the following events occurs
2.  All events in some events occur

A thread, how do you express its needs?

There is one in each thread. **rt\_thread** The structure, which has two members:

```text
struct rt_thread{    ......##if defined(RT_USING_EVENT)    /* thread event */    rt_uint32_t event_set;    rt_uint8_t  event_info;##endif    ......}
```

The roles of these two members are as follows:

-   event&#92;_set: What events do you want to wait for?
-   You can set the corresponding bit, for example, set to `(1 << 30) | (1 << 0)` 0, event 30
-   So, does it want to wait for both event 0 and event 30 to occur, or does it want to wait for either event 0 or event 30 to occur?
-   Need to use **event\_info** Further description
-   event&#92;_info: 3 values
-   RT&#92;_EVENT&#92;_FLAG&#92;_AND: The logic and, for example, event 0 and event 30 occur, only satisfy its expectations
-   RT&#92;_EVENT&#92;_FLAG&#92;_OR: Logic or, for example, event 0, event 30 occurs any of which satisfies its expectations
-   RT&#92;_EVENT&#92;_FLAG&#92;_CLEAR: Whether to clear events after waiting for the expected event

### Operation of the event set {#事件集的操作}

The event set and queue, signal volume, etc. are not very similar and are mainly concentrated in two places:

-   Wake up who?
-   Queue, signal: only one thread is awakened when an event occurs
-   Event set: When an event occurs, it wakes up all the threads that meet the symbol conditions, simply saying it has the function of "broadcasting".
-   Queue, signal volume: consuming resource, queue data is lost when read; signal volume is reduced when acquired
-   Event collection: the awakened thread has two options, to keep the event unchanged or to delete the event

The typical operation of the event set is as shown in the above diagram:

-   Create an event set first
-   Threads C, D waiting for events:
-   What event is waiting for? You can wait for one bit, any of some bits, or more than one bit. Simply put, it's an or, and relationship.
-   When an event is received, do you want to clear it?
-   Thread A, B generate events: set some bit, some bits in the event set

## Event set function {#事件集函数}

### Creation/initialization {#创建初始化}

Before using an event set, a handle is created and obtained; when using an event set, the handle is used to indicate which event set is being used.

![K230 Embedded AI Full Stack Development Guide - 117](../../../../../docs/K230FullStackManual/images/image-117.png)

There are two methods of creating event sets: dynamic memory allocation, static memory allocation, and the creation of a new event set.

1.  Dynamically allocate memory: rt&#92;_event&#92;_create, assign an event object from the object manager and initialize it
2.  Static allocated memory: rt&#92;_event&#92;_init, event set allocated by the compiler at compilation

The following is a prototype of the &#42;&#42;rt&#92;_event&#92;_create()&#42;&#42; function:

```text
rt_event_t rt_event_create(const char* name, rt_uint8_t flag);
```

| Parameters | Description |
| --- | --- |
| name | Event set name |
| flag | Event collection flag, optional: RT_IPC_FLAG_FIFO or RT_IPC_FLAG_PRIO |
| Return value | Event set handler: successful, returns the handle, and later uses the handle to operate the event setRT_NULL: failed |

&#42;&#42;rt&#92;_event &#92;_init()&#42;&#42;Preforms are as follows:

```text
rt_err_t rt_event_init(rt_event_t event, const char* name, rt_uint8_t flag);
```

| Parameters | Description |
| --- | --- |
| mutex | The handle of the event set object |
| name | Event set name |
| flag | Event collection flag, optional: RT_IPC_FLAG_FIFO or RT_IPC_FLAG_PRIO |
| Return value | RT_EOK: Success |

### Delete/Detach {#删除脱离}

When an event set is no longer used:

1.  Delete it: **rt\_event\_delete()**, only the set of events created with &#42;&#42;rt&#92;_event &#92;_create()&#42;&#42; can be deleted
2.  Get out of it: **rt\_event\_detach()** The event set is initialized using &#42;&#42;rt&#92;_event&#92;_init()&#42;&#42;.

The function of deleting the event set is that it frees memory.

```text
rt_err_t rt_event_delete(rt_event_t event);
```

When deleting an event set, if there are threads waiting for the event set, the kernel will first wake those threads (thread returns -RT&#92;_ERROR), then release the memory used by the event set, and finally delete the event set object.

The decoupling of an event set is the decoupling of the event set object from the kernel object manager.

```text
rt_err_t rt_event_detach(rt_event_t event);
```

When disconnecting from an event set, if there are threads waiting for the event set, the kernel wakes them first (thread returns -RT&#92;_ERROR).

### Send/Receive Events {#发送接收事件}

RT-Thread provides the functions for sending events and receiving events:

1.  rt&#92;_event&#92;_send() Sends one or more events
2.  rt&#92;_event&#92;_recv() Receives events, up to 32 simultaneously

The function &#42;&#42;rt&#92;_event&#92;_send()&#42;&#42; for sending events is prototyped as follows:

```text
rt_err_t rt_event_send(rt_event_t event, rt_uint32_t set);
```

Use the &#42;&#42;rt&#92;_event&#92;_send()&#42;&#42; function to send events, i.e. set events, which events to set?

After the function sets an event, it goes through the threads waiting for the event and wakes the thread if the event expected by the thread is met.

The parameters are described as follows:

| Parameters | Description |
| --- | --- |
| event | The handle of the event set object |
| set | What events to send |
| Return value | RT_EOK: Successful mutex acquisition |

The function rt&#92;_event&#92;_recv() for receiving events is prototyped as follows:

```text
rt_err_t rt_event_recv(rt_event_t event,                           rt_uint32_t set,                           rt_uint8_t option,                           rt_int32_t timeout,                           rt_uint32_t* recved);
```

Use the &#42;&#42;rt&#92;_event&#92;_recv()&#42;&#42; function to receive events, and determine whether the event has occurred by using the parameters set and option:

1.  set: what events to receive
2.  option: Do you want to receive all events in these events or any one event?

If the expected event does not occur, the thread is suspended until the event occurs or timeout. If timeout occurs, the thread exit returns -RT&#92;_ETIMEOUT.

If the expected event has occurred, depending on whether the option parameter is set **RT\_EVENT\_FLAG\_CLEAR** to decide whether to reset the corresponding event flag.

The parameters are described as follows:

| Parameters | Description |
| --- | --- |
| event | The handle of the event set object |
| set | What to expect |
| option | Receiving options |
| timeout | Specify timeout time |
| recved | Incidents referred to received |
| Return value | RT_EOK: Received successfully - RT_ETIMEOUT: Received timeout - RT_ERROR: Received error |

Where option is preferable:

1.  Select **Logic and** or **Logic or** The way of receiving events: **RT\_EVENT\_FLAG\_OR** or **RT\_EVENT\_FLAG\_AND**
2.  Select **Clear Reset** Event marker position: **RT\_EVENT\_FLAG\_CLEAR**

## Waiting for multiple events {#_示例_等待多个事件}

The source code for this section is: event&#92;_group&#92;_wait&#92;_multi&#92;_events.

Suppose the chef waits for his employees to do these things before he can cook: wash the dishes, make the fire.

This program creates 3 threads:

1.  Thread 1: Washing the Dishes
2.  Thread 2: Fire
3.  Thread 3: Frying.

The main function code is as follows, and it creates three threads:

```text
int main(void){	/* Create a Static Event Set */	if (rt_event_init(&event, "event", RT_IPC_FLAG_FIFO)!= RT_EOK)    {        rt_kprintf("rt_mutex_create error.\n");        return -1;    }		/* 创建动态线程cooking thread，优先级为 THREAD_PRIORIT-2 = 13 */    cooking_thread = rt_thread_create("CookingThread",    //线程名字                            cooking_thread_entry,         //入口函数							(void *)cooking_thread_name,  //入口函数参数                            THREAD_STACK_SIZE,            //栈大小                            THREAD_PRIORITY-2,            //线程优先级				            THREAD_TIMESLICE);            //线程时间片大小    /* 判断创建结果,再启动cooking线程 */    if (cooking_thread != RT_NULL)        rt_thread_startup(cooking_thread);			/* 创建动态线程firing thread，优先级为 THREAD_PRIORIT-1 = 14 */    firing_thread = rt_thread_create("FiringThread",     //线程名字                            firing_thread_entry,         //入口函数							(void *)firing_thread_name,  //入口函数参数                            THREAD_STACK_SIZE,           //栈大小                            THREAD_PRIORITY-1,           //线程优先级				            THREAD_TIMESLICE);           //线程时间片大小    /* 判断创建结果,再启动firing线程 */    if (firing_thread != RT_NULL)        rt_thread_startup(firing_thread);				/* 创建动态线程washing thread，优先级为 THREAD_PRIORIT = 15 */    washing_thread = rt_thread_create("WashingThread",    //线程名字                            washing_thread_entry,         //入口函数							(void *)washing_thread_name,  //入口函数参数                            THREAD_STACK_SIZE,            //栈大小                            THREAD_PRIORITY,              //线程优先级				            THREAD_TIMESLICE);            //线程时间片大小									/* 判断创建结果,再启动washing线程 */    if (washing_thread != RT_NULL)        rt_thread_startup(washing_thread);		    return 0;}
```

Take it. **event\_group\_wait\_multi\_events** Uploading the directory to Ubuntud k230&#92;_sdk/src/big/rt-smart/userappsCompile the following command:

First, go to the "k230&#92;_sdk/src/big/rt-smart/” directory, configure environment variables:

```text
ubuntu@ubuntu2004:~/k230_sdk/src/big/rt-smart$ source smart-env.sh riscv64
Arch         => riscv64CC           => gccPREFIX       => riscv64-unknown-linux-musl-EXEC_PATH    => /home/canaan/k230_sdk/src/big/rt-smart/../../../toolchain/riscv64-linux-musleabi_for_x86_64-pc-linux-gnu/bin
```

Then enter'k230 &#92;&#92;_sdk/src/big/rt-smart/userappsContents, compiler

```text
canaan@develop:~/k230_sdk/src/big/rt-smart/userapps$ scons --directory=event_group_wait_mutli_events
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

The program is not in the **event\_group\_wait\_multi\_events** Under the folder:

![K230 Embedded AI Full Stack Development Guide - 118](../../../../../docs/K230FullStackManual/images/image-118.png)

We can see an executable program named “test.elf”;

The test.elf file is then pushed to the sharefs directory of the little core linux using ADB, and then the test.elf file appears in the sharefs directory of the big core rt-smart:

```text
sudo abd push test.elf /sharefs 
```

![K230 Embedded AI Full Stack Development Guide - 119](../../../../../docs/K230FullStackManual/images/image-119.png)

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

The code and execution process for these three threads is as follows:

-   A: The "Fry Thread" has the highest priority and is executed first. It waits for two events to happen: washing the dishes, fire, and blocking.
-   B: The fire thread then executes, and one of the events it waits for does not occur: washing dishes, entering a blocked state
-   C: The washing thread then runs, it washes the dishes, and sends the washing event.
-   D: The fire thread waits for the event to be satisfied, continues from B, starts fire, sends the fire event
-   E: The "Fry Thread" waiting event is satisfied, continues from A, starts frying

![K230 Embedded AI Full Stack Development Guide - 120](../../../../../docs/K230FullStackManual/images/image-120.png)

 -
The result is shown in the following diagram, where the Cooking thread must wait for the Washing and Firing threads to be executed before it can be executed.

![K230 Embedded AI Full Stack Development Guide - 121](../../../../../docs/K230FullStackManual/images/image-121.png)

---

Copyright Shenzhen 100ASK Technology Co., Ltd.
Unauthorized copying, reproduction, modification, or distribution of this manual may result in legal action.
