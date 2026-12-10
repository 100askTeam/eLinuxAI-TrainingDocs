---
sidebar_position: 25
---
# 2.12 WDT API

## Introduction {#前言}

### Overview {#概述}

This document mainly describes the WDT class API under the machine module.

### Audience {#读者对象}

This guide is intended for:

- Technical support engineers
- Software developers

### Abbreviations {#缩略词定义}

| Abbreviations | Description      |
| ---- | --------- |
| WDT  | watch dog |

### Revision history {#修订记录}

| Document version number | Note on amendment | Modifiers | Date       |
| ---------- | -------- | ------ | ---------- |
| V1.0       | First edition     | Software Department | 2023-09-19 |

## 1. Overview {#1-概述}

The K230 contains two WDT hardware modules, which are used to reboot the system if an application crashes and eventually enters an irrecoverable state. Once started, it automatically reboots after timeout if no regular feed is performed during hardware run.

## 2. API Description {#2-api描述}

The WDT class is located under the machine module

### 2.1. Example {#21-示例}

```
from machine import WDT
# Example wdt1, mimeout is 3s
wdt1 = WDT(1,3)
# Feeding Dog Operation
wdt1.feed()
```



### 2.2 Constructive functions {#22-构造函数}

```
wdt = WDT(id=1, timeout=5)
```



Parameters

- id: WDT number, value: &#91;0,1&#93;, default 1
- Timeout: Timeout value, units s, default 5

**Note:** WDT0 is not available for now

### 2.3 feed

```
WDT.feed()
```



Feeding Dog Operation

Parameters

No

Return value

No