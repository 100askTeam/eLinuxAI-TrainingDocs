---
sidebar_position: 8
title: "Message queues"
description: "K230 Embedded AI Full-Stack Development Handbook: Message queues"
toc_max_heading_level: 3
---

# Message queues

> Adapted from the K230 Development Manual, version 1.0 (November 30, 2024). The text, tables, sample code, and figures come from the original manual.

Message queues can be used to directly transmit information from thread to thread, thread to interrupt, and interrupt to thread.

This chapter covers the following:

1.  How to create and delete message queues
2.  How to save messages in a message queue
3.  How to send data to a message queue, and how to read data from a message queue
4.  What does blocking on the message queue mean?

## Message Queue Properties {#消息队列的特性}

### Routine operations {#常规操作}

Message queues are a common inter-thread communication mode used to transmit data.

It can be used in many situations: message exchange between threads, interrupting service programs sending data to threads.

The simplified operation of the message queue is shown in the following figure, which shows:

1.  A message queue can contain several messages
2.  Each message can hold the same amount of data
3.  When creating a message queue, you specify the length (number of messages) and data size of the message.
4.  Data is handled using the FIFO (First In First Out) method: data is written to the tail and read from the head
5.  The message queue is a list of messages that are sent to the server.

![K230 Embedded AI Full Stack Development Guide - 083](../../../../../docs/K230FullStackManual/images/image-083.png)

More detailed operations are shown in the following figure:

![K230 Embedded AI Full Stack Development Guide - 084](../../../../../docs/K230FullStackManual/images/image-084.png)![K230 Embedded AI Full Stack Development Guide - 085](../../../../../docs/K230FullStackManual/images/image-085.png)

### Two methods of data transfer {#传输数据的两种方法}

There are two methods of using message queues to transmit data:

1.  Copy: Copy data and variable values to the message queue
2.  Copying data and variable addresses to the message queue

RT-Thread uses the copy value method, which is simpler:

1.  The value of a local variable can be sent to the message queue, and subsequently even if the function exits and the local variable is retrieved, the data in the message queue is not affected.
2.  No buffers are allocated to save data, buffers are in the message queue
3.  Local variables can be used again immediately
4.  Sending thread, receiving thread decoupling: the receiving thread does not need to know who the data is, nor does it need to send threads to release the data
5.  If the data is really too big, you can still use the message queue to transfer its address.
6.  Space for message queues is allocated by the RT-Thread kernel, no threading concerns

### Blocking access to message queues {#消息队列的阻塞访问}

Anyone who knows the handle of the message queue can read and write the message queue.

Threads and ISRs can read and write message queues. Multiple threads can read and write message queues.

When a thread reads a message queue, it can return an error immediately if it fails to read or write, or it can block. Blocking can be specified for a timeout. In oral language, it is like setting an alarm clock: if it can read and write, it immediately enters readiness, otherwise it blocks until the timeout.

For example, when a thread reads a message queue:

-   If a message is available in the message queue, it is immediately retrieved and returned
-   If there is no available message in the message queue, the thread has two options: return an error value immediately or block for a while
-   If a thread is blocked, when is it awakened?
-   If another thread or interrupt service writes to the queue within the specified time, it will wake it
-   Otherwise, an error is returned after the specified time has expired.

The number of threads in the message queue is not limited.

-   Multiple threads want to write to the queue, but the queue is full, and these threads can enter a blocked state: they are all waiting for the queue to have space
-   So: when the queue has space, wake that thread?
-   Multiple threads want to read the queue, but the queue is empty, and these threads can enter a blocked state: they are all waiting for data in the queue
-   So: when the queue has data, wake that thread?
-   There are two ways to wake up who? When creating a queue, you can specify a flag parameter
-   RT&#92;_IPC&#92;_FLAG&#92;_PRIO: Indicates that the highest priority waiting thread is being awakened
-   RT&#92;_IPC&#92;_FLAG&#92;_FIFO: indicates the longest waiting thread to wake up

## Message Queue Function {#消息队列函数}

Processes for using message queues: creating/initializing message queues, sending message queues, receiving message queues, deleting/unqueuing message queues.

