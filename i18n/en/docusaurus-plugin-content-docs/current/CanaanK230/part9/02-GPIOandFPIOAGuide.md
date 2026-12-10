---
sidebar_position: 2
exclude_boards: [AIMaix]
---
#  GPIO and FPIOA

Difference between GPIO and FPIOA:

|              | GPIO             | FPIOA                           |
| ------------ | ---------------- | ------------------------------- |
| Function         | Direct control of high and low voltage levels | Dynamic mapping pins to functions              |
| Using the chip     | All MCUs Universal    | Mainly used for K210                   |
| Role         | Input Output Signal     | Map UART, PWM, SPI, I2C and more |
| Whether fixed function | Fixed             | Configurable                          |



## 1.GPIO

**GPIO Input/Output**
 Translation: universal input output pin

It's... **One of the most common interfaces for external communication of microcontrollers** It can be used to receive external input signals (such as buttons) or output signals (control LEDs, buzzers, etc.).

GPIO Features:

- Yes, I can. **Set as input or output**
- Input mode: reading level (high/low)
- Output mode: set level (high/low)
- Control peripherals, detect switches, communicate



## 2. FPIOA

**FPIOA Full name: Field Program IO Array**
 Translation: Field Programmable IO Array

This is a feature unique to K210 chips (such as MAIXDUINO, Sipeed) that other general MCUs do not have.

FPIOA is like a **Multi-functional router** You can put a fixed one. **Physical pin** Map (binding) to different functions, for example:

- UART
- SPI (Bus)
- GPIO
- PWM (pulse width modulation)
- I2C
- Functional interfaces for microphone, camera, etc.

FPIOA means:

> A K230 pin is not a fixed function, but is "dynamically configured" by you!



## 3. Expansion pins of the development board {#3开发板的拓展引脚}

![image-20250421160706331](../../../../../../docs/CanaanK230/part9/${images}/image-20250421160706331.png)

The GPIO levels at the pins are 3.3V, and these can also be reused for IIC, SPI, PWM, PDM, IIS and other functions.