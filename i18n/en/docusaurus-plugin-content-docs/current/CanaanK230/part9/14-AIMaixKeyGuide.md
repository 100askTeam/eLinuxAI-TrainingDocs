---
sidebar_position: 4

boards: [AIMaix]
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

![image-20260605093755373](../../../../../../docs/CanaanK230/part9/images/image-20260605093755373.png)

Key position on hardware:

![image-20260605094242470](../../../../../../docs/CanaanK230/part9/images/image-20260605094242470.png)

## 3. Code walkthrough {#3代码解析}

```python
from machine import Pin, FPIOA
```
- from `machine` Importing in the module `Pin` and `FPIOA` Class.
- `Pin` Operates GPIO pins (set inputs, outputs, read parity)
- `FPIOA` Used to map physical pins to different functions (e.g., GPIO, UART, PWM, etc.)

```python
import time
```
- Imports `time` Modules for delay (e.g., to reduce vibrations or avoid over-speeding of the main cycle)

```python
fpioa = FPIOA()
```
- Create a new account `FPIOA` The example object, used to configure pin mapping relationships.

### Set LED pin function (multiple) {#设置-led-引脚功能多个}
```python
io_pins = [5, 13, 12, 33, 2, 28, 26]
for pin_num in io_pins:
    gpio_func = getattr(FPIOA, f'GPIO{pin_num}')
    fpioa.set_function(pin_num, gpio_func)
```
- Define the list of physical pins used by LEDs `io_pins`。
- Pass through each pin number, through `getattr` Dynamically acquire the corresponding GPIO function constant (e.g. `FPIOA.GPIO5`）。
- Call `fpioa.set_function()` Map the physical pin to the GPIO function of the same number.

### Set key pin function (multiple) {#设置按键引脚功能多个}
```python
key_pins = [14, 18, 29, 27]
for pin_num in key_pins:
    gpio_func = getattr(FPIOA, f'GPIO{pin_num}')
    fpioa.set_function(pin_num, gpio_func)
```
- Define the list of physical pins used by the key `key_pins`。
- Similarly, each key pin is mapped to the corresponding GPIO function.

### Instancing LED objects (multiple) {#实例化-led-对象多个}
```python
leds = []
for pin_num in io_pins:
    led = Pin(pin_num, Pin.OUT, pull=Pin.PULL_NONE, drive=7)
    led.value(1)      # Initial shutdown (high level shutdown, assuming low level light)
    leds.append(led)
```
- Create an empty list `leds` Store LED objects.
- LED pin number:
  - Creation `Pin` Objective, set to **Output mode**（`Pin.OUT`(Not up and down)`Pin.PULL_NONE`(driving capacity) `7`(Maximum).
  - Initial output high level `1`(off), as it is assumed that the LED is low-level.
  - Add an object to `leds` List.

### Instancing keystroke objects (multiple) {#实例化按键对象多个}
```python
keys = []
for pin_num in key_pins:
    key = Pin(pin_num, Pin.IN, Pin.PULL_UP)
    keys.append(key)
```
- Create an empty list `keys` Store key objects.
- Key pin number:
  - Creation `Pin` Objective, set to **Input mode**（`Pin.IN`(1) The following paragraphs apply: **Up-pull resistor**（`Pin.PULL_UP`）。
  - The value is 1. `1` The value of the index is 1. `0`(Because the other end of the key is grounded).
  - Add an object to `keys` List.

### Main loop: Continuously monitors the key and controls the LED {#主循环持续监测按键并控制-led}
```python
while True:
    any_pressed = False
    for key in keys:
        if key.value() == 0:   # Detects to press (low level)
            any_pressed = True
            break

    if any_pressed:
        # All LEDs are lit (output low level)
        for led in leds:
            led.value(0)
        print("所有 LED 点亮")
    else:
        # Turn off all LEDs (output high level)
        for led in leds:
            led.value(1)
        print("所有 LED 熄灭")

    time.sleep_ms(50)   # Delay 50ms to reduce shake and avoid printing too fast
```
- **Infinite loop** The key is the same as the key.
- Go through all keystroke objects, call `key.value()` Read level:
  - If any key reads `0`(press down) then set `any_pressed = True` and jump out of the detection loop.
- Based on `any_pressed` Determine LED behavior:
  - **True**(key-pressed): cross-country `leds` And each LED outputs **Low level `0`**(Lights up)
  - **False**(All keys released): `leds` And each LED outputs **High level `1`**(Extinction).
- Print status information (optional).
- `time.sleep_ms(50)` The delay of 50 milliseconds provides a simple shake-absorbing effect while avoiding serial print-outs.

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

# ========== Initializing FPIOA and mapping functionality ==========
fpioa = FPIOA()

# List of LED pins to be controlled (physical pin number -> map to GPIO with the same number)
io_pins = [5, 13, 12, 33, 2, 28, 26]
for pin_num in io_pins:
    gpio_func = getattr(FPIOA, f'GPIO{pin_num}')
    fpioa.set_function(pin_num, gpio_func)

# Key pin mapping (physical pin -> GPIO)
key_pins = [14, 18, 29, 27]
for pin_num in key_pins:
    gpio_func = getattr(FPIOA, f'GPIO{pin_num}')
    fpioa.set_function(pin_num, gpio_func)

# ========== == sync, corrected by elderman == @elder_man
# Initialize all LEDs for output, default high level (off, assume low level on)
leds = []
for pin_num in io_pins:
    led = Pin(pin_num, Pin.OUT, pull=Pin.PULL_NONE, drive=7)
    led.value(1)      # Initial extinction (high level)
    leds.append(led)

# Initialization key: pull input up, press to read 0, release to 1
keys = []
for pin_num in key_pins:
    key = Pin(pin_num, Pin.IN, Pin.PULL_UP)
    keys.append(key)

# ========== ♪ Main cycle ♪
while True:
    # Checks whether any key has been pressed (value 0)
    any_pressed = False
    for key in keys:
        if key.value() == 0:
            any_pressed = True
            break

    # Control of all LEDs according to key status
    if any_pressed:
        # Press any key → Turn on all LEDs (low level)
        for led in leds:
            led.value(0)   # Modification point: lighted to 0 (low level)
        print("所有 LED 点亮")
    else:
        # All keys released → Turn off all LEDs (high level)
        for led in leds:
            led.value(1)   # Modification point: off to 1 (high level)
        print("所有 LED 熄灭")

    # Delay-reduction to avoid printing too fast
    time.sleep_ms(50)
```



## 4. Expected results {#4实验结果}

Run the example code in CanMV IDE K230 after connecting the development board:

![image-20260605094540799](../../../../../../docs/CanaanK230/part9/images/image-20260605094540799.png)

After the operation is complete, pressKey1/Key2/Key3/Key4The LED light will be lit, and releasing any key will turn the LED on.