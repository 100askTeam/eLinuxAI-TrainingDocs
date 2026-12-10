---
sidebar_position: 23
---
# 2.10 SPI API

## Introduction {#前言}

### Overview {#概述}

This document mainly describes the SPI class API under the machine module.

### Audience {#读者对象}

This guide is intended for:

- Technical support engineers
- Software developers

### Abbreviations {#缩略词定义}

| Abbreviations | Description                        |
| ---- | --------------------------- |
| SPI  | Serial Peripheral Interface |

### Revision history {#修订记录}

| Document version number | Note on amendment | Modifiers | Date       |
| ---------- | -------- | ------ | ---------- |
| V1.0       | First edition     | Software Department | 2023-10-23 |

## 1. Overview {#1-概述}

The K230 contains three SPI hardware modules, with configurable polarity of the chips; support clock speeds can be adjusted. Channel output IO configuration refers to IOMUX module.

## 2. API Description {#2-api描述}

The SPI class is located under the machine module

### 2.1. Example {#21-示例}

```
from machine import SPI
# spi init clock 5MHz, polarity 0, phase 0, data bitwide 8bits
spi = SPI(id, baudrate=5000000, polarity=0, phase=0, bits=8)
# Sending data to the slave
spi.write(buf)
# Sending data while reading data to variables
spi.write_readinto(write_buf, read_buf)
# close spi
spi.deinit()
```



### 2.2 Constructive functions {#22-构造函数}

```
spi = machine.SPI(id, baudrate=20, polarity=0, phase=0, bits=8)
```



Parameters

- id： SPI ID, [0~2] (spi.SPI0~spi.SPI2)
- baudrate: SPI clock baudrate, Fsclk_out=Fssi_clk/BAUDR
- polarity: polarity
- phase: phase
- bits: Data bit width

### 2.3 read

```
spi.read(nbytes)
```



Reads the specified number of bytes

Parameters

- nbytes: Read length

Return value

Return to the bytes object

### 2.4 readinto

```
spi.readinto(buf)
```



Reads to the specified buffer

Parameters

- buf: buffer of bytearray type

Return value

No

### 2.5 write

```
spi.write(buf)
```



Sending data

Parameters

- buf: bytearray type, defined data and length

Return value

No

### 2.6 write_readinto

```
spi.write_readinto(write_buf, read_buf)
```



Send data and read data to variables at the same time

Parameters

- write_buf: bytearray type, defines the data to be sent and the length
- read_buf: bytearray type, defines the location of the receiving data store

Return value

No

### 2.7 deinit

```
spi.deinit()
```



Cancellation of SPI

Parameters

No

Return value

No