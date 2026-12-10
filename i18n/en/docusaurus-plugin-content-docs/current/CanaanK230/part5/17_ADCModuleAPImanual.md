---
sidebar_position: 17
---
# 2.4 ADC API

## Introduction {#前言}

### Overview {#概述}

This document mainly describes the ADC class API under the machine module.

### Audience {#读者对象}

This guide is intended for:

- Technical support engineers
- Software developers

### Abbreviations {#缩略词定义}

| Abbreviations | Description                                     |
| ---- | ---------------------------------------- |
| ADC  | Analog to Digital Converter |

### Revision history {#修订记录}

| Document version number | Note on amendment | Modifiers | Date       |
| ---------- | -------- | ------ | ---------- |
| V1.0       | First edition     | Software Department | 2023-09-27 |

## 1. Overview {#1-概述}

The K230 contains an internal ADC hardware module with 6 channels, 12bit sampling resolution (0-4095) and 1M sampling rate.

## 2. API Description {#2-api描述}

ADC class is located under machine module

### 2.1. Example {#21-示例}

```
from machine import ADC
# Instanced ADC Channel 0
adc = ADC(0)
# Get ADC Channel 0 Sample Value
print(adc.read_u16())
# Get ADC channel 0 voltage value
print(adc.read_uv(), "uV")
```



### 2.2 Constructive functions {#22-构造函数}

```
adc = ADC(channel)
```



Parameters

- channel: ADC channel number, value: &#91;0,5&#93;

### 2.3 read_u16

```
ADC.read_u16()
```



Get Channel Sampling Value

Parameters

No

Return value

Returns the current ADC channel sampling value, &#91;0-4095&#93;

### 2.4 read_uv

```
ADC.read_uv()
```



Get channel voltage values

Parameters

No

Return value

Returns current ADC channel voltage value, &#91;0-1800000&#93;
