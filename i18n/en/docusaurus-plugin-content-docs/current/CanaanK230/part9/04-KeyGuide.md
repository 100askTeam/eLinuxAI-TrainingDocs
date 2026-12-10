---
sidebar_position: 4
exclude_boards: [AIMaix]
---
# Push buttons

## 1. Objective {#1实验目的}

Through this experiment, the following skills are acquired:

- Understanding the role and use of FPIOA
- Master the configuration of GPIO pin inputs and outputs
- Control of LED light on and off with two buttons



## 2. Principle analysis {#2原理解析}

The pin functionality of the K230 is configured through the FPIOA (Flexible External Input Output Array) module, which allows users to map any physical pin to the required functions, such as GPIO input/output, UART, PWM, etc.

In this experiment:

- Using FPIOA, pin 52 is set to GPIO output and LED is connected;
- Pins 46 and 47 are set to GPIO inputs using FPIOA, connecting two buttons;
- Press GPIO46 and LED will light;
- Press GPIO47 and turn off the LED.

We can see the GPIO connected to the two keys by looking at the circuit diagram.

![image-20250421164937567](../../../../../../docs/CanaanK230/part9/${images}/image-20250421164937567.png)

Key position on hardware:

![image-20250421165122519](../../../../../../docs/CanaanK230/part9/${images}/image-20250421165122519.png)

## 3. Code walkthrough {#3代码解析}

```
from machine import Pin, FPIOA
```

- from `machine` Importing in the module `Pin` and `FPIOA` Class.

- `Pin` Operates GPIO pins (set inputs, outputs, read parity)
- `FPIOA` Used to map physical pins to different functions (e.g., GPIO, UART, PWM, etc.)



```
import time
```

Imports `time` Modules for delay (e.g., preventing key shake)



```
fpioa = FPIOA()
```

 Create a new account `FPIOA` The example object, used to configure pin mapping relationships.



```
fpioa.set_function(33, FPIOA.GPIO33)
```

The physical pin **No. 33** Map as **GPIO33** Function. This pin will serve as an output for controlling the LED.



```
fpioa.set_function(46, FPIOA.GPIO46)
```

The physical pin **No. 46** Map as **GPIO46** We use it as a "light button" input.



```
fpioa.set_function(47, FPIOA.GPIO47)
```

The physical pin **No. 47** Map as **GPIO47** The "off" button is used to turn off the power.



```
led = Pin(52, Pin.OUT)
```

Creation `led` Object, bound to GPIO52 and set to **Output mode** This pin is connected to the LED and is used to control the on/off.



```
btn_on = Pin(46, Pin.IN, Pin.PULL_UP)
```

 Creation `btn_on` Button object, connected to GPIO46, as **Input mode** And open it. **Up-pull resistor** When the button is pressed, the level changes to `0`(Low level)



```
btn_off = Pin(47, Pin.IN, Pin.PULL_UP)
```

Creation `btn_off` Button object, connected to GPIO47, also for input and enables pull up. Press is also low level, release is high level



Enters an infinite loop for continuous monitoring of button status.

```
while True:
	#Judgment: If the power button is pressed (read to low level)
    if btn_on.value() == 0:  # Press GPIO46, light up.
    	#Delay 10ms, do a ** shake-reduction treatment ** to prevent incorrect triggering
        time.sleep_ms(10)
        #Confirm again that the key is still pressed, and make sure that the shake is not misjudged
        if btn_on.value() == 0:
            led.value(1) # LED lights up (set GPIO52 to high level)
            print("灯亮")
            while btn_on.value() == 0: # Wait for the user to release the button to avoid multiple triggers of a key
                pass

    if btn_off.value() == 0:  # Press GPIO47, turn off the light.
        time.sleep_ms(10)
        if btn_off.value() == 0:
            led.value(0)
            print("灯灭")
            while btn_off.value() == 0:
                pass
```

 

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
from machine import Pin, FPIOA
import time

# Initializing FPIOA and mapping functionality
fpioa = FPIOA()
fpioa.set_function(33, FPIOA.GPIO33)  # LED connected to GPIO33
fpioa.set_function(46, FPIOA.GPIO46)  # Key 1 (light)
fpioa.set_function(47, FPIOA.GPIO47)  # Key 2 (off)

# Initialization equipment
led = Pin(33, Pin.OUT)                    # LED output control
btn_on = Pin(46, Pin.IN, Pin.PULL_UP)     # On/Off button (GPIO46)
btn_off = Pin(47, Pin.IN, Pin.PULL_UP)    # Power off switch (GPIO47)

while True:
    if btn_on.value() == 0:  # Press GPIO46, light up.
        time.sleep_ms(10)
        if btn_on.value() == 0:
            led.value(1)
            print("灯亮")
            while btn_on.value() == 0:
                pass

    if btn_off.value() == 0:  # Press GPIO47, turn off the light.
        time.sleep_ms(10)
        if btn_off.value() == 0:
            led.value(0)
            print("灯灭")
            while btn_off.value() == 0:
                pass
```



## 4. Expected results {#4实验结果}

Run the example code in CanMV IDE K230 after connecting the development board:

![image-20250421170006048](../../../../../../docs/CanaanK230/part9/${images}/image-20250421170006048.png)

After the operation is complete, pressing Key1 will turn off the LED slow flash, and pressing Key2 will turn on the LED slow flash.