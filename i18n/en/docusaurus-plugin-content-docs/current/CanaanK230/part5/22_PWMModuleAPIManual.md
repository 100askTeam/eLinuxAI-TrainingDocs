---
sidebar_position: 22
---
# 2.9 PWM API

## Introduction {#前言}

### Overview {#概述}

This document mainly describes the PWM API under the machine module.

### Audience {#读者对象}

This guide is intended for:

- Technical support engineers
- Software developers

### Abbreviations {#缩略词定义}

| Abbreviations | Description         |
| ---- | ------------ |
| PWM  | Pulse width modulation module |

### Revision history {#修订记录}

| Document version number | Note on amendment | Modifiers | Date       |
| ---------- | -------- | ------ | ---------- |
| V1.0       | First edition     | Software Department | 2023-09-17 |

## 1. Overview {#1-概述}

The K230 contains two PWM hardware modules, each module has 3 output channels, the module output frequency is adjustable, but 3 channels are shared, the channel space ratio is independently adjustable. Therefore, channels 0, 1, 2 share frequency, channels 3, 4, 5 share frequency. Channel output IO configuration refers to IOMUX module.

## 2. API Description {#2-api描述}

PWM class is located under machine module

### 2.1. Example {#21-示例}

```
from machine import PWM
# channel 0 output freq 1kHz duty 50%, enable
pwm0 = PWM(0, 1000, 50, enable = True)
# disable channel 0 output
pwm0.enable(False)
# set channel 0 output freq 2kHz
pwm0.freq(2000)
# set channel 0 output duty 10%
pwm0.duty(10)
# enable channel 0 output
pwm0.enable(True)
# release channel 0
pwm0.deinit()
```



### 2.2 Constructive functions {#22-构造函数}

```
pwm = PWM(channel, freq, duty=50, enable=False)
```



Parameters

- channel: PWM channel number, value: &#91;0,5&#93;
- Freq: PWM channel output frequency
- duty: PWM channel output gap ratio, indicating the percentage of high level over the entire cycle, value: &#91;0,100&#93;, optional parameter, default 50
- enable: PWM channel output is enabled immediately, optional parameter, default False

### 2.3 freq

```
PWM.freq([freq])
```



Get or set the output frequency of the PWM channel

Parameters

- freq: PWM channel output frequency, optional parameter, returns current frequency if no parameter is passed

Return value

Returns empty or current PWM channel output frequency

### 2.4 duty

```
PWM.duty([duty])
```



Get or set PWM channel output space ratio

Parameters

- duty: PWM channel output blanking ratio, optional parameter, returns current blanking ratio if no parameter is passed

Return value

Returns empty or current PWM channel output empty ratio

### 2.5 enable

```
PWM.enable(enable)
```



Enable or disable PWM channel output

Parameters

- enable: Enables or disables PWM channel output

Return value

No

### 2.6 deinit

```
PWM.deinit()
```



Freeing up PWM channel resources

Parameters

No

Return value

No
