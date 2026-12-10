---
sidebar_position: 9
title: "Mailboxes"
description: "K230 Embedded AI Full-Stack Development Handbook: Mailboxes"
toc_max_heading_level: 3
---

# Mailboxes

> Adapted from the K230 Development Manual, version 1.0 (November 30, 2024). The text, tables, sample code, and figures come from the original manual.

The message queue is essentially a linked list:

1.  Block list of empty messages: When writing a message to a queue, the message block is first obtained from the block list of empty messages; when reading a message from the queue, the message block is placed in the block list of empty messages
2.  Block header chain list: When a message is written to a block, the block is placed in the tail; when reading from a queue, the message is read from the header.

Message queues can be used to transmit messages of all sizes, and it writes messages and reads messages using memcpy.

If we are only sending small amounts of data, like some numbers, we can use email: it is more efficient.

This chapter covers the following:

1.  How to create and delete email accounts
2.  How to save data in the mailbox
3.  How to write data to the mailbox, how to read data from the mailbox
4.  What does it mean to be a citizen?

## The characteristics of the mailbox {#邮箱的特性}

The mailbox is essentially a circular buffer:

![K230 Embedded AI Full Stack Development Guide - 095](../../../../../docs/K230FullStackManual/images/image-095.png)

-   Each message in the mailbox can only contain 4 bytes of content (for 32-bit systems, the pointer size is just 4 bytes);
-   Messages are usually sent unblocked, threads and interrupts can send messages; blocking can also be used;
-   Reception of mail is usually blocked, depending on whether there is mail in the mailbox;
-   When a thread sends a message to a mailbox:
-   If the mailbox is not full, write the value into the mailbox
-   If the mailbox is full:
-   Send threads can be returned directly to -RT&#92;_EFULL
-   It can also be suspended for a period of time, during which time other threads or interrupt service programs read the mailbox and awaken the suspended thread.
-   When a thread receives mail from a mailbox:
-   If the mailbox is not empty, read the values in the mailbox
-   If the mailbox is empty:
-   Receiving line can return directly to -RT&#92;_ETIMOUT
-   It can also be suspended for a period of time, during which time other threads or interrupt service programs write to the mailbox, awakening the suspended thread.

## Mailbox Operation Function {#邮箱操作函数}

Mailboxes are managed by mailbox control units and structured by the **rt\_mailbox** I am not sure.

Processes for using mailboxes: creating/initializing mailboxes, sending mail, receiving mail, deleting/unlocking mailboxes.

### Creation/initialization {#创建初始化}

There are two methods of creating a mailbox:

1.  Dynamically allocated memory: **rt\_mb\_create()** The memory size allocated to the mailbox is the size of the message multiplied by the mailbox capacity.
2.  Static allocated memory: **rt\_mb\_init()** The memory of the mailbox is pre-allocated, for example, as an array.

The following is a prototype of the &#42;&#42;rt&#92;_mb&#92;_create()&#42;&#42; function:

```text
rt_mailbox_t rt_mb_create (const char* name, rt_size_t size, rt_uint8_t flag);
```

| Parameters | Description |
| --- | --- |
| name | Email address |
| size | Mailbox capacity |
| flag | Mailbox waiting mode: RT_IPC_FLAG_FIFO or RT_IPC_FLAG_PRIO |
| Return value | The mailbox object handle: success, return the handle, and use the handle later to operate the mailboxRT_NULL: failed |

&#42;&#42;rt&#92;_mb &#92;_init()&#42;&#42;Preforms are as follows:

```text
rt_err_t rt_mb_init(rt_mailbox_t mb,                const char* name,                void* msgpool,                rt_size_t size,                rt_uint8_t flag)
```

| Parameters | Description |
| --- | --- |
| mb | The Handle of the Mailbox Object |
| name | Name of the mailbox |
| msgpool | Buffer zone indicator |
| size | Mailbox capacity |
| flag | Mailbox waiting mode: RT_IPC_FLAG_FIFO or RT_IPC_FLAG_PRIO |
| Return value | RT_EOK: Success |

### Delete/Detach {#删除脱离}

When a mailbox is no longer used:

