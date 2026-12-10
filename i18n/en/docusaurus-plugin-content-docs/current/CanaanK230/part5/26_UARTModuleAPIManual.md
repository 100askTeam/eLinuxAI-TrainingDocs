---
sidebar_position: 26
---
# 2.13 UART API

## Introduction {#前言}

### Overview {#概述}

This document mainly describes the UART API under the machine module.

### Audience {#读者对象}

This guide is intended for:

- Technical support engineers
- Software developers

### Abbreviations {#缩略词定义}

| Abbreviations | Description |
| ---- | ---- |
|      |      |

### Revision history {#修订记录}

| Document version number | Note on amendment | Modifiers | Date       |
| ---------- | -------- | ------ | ---------- |
| V1.0       | First edition     | Software Department | 2023-09-17 |

## 1. Overview {#1-概述}

Internal K230 contains five UART hardware modules, of which UART0 is occupied by mini-nuclear sh, UART3 by big core sh, and the remaining UART1, UART2, UART4 are available for users. UART IO Configuration Reference IOMUX Module.

## 2. API Description {#2-api描述}

The UART class is located under the machine module

### 2.1. Example {#21-示例}

```
from machine import UART
# UART1: baudrate 115200, 8bits, parity none, one stopbits
u1 = UART(UART.UART1, baudrate=115200, bits=UART.EIGHTBITS, parity=UART.PARITY_NONE, stop=UART.STOPBITS_ONE)
# UART write
u1.write("UART1 test")
# UART read
r = u1.read()
# UART readline
r = u1.readline()
# UART readinto
b = bytearray(8)
r = u1.readinto(b)
# UART deinit
u1.deinit()
```



### 2.2 Constructive functions {#22-构造函数}

```
uart = UART(id, baudrate=115200, bits=UART.EIGHTBITS, parity=UART.PARITY_NONE, stop=UART.STOPBITS_ONE)
```



Parameters

- id: UART number, valid values UART1, UART2, UART4
- baudrate: UART port rate, optional parameter, default 115200
- bits: The number of bits per character, valid values FIVEBITS, SIXBITS, SEVENBITS, EIGHTBITS, optional parameter, default EIGHTBITS
- parity: Odds check, valid values PARITY_NONE, PARITY_ODD, PARITY_EVEN, optional parameters, default PARITY_NONE
- stop: Number of stop bits, valid values STOPBITS_ONE, STOPBITS_TWO, optional parameters, default STOPBITS_ONE

### 2.3 init

```
UART.init(baudrate=115200, bits=UART.EIGHTBITS, parity=UART.PARITY_NONE, stop=UART.STOPBITS_ONE)
```



Configuring UART

Parameters

Reference constructor function

Return value

No

### 2.4 read

```
UART.read([nbytes])
```



Read character. If specified as nbytes, read up to that number of bytes. Otherwise, read as much data as possible.

Parameters

- nbytes: Maximum number of bytes read, optional parameter

Return value

A byte object that includes read bytes

### 2.5 readline

```
UART.readline()
```



Reads a line and ends with a newline.

Parameters

No

Return value

A byte object that includes read bytes

### 2.6 readinto

```
UART.readinto(buf[, nbytes])
```



Reads bytes into buf. If specified as nbytes, reads up to that number of bytes. Otherwise, reads up to len(buf) bytes.

Parameters

- buf: A buffer object
- nbytes: Maximum number of bytes read, optional parameter

Return value

Number of bytes read and saved to buf

### 2.7 write

```
UART.write(buf)
```



Writes the byte buffer to the UART.

Parameters

- buf: A buffer object

Return value

Number of bytes written

### 2.8 deinit

```
UART.deinit()
```



Freeing up UART resources

Parameters

No

Return value

No