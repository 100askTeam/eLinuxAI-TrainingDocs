---
sidebar_position: 3
exclude_boards: [AIMaix]
---
# Light an LED with GPIO

In this article, we will learn how to light an LED with MicroPython control GPIO pins through a simple example.



## 1. Hardware circuits {#1硬件电路}

1.  The positive pole (long foot) of the LED is connected to a GPIO pin on the development board (e.g. GPIO33)
2. Negative pole (short foot) of the LED grounded by resistor (GND)

We can see by looking at the circuit board diagram, we know:

![image-20250421161147410](../../../../../../docs/CanaanK230/part9/${images}/image-20250421161147410.png)

Position of the slow flash LED on the development board:
![image-20250421161237626](../../../../../../docs/CanaanK230/part9/${images}/image-20250421161237626.png)

When GPIO33 is at high level, the slow flashing light will be lit.

## 2. Experimental analysis {#2实验解析}

FPIOA is a feature of the K230 that allows you to dynamically configure a physical pin to one of the many functions such as UART, I2C, SPI, PWM, GPIO, etc. Each pin can only be mapped to one function at a time, but the user can freely choose how it is mapped.

This means that you can:

- The UART is the TX/RX Map to any pin you want;
- Map the PWM output to the pins near the motor;
- Or, as in the example in this article, map a GPIO function to a specified pin to turn on a light.

### Import the module {#导入模块}

```
from machine import FPIOA, Pin
import time
```

### Constructive function {#构造函数}

```
fpioa = FPIOA()
```

### Set pin function {#设置引脚功能}

```
fpioa.set_function(33, FPIOA.GPIO33)
```

### Exempt Pin33 for controlling LEDs {#实例化pin33用于控制led}

```
pin = Pin(33, Pin.OUT, pull=Pin.PULL_NONE, drive=7)
```

### Control PIN {#控制pin}

```
#Output low level
pin.value(0)
#Output high level
pin.value(1)
```

## 3. Example code {#3示例代码}

```
'''
本程序遵循GPL V3协议, 请遵循协议
实验平台: DshanPI CanMV
开发板文档站点	: https://eai.100ask.net/
百问网学习平台   : https://www.100ask.net
百问网官方B站    : https://space.bilibili.com/275908810
百问网官方淘宝   : https://100ask.taobao.com
'''
from machine import FPIOA, Pin
import time

# FPIOA instance
fpioa = FPIOA()
# Set Pin33 to GPIO33
fpioa.set_function(33, FPIOA.GPIO33)

# Pin33 instanced for output
pin = Pin(33, Pin.OUT, pull=Pin.PULL_NONE, drive=7)

while True:
    pin.value(0)   # Turns on the currently selected LED
    time.sleep(0.5)  # Wait 0.5 seconds.
    pin.value(1)  # Turn off the currently selected LED
    time.sleep(0.5)  # Wait 0.5 seconds from machine import Pin
```



## 4. Operational results {#4运行结果}

Run the example code in CanMV IDE K230 after connecting the development board:

![image-20250421163347494](../../../../../../docs/CanaanK230/part9/${images}/image-20250421163347494.png)

After successful operation, the slow flashing light on the board will be visible:

![image-20250421163738950](../../../../../../docs/CanaanK230/part9/${images}/image-20250421163738950.png)