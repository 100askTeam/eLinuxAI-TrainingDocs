---
sidebar_position: 18
---
# 2.5 FFT API

## Introduction {#前言}

### Overview {#概述}

This document is about the use of FFT in canmv.

### Audience {#读者对象}

This guide is intended for:

- Technical support engineers
- Software developers

### Abbreviations {#缩略词定义}

| Abbreviations | Description                                      |
| ---- | ----------------------------------------- |
| FFT  | Fast Fourier transform |

### Revision history {#修订记录}

| Document version number | Note on amendment | Modifiers | Date       |
| ---------- | -------- | ------ | ---------- |
| V1.0       | First edition     | Software Department | 2023-10-16 |

## 1. Overview {#1-概述}

FFT Fast Fourier Transform module, performs Fourier transformation on input data and returns the corresponding frequency amplitude value, FFT Fast Fourier Operation can convert time domain signal to frequency signal

## 2. API Description {#2-api描述}

FFT provides a class FFT, which implements three functions, run(), frequency(), amplitude().

### 2.1 Class machine.FFT {#21-类-machinefft}

Description

Creates a new FFT object with the specified parameters.

Syntax

```
from machine import FFT
import array
data = array.array('i',[1,2,3,4,5,6,7,8])
fft1 = FFT(data, 64, 0)
```



Parameters

| Parameter name | Description                                                   | Input/output |
| -------- | ------------------------------------------------------ | --------- |
| data     | The input time zone data, bytearray type.                       | Input      |
| points   | FFT operation points, supporting 64, 128, 256, 512, 1024, 2048 and 4096 points | Input      |
| shift    | Offset, default 0                                          | Input      |

Return value

| Return value | Description |
| ------ | ---- |
| 0      | Success |
| Nonzero   | Failure |

Notes

No

Example

No

Related topics

No

#### 2.1.1 run()

Description

Get the converted data.

Syntax

```
res = fft1.run()
```



Parameters

No

Return value

| Return value | Description                                                         |
| ------ | ------------------------------------------------------------ |
| res    | Returns the calculated frequency domain data, represented as a list type, which has points subgroups, each of which has 2 elements, the first element being real and the second virtual |

Notes

No

Example

No

Related topics

No

#### 2.1.2 freq()

Description

Get the converted data.

Syntax

```
res = FFT.freq(points, sample_rate)
```



Parameters

| Parameter name    | Description       | Input/output |
| ----------- | ---------- | --------- |
| points      | Count the points. | Input      |
| sample_rate | Sampling rate     | Input      |
| No          |            |           |

Return value

| Return value | Description                                                     |
| ------ | -------------------------------------------------------- |
| res    | Returns a list of frequencies for all frequency points after the operation is performed |

Notes

No

Example

No

Related topics

No

#### 2.1.3 amplitude()

Description

The function is used to calculate the amplitude of each frequency point after FFT operations, currently used for testing, users can write their own amplitude handling functions in Python

Syntax

```
amp = FFT.amplitude(FFT_res)
```



Parameters

| Parameter name | Description                    | Input/output |
| -------- | ----------------------- | --------- |
| FFT_res  | The result of the run function. | Input      |

Return value

| Return value | Description                                       |
| ------ | ------------------------------------------ |
| amp    | Returns a list that stores the amplitude values of each frequency point |

Notes

No

Example

No

Related topics

No
