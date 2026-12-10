---
sidebar_position: 32
---
# 3.9 Power management API

## Introduction {#前言}

### Overview {#概述}

This document mainly describes the pm API under the mpp module.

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

The PM module is a power management module, specifically referred to in the SDK description of the PM framework ([K230_PM Framework User Guide.md](https://github.com/kendryte/k230_docs/blob/main/zh/01_software/board/mpp/K230_PM框架使用指南.md)) Micropython contains both cpu and kpu parts.

## 2. API Description {#2-api描述}

The pm class is located under the mpp module, which contains two instance objects cpu, kpu

### 2.1. Example {#21-示例}

```
from mpp import pm
# get current cpu freq
pm.cpu.get_freq()
# get cpu support freq list
pm.cpu.list_profiles()
# set cpu freq
pm.cpu.set_profile(1)
```



### 2.2 get_freq

```
pm.pm_domain.get_freq()
```



Get specified domain frequency

Parameters

No

Return value

Specific domain frequency

### 2.3 list_profiles

```
pm.pm_domain.list_profiles()
```



Frequency list for obtaining specified domain support

Parameters

No

Return value

List of frequencies supported by specific domains

### 2.4 set_profile

```
pm.pm_domain.set_profile(index)
```



Set frequency sequence for specified domain

Parameters

- index: Frequency sequence

Return value

No