### Creation/initialization {#创建初始化}

There are two methods of creating message queues: dynamic allocation of memory, static allocation of memory, and the creation of a message queue by the user.

1.  Dynamically allocated memory: rt&#92;_mq&#92;_create, dynamic allocation within the message queue's inherent function
2.  Static allocation of memory: rt&#92;_mq&#92;_init, memory for message queues must be allocated in advance

The following is a prototype of the &#42;&#42;rt&#92;_mq&#92;_create()&#42;&#42; function:

```text
rt_mq_t rt_mq_create(const char* name, rt_size_t msg_size,        rt_size_t max_msgs, rt_uint8_t flag);
```

| Parameters | Description |
| --- | --- |
| name | Name of the message queue |
| msg_size | Size of each message in the message queue: in bytes |
| max_msgs | How many messages can a message queue store? |
| flag | The message queue waits for: RT_IPC_FLAG_FIFO or RT_IPC_FLAG_PRIO |
| Return value | Message queue object handle: Success, return handle, and later use handler to operate message queue RT_NULL: Failed |

&#42;&#42;rt&#92;_mq &#92;_init()&#42;&#42;Preforms are as follows:

```text
rt_err_t rt_mq_init(rt_mq_t mq, const char* name,                    void *msgpool, rt_size_t msg_size,                    rt_size_t pool_size, rt_uint8_t flag);
```

| Parameters | Description |
| --- | --- |
| mq | Message Queue Object Handles |
| name | Name of the message queue |
| msgpool | Pointer to the buffer that stores the message |
| msg_size | Size of each message in the message queue: in bytes |
| pool_size | Buffer size for storing messages |
| flag | The message queue waits for: RT_IPC_FLAG_FIFO or RT_IPC_FLAG_PRIO |
| Return value | Non-0: Success, return handle, later use handle to run message queue NULL: Failed because pxQueueBuffer is NULL |

### Delete/Detach {#删除脱离}

When a message queue is no longer used:

1.  Delete it: **rt\_mq\_delete()**, only remove the queue created with &#42;&#42;rt&#92;_mq &#92;_create()&#42;&#42;
2.  Get out of it: **rt\_mq\_detach()** The queue is initialized using the r&#42;&#42;t&#92;_mq&#92;_init()&#42;&#42; command.

The message queue is a static queue. **rt\_mq\_delete()** The prototype is as follows:

```text
rt_err_t rt_mq_delete(rt_mq_t mq);
```

