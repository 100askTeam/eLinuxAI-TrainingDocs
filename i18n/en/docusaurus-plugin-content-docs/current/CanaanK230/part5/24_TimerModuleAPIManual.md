---
sidebar_position: 24
---
# 2.11 Timer API

## Introduction {#前言}

### Overview {#概述}

This document mainly describes the Timer API in the machine module.

### Audience {#读者对象}

This guide is intended for:

- Technical support engineers
- Software developers

### Abbreviations {#缩略词定义}

| Abbreviations  | Description   |
| ----- | ------ |
| Timer | Timer |

### Revision history {#修订记录}

| Document version number | Note on amendment | Modifiers | Date       |
| ---------- | -------- | ------ | ---------- |
| V1.0       | First edition     | Software Department | 2023-09-22 |

## 1. Overview {#1-概述}

The K230 contains six timer hardware modules with a minimum timing cycle of 1us.

## 2. API Description {#2-api描述}

Timer class is located under machine module

### 2.1. Example {#21-示例}

```
from machine import Timer
# Instance a soft timer
tim = Timer(-1)
tim.init(period=100, mode=Timer.ONE_SHOT, callback=lambda t:print(1))
tim.init(period=1000, mode=Timer.PERIODIC, callback=lambda t:print(2))
tim.deinit()
```



### 2.2 Constructive functions {#22-构造函数}

```
timer = Timer(index, mode=Timer.PERIODIC, freq=-1, period=-1, callback=None, arg=None)
```



Parameters

- index: Timer number, value: &#91;-1,5&#93;, -1 represents software timer
- mode: Operating mode, single or cyclic, optional parameter
- freq: Timer operating frequency, support floating point, unit Hz, optional parameter, priority higher than `period`
- period: Timer running cycle, unit ms, optional parameter
- callback: Timeout callback function, must be set, with one parameter
- arg: Timeout callback function parameter, optional

**Note:** &#91;0-5&#93; Hardware Timer is not available

### 2.3 init

```
Timer.init(mode=Timer.PERIODIC, freq=-1, period=-1, callback=None, arg=None)
```



Initializing timer parameters

Parameters

- mode: Operating mode, single or cyclic, optional parameter
- freq: Timer operating frequency, support floating point, unit Hz, optional parameter, priority higher than `period`
- period: Timer running cycle, unit ms, optional parameter
- callback: Timeout callback function, must be set, with one parameter
- arg: Timeout callback function parameter, optional

Return value

No

### 2.4 deinit

```
Timer.deinit()
```



Release Timer resources

Parameters

No

Return value

No