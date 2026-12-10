---
sidebar_position: 9
---
# Threads

## 1. Objective {#1实验目的}

Implement multi-threaded tasks



## 2. How it works {#2实验原理}

Multithreading in MicroPython:

- Each thread is rotated by the scheduler to execute a time slot (similar to "collaborative multitasking scheduling").
- Yes. **Pseudoconcurrency**"and not true multicore parallelism (except on multicore platforms).
- `_thread` Lightweight threads, suitable for executing simple concurrent tasks (such as printing, querying, flashing lights, etc.).

## 3. Reference Code {#3参考代码}

```
'''
本程序遵循GPL V3协议, 请遵循协议
实验平台: DshanPI CanMV
开发板文档站点	: https://eai.100ask.net/
百问网学习平台   : https://www.100ask.net
百问网官方B站    : https://space.bilibili.com/275908810
百问网官方淘宝   : https://100ask.taobao.com
'''
import _thread
import time

def func(name):
    while 1:
        print("hello {}".format(name))
        time.sleep(1)

_thread.start_new_thread(func,("1",))
_thread.start_new_thread(func,("2",))

while 1:
    pass
```



## 4. Expected results {#4实验结果}

Running code in the IDE, you can see the serial terminal print repeatedly executing two threads.

![image-20250421185038906](../../../../../../docs/CanaanK230/part9/${images}/image-20250421185038906.png)