When deleting a message queue, if there are threads waiting for the queue, the kernel wakes them up (thread returns -RT&#92;_ERROR), then frees the memory used by the message queue, and finally deletes the message queue object.

Unqueuing is the process of removing a message queue object from the kernel object manager.

```text
rt_err_t rt_mq_detach(rt_mq_t mq);
```

When unqueuing a message queue, if there are threads waiting for the queue, the kernel wakes them first (thread returns -RT&#92;_ERROR).

### Send a message {#发消息}

RT-Thread has three functions for sending messages:

1.  rt&#92;_mq&#92;_send() Send a message
2.  rt&#92;_mq&#92;_send&#92;_wait() Sends a message in a waiting mode
3.  rt&#92;_mq&#92;_urgent() Sends an urgent message

Messages can be written to the message queue by threads or interrupt services.

When sending a message, an empty message block is taken from the empty message chain table, the message is copied to that block, and then the message block is hung at the end of the message queue.

When using &#42;&#42;rt&#92;_mq&#92;_send()&#42;&#42; to send a message, the message is sent successfully only if there is an empty message block in the queue, otherwise the error code (-RT&#92;_EFULL) is returned.

When sending messages using &#42;&#42;rt&#92;_mq&#92;_send&#92;_wait()&#42;&#42;, if there is no available blank message block in the queue, it waits according to the timeout parameter and returns an error after the timeout.

When sending a message using &#42;&#42;rt&#92;_mq&#92;_urgent()&#42;&#42;, the message block is also obtained first, and it is placed in the header of the message queue so that the message can be read at the first time.

The prototype function for sending messages is as follows:

```text
rt_err_t rt_mq_send (rt_mq_t mq, void* buffer, rt_size_t size);
```

The parameters are described as follows:

| Parameters | Description |
| --- | --- |
| mq | Message Queue Object Handles |
| buffer | Content of the message |
| size | Message size |
| Return value | RT_EOK: successfully sent -RT_EFULL: message queue full -RT_ERROR: message length exceeds the maximum message length in the queue |

The function prototype for sending messages in the waiting mode is as follows:

```text
rt_err_t rt_mq_send_wait(rt_mq_t     mq,                     const void *buffer,                     rt_size_t   size,                     rt_int32_t  timeout);
```

The parameters are described as follows:

| Parameters | Description |
| --- | --- |
| mq | Message Queue Object Handles |
| buffer | Content of the message |
| size | Message size |
| timeout | Timeout |
| Return value | RT_EOK: successfully sent -RT_EFULL: message queue full -RT_ERROR: message length exceeds the maximum message length in the queue |

The prototype function for sending emergency messages is as follows:

```text
rt_err_t rt_mq_urgent(rt_mq_t mq, void* buffer, rt_size_t size);
```

The parameters are described as follows:

| Parameters | Description |
| --- | --- |
| mq | Message Queue Object Handles |
| buffer | Content of the message |
| size | Message size |
| Return value | RT_EOK: successfully sent -RT_EFULL: message queue full -RT_ERROR: message length exceeds the maximum message length in the queue |

### Receive messages {#收消息}

When the queue has messages, the message-receive function can be used to receive messages from the queue.

If no message is received, wait until the timeout ends, according to the specified timeout parameter.

The function prototype is as follows:

```text
rt_err_t rt_mq_recv (rt_mq_t mq, void* buffer,                rt_size_t size, rt_int32_t timeout);
```

The parameters are described as follows:

| Parameters | Description |
| --- | --- |
| mq | Message Queue Object Handles |
| buffer | Content of the message |
| size | Message size |
| timeout | Timeout |
| Return value | RT_EOK: Successful reception - RT_ETIMEOUT: Timeout of reception - RT_ERROR: Failed, returns error |

## Basic Use of Message Queues {#_示例_消息队列的基本使用}

The code for this section is: queue.

The program creates a message queue, then creates two sending threads and one receiving thread:

1.  Send thread priority 15, writes 100 and 200 to the message queue
2.  Receiving thread priority 15+1, read message queue, print value

The message queue created in the main function, created the sending thread, received the thread, code as follows:

```text
int main(void){	rt_err_t result;    /* Initializing Message Queue */    result = rt_mq_init(&mq,                        //消息队列对象的句柄                        "mqt",                      //消息队列的名字                        &msg_pool[0],               //内存池指向msg_pool                         1,                         //每个消息的大小是1字节                          sizeof(msg_pool),           //内存池的大小是msg_pool的大小                          RT_IPC_FLAG_FIFO);          //如果有多个线程等待，按照先来先得到的方法分配消息     if (result != RT_EOK)    {        rt_kprintf("rt_mq_init ERR\n");        return -1;    }		/* 创建动态线程thread1，优先级为 THREAD_PRIORIT = 15 */    thread1 = rt_thread_create("thread1",          //线程名字                            thread1_entry,         //入口函数						(void *)&(int){100},           //入口函数参数                            THREAD_STACK_SIZE,     //栈大小                            THREAD_PRIORITY,       //线程优先级				            THREAD_TIMESLICE);     //线程时间片大小    /* 判断创建结果,再启动线程1 */    if (thread1 != RT_NULL)        rt_thread_startup(thread1);				   	/* 创建动态线程thread2，优先级为 THREAD_PRIORIT = 15 */    thread2 = rt_thread_create("thread2",          //线程名字                            thread1_entry,         //入口函数						(void *)&(int){200},           //入口函数参数                            THREAD_STACK_SIZE,     //栈大小                            THREAD_PRIORITY,       //线程优先级				            THREAD_TIMESLICE);     //线程时间片大小    /* 判断创建结果,再启动线程2 */    if (thread2 != RT_NULL)        rt_thread_startup(thread2);				/* 创建动态线程thread3，优先级为 THREAD_PRIORIT+1 = 16 */    thread3 = rt_thread_create("thread3",          //线程名字                            thread2_entry,         //入口函数							NULL,                  //入口函数参数                            THREAD_STACK_SIZE,     //栈大小                            THREAD_PRIORITY + 1,   //线程优先级				            THREAD_TIMESLICE);     //线程时间片大小    /* 判断创建结果,再启动线程3 */    if (thread3 != RT_NULL)        rt_thread_startup(thread3);
			while (1)
    {
    	rt_thread_mdelay(100);
}	
    return 0;}
```

In the function that sends the thread, constantly writes numerical values to the message queue, coded as follows:

```text
/* Input function of thread 1 */ static void thread1_entry(void *parameter) { 	int result; 	int *buf = parameter; 	 	/* 线程1 */ 	while(1) 	{ 		/* 发送消息 */ 		result = rt_mq_send(&mq, &buf, sizeof(int)); 		if (result != RT_EOK) 		{ 			rt_kprintf("rt_mq_send ERR\n"); 		} 		rt_kprintf("rt_mq_send:%d\n\r", buf);	 		 		rt_thread_mdelay(10); 	} }
```

In the function of the receiving thread, read the message queue, determine the return value, print, code as follows:

```text
/* Input function of thread 2 */static void thread2_entry(void *parameter){	int buf = 0;		/* 线程1 */	while(1)	{        /* 接收消息 */        if (rt_mq_recv(&mq, &buf, sizeof(buf), RT_WAITING_FOREVER) == RT_EOK)        {            rt_kprintf("rt_mq_recv:%d\n\r", buf);        }		rt_thread_mdelay(10);	}}
```

Take it. **queue** Uploading the directory to Ubuntud k230&#92;_sdk/src/big/rt-smart/userappsCompile the following command:

First, go to the "k230&#92;_sdk/src/big/rt-smart/” directory, configure environment variables:

```text
ubuntu@ubuntu2004:~/k230_sdk/src/big/rt-smart$ source smart-env.sh riscv64
Arch         => riscv64CC           => gccPREFIX       => riscv64-unknown-linux-musl-EXEC_PATH    => /home/canaan/k230_sdk/src/big/rt-smart/../../../toolchain/riscv64-linux-musleabi_for_x86_64-pc-linux-gnu/bin
```

Then enter'k230 &#92;&#92;_sdk/src/big/rt-smart/userappsContents, compiler

```text
canaan@develop:~/k230_sdk/src/big/rt-smart/userapps$ scons --directory=queue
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

The program is not in the **queue** Under the folder:

![K230 Embedded AI Full Stack Development Guide - 086](../../../../../docs/K230FullStackManual/images/image-086.png)

We can see an executable program named “test.elf”;

The test.elf file is then pushed to the sharefs directory of the little core linux using ADB, and then the test.elf file appears in the sharefs directory of the big core rt-smart:

```text
sudo abd push test.elf /sharefs 
```

![K230 Embedded AI Full Stack Development Guide - 087](../../../../../docs/K230FullStackManual/images/image-087.png)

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

The procedure runs as follows:

![K230 Embedded AI Full Stack Development Guide - 088](../../../../../docs/K230FullStackManual/images/image-088.png)

 -
The thread routing is shown in the following diagram:

![K230 Embedded AI Full Stack Development Guide - 089](../../../../../docs/K230FullStackManual/images/image-089.png)

## &#92;_data&#92;_examples&#92;_decipher data source {#_data_示例_分辨数据源}

The code for this section is queue&#92;_datasource.

When there are multiple sending threads that send data through the same message queue, how does the receiving thread identify the data source? Data itself carries "source" information, for example, data written to the message queue is a structure, and lDataSouceID in the structure is used to represent the data source:

```text
typedef struct {	ID_t eDataID;	int32_t lDataValue;}Data_t;
```

The different sending threads first construct a structure, fill in their eDataID and then write the message queue; after the receiving thread reads the data, the data source can be known based on the eDataID, as shown in the following figure:

1.  Data sent by CAN thread: eDataID=eMotorSpeed
2.  Data sent by HMI thread: eDataID=eSpeedSetPoint

![K230 Embedded AI Full Stack Development Guide - 090](../../../../../docs/K230FullStackManual/images/image-090.png)

The queue&#92;_datasource program creates a message queue, then creates two sending threads and one receiving thread:

1.  Message queue created to send the structure: data size is the size of the structure
2.  The sending thread has priority 15 and writes its own structure to the message queue, which will indicate the data source.
3.  Receive thread priority 14, read message queue, print information according to data source

The main function creates a message queue, creates a sending thread, and creates a receiving thread, as follows:

```text
/* Define 2 data sources (IDs) */ typedef enum { 	eMotorSpeed, 	eSpeedSetPoint } ID_t;  /* 定义在消息队列中传输的数据的格式 */ typedef struct {     ID_t eDataID;     int32_t lDataValue; }Data_t;  /* 定义2个结构体 */ static const Data_t send_data[2] = { 	{eMotorSpeed,    10}, /* CAN线程发送的数据 */ 	{eSpeedSetPoint, 5}   /* HMI线程发送的数据 */ };  /* 创建消息队列时，增加容量 */
static rt_uint8_t msg_pool[10 * sizeof(Data_t)];  // Increase the capacity of the queue
int main(void) { 	rt_err_t result;      /* Initializing Message Queue */     result = rt_mq_init(&mq,                        //消息队列对象的句柄                         "mqt",                      //消息队列的名字                         &msg_pool[0],               //内存池指向msg_pool                          2,                          //每个消息的大小是1字节                           sizeof(msg_pool),           //内存池的大小是msg_pool的大小                           RT_IPC_FLAG_FIFO);          //如果有多个线程等待，按照先来先得到的方法分配消息       if (result != RT_EOK)     {         rt_kprintf("rt_mq_init ERR\n");         return -1;     } 	 	/* 创建动态线程thread1，优先级为 THREAD_PRIORIT = 15 */     thread1 = rt_thread_create("thread1",          //线程名字                             thread1_entry,         //入口函数 							(void *)&send_data[0],           //入口函数参数                             THREAD_STACK_SIZE,     //栈大小                             THREAD_PRIORITY,       //线程优先级 				            THREAD_TIMESLICE);     //线程时间片大小      /* 判断创建结果,再启动线程1 */     if (thread1 != RT_NULL)         rt_thread_startup(thread1);				     	/* 创建动态线程thread2，优先级为 THREAD_PRIORIT = 15 */     thread2 = rt_thread_create("thread2",          //线程名字                             thread1_entry,         //入口函数 							(void *)&send_data[1],           //入口函数参数                             THREAD_STACK_SIZE,     //栈大小                             THREAD_PRIORITY,       //线程优先级 				            THREAD_TIMESLICE);     //线程时间片大小      /* 判断创建结果,再启动线程2 */     if (thread2 != RT_NULL)         rt_thread_startup(thread2);		 	 	/* 创建动态线程thread3，优先级为 THREAD_PRIORIT+1 = 16 */     thread3 = rt_thread_create("thread3",          //线程名字                             thread2_entry,         //入口函数 							NULL,                  //入口函数参数                             THREAD_STACK_SIZE,     //栈大小                             THREAD_PRIORITY + 1,   //线程优先级 				            THREAD_TIMESLICE);     //线程时间片大小      /* 判断创建结果,再启动线程3 */     if (thread3 != RT_NULL)         rt_thread_startup(thread3);		 		while (1)
    {
    	rt_thread_mdelay(100);
}		
     return 0; }
```

In the function that sends the thread, constantly writes numerical values to the message queue, coded as follows:

```text
/* Input function of thread 1 */static void thread1_entry(void *parameter){	int result;	Data_t *buf = parameter;			/* 线程1 */	while(1)	{		/* 发送消息 */		result = rt_mq_send(&mq, buf, sizeof(buf));		if (result != RT_EOK)		{			rt_kprintf("rt_mq_send ERR\n");		}			rt_thread_mdelay(10);	}}
```

In the function of the receiving thread, read the message queue, determine the return value, print, code as follows:

```text
/* Input function of thread 2 */static void thread2_entry(void *parameter){	Data_t buf;		/* 线程2 */	while(1)	{        /* 接收消息 */        if (rt_mq_recv(&mq, &buf, sizeof(buf), RT_WAITING_FOREVER) == RT_EOK)        {						if(buf.eDataID == eMotorSpeed)			{				rt_kprintf("From CAN, MotorSpeed = %d\r\n", buf.lDataValue);			}			else if(buf.eDataID == eSpeedSetPoint)			{				rt_kprintf("From HMI, SpeedSetPoint = %d\r\n", buf.lDataValue);			}        }		rt_thread_mdelay(10);	}}
```

Take it. **queue\_datasource** Uploading the directory to Ubuntud k230&#92;_sdk/src/big/rt-smart/userappsCompile the following command:

First, go to the "k230&#92;_sdk/src/big/rt-smart/” directory, configure environment variables:

```text
ubuntu@ubuntu2004:~/k230_sdk/src/big/rt-smart$ source smart-env.sh riscv64
Arch         => riscv64CC           => gccPREFIX       => riscv64-unknown-linux-musl-EXEC_PATH    => /home/canaan/k230_sdk/src/big/rt-smart/../../../toolchain/riscv64-linux-musleabi_for_x86_64-pc-linux-gnu/bin
```

Then enter'k230 &#92;&#92;_sdk/src/big/rt-smart/userappsContents, compiler

```text
canaan@develop:~/k230_sdk/src/big/rt-smart/userapps$ scons --directory=queue_datasource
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

The program is not in the **queue\_datasource** Under the folder:

![K230 Embedded AI Full Stack Development Guide - 091](../../../../../docs/K230FullStackManual/images/image-091.png)

We can see an executable program named “test.elf”;

The test.elf file is then pushed to the sharefs directory of the little core linux using ADB, and then the test.elf file appears in the sharefs directory of the big core rt-smart:

```text
sudo abd push test.elf /sharefs 
```

![K230 Embedded AI Full Stack Development Guide - 092](../../../../../docs/K230FullStackManual/images/image-092.png)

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

![K230 Embedded AI Full Stack Development Guide - 093](../../../../../docs/K230FullStackManual/images/image-093.png)

The thread routing is shown in the following diagram:

1.  t1: HMI is the last highest priority thread created, it executes first, writes five data to the message queue at once, and fills the message queue
2.  t2: The message queue is full, and the HMI thread enters a blocked state when it starts the 6th write operation. At this point, the CAN thread is the highest priority readiness thread, and it begins execution
3.  t3: CAN thread finds that message queue is full and enters blocked state; receiving thread becomes the highest priority ready thread and starts running
4.  t4: Now, the HMI thread and CAN thread have higher priority than the receiving thread, and they are waiting for free space in the message queue; once the receiving thread reads one data, it is grabbed immediately. Who is grabbed? Who waits the longest? The HMI thread! So at t4, switch to the HMI thread.
5.  t5: The HMI thread writes the 6th data to the message queue, then blocks again, this is the CAN thread that has been blocked for a long time. The receiving thread becomes the highest priority readiness thread, and execution begins.
6.  t6: Now, the HMI thread and the CAN thread have higher priority than the receiving thread, and they are waiting for free space in the message queue; once the receiving thread reads one data, it is immediately grabbed. Who is grabbed? Who waits the longest? The CAN thread! So at t6, switch to the CAN thread.
7.  t7: CAN thread writes data to message queue, but because there is only one space for writing, it immediately enters blocked state again. In this case, HMI thread and CAN thread are both waiting for free space, and only the receiving thread can continue execution.

![K230 Embedded AI Full Stack Development Guide - 094](../../../../../docs/K230FullStackManual/images/image-094.png)

---

Copyright Shenzhen 100ASK Technology Co., Ltd.
Unauthorized copying, reproduction, modification, or distribution of this manual may result in legal action.
