---
sidebar_position: 10
exclude_boards: [AIMaix]
---
# Control a servo with PWM

## 1. Objective {#1实验目的}

This example program is done by using the PWM function on the K230 development board to control a standard 180 degree servo. **Rotation back and forth** The steering wheel will gradually turn from -90° to +90° and then return to -90° in the opposite order, forming a complete "go-back" loop.

This subsection is implemented on the experimental SG90 wheel, before starting please read the wiring instructions, as shown in the following figure,

- Connect the VCC of the servo to the 5V of the extension pin of the development board;
- Connecting the GND of the servo to the GND of the extension pin of the development board;
- The PWM signal line of the servo is connected to the extension pins of the development board with the IO42;

![image-20250422102022474](../../../../../../docs/CanaanK230/part9/${images}/image-20250422102022474.png)

## 2. How it works {#2实验原理}

**PWM is a technology that uses a "switch-on" pulse signal to simulate an "analog signal".**

It's at the core of rapidly switching circuits, by controlling **High level duration** The output power is adjusted.

![image-20250422101152392](../../../../../../docs/CanaanK230/part9/${images}/image-20250422101152392.png)

**Period (T)**: time of high and low level change

**Duty Cycle**: percentage of high levels over the entire cycle

For example:

| Vacancy ratio | High level duration | Analog output effect (assuming 5V) |
| ------ | -------------- | ---------------------- |
| 0%     | 0ms            | 0V                     |
| 50%    | T/2            | 2.5V (average voltage)       |
| 100%   | T              | 5V                     |

**Role and application of PWM:**

1. **servo control**

- Standard servo works in **50Hz (20ms cycle)**
- PWM high-level width control servo angle:
  - 0.5ms（2.5%） → -90°
  - 1.5ms（7.5%） → 0°
  - 2.5ms（12.5%）→ +90°

2. **Electric motor speed adjustment**: Controlling the speed of the DC motor, the greater the PWM gap ratio, the faster the motor turns.

3. **LED dimming**: Controls brightness: higher than space occupied → brighter, lower than space occupied → darker

4. **Audio output**: Simple sound signals can be generated with PWM.

## 3. Code walkthrough {#3代码解析}

### Import the module {#导入模块}

```
from machine import Pin, PWM
from machine import FPIOA
import time
```

### Pin function configuration {#引脚功能配置}

```
fpioa = FPIOA()
fpioa.set_function(42, FPIOA.PWM0)
```

Use `FPIOA` Map the physical pin IO42 to `PWM0` The function, the control signal output of the servo is sent from this pin.



### PWM initialization {#pwm-初始化}

```
S1 = PWM(0, 50, duty=0, enable=True)
```

`PWM(0, 50)`: Select PWM channel 0, frequency 50Hz (control frequency of standard servo).

`duty=0`: Initialization gap ratio is 0 (no valid signals are sent by default).

`enable=True`: Enables the PWM channel.

### Steering wheel angle control function {#舵机角度控制函数}

```
def Servo(servo, angle):
    duty = (angle + 90) / 180 * 10 + 2.5
    servo.duty(duty)
```

The control signal of the servo is a PWM pulse, **Different occupancy ratios** This function converts the input angle (-90° to +90°) into a space ratio (about 2.5% to 12.5%):

- -90° → 2.5% of space
- 0° → 7.5% of the space
- +90° → 12.5% of space



### Control wheel reverse rotation {#控制舵机往复旋转}

```
angles_forward = [-90, -45, 0, 45, 90]
angles_backward = [45, 0, -45, -90]

while True:
    for angle in angles_forward:
        Servo(S1, angle)
        time.sleep(0.5)

    for angle in angles_backward:
        Servo(S1, angle)
        time.sleep(0.5)
```

- Cycle 1: Steering wheel turns to -90 → -45 → 0 → 45 → 90
- Second cycle: the servo returns from 45 to -90, forming a "reset"

Pause for 0.5 seconds between each step to make the movement look smooth and natural.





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
from machine import Pin, PWM
from machine import FPIOA
import time

# Configuration pin 42 for PWM0 function
fpioa = FPIOA()
fpioa.set_function(42, FPIOA.PWM0)

# Initialized servo PWM object (PWM channel 0, frequency 50Hz)
S1 = PWM(0, freq=50, duty=0)

def Servo(servo, angle):
    '''
    舵机角度控制函数
    角度范围：-90 到 90
    对应 PWM 占空比范围：2.5% ~ 12.5%
    '''
    duty =int((angle + 90) / 180 * 10 + 2.5)  # Map angle to duty space ratio
    servo.duty(duty)

# Define the rotation angle sequence: first move to 90, then gradually move back to -90
angles_forward = [-90, -45, 0, 45, 90]
angles_backward = [45, 0, -45, -90]

while True:
    # Clockwise rotation
    for angle in angles_forward:
        Servo(S1, angle)
        time.sleep(0.5)

    # Back to the start position
    for angle in angles_backward:
        Servo(S1, angle)
        time.sleep(0.5)
```



## 5. Expected results {#5实验结果}

Control a standard 180 degree SG90 servo **Rotation back and forth**。

![image-20250422103125113](../../../../../../docs/CanaanK230/part9/${images}/image-20250422103125113.png)