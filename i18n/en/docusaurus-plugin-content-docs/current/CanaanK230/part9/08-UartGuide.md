---
sidebar_position: 8
exclude_boards: [AIMaix]
---
# UART serial port

## 1. Objective {#1实验目的}

This experiment uses MicroPython to control the UART3 interface of the K230, which implements serial:

- Pin mapping (via FPIOA)
- Serial port initialization
- Serial port data transmission
- Serial port receives data (read / readline / readinto)

Suitable for communication with external serial devices (e.g. sensors, PCs, Bluetooth modules, etc.).



## 2. How it works {#2实验原理}

UART (Universal Asynchronous Receiver Transmitter) is a common serial communication protocol used for point-to-point data transmission.

Common configuration parameters include:

- **Baud rate**: Data transfer rate (e.g. 9600, 115200)
- **Data bit**: Number of bits of data per frame (e.g. 8 bits)
- **Calibration digit**: used for error detection (no)
- **Stop bit**: Frame end marker bit (usually 1 bit)



The K230 contains five UART hardware modules, of which UART0 system occupies the default terminal, the remaining UART3, UART1, UART2, UART4. The following is a description of the default serial ports provided by default:

UART0:

![image-20250421181426811](../../../../../../docs/CanaanK230/part9/${images}/image-20250421181426811.png)

UART3:

![image-20250421181623312](../../../../../../docs/CanaanK230/part9/${images}/image-20250421181623312.png)

UART2:

![image-20250421181714743](../../../../../../docs/CanaanK230/part9/${images}/image-20250421181714743.png)

> UART2 can be connected with ZH1.5mm spaced terminal cable!!

## 3. Code walkthrough {#3代码解析}

### Import the module {#导入模块}

```
from machine import UART
from machine import FPIOA
```

Modules for importing control serial ports (UART) and pin mapping (FPIOA).

### FPIOA instance {#实例化-fpioa}

```
fpioa = FPIOA()
```

Pin function overmapping

### Reusable pin function {#复用引脚功能}

```
fpioa.set_function(44, fpioa.UART2_TXD)
fpioa.set_function(45, fpioa.UART2_RXD)
```

Configure the physical pins GPIO44 and GPIO45 for TX (sending) and RX (receiving) functions of UART2 respectively.

```
uart = UART(UART.UART2, baudrate=115200, bits=UART.EIGHTBITS, 
            parity=UART.PARITY_NONE, stop=UART.STOPBITS_ONE)
```

Initializing UART3, setting parameters:

- Port rate: 115200
- Data bit: 8 bits
- Calibration digits: none
- Stop position: 1

### Send string {#发送字符串}

```
r = uart.write("UART test")
print(r)
```

Sending strings over serial port `"UART test"` Returns the number of bytes written.

### Receiving data {#接收数据}

```
r = uart.read()
print(r)
```

Reads received data (if any), returns byte data or `None`。

### Read serial data line by line {#按行读取串口数据}

```
r = uart.readline()
print(r)
```

Read serial data line by line, encountering a line break (`\n`(End of the meeting.)

### Data storage {#保存数据}

```
b = bytearray(8)
r = uart.readinto(b)
print(r)
```

Write the received data to `bytearray` In the case of the 1000MHz band, the 1000MHz band is used for receiving fixed-length data packets.

### Receiving data in infinite loops {#无限循环中接收数据}

```
while True:
    t = uart.read()
    if t != None:
        print(t)
    time.sleep(0.1)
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
from machine import UART
from machine import FPIOA
import time

# FPIOA instance
from machine import FPIOA
fpioa = FPIOA()
#Set the pin44 to send the trachea foot for serial 2.
fpioa.set_function(44, fpioa.UART2_TXD)
#Set pin45 for serial port 2 receive pipe foot
fpioa.set_function(45, fpioa.UART2_RXD)

#UART: baudrate 115200, 8bits, parity none, one stopbits
uart = UART(UART.UART2, baudrate=115200, bits=UART.EIGHTBITS, parity=UART.PARITY_NONE, stop=UART.STOPBITS_ONE)
#Print serial port configuration
print(uart)
# UART write
r = uart.write("Hello 100ASK UART test")
print(r)
# UART read
r = uart.read()
print(r)
# UART readline
r = uart.readline()
print(r)
# UART readinto
b = bytearray(8)
r = uart.readinto(b)
print(r)

while True:
    t = uart.read()
    if t != None:
        print(t)
    time.sleep(0.1)
```



## 5. Expected results {#5实验结果}

Experiments **ZH1.5mm spaced terminal cable** Connect the UART2 port on the development board and the other end to the serial module. After connecting, connect the serial module to the USB port of the computer.

![image-20250421183134510](../../../../../../docs/CanaanK230/part9/${images}/image-20250421183134510.png)

> Warning: 3.3V not compatible!

After the connection is completed and the CanMV IDE K230 runs the example program, the data sent can be seen on the USB serial module, and the content of the input in the serial terminal will be printed on the serial terminal of the IDE.

![image-20250421184434170](../../../../../../docs/CanaanK230/part9/${images}/image-20250421184434170.png)