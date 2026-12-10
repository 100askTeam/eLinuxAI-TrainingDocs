---
sidebar_position: 18
---
# 2.6 K230 CanMV Pin API

## Introduction {#前言}

### Overview {#概述}

This document mainly describes the Pin API under the machine module.

### Audience {#读者对象}

This guide is intended for:

- Technical support engineers
- Software developers

### Abbreviations {#缩略词定义}

| Abbreviations | Description                                           |
| ---- | ---------------------------------------------- |
| GPIO | General Purpose Input Output |

### Revision history {#修订记录}

| Document version number | Note on amendment | Modifiers | Date       |
| ---------- | -------- | ------ | ---------- |
| V1.0       | First edition     | Software Department | 2023-09-20 |

## 1. Overview {#1-概述}

The K230 contains 64 GPIO pins, each pin can be configured as an input or output, can be configured to pull up and down, and can be configured to drive capabilities.

## 2. API Description {#2-api描述}

The Pin class is located under the machine module

### Example {#示例}

```
from machine import Pin
# Pin2 for output
pin = Pin(2, Pin.OUT, pull=Pin.PULL_NONE, drive=7)
# Set the output to high
pin.value(1)
# Set the output to low
pin.value(0)
```



### Constructive function {#构造函数}

```
pin = Pin(index, mode, pull=Pin.PULL_NONE, drive=7)
```



Parameters

- index: Pin number, value: &#91;0,63&#93;
- mode: Input or output mode
- pull: pull configuration, optional parameters, default is PULL_NONE
- drive: drive capability configuration, optional parameter, default 7

### init

```
Pin.init(mode, pull=Pin.PULL_NONE, drive=7)
```



Configuration pin mode, pull up and pull down, drive capability

Parameters

- mode: Input or output mode
- pull: pull configuration, optional parameters, default is PULL_NONE
- drive: drive capability configuration, optional parameter, default 7

Return value

No

### value

```
Pin.value([value])
```



Get pin input or set pin output

Parameters

- value: output value, optional parameter, returns input value if no parameter is passed

Return value

Returns an empty or current pin input value

### mode

```
Pin.mode([mode])
```



Get or set pin input output mode

Parameters

- mode: input output mode, optional parameter, returns current input output mode if no parameter is passed

Return value

Returns to empty or current pin input output mode

### pull

```
Pin.pull([pull])
```



Get or set pin pull configuration

Parameters

- pull: pulls the configuration, optional parameters, returns the current pull configuration if no parameters are passed

Return value

Returns to empty or current pin pull configuration

### drive

```
Pin.drive([drive])
```



Acquiring or setting pin drive capabilities

Parameters

- drive: drive capability, optional parameter, returns current drive capability if no parameter is passed

Return value

Return to empty or current pin drive capability

### on

```
Pin.on()
```



Set Output High

Parameters

No

Return value

No

### off

```
Pin.off()
```



Set Output Low

Parameters

No

Return value

No

### high

```
Pin.high()
```



Set Output High

Parameters

No

Return value

No

### low

```
Pin.low()
```



Set Output Low

Parameters

No

Return value

No
