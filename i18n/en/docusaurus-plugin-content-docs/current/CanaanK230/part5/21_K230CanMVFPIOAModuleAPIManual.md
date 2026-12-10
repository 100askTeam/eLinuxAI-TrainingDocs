---
sidebar_position: 21
---
# 2.8 K230 CanMV FPIOA API

## Introduction {#前言}

### Overview {#概述}

This document mainly describes the FPIOA API under the machine module.

### Audience {#读者对象}

This guide is intended for:

- Technical support engineers
- Software developers

### Abbreviations {#缩略词定义}

| Abbreviations  | Description                                                         |
| ----- | ------------------------------------------------------------ |
| GPIO  | General Purpose Input Output               |
| iomux | Pin multiplexing (pipe foot function selection)                               |
| FPIOA | Field Programable Input and Output Array (field programmable IO array) |

### Revision history {#修订记录}

| Document version number | Note on amendment | Modifiers | Date       |
| ---------- | -------- | ------ | ---------- |
| V1.0       | First edition     | Software Department | 2023-10-08 |

## 1. Overview {#1-概述}

IOMUX mainly configures the physical PAD (tube foot) function, because of the soc function multi-pads few, multiple functions share the same oneI/OThe pads, but a pad can only use one of the functions at a time, so you need IOMUX to select functions. IOMUX is also called FPIOA, Pin multiplexing, pad function selection, etc.

## 2. API Description {#2-api描述}

FPIOA class is located under machine module

### Example {#示例}

```
from machine import FPIOA
# FPIOA instance
fpioa = FPIOA()
# Print all pin configurations
fpioa.help()
# Printing specified pin detailed configuration
fpioa.help(0)
# Print all available configuration pins for the specified function
fpioa.help(FPIOA.IIC0_SDA, func=True)
# Set Pin0 to GPIO0
fpioa.set_function(0, FPIOA.GPIO0)
# Set Pin2 to GPIO2, while configuring the other items
fpioa.set_function(2, FPIOA.GPIO2, ie=1, oe=1, pu=0, pd=0, st=1, sl=0, ds=7)
# Gets the pin where the specified function is currently located
fpioa.get_pin_num(FPIOA.UART0_TXD)
# Get current function of specified pin
fpioa.get_pin_func(0)
```



### Constructive function {#构造函数}

```
fpioa = FPIOA()
```



Parameters

No

### freq

```
FPIOA.set_function(pin, func, ie=-1, oe=-1, pu=-1, pd=-1, st=-1, sl=-1, ds=-1)
```



Setting the pin function

Parameters

- pin: Pin number, value: &#91;0,63&#93;
- func: function number
- ie: Reset input enable, optional parameter
- oe: Reset output enablement, optional parameter
- pu: Reset pull-up power, optional parameter
- pd: Reset the dropdown power, optional parameter
- st: Reset st enable, optional parameter
- sl: Reset sl enable, optional parameter
- ds: Reset drive capability, optional parameter

Return value

No

### get_pin_num

```
PWM.get_pin_num(func)
```



Gets the current pin of a specified function

Parameters

- func: function number

Return value

Returns blank or pin number

### get_pin_func

```
PWM.get_pin_func(pin)
```



Get current function of specified pin

Parameters

- pin: pin number

Return value

Pin current function number

### help

```
PWM.help([number, func=false])
```



Print pin configuration hints

Parameters

- number: Pin number or function number, optional parameter
- func: Enables function number query, optional parameter

Return value

There are three possible types:

1. Configuration information for all pins (no number set)
2. Specify the pin's detailed configuration information (set number, no set function or set to false)
3. Specify all configurable pin numbers for the function (set number, set function to true)
