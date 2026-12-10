---
sidebar_position: 5
---
# Real-time clock (RTC)

## 1. Objective {#1实验目的}

In embedded systems, **Real-Time Clock (RTC)** It can maintain time information after the system power is cut off (if battery is fitted) and can provide accurate time information while the system is running.

This tutorial will teach you how to use the MicroPython `machine.RTC` For example:

- Get the current system time
- Set custom time
- Printing the current time in real time

## 2. How it works {#2实验原理}

The RTC module is equipped with a crystal driven **High precision timer circuit** The RTC registers are used to store time information, such as year, month, day, hour, minute, second, etc., and to update the internal time data (e.g., year, month, day, hour, minute, second) by periodically counting. **K230** The RTC uses the same protocol as the ADC. **1.8V Power supply network** That means that **Once the board is completely powered off, the RTC stops running and the time is interrupted.**。



## 3. Code walkthrough {#3代码解析}

### Initialization {#初始化}

```
rtc = RTC()
print(rtc.datetime())
```

`RTC()` Create an RTC instance

`rtc.datetime()` Gets the date and time of the current RTC, returning a subset in the format:

> (year, month, day, week, hour, minute, second, millisecond)



### Set the current time {#设置当前时间}

```
rtc.init((2025, 4, 28, 2, 23, 59, 0, 0))
```

Time set to: Tuesday, April 28, 2025 23:59:00

Note: Weeks start at 0, `0=星期一`，`1=星期二` and so on.



### Printing the current time in real time {#实时打印当前时间}

```
while True:
    print(rtc.datetime())
    time.sleep(1)
```

Constantly retrieves and prints the current RTC time, updated once per second.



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
from machine import RTC
import time

# Instantiated RTC
rtc = RTC()
# Get current time
print(rtc.datetime())
# Set the current time
rtc.init((2025,4,28,2,23,59,0,0))

while True:

    print(rtc.datetime()) #Printing time

    time.sleep(1) #1 second delay
```



## 5. Expected results {#5实验结果}

Run the example code in CanMV IDE K230 after connecting the development board:

![image-20250421171736752](../../../../../../docs/CanaanK230/part9/${images}/image-20250421171736752.png)

The experimental results will be printed on the serial terminal in the RTC time information:

![image-20250421171810061](../../../../../../docs/CanaanK230/part9/${images}/image-20250421171810061.png)

Since the development board does not support battery backup, the time will be reset after power failure.