1.  Delete it: **rt\_mb\_delete()**, only the mailbox created with &#42;&#42;rt&#92;_mb&#92;_create()&#42;&#42; can be deleted
2.  Get out of it: **rt\_mb\_detach()**, can only be removed from the initialized mailbox &#42;&#42;rt&#92;_mb &#92;_init()&#42;&#42;

The function is called a static function. **rt\_mb\_delete()** The prototype is as follows:

```text
rt_err_t rt_mb_delete (rt_mailbox_t mb);
```

When deleting a mailbox, if there are threads waiting for the mailbox, the kernel wakes them up (thread returns -RT&#92;_ERROR), then frees the memory used by the mailbox, and finally deletes the mailbox object.

Unboxing will cause the mailbox object to be unboxed from the kernel object manager.

```text
rt_err_t rt_mb_detach(rt_mailbox_t mb);
```

When logging out of a message mailbox, if there are threads waiting for the mailbox, the kernel wakes them first (thread returns -RT&#92;_ERROR).

### Send a message {#发邮件}

RT-Thread has three functions for sending mail:

1.  rt&#92;_mb&#92;_send() Send a message
2.  rt&#92;_mb&#92;_send&#92;_wait() Wait for sending a message
3.  rt&#92;_mb&#92;_urgent() Sends an urgent message

Threads or interrupt services can be done by writing messages to the mailbox.

The message sent can be 32-bit data in any format, an integer value or a pointer to a block of memory.

When using &#42;&#42;rt&#92;_mq&#92;_send()&#42;&#42; to send a message, the message is sent successfully only if there is free space available in the mailbox, otherwise it returns an error code (-RT&#92;_EFULL).

When sending messages using &#42;&#42;rt&#92;_mq&#92;_send&#92;_wait()&#42;&#42;, if there is no available free space in the mailbox, it waits according to the timeout parameter and returns an error after the timeout.

When using &#42;&#42;rt&#92;_mq&#92;_urgent()&#42;&#42; to send a message, it inserts the message at the top of the mail queue only if there is available free space in the mailbox, so that the message can be read at the first time.

The prototype function for sending mail is as follows:

```text
rt_err_t rt_mb_send (rt_mailbox_t mb, rt_uint32_t value)
```

The parameters are described as follows:

| Parameters | Description |
| --- | --- |
| mb | The Handle of the Mailbox Object |
| value | Content of the message |
| Return value | RT_EOK: successfully sent - RT_EFULL: mailbox full |

The function prototype for waiting-mode sending of mail is as follows:

```text
rt_err_t rt_mb_send_wait (rt_mailbox_t mb,                  rt_uint32_t value,                  rt_int32_t timeout);
```

The parameters are described as follows:

| Parameters | Description |
| --- | --- |
| mb | The Handle of the Mailbox Object |
| value | Content of the message |
| timeout | Timeout |
| Return value | RT_EOK: successfully sent - RT_ETIMEOUT: timeout of sending - RT_ERROR: sending failed |

The prototype function for sending urgent mail is as follows:

```text
rt_err_t rt_mb_urgent (rt_mailbox_t mb, rt_ubase_t value);
```

The parameters are described as follows:

| Parameters | Description |
| --- | --- |
| mb | The Handle of the Mailbox Object |
| value | Content of the message |
| Return value | RT_EOK: successfully sent - RT_EFULL: mailbox full |

### Receive mail {#收邮件}

When there is mail in the mailbox, the mail-in function can be used to receive mail from the mailbox.

If no message is received, wait until the timeout expires, according to the specified timeout parameter.

The function prototype is as follows:

```text
rt_err_t rt_mb_recv (rt_mailbox_t mb, rt_uint32_t* value, rt_int32_t timeout);
```

The parameters are described as follows:

| Parameters | Description |
| --- | --- |
| mb | The Handle of the Mailbox Object |
| value | Content of the message |
| timeout | Timeout |
| Return value | RT_EOK: Successful reception - RT_ETIMEOUT: Timeout of reception - RT_ERROR: Failed, returns error |

## Basic Use of the Mailbox {#_示例_邮箱的基本使用}

The code for this section is queue&#92;_mailbox.

In the main function, create a mailbox, create a sending thread, and create a receiving thread:

The code is as follows:

```text
int main(void){	rt_err_t result;    /* Initialized mailbox */    result = rt_mb_init(&mb,                       //邮箱对象的句柄                        "mbt",                     //邮箱的名字                        &mb_pool[0],               //内存池指向mb_pool                        sizeof(mb_pool) / 4,       //邮箱中能容纳的邮件数量,每封邮件占四字节                          RT_IPC_FLAG_FIFO);         //如果有多个线程等待，按照先来先得到的方法分配邮件     if (result != RT_EOK)    {        rt_kprintf("rt_mb_init ERR\n");        return -1;    }		/* 创建动态线程thread1，优先级为 THREAD_PRIORIT-1 = 14 */    thread1 = rt_thread_create("thread1",          //线程名字                            thread1_entry,         //入口函数							(void *)mb_str,        //入口函数参数                            THREAD_STACK_SIZE,     //栈大小                            THREAD_PRIORITY - 1,   //线程优先级				            THREAD_TIMESLICE);     //线程时间片大小    /* 判断创建结果,再启动线程1 */    if (thread1 != RT_NULL)        rt_thread_startup(thread1);				   	/* 创建动态线程thread2，优先级为 THREAD_PRIORIT = 15 */    thread2 = rt_thread_create("thread2",          //线程名字                            thread2_entry,         //入口函数							RT_NULL,               //入口函数参数                            THREAD_STACK_SIZE,     //栈大小                            THREAD_PRIORITY,       //线程优先级				            THREAD_TIMESLICE);     //线程时间片大小    /* 判断创建结果,再启动线程2 */    if (thread2 != RT_NULL)        rt_thread_startup(thread2);	
		while (1)
    {
    	rt_thread_mdelay(100);
}		
    return 0;}
```

In the function of sending threads, the mail is sent continuously to the mailbox, coded as follows:

```text
/* Input function of thread 1 */static void thread1_entry(void *parameter){	rt_err_t result;	int count = 0;		/* 线程1 */	while(1)	{		/* 发送邮箱 */		count++;		result = rt_mb_send(&mb, (rt_ubase_t)count);		if (result != RT_EOK)		{			rt_kprintf("rt_mb_send ERR\n");		}		rt_kprintf("rt_mb_send:%d\n\r", count);					rt_thread_mdelay(10);	}}
```

In the function of the receiving thread, read the message, print, code as follows:

```text
/* Input function of thread 2 */static void thread2_entry(void *parameter){	int val;		/* 线程2 */	while(1)	{        /* 接收消息 */        if (rt_mb_recv(&mb, (rt_ubase_t *)&val, RT_WAITING_FOREVER) == RT_EOK)        {            rt_kprintf("rt_mb_recv:%d\n\r", val);        }		rt_thread_mdelay(5);	}}
```

Take it. **queue\_mailbox** Uploading the directory to Ubuntud k230&#92;_sdk/src/big/rt-smart/userappsCompile the following command:

First, go to the "k230&#92;_sdk/src/big/rt-smart/” directory, configure environment variables:

```text
ubuntu@ubuntu2004:~/k230_sdk/src/big/rt-smart$ source smart-env.sh riscv64
Arch         => riscv64CC           => gccPREFIX       => riscv64-unknown-linux-musl-EXEC_PATH    => /home/canaan/k230_sdk/src/big/rt-smart/../../../toolchain/riscv64-linux-musleabi_for_x86_64-pc-linux-gnu/bin
```

Then enter'k230 &#92;&#92;_sdk/src/big/rt-smart/userappsContents, compiler

```text
canaan@develop:~/k230_sdk/src/big/rt-smart/userapps$ scons --directory=queue_mailbox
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

The program is not in the **queue\_mailbox** Under the folder:

![K230 Embedded AI Full Stack Development Guide - 096](../../../../../docs/K230FullStackManual/images/image-096.png)

We can see an executable program named “test.elf”;

The test.elf file is then pushed to the sharefs directory of the little core linux using ADB, and then the test.elf file appears in the sharefs directory of the big core rt-smart:

```text
sudo abd push test.elf /sharefs 
```

![K230 Embedded AI Full Stack Development Guide - 097](../../../../../docs/K230FullStackManual/images/image-097.png)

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

![K230 Embedded AI Full Stack Development Guide - 098](../../../../../docs/K230FullStackManual/images/image-098.png)

---

Copyright Shenzhen 100ASK Technology Co., Ltd.
Unauthorized copying, reproduction, modification, or distribution of this manual may result in legal action.
