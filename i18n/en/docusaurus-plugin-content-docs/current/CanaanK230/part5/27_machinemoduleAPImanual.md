---
sidebar_position: 27
---
# 2.14 machine API

## Introduction {#前言}

### Overview {#概述}

This document mainly describes the API under the machine module.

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

The machine module contains specific functions related to hardware on a particular board. Most of the functions in the module allow direct and unrestricted access and control of hardware blocks on the system. If used improperly, it can cause board failure, dead machines, crashes, and in extreme cases, hardware damage.

## 2. API Description {#2-api描述}

### 2.1 reset

```
machine.reset()
```



Immediately restore SOC

Parameters

No

Return value

No

### 2.2 mem_copy

```
machine.mem_copy(dst, src, size)
```



Memory copy

Parameters

- dst: target address
- src: source address
- size: number of bytes

Return value

No