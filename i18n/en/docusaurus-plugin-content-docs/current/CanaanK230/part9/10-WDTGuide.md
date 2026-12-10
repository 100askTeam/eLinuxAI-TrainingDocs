---
sidebar_position: 10
---
# Watchdog timer (WDT)

## 1. Objective {#1实验目的}

Learn how to reposition the dog.

## 2. How it works {#2实验原理}

Watchdog Timer (WDT) is a type of time-based security. **Prevents program deadlock or deadlock** The main function of the hardware timer is to **Automatically restart equipment in case of system anomalies, thus restoring normal operation** The system is designed to ensure stability and reliability.

□ In embedded systems or single-chip operations, sometimes due to various reasons (such as logical errors in the program, electromagnetic interference, memory leaks, etc.), the main program gets stuck in a dead loop or deadlock and cannot continue executing.

The role of the guard dog is to **Automatically restore the system in case of failure**！



## 3. Code walkthrough {#3代码解析}

### Import the module {#导入模块}

```
from machine import WDT # Import WDT (Watchdog Timer) module
import time
from machine import Pin # Module for importing control GPIO pins
```

`WDT`: Watchdog timer

`Pin`: Control GPIO pins, e.g. LED on or off

`time`: for delay control



### Creating an object {#创建对象}

```
wdt = WDT(1, 3) # Creates a watchdog object numbered 1 with a timeout of 3 seconds
```

Create a new account **Watchdog Timer** Subject.

`1` Indicates that WDT1 (number) is used, `3` It is a very good book.

If the dog is not fed for more than 3 seconds, the system will restart.

### Create a control light {#创建控制灯}

```
led = Pin(33, Pin.OUT) # Create an object to control the GPIO33 pin, set to output mode
```

### Feeding Dog Operation {#喂狗操作}

```
for i in range(3):
    time.sleep(1)         # 1 second delay
    led.value(1)          # Light up the LED light
    print(i)              # Number of print cycles
    wdt.feed()            # Hey, dog, reset the watchdog timer.
    time.sleep(0.5)       # Wait 0.5 seconds.
    led.value(0)          # Turn off the LED light
```

This. `for` Cycle simulation **Feeding dogs during normal operation** Three times in total:

- Per cycle:
  - LED lights up after 1 second delay
  - Feed dog once (system is normal)
  - Wait 0.5 seconds and turn off LED

Each time the dog is fed, the LED lights up once and then turns off, indicating a "heartbeat".

### Simulator exception {#模拟程序异常}

```
while True:
    time.sleep(0.01) # Master program is empty, no dogs.
```

- The program enters a **Infinite loop** The program is simulated to "crash" or to an anomalous state.
- At this time **No more dogs.** The watchdog timer will be in three seconds. **Timeout triggers system restart**。



## 4. Example code {#4示例代码}

```
'''
本程序遵循GPL V3协议, 请遵循协议
实验平台: DshanPI CanMV
开发板文档站点	: https://eai.100ask.net/
百问网学习平台   : https://www.100ask.net
百问网官方B站    : https://space.bilibili.com/275908810
百问网官方淘宝   : https://100ask.taobao.com
'''
from machine import WDT, Pin, FPIOA  # Import the module
import time

# Map GPIO33 to regular GPIO functionality
fpioa = FPIOA()
fpioa.set_function(33, FPIOA.GPIO33)

# Initialized LED pin for output
led = Pin(33, Pin.OUT)

# Build a guard dog object, number one, timeout 3 seconds.
wdt = WDT(1, 3)

# Feed dog every second, 3 times
for i in range(3):
    time.sleep(1)
    print("喂狗次数:", i + 1)

    # LED lights up
    led.value(1)
    wdt.feed()  # Dog!
    time.sleep(0.5)  # LED light 0.5 seconds
    led.value(0)  # Off LED

# Stop feeding the dog, the system will automatically reset in three seconds.
while True:
    time.sleep(0.5)
```

## 5. Expected results {#5实验结果}

Run the sample code in the CanMV IDE, and each time the dog is fed, the control lights flash, and the simulated system eventually crashes and restarts.

![image-20250421190834498](../../../../../../docs/CanaanK230/part9/${images}/image-20250421190834498.png)

