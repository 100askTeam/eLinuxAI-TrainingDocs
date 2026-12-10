---
sidebar_position: 12
---
# 1.2 hashlib API

## Introduction {#前言}

### Overview {#概述}

This document mainly describes the decryption algorithm library - uhashlib in the CanMV project.

### Audience {#读者对象}

This guide is intended for:

- Technical support engineers
- Software developers

### Abbreviations {#缩略词定义}

| Abbreviations | Description                    |
| ---- | ----------------------- |
| SHA1 | Secure Hash Algorithm 1 |
| SHA2 | Secure Hash Algorithm 2 |

### Revision history {#修订记录}

| Document version number | Note on amendment                      | Modifiers | Date       |
| ---------- | ----------------------------- | ------ | ---------- |
| V1.0       | First edition                          | Yang Fan   | 2023-09-15 |
| V1.1       | Modification of the sample procedures and addition of a user guide    | Yang Fan   | 2023-10-10 |
| V1.2       | Increased SHA1 and MD5 software-source implementation | Yang Fan   | 2023-10-13 |

## 1. Overview {#1-概述}

The Uhashlib library provides hashing algorithms based on MD5, SHA1, SHA2 binary data.

## 2. API Description {#2-api描述}

The Uhashlib library provides three classes: md5, sha1, and sha256, which implement two functions, update() for data update and digest() for message summary. md5 and sha1 are software-based implementations of Micropython; sha256 is accelerated by the underlying hardware accelerator.

***Note: This document does not describe the detailed steps for md5 and sha1, see micropython &#91;hash official documentation&#93; https://docs.micropython.org/en/latest/library/hashlib.html***

### 2.1 Class sha256 {#21-类-sha256}

Description

The class sha256 is used to create a SHA256 hash object and selectively send data to it.

Syntax

```
uhashlib.sha256([data])
```



Parameters

| Parameter name   | Description       | Input/output |
| ---------- | ---------- | --------- |
| Your email (optional) | Binary data | Input      |

Return value

| Return value | Description |
| ------ | ---- |
| 0      | Success |
| Nonzero   | Failure |

Notes

No

Example

```
data = bytes([0]*64)
hash_obj = uhashlib.sha256(data)
hash_obj.update(data)
dgst = hash_obj.digest()
print(dgst)
```



Related topics

No

#### 2.1.1 Data update function update() {#211-数据更新函数-update}

Description

If binary data is required to be entered multiple times, the update() function can be called to update the data.

Syntax

```
obj.update(data)
```



Parameters

| Parameter name | Description           | Input/output |
| -------- | -------------- | --------- |
| data     | Enter binary data | Input      |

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

#### 2.1.2 Message summary function digest() {#212-消息摘要函数-digest}

Description

Returns the hash value of all input data.

***Note: In Micropython, using this function will complete the final calculation, not simply display the result, so it can only be called once, if you want to use the value more than once, save it in a variable.***

Syntax

```
dgst = hash.digest()
print(dgst)

/*********** note ***********/
a = hash.digest()
b = hash.digest() # Error
```



Parameters

No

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

#### 2.1.3 Hexadecimal message summary function hexdigest() {#213-十六进制消息摘要函数-hexdigest}

This method is not implemented. A similar effect can be achieved by using binascii.hexlify (hash.digest()).

## 3. Model procedures {#3-示例程序}

### Calculating the hash value {#计算-hash-值}

```
import uhashlib
import binascii

# init sha256 obj
obj = uhashlib.sha256()
# input data1
obj.update(b'hello')
# input data2
obj.update(b'world')
# compute digest
dgst = obj.digest()
print(binascii.hexlify(dgst))
# b'936a185caaa266bb9cbe981e9e05cb78cd732b0b3280eb944412bb6f8f8f07af'
```



## 4. Guidelines for use {#4-使用指南}

As of the current release, the uhashlib library has tested the following cases. Testing References *./tests/cipher/cipher.py*, start the kmv development board, enter the REPL and pass the command **import sdcard.app.tests.cipher.cipher** Run the test demo directly.

| Class       | Test case                  | Test results |
| -------- | -------------------------- | -------- |
| uhashlib | Call update() once to update data | pass     |
| uhashlib | Call update() multiple times to update data | pass     |
