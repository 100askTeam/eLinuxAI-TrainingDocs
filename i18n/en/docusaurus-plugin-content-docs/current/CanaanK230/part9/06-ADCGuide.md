---
sidebar_position: 6
---
# Analog-to-digital converter (ADC)

## 1. Objective {#1实验目的}

Learn the basics of ADC and implement ADC reading on the development board.

## 2. How it works {#2实验原理}

**ADC** is **Analog-to-Digital Converter** Abbreviation for the United Nations **Module converter**。

It's the same thing. **Analog signal\**Converted to\** Digital** This allows processors (such as the K230) to recognize and process real-world analog data.



Suppose you read the light intensity with a photoresistor, which outputs an analog voltage of 0 to 1.8V. But your processor can only process digital signals, and it cannot understand "how many volts is the voltage", so you need an ADC:

- ADC reads voltage, e.g. 0.9V
- Convert it to a numeric value, for example 2048 for a 12-bit ADC (range 0-4095)
- You can use this number to determine in the program "light or dark now"

Common ADC resolutions are:

- **8th**：0~255
- **10th**：0~1023
- **12th**：0~4095
- **16th**：0~65535

The higher the number of bits, the higher the accuracy, and the more subtle analog signal changes can be detected.



The K230 provides multiple ADC channels, with different input voltage ranges for each channel:

| Channel number | Corresponding pin | Voltage range |
| ------ | -------- | -------- |
| ADC0   | 10th row   | 0 ~ 3.6V |
| ADC1   | 9th Row    | 0 ~ 3.6V |
| ADC2   | Row 11   | 0 ~ 1.8V |
| ADC3   | 12th row   | 0 ~ 1.8V |



## 3. Code walkthrough {#3代码解析}

### Import ADC Classes {#导入adc类}

```
from machine import ADC
import time
```

- `from machine import ADC` From: `machine` Importing in the module `ADC` Class, used to control analog-to-digital converters.
- `import time`: Import time module for delayed operations, e.g. `time.sleep(1)`。

### Creating an ADC object {#创建adc-对象}

```
adc = ADC(0) #Channel 0
```

Create an ADC object representing channel 0 (i.e. connected to pin 32).

You can now read voltage data through this object.

### Get ADC channel sampling values {#获取adc通道采样值}

```
 print(adc.read_u16())
```

`adc.read_u16()`: Reads the raw sampling value of the ADC, a 16-bit integer, ranging from 0 to 65535.

The larger the value, the higher the voltage.

### Get current voltage of ADC channel {#获取当前-adc-通道的电压}

```
    # Gets the ADC channel voltage value, keeping 2 as decimal. Channels 0, 1 have actual measurement ranges of 0-3.6V, return value x2.
    print('%.2f'%(adc.read_uv()/1000000*2), "V")
```

`adc.read_uv()`: Get the current voltage of the ADC channel, in microvolts (µV).

`/1000000`: Convert microvolts to volts (V).

`*2`: Since the ADC0 actually samples from 0 to 3.6V, the real pin voltage must be multiplied by 2 here.

`'%.2f' % ...`: Formatted as a string with two decimals.

The final result is printed as: `1.65 V`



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
from machine import ADC
import time

# Object to create ADC0 channel (connected to pin 32)
adc = ADC(0)  # Displays ADC Channel 0

while True:
    # Read raw sample value (16 bits, range 0~65535)
    print(adc.read_u16())

    # Read the converted voltage value (V), retaining two decimal places
    # Note: ADC0/ADC1 has an actual sampling range of 0-1.8V, but the pin voltage range is 0-3.6V, so it needs to be multiplied by 2
    print('%.2f' % (adc.read_uv() / 1000000 * 2), "V")

    time.sleep(1)  # Samples once per second
```



## 5. Expected results {#5实验结果}

Run the example code in CanMV IDE K230 after connecting the development board:

![image-20250421172951150](../../../../../../docs/CanaanK230/part9/${images}/image-20250421172951150.png)

After the operation is completed, the voltage acquired by the ADC is continuously printed.

![image-20250421173040201](../../../../../../docs/CanaanK230/part9/${images}/image-20250421173040201.png)