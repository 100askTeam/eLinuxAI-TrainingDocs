---
sidebar_position: 20
---
# 2.7 I2C API

## Introduction {#前言}

### Overview {#概述}

This document mainly describes the I2C class API under the machine module.

### Audience {#读者对象}

This guide is intended for:

- Technical support engineers
- Software developers

### Abbreviations {#缩略词定义}

| Abbreviations | Description               |
| ---- | ------------------ |
| I2C  | Binary bidirectional communication module |

### Revision history {#修订记录}

| Document version number | Note on amendment | Modifiers | Date       |
| ---------- | -------- | ------ | ---------- |
| V1.0       | First edition     | Software Department | 2023-09-21 |

## 1. Overview {#1-概述}

K230 includes five I2C hardware modules, supporting standards100kb/sQuick.400kb/sMode, high speed mode3.4Mb/sChannel output IO configuration refers to the IOMUX module.

## 2. API Description {#2-api描述}

I2C class is located under machine module

### 2.1. Example {#21-示例}

```
from machine import I2C
# i2c0 init 100KHz clock
i2c = I2C(0, freq=100000)
# Scan the slave on the I2C bus
i2c.scan()
# Reading data from the bus
i2c.readfrom(addr, len, True)
# Read data and place it in buff
i2c.readfrom_into(addr, buf, True)
# Sending data to the slave
i2c.writeto(addr, buf, True)
# Read slave register
i2c.readfrom_mem(addr, memaddr, nbytes, mem_size=8)
# Read slave register and place it in buff
i2c.readfrom_mem_into(addr, memaddr, buf, mem_size=8)
# Write data to slave register
i2c.writeto_mem(addr, memaddr, buf, mem_size=8)
# i2c deinit
i2c.deinit()
```



### 2.2 Constructive functions {#22-构造函数}

```
i2c = I2C(id, freq=100000)
```



Parameters

- id： I2C ID, [0~4] (I2C.I2C0~I2C.I2C4)
- Freq: I2C clock frequency

### 2.3 scan

```
i2c.scan()
```



Scanning the I2C bus from the machine

Parameters

No

Return value

list object, containing all scanned from addresses

### 2.4 readfrom

```
i2c.readfrom(addr, len, True)
```



Read data from bus

Parameters

- addr: From address
- len: Data length
- stop: Whether to generate a stop signal, retained, currently only the default value is available

Return value

Data read, bytes type

### 2.5 readfrom_into

```
i2c.readfrom_into(addr, buf, True)
```



Read data and put it into the variables

Parameters

- addr: From address
- buf: bytearray type, length defined, read data stored here
- stop: Whether to generate a stop signal, retained, currently only the default value is available

Return value

No

### 2.6 writeto

```
i2c.writeto(addr, buf, True)
```



Data sent to the machine

Parameters

- addr: From address
- buf: Data to be sent
- stop: Whether to generate a stop signal, retained, currently only the default value is available

Return value

Number of successfully sent bytes

### 2.7readfrom_mem

```
i2c.readfrom_mem(addr, memaddr, nbytes, mem_size=8)
```



Read from the machine register

Parameters

- addr: From address
- memaddr: Address from host register
- nbytes: Length of reads required
- mem_size: Register width, default 8 bits

Return value

Returns the read data of the bytes type

### 2.8 readfrom_mem_into

```
i2c.readfrom_mem_into(addr, memaddr, buf, mem_size=8)
```



Reads from the host register value to the specified variable

Parameters

- addr: From address
- memaddr: Address from host register
- buf: bytearray type, length defined, read data stored here
- mem_size: Register width, default 8 bits

Return value

No

### 2.9 writeto_mem

```
i2c.writeto_mem(addr, memaddr, buf, mem_size=8)
```



Write data to the machine register

Parameters

- addr: From address
- memaddr: Address from host register
- buf: Data to be written
- mem_size: Register width, default 8 bits

Return value

No

### 2.10 deinit

```
i2c.deinit()
```



Freeing up i2c resources

Parameters

No

Return value

No
