---
sidebar_position: 7
boards: [AIMaix]
---
# Timers

♫ In embedded development, **Timer** It is a very common tool, often used for cyclical tasks, delayed execution, hardware control and other functions. MicroPython provides `machine.Timer` The class allows us to quickly implement time-control logic in a software way.

This example shows how to use `Timer` Implement single and cycle scheduled tasks.

## 1. Objective {#1实验目的}

Learn to use the timer.

## 2. How it works {#2实验原理}

**Timer** A timer is a hardware module inside a microcontroller that counts clock pulses and performs certain tasks at a specified time interval. **Delay, recurring task, interrupt trigger** The basis of the functions.

Timers not only "count the time", but can also be used to measure pulse width, frequency, capture external events, etc.

| Model                     | Description                                           |
| ------------------------ | ---------------------------------------------- |
| **One-shot** | The timer runs only once and stops when the time is reached.             |
| **Periodic mode** | The timer restarts whenever the set time is reached, continuously triggering events. |



## 3. Code walkthrough {#3代码解析}

###  Import the module {#导入模块}

```
from machine import Timer
import time
```

`Timer` Time-based, located at `machine` In the module.

`time` Module used for blocking delay.

### Creating a Timer Object {#创建定时器对象}

```
tim = Timer(-1)
```

Creates a software timer. Parameters `-1` This is a good thing. **Software timer** The CPU is the main processor.

If a hardware timer is used (supported by some chips), numbers such as 0, 1, and 2 can be passed.

### Single mode timer {#单次模式定时器}

```
tim.init(period=100, mode=Timer.ONE_SHOT, callback=lambda t:print(1))
```

`period=100` Indicates triggered after 100 milliseconds.

`mode=Timer.ONE_SHOT` Indicates single execution.

`callback=lambda t:print(1)` The callback function called when triggered, here prints the number 1.

```
time.sleep(0.2)
```

The program is paused for 0.2 seconds (200ms) to ensure that we can see the timer printout.

### Cycle Mode Timer {#周期模式定时器}

```
tim.init(freq=1, mode=Timer.PERIODIC, callback=lambda t:print(2))
```

`freq=1` Denotes a triggered one time per second (1Hz).

`mode=Timer.PERIODIC` Indicates cyclical execution.

Callback function prints the number 2.

```
time.sleep(2)
```

Let the program run for 2 seconds to observe the timer print 2 (prints 2 times).

### Stop and release the timer {#停止并释放定时器}

```
tim.deinit()
```

Shut down timers to free up resources and avoid system resource consumption or unexpected triggers.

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
from machine import Timer
import time

# Instance a soft timer
tim = Timer(-1)
# Initialization timer for single mode, cycle 100ms
tim.init(period=100, mode=Timer.ONE_SHOT, callback=lambda t:print(1))
time.sleep(0.2)
# Initialization timer in cycle mode, frequency 1Hz
tim.init(freq=1, mode=Timer.PERIODIC, callback=lambda t:print(2))
time.sleep(2)
# Freeing up timer resources
tim.deinit()
```



## 5. Expected results {#5实验结果}

Run the example code in CanMV IDE K230 after connecting the development board:

![image-20250421174050064](../../../../../../docs/CanaanK230/part9/${images}/image-20250421174050064.png)

After the run is completed, output is 1 and 2. The first "1" comes from the single timer after 100ms.



## 6. Control LED timer sample code {#6控制led的定时器示例代码}

```
'''
  Copyright (C) 2008-2023 深圳百问网科技有限公司
  All rights reserved

 免责声明: 百问网编写的程序, 用于商业用途请遵循GPL许可, 百问网不承担任何后果！

 本程序遵循GPL V3协议, 请遵循协议
 百问网学习平台   : https://www.100ask.net
 百问网交流社区   : https://forums.100ask.net
 百问网官方B站    : https://space.bilibili.com/275908810
 本程序所用开发板 : DshanPI-CanMV开发板
 开发板文档站点	： https://eai.100ask.net/
 百问网官方淘宝   : https://100ask.taobao.com
 联系我们(E-mail) : weidongshan@100ask.net
'''
from machine import Pin, FPIOA, Timer
import time

# ========== FPIOA Mapping ==========
fpioa = FPIOA()

# List of LED pins to be controlled (physical pin number)
io_pins = [5, 13, 12, 33, 2, 28, 26]

# Map each physical pin to the same number GPIO function
for pin_num in io_pins:
    gpio_func = getattr(FPIOA, f'GPIO{pin_num}')
    fpioa.set_function(pin_num, gpio_func)

# ========== Initialized LED pins for output mode ==========
leds = []
for pin_num in io_pins:
    led = Pin(pin_num, Pin.OUT, pull=Pin.PULL_NONE, drive=7)
    led.value(0)      # Initial off (assume low level light, change to 0 if high level light)
    leds.append(led)

# ========== Timer callback function: turn on all LEDs ==========
def turn_on_all_leds(t):
    for led in leds:
        led.value(1)      # Light LED (depending on the actual circuit, it may be 0 or 1, here assuming high level light)
    print("所有 LED 已点亮（定时器触发）")

# ========== Create a timer and set it to single mode ==========
tim = Timer(-1)               # Create a software timer
tim.init(period=1000, mode=Timer.ONE_SHOT, callback=turn_on_all_leds)   # Delay 1000ms after light up

print("定时器已启动，1 秒后将点亮所有 LED...")

# ========== Main thread: keep running for a while, then stop the timer ==========
time.sleep(2)                 # Wait for the timer to complete
tim.deinit()                  # Stop timer (optional)
print("定时器已释放，LED 保持点亮状态")

```

