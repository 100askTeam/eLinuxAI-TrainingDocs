---
sidebar_position: 7
title: "Synchronization, mutual exclusion, and communication"
description: "K230 Embedded AI Full-Stack Development Handbook: Synchronization, mutual exclusion, and communication"
toc_max_heading_level: 3
---

# Synchronization, mutual exclusion, and communication

> Adapted from the K230 Development Manual, version 1.0 (November 30, 2024). The text, tables, sample code, and figures come from the original manual.

This chapter is an overview. Multitasking can be thought of as a team, where each task is equivalent to one person in the team. Team members coordinate work progress (synchronization), conference room use (exclusiveness), and communication (communication). The concepts involved in multitasking can be found in real-life examples.

All RTOSs involve these concepts: queues, events, signal volume, mutex, etc. Let's start by taking these concepts to a higher level.

## Concepts of synchronization and mutual exclusion {#同步与互斥的概念}

One sentence understands synchronization and exclusion: I wait until you use your toilet, and then I use it again.

What is synchronization? It is: Oops, I am using the toilet, you wait.

What is mutex? It is: oh, oh, I am using the toilet and you cannot come in.

Synchronization and exclusion are often discussed together, because they are closely related, and the “exclusion” operation can be achieved by using “synchronization.” I “wait” until you use your toilet, and then I use my toilet again.

Another example. In a team event, colleague A finishes writing a report before manager B reports to the leader. Manager B has to wait for colleague A to finish writing the report, and there is a dependency between AB and B, so B has to slow down, which is called synchronization. In a team event, colleague A has already used the meeting room, and manager B wants to use it, even though manager B is the leader, he has to wait, which is called mutual exclusion.

Sometimes it is easier to understand the code, the pseudocode is as follows:

```text
01 void  抢厕所(void)02 {03    if (有人在用) 我眯一会;04    用厕所;05    喂，醒醒，有人要用厕所吗;06 }
```

Suppose that A and B are both rising early to grab a toilet, and A takes it first; B slows down, and thus glances for a moment; and when A wakes B after he has used it, B also goes happy to the toilet.

In this process, A and B are mutually excluding access to the "toilet", which is called the critical resource. We use the synchronization mechanism of "sleep-wake" to achieve "mutually excluding access" to the critical resource.

Resources that can only be used by one person at a time are called critical resources.

For example, threads A and B print through serial ports, and the serial port is a critical resource. If A and B use serial ports at the same time, the printed information is mixed and cannot be distinguished. So when using serial ports, it should be: after A, B is used again; after B, A is used again.

## Synchronization and Exclusion Are Not Simple {#同步与互斥并不简单}

## Comparison of methods {#各类方法的对比}

The kernel methods that can achieve synchronization and mutual exclusion are: signal, mutex, event, mailbox, message queue.

They all have similar operating methods: acquire/release, block/wake, timeout. For example:

1.  A acquires resources, A releases resources when they are used
2.  A blocks if it cannot get resources, B releases resources and awakens A
3.  A blocks the resource that cannot be accessed and sets an alarm; A either returns over time or is awakened during this time by B's release of resources.

These core objects are so many and so different that I cannot remember how to do it. I cannot remember how to distinguish them by comparison.

1.  Can it transmit information? Can it only transmit status?
2.  For all beings? For you alone?
3.  I produce, you consume?
4.  I lock it, and only I can open it.

| Kernel object | Consumers | Producer | Data/status | Description |
| --- | --- | --- | --- | --- |
| Signal quantity | ALL | ALL | Quantity: 0~n anyone can increase a quantity, anyone can consume a quantity | Number of resources used to maintain, no limits on producers, consumers, one resource can awaken only one receiver |
| mutex | A lock | Only A can open the door. | I lock: 1 becomes 0, can only be unlocked by me: 0 becomes 1 | It's like an empty toilet, locked by the one who uses it and only opened by the one who uses it. |
| Events | ALL | ALL | Multiple bits: or, with anyone can set (produce) multiple bits, anyone can wait for a bit, several bits | Used to transmit events, can be N events, sender, receiver unlimited, can wake multiple receivers: like broadcast |
| Mailboxes | ALL | ALL | Mail can be sent to all threads or to specific threads when mailboxes are used for fixed 4 bytes per message | = pointer size: no limit on senders, receivers can be multiple or one |
| Message queues | ALL | ALL | Data: A number of data points where anyone can throw data into the queue and anyone can read data from the queue | Used to transmit data, no limits on sender, receiver, a data can only wake one receiver |

The graphical comparison is as follows:

-   Signal quantity:
-   The core is "counting value"
-   When threads, ISR release signals, let count values be plus 1
-   Thread, ISR receives signal amount, let count value minus 1
-   mutex:
-   Number values only 0 or 1
-   Whoever gets the mutex must release the same mutex.
-   Events:
-   An event is represented by one bit, 1 means that the event occurred, 0 means that it did not occur.
-   Can be used to indicate that an event, combination of events has occurred and data cannot be transmitted
-   Broadcast effect: an event or combination of events occurs and multiple threads waiting for it are awakened
-   E-mail:
-   Messages are fixed 4 bytes, i.e. pointer size
-   Can be sent to all threads or to a specific thread
-   Recipients can be multiple or one
-   Message Queue:
-   You can put any data in it, you can put multiple data
-   Threads and ISRs can put data in; threads and ISRs can read data from

![K230 Embedded AI Full Stack Development Guide - 082](../../../../../docs/K230FullStackManual/images/image-082.png)

---

Copyright Shenzhen 100ASK Technology Co., Ltd.
Unauthorized copying, reproduction, modification, or distribution of this manual may result in legal action.
