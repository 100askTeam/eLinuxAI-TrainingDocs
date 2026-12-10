---
sidebar_position: 3

boards: [AIMaix]
---
# Light an LED with GPIO

In this article, we will learn how to light an LED with MicroPython control GPIO pins through a simple example.



## 1. Hardware circuits {#1硬件电路}

1.  The positive pole (long foot) of the LED is connected to a GPIO pin on the development board (e.g. GPIO33)
2. Negative pole (short foot) of the LED grounded by resistor (GND)

We can see by looking at the circuit board diagram, we know:

![image-20260604185750697](../../../../../../docs/CanaanK230/part9/images/image-20260604185750697.png)

LEDs in the development board:
![image-20260604190023996](../../../../../../docs/CanaanK230/part9/images/image-20260604190023996.png)

When GPIO5, GPIO13, GPIO12, GPIO33, GPIO2, GPIO28, GPIO26 are high, the LEDs in the red box above will light.

## 2. Experimental analysis {#2实验解析}

   FPIOA is a feature of the K230 that allows you to dynamically configure a physical pin to one of the many functions such as UART, I2C, SPI, PWM, GPIO, etc. Each pin can only be mapped to one function at a time, but the user can freely choose how it is mapped.

This means that you can:

- The UART is the TX/RX Map to any pin you want;
- Map the PWM output to the pins near the motor;
- Or, as in the example in this article, map a GPIO function to a specified pin to turn on a light.

### Import the module {#导入模块}

```python
from machine import FPIOA, Pin
import time
```
- `FPIOA` The functional mapping of the pins on the chip can be used to map the physical pins to GPIO, UART, I2C, etc.
- `Pin`: Controls the direction, output value, pull up/down, etc. of a specific GPIO pin.
- `time`: Provides a delay function (e.g. `sleep_ms()`）。

---

### Constructive function {#构造函数}

```python
fpioa = FPIOA()
```
- Instance one `FPIOA` The object, which is then used to set the pin function.

---

### Pin Setting Function (Multiple Pins) {#设置引脚功能多个引脚}

```python
io_pins = [2, 5, 12, 13, 26, 28, 33]
for pin_num in io_pins:
    gpio_func = getattr(FPIOA, f'GPIO{pin_num}')
    fpioa.set_function(pin_num, gpio_func)
```
- `io_pins`: Defines the list of physical pins to be controlled (in order from left to right).
- `getattr(FPIOA, f'GPIO{pin_num}')`: Dynamic Acquisition `FPIOA.GPIO2`、`FPIOA.GPIO5` Equal constant.
- `fpioa.set_function(pin_num, gpio_func)` Map each physical pin to the corresponding GPIO function.

---

### Instancing Pin objects for controlling LEDs (multiple) {#实例化-pin-对象用于控制-led多个}

```python
led_pins = []
for pin_num in io_pins:
    pin = Pin(pin_num, Pin.OUT, pull=Pin.PULL_NONE, drive=7)
    pin.value(1)      # Initial shutdown (low level light assumption)
    led_pins.append(pin)
```
- `Pin(pin_num, Pin.OUT, pull=Pin.PULL_NONE, drive=7)`：
  - Set the mapped pin as the output mode.
  - `pull=Pin.PULL_NONE` No internal pull-up or pull-down.
  - `drive=7`: Maximum drive current.
- `pin.value(1)`: Initial output high level, LED off (assuming low level is lit).
- `led_pins.append(pin)`: Save each pin object for subsequent loop control.

---

### Control PIN (flow lamp effect) {#控制-pin流水灯效果}

```python
while True:
    for pin in led_pins:
        pin.value(0)      # Output low level, light current LED
        time.sleep_ms(300)  # Keep on light 300ms
        pin.value(1)      # Output high level, turn off current LED
        time.sleep_ms(100)  # Wait 100ms after switching off, then switch on the next one
```
- `pin.value(0)`: Output low level → LED light (assuming low level is effective).
- `pin.value(1)`: Output high level → turn off the LED.
- `time.sleep_ms(300)`: Delay 300 ms.
- `time.sleep_ms(100)`: Delay of 100 ms to create a visible interval between the lighting of neighbouring LEDs.
- Infinite cycles of light and dark from left to right create a flowing lamp effect.

## 3. Example code {#3示例代码}

```
'''
本程序遵循 GPL V3 协议，请遵循协议
实验平台: DshanPI CanMV
开发板文档站点: https://eai.100ask.net/
百问网学习平台: https://www.100ask.net
百问网官方B站: https://space.bilibili.com/275908810
百问网官方淘宝: https://100ask.taobao.com
'''
from machine import FPIOA, Pin
import time

# FPIOA instance
fpioa = FPIOA()

# List of physical pins to be controlled (order from left to right)
io_pins = [5, 13, 12, 33, 2, 28, 26]

# Stores Pin objects for each pin
led_pins = []

# Configure each physical pin for the corresponding GPIO function (e.g. physical pin 2 -> GPIO2)
for pin_num in io_pins:
    # Dynamically acquire GPIO function constants, such as FPIOA.GPIO2
    gpio_func = getattr(FPIOA, f'GPIO{pin_num}')
    fpioa.set_function(pin_num, gpio_func)
    # Create Pin object, output mode, initial high level (LED off, assume low level on)
    pin = Pin(pin_num, Pin.OUT, pull=Pin.PULL_NONE, drive=7)
    pin.value(1)   # Initial extinction
    led_pins.append(pin)

# Main circuit: each LED is lit from left to right
while True:
    for pin in led_pins:
        pin.value(0)      # Lights up the current LED
        time.sleep_ms(300) # Light up 300 ms
        pin.value(1)      # Turn off current LED
        time.sleep_ms(100) # Wait a moment after it goes out, then turn on the next one.
```



## 4. Operational results {#4运行结果}

Run the example code in CanMV IDE K230 after connecting the development board:

![image-20260605091730846](../../../../../../docs/CanaanK230/part9/images/image-20260605091730846.png)

After successful operation, the LEDs on the board will light up in the following sequence:

![image-20260604190023996](../../../../../../docs/CanaanK230/part9/images/image-20260604190023996.png)



## 5. Conclusion {#5总结}

- using **FPIOA** Map physical pins to GPIO functionality.
- Use **Pin** The object is set to output mode.
- Low level/high level outputs are sequentially output in the loop, with LEDs being lit in sequence in combination with a delay.