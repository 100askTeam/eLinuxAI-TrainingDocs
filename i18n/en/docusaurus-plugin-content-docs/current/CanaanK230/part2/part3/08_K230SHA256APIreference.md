---
sidebar_position: 8
---

# K230 SHA256 API

## 1. Functional introduction {#1-功能介绍}

SHA256 is mainly used to calculate the hash value of data, and the SHA256 algorithm is implemented in big core rt-smart to calculate the hash value of data. The code logic is shown in the following diagram:

![sha256](../../../../../../../docs/CanaanK230/part2/part3/images/sha256.png)

## 2. API references {#2-api-参考}

The SHA256 module provides the following APIs:

- [kd_mpi_cipher_sha256](#21-kd_mpi_cipher_sha256)

### 2.1 kd_mpi_cipher_sha256

Description

Based on the incoming message, calculates the hash value of the message.

Syntax

kd_mpi_cipher_sha256(const void \*data, k_u32 len, k_u8 \*hash);

Parameters

| Parameter name        | Description                          | Input/output |
|-----------------|-------------------------------|-----------|
| data            | Messages received                      | Input      |
| len            | Length of incoming messages                    | Input      |
| hash            | The calculated hash value               | Output      |

Return value

| Return value  | Description                            |
|---------|---------------------------------|
| 0       | Success.                          |
| Nonzero    | Failed, refer to error code definition |

Chip-specific differences

No

Requirements

- Header files: mpi_cipher_api.h
- Library: libcipher.a

Notes

No

Example

No

Related topics

No

## 3. Debugging and printing information {#3-调试及打印信息}

Write a user-state application *sample_cipher.c* Test SHA256 functionality.

Test code has been written, located at *mpp/userapps/sample/sample_cipher* Under the catalogue, the specific debugging methods are as follows:

1. After the big core starts, enter *bin* (a) Catalogue;
1. Operations *sample_cipher.elf* (a) Procedures;
1. Print the information.

Specific printing information is as follows:

```shell
msh />cd bin/
msh /bin>./sample_cipher.elf
input = ''
digest: e3b0c442 98fc1c14 9afbf4c8 996fb924 27ae41e4 649b934c a495991b 7852b855
result: PASS

input = 'abc'
digest: ba7816bf 8f01cfea 414140de 5dae2223 b00361a3 96177a9c b410ff61 f20015ad
result: PASS

input = 'abcdbcdecdefdefgefghfghighijhijkijkljklmklmnlmnomnopnopq'
digest: 248d6a61 d20638b8 e5c02693 0c3e6039 a33ce459 64ff2167 f6ecedd4 19db06c1
result: PASS

input = 'The quick brown fox jumps over the lazy dog'
digest: d7a8fbb3 07d78094 69ca9abc b0082e4f 8d5651e4 6d3cdb76 2d02d0bf 37c9e592
result: PASS

input = 'The quick brown fox jumps over the lazy cog'
digest: e4c4d8f3 bf76b692 de791a17 3e053211 50f7a345 b46484fe 427f6acc 7ecc81be
result: PASS

input = 'bhn5bjmoniertqea40wro2upyflkydsibsk8ylkmgbvwi420t44cq034eou1szc1k0mk46oeb7ktzmlxqkbte2sy'
digest: 9085df2f 02e0cc45 5928d0f5 1b27b4bf 1d9cd260 a66ed1fd a11b0a3f f5756d99
result: PASS
```
