---
sidebar_position: 11
---
# 1.1 ucryptolib API

## Introduction {#前言}

### Overview {#概述}

This document mainly describes the decryption algorithm library - ucryptolib in the CanMV project.

### Audience {#读者对象}

This guide is intended for:

- Technical support engineers
- Software developers

### Abbreviations {#缩略词定义}

| Abbreviations | Description                         |
| ---- | ---------------------------- |
| AES  | Advanced Encryption Standard |
| GCM  | Galois/Counter Mode          |

### Revision history {#修订记录}

| Document version number | Note on amendment                          | Modifiers | Date       |
| ---------- | --------------------------------- | ------ | ---------- |
| V1.0       | First edition                              | Yang Fan   | 2023-09-15 |
| V1.1       | Modification of the sample procedures and addition of a user guide        | Yang Fan   | 2023-10-10 |
| V1.2       | Increase AES-ECB/CBC/CTR Software generation implementation | Yang Fan   | 2023-10-13 |

## 1. Overview {#1-概述}

The Ucryptolib library provided by AES-ECB/CBC/CTR, AES-GCM, SM4 with decryption function.AES-ECB/CBC/CTR The three modes are implemented by software source micropython, and AES-GCM and SM4 are accelerated by underlying hardware accelerators.

***Note: This document will not introduce AES-ECB/CBC/CTR The three modes of decryption are described in detail in Micropython. [Cryptolib official documentation](https://docs.micropython.org/en/latest/library/cryptolib.html)***

## 2. API Description {#2-api描述}

The Ucryptolib library provides two classes, aes and sm4, which implement two functions, encrypt() for encryption and decrypt() for decryption.

### 2.1 Class aes {#21-类-aes}

Description

The class aes is used to initialize an AES-GCM international decryption object, thus completing the encryption/decryption operation. At the same time, in the AES-GCM decryption algorithm, key, mode, IV, and AAD must be entered during initialization.

***Note: After initialization, the decryption object can only be used for encryption or decryption operations, and it is not allowed to create a password object that can be used for both encryption and decryption operations.***

Syntax

```
ucryptolib.aes((key, mode, IV, AAD))
```



Parameters

| Parameter name | Description                                                         | Input/output |
| -------- | ------------------------------------------------------------ | --------- |
| key      | Decryption key, supported key length 256 bits                        | Input      |
| mode     | Decryption mode, supported decryption mode is AES-GCM, here set mode=0 | Input      |
| IV       | Initialization vector, supported IV length 12 bytes                        | Input      |
| AAD      | Additional data                                                     | Input      |

Return value

| Return value | Description |
| ------ | ---- |
| 0      | Success |
| Nonzero   | Failure |

Notes

No

Example

```
/**********encrypt************/
key = b'\x24\x50\x1a\xd3\x84\xe4\x73\x96\x3d\x47\x6e\xdc\xfe\x08\x20\x52\x37\xac\xfd\x49\xb5\xb8\xf3\x38\x57\xf8\x11\x4e\x86\x3f\xec\x7f'
iv = b'\x9f\xf1\x85\x63\xb9\x78\xec\x28\x1b\x3f\x27\x94'
aad = b'\xad\xb5\xec\x72\x0c\xcf\x98\x98\x50\x00\x28\xbf\x34\xaf\xcc\xbc\xac\xa1\x26\xef'
pt = b'\x27'

crypto = ucryptolib.aes(key, 0, iv, aad)
inbuf = pt
outbuf = bytearray(17)
crypto.encrypt(inbuf, outbuf)

/**********decrypt************/
ct = b'\xeb'
tag = b'\x63\x35\xe1\xd4\x9e\x89\x88\xea\xc4\x8e\x42\x19\x4e\x5f\x56\xdb'
crypto = ucryptolib.aes(key, 0, iv, aad)
inbuf = ct + tag
outbuf = bytearray(1)
crypto.decrypt(inbuf, outbuf)
```



Related topics

No

#### 2.1.1 Encryption function encrypt() {#211-加密函数-encrypt}

Description

Encryption of input data. Input data is stored in inbuf, and the encryption results are stored in the output buffer outbuf if:

1. If no outbuf is given, the encryption function encrypt() will return an object of the bytes type;
2. If outbuf is given and outbuf = inbuf, the data will be encrypted locally.

Syntax

```
crypto.encrypt(inbuf[, outbuf])
```



Parameters

| Parameter name     | Description                               | Input/output |
| ------------ | ---------------------------------- | --------- |
| inbuf        | Input buffer area, store plaintext data to be encrypted   | Input      |
| Outbuf (optional) | Output buffer, storing encrypted completed ciphertext data | Input      |

Return value

| Return value | Description |
| ------ | ---- |
| 0      | Success |
| Nonzero   | Failure |

Notes

The returned data (ciphertext data) is in the format: ciphertext + TAG, with a fixed TAG length of 16 bytes.

Example

No

Related topics

No

#### 2.1.2 Decryption function decrypt() {#212-解密函数-decrypt}

Description

The input data is stored in inbuf, and the decryption results are stored in the output buffer outbuf, if:

1. If no outbuf is given, the decrypt function decrypt() will return an object of the bytes type;
2. If outbuf is given and outbuf = inbuf, the data will be decrypted locally.

Syntax

```
crypto.decrypt(inbuf[, outbuf])
```



Parameters

| Parameter name     | Description                               | Input/output |
| ------------ | ---------------------------------- | --------- |
| inbuf        | Input buffer area, storing the ciphertext data to be decrypted   | Input      |
| Outbuf (optional) | Output buffer, storing decrypted plaintext data | Input      |

Return value

| Return value | Description |
| ------ | ---- |
| 0      | Success |
| Nonzero   | Failure |

Notes

The returned decrypted data (plain text data) is in the format: plain text.

Example

No

Related topics

No

### 2.2 Class sm4 {#22-类-sm4}

Description

The sm4 class is used to initialize a secret and decrypt object, thus completing the encryption/decryption operation.

***Note: After initialization, the decryption object can only be used for encryption or decryption operations, and it is not allowed to create a password object that can be used for both encryption and decryption operations.***

Syntax

```
ucryptolib.sm4((key, mode[, IV]))
```



Parameters

| Parameter name | Description                                                         | Input/output |
| -------- | ------------------------------------------------------------ | --------- |
| key      | Decryption key, supported key length 128 bits                        | Input      |
| mode     | Plus decryption mode, supported by the following modes: ecb/cbc/cfb/ofb/ctrMode is 1/2/3/5/6 | Input      |
| IV (optional) | Initialization vector, supported IV length 20 bytes                        | Input      |

Return value

| Return value | Description |
| ------ | ---- |
| 0      | Success |
| Nonzero   | Failure |

Notes

No

Example

```
/**********encrypt************/
key = b'\x01\x23\x45\x67\x89\xab\xcd\xef\xfe\xdc\xba\x98\x76\x54\x32\x10'
iv = b'\x00\x01\x02\x03\x04\x05\x06\x07\x08\x09\x0a\x0b\x0c\x0d\x0e\x0f'
pt = b'\xaa\xaa\xaa\xaa\xbb\xbb\xbb\xbb\xcc\xcc\xcc\xcc\xdd\xdd\xdd\xdd\xee\xee\xee\xee\xff\xff\xff\xff\xaa\xaa\xaa\xaa\xbb\xbb\xbb\xbb'
crypto = ucryptolib.sm4(key, 2, iv)
inbuf = pt
outbuf = bytearray(32)
crypto.encrypt(inbuf, outbuf)

/**********decrypt************/
ct = b'\x78\xeb\xb1\x1c\xc4\x0b\x0a\x48\x31\x2a\xae\xb2\x04\x02\x44\xcb\x4c\xb7\x01\x69\x51\x90\x92\x26\x97\x9b\x0d\x15\xdc\x6a\x8f\x6d'
crypto = ucryptolib.sm4(key, 2, iv)
inbuf = ct
outbuf = bytearray(32)
crypto.decrypt(inbuf, outbuf)
```



Related topics

No

#### 2.2.1 Encryption function encrypt() {#221-加密函数-encrypt}

Description

Encryption of input data. Input data is stored in inbuf, and the encryption results are stored in the output buffer outbuf if:

1. If no outbuf is given, the encryption function encrypt() will return an object of the bytes type;
2. If outbuf is given and outbuf = inbuf, the data will be encrypted locally.

Syntax

```
crypto.encrypt(inbuf[, outbuf])
```



Parameters

| Parameter name     | Description                               | Input/output |
| ------------ | ---------------------------------- | --------- |
| inbuf        | Input buffer area, store plaintext data to be encrypted   | Input      |
| Outbuf (optional) | Output buffer, storing encrypted completed ciphertext data | Input      |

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

#### 2.2.2 Decryption function decrypt() {#222-解密函数-decrypt}

Description

The input data is stored in inbuf, and the decryption results are stored in the output buffer outbuf, if:

1. If no outbuf is given, the decrypt function decrypt() will return an object of the bytes type;
2. If outbuf is given and outbuf = inbuf, the data will be decrypted locally.

Syntax

```
crypto.decrypt(inbuf[, outbuf])
```



Parameters

| Parameter name     | Description                               | Input/output |
| ------------ | ---------------------------------- | --------- |
| inbuf        | Input buffer area, storing the ciphertext data to be decrypted   | Input      |
| Outbuf (optional) | Output buffer, storing decrypted plaintext data | Input      |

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

## 3. Model procedures {#3-示例程序}

### 3.1 aes and decryption {#31-aes-加解密}

```
/********** AES-GCM encrypt ************/
import ucryptolib

# key(256 bytes)
key = b'\x24\x50\x1a\xd3\x84\xe4\x73\x96\x3d\x47\x6e\xdc\xfe\x08\x20\x52\x37\xac\xfd\x49\xb5\xb8\xf3\x38\x57\xf8\x11\x4e\x86\x3f\xec\x7f'
# iv(12 bytes)
iv = b'\x9f\xf1\x85\x63\xb9\x78\xec\x28\x1b\x3f\x27\x94'
# aad(20 bytes)
aad = b'\xad\xb5\xec\x72\x0c\xcf\x98\x98\x50\x00\x28\xbf\x34\xaf\xcc\xbc\xac\xa1\x26\xef'
# plaintext(51 bytes)
pt = b'\x27\xf3\x48\xf9\xcd\xc0\xc5\xbd\x5e\x66\xb1\xcc\xb6\x3a\xd9\x20\xff\x22\x19\xd1\x4e\x8d\x63\x1b\x38\x72\x26\x5c\xf1\x17\xee\x86\x75\x7a\xcc\xb1\x58\xbd\x9a\xbb\x38\x68\xfd\xc0\xd0\xb0\x74\xb5\xf0\x1b\x2c'
ct = b'\xeb\x7c\xb7\x54\xc8\x24\xe8\xd9\x6f\x7c\x6d\x9b\x76\xc7\xd2\x6f\xb8\x74\xff\xbf\x1d\x65\xc6\xf6\x4a\x69\x8d\x83\x9b\x0b\x06\x14\x5d\xae\x82\x05\x7a\xd5\x59\x94\xcf\x59\xad\x7f\x67\xc0\xfa\x5e\x85\xfa\xb8'
tag = b'\xbc\x95\xc5\x32\xfe\xcc\x59\x4c\x36\xd1\x55\x02\x86\xa7\xa3\xf0'
# init cipher object(aes-gcm)
crypto = ucryptolib.aes(key, 0, iv, aad)
inbuf = pt
# outbuf = ciphertext + tag
outbuf = bytearray(67)
crypto.encrypt(inbuf, outbuf).hex(' ')

/********** AES-GCM decrypt ************/
crypto = ucryptolib.aes(key, 0, iv, aad)
# ciphertext + tag
inbuf = ct + tag
outbuf = bytearray(51)
crypto.decrypt(inbuf, outbuf).hex(' ')
```



### 3.2 sm4 and decryption {#32-sm4-加解密}

```
import ucryptolib

/********** SM4-ECB encrypt ************/
# key(128 bits)
key = b'\x01\x23\x45\x67\x89\xab\xcd\xef\xfe\xdc\xba\x98\x76\x54\x32\x10'
iv = b'\x00\x01\x02\x03\x04\x05\x06\x07\x08\x09\x0a\x0b\x0c\x0d\x0e\x0f'
# plaintext(32 bytes)
pt = b'\xaa\xaa\xaa\xaa\xbb\xbb\xbb\xbb\xcc\xcc\xcc\xcc\xdd\xdd\xdd\xdd\xee\xee\xee\xee\xff\xff\xff\xff\xaa\xaa\xaa\xaa\xbb\xbb\xbb\xbb'
ct = b'\x5e\xc8\x14\x3d\xe5\x09\xcf\xf7\xb5\x17\x9f\x8f\x47\x4b\x86\x19\x2f\x1d\x30\x5a\x7f\xb1\x7d\xf9\x85\xf8\x1c\x84\x82\x19\x23\x04'
# init cipher object(sm4-ebc)
crypto = ucryptolib.sm4(key, 1)
inbuf = pt
outbuf = bytearray(32)
crypto.encrypt(inbuf, outbuf).hex(' ')

/********** SM4-EBC decrypt ************/
# init cipher object(aes-ebc)
crypto = ucryptolib.sm4(key, 1)
inbuf = ct
outbuf = bytearray(32)
crypto.decrypt(inbuf, outbuf).hex(' ')
```



## 4. Guidelines for use {#4-使用指南}

As of the current release, the ucryptolib library has tested the following cases. *./tests/cipher/cipher.py*, start the kmv development board, enter the REPL and pass the command **import sdcard.app.tests.cipher.cipher** Run the test demo directly.

| Class      | Methods              | Test case                       | Test results |
| ------- | ----------------- | ------------------------------- | -------- |
| aes-gcm | encrypt / decrypt | ivlen=12, ptlen=0, aadlen=0     | pass     |
|         |                   | ivlen=12, ptlen=1, aadlen=20    | pass     |
|         |                   | ivlen=12, ptlen=51, aadlen=0    | pass     |
|         |                   | ivlen=12, ptlen=51, aadlen=20   | pass     |
| sm4-ecb | encrypt / decrypt | keybits=128, ptlen=32           | pass     |
| sm4-cbc | encrypt / decrypt | keybits=128, ivlen=16, ptlen=32 | pass     |
| sm4-cfb | encrypt / decrypt | keybits=128, ivlen=16, ptlen=32 | pass     |
| sm4-ofb | encrypt / decrypt | keybits=128, ivlen=16, ptlen=32 | pass     |
| sm4-ctr | encrypt / decrypt | keybits=128, ivlen=16, ptlen=64 | pass     |
