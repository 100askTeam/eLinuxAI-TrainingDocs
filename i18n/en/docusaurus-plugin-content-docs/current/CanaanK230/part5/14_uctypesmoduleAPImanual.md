---
sidebar_position: 14
---
# 2.1 uctypes API

## Introduction {#前言}

### Overview {#概述}

This document mainly describes the uctypes module API.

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

Access binary data in a structured way

The module implements an "external data interface" for MicroPython. The idea behind it is similar to CPython. `ctypes` Modules, but the actual API is different, flowline type and small size optimization. The basic idea of this module is to define a data structure layout with broadly the same functions as those allowed in the C language, and then access it by reference sub-fields using familiar dots.

> **Warning**
>
> The uctypes module allows access to any memory address of the machine (including I/O and control registers). Incautious use of it may result in crashes, data loss, and even hardware failure.
>
> **Also available in English `ustruct` Module**
>
> Standard Python methods for accessing binary data structures (not well extended to large and complex structures).

## 2. Structural description {#2-结构说明}

### 2.1. Example {#21-示例}

```
import uctypes

# Example 1: Subset of ELF file header
# https://wikipedia.org/wiki/Executable_and_Linkable_Format#File_header
ELF_HEADER = {
    "EI_MAG": (0x0 | uctypes.ARRAY, 4 | uctypes.UINT8),
    "EI_DATA": 0x5 | uctypes.UINT8,
    "e_machine": 0x12 | uctypes.UINT16,
}

# "f" is an ELF file opened in binary mode
buf = f.read(uctypes.sizeof(ELF_HEADER, uctypes.LITTLE_ENDIAN))
header = uctypes.struct(uctypes.addressof(buf), ELF_HEADER, uctypes.LITTLE_ENDIAN)
assert header.EI_MAG == b"\x7fELF"
assert header.EI_DATA == 1, "Oops, wrong endianness. Could retry with uctypes.BIG_ENDIAN."
print("machine:", hex(header.e_machine))


# Example 2: In-memory data structure, with pointers
COORD = {
    "x": 0 | uctypes.FLOAT32,
    "y": 4 | uctypes.FLOAT32,
}

STRUCT1 = {
    "data1": 0 | uctypes.UINT8,
    "data2": 4 | uctypes.UINT32,
    "ptr": (8 | uctypes.PTR, COORD),
}

# Suppose you have address of a structure of type STRUCT1 in "addr"
# uctypes.NATIVE is optional (used by default)
struct1 = uctypes.struct(addr, STRUCT1, uctypes.NATIVE)
print("x:", struct1.ptr[0].x)


# Example 3: Access to CPU registers. Subset of STM32F4xx WWDG block
WWDG_LAYOUT = {
    "WWDG_CR": (0, {
        # BFUINT32 here means size of the WWDG_CR register
        "WDGA": 7 << uctypes.BF_POS | 1 << uctypes.BF_LEN | uctypes.BFUINT32,
        "T": 0 << uctypes.BF_POS | 7 << uctypes.BF_LEN | uctypes.BFUINT32,
    }),
    "WWDG_CFR": (4, {
        "EWI": 9 << uctypes.BF_POS | 1 << uctypes.BF_LEN | uctypes.BFUINT32,
        "WDGTB": 7 << uctypes.BF_POS | 2 << uctypes.BF_LEN | uctypes.BFUINT32,
        "W": 0 << uctypes.BF_POS | 7 << uctypes.BF_LEN | uctypes.BFUINT32,
    }),
}

WWDG = uctypes.struct(0x40002c00, WWDG_LAYOUT)

WWDG.WWDG_CFR.WDGTB = 0b10
WWDG.WWDG_CR.WDGA = 1
print("Current counter:", WWDG.WWDG_CR.T)
```



### 2.2 Define the structure layout {#22定义结构布局}

The structure layout is defined by "descriptors" - a Python dictionary that encodes field names as keys, and as associative values to access other properties needed for them:

```
{
    "field1": <properties>,
    "field2": <properties>,
    ...
}
```



Currently, `uctypes` The offset for each field needs to be specified explicitly. The offset is given in bytes from the structure.

The following are examples of coding for different field types:

- Scale Type:

```
"field_name": offset | uctypes.UINT32
```



In other words, the value is a scale type identifier, and is performed or operated on with the field offset (in bytes) at the beginning of the structure.

- Recursive structure:

```
"sub": (offset, {
    "b0": 0 | uctypes.UINT8,
    "b1": 1 | uctypes.UINT8,
})
```



The value is a 2-element group, the first element of which is the offset, and the second is the structure descriptor dictionary (note: the offset in a recursive descriptor is related to the structure it defines). Of course, recursive structures can be specified not only by text dictionary, but also by reference by name to the structure descriptor dictionary (defined earlier).

- Array of original types:

```
"arr": (offset | uctypes.ARRAY, size | uctypes.UINT8),
```



That is, the value is a two-element group, the first element of which is the ARRAY marker OR with offset, and the second is the number of elements in the scale element type ORed array.

&#42;Polymer type array:

```
"arr2": (offset | uctypes.ARRAY, size, {"b": 0 | uctypes.UINT8}),
```



That is, the value is a three-element array, with the first element being the ARRAY symbol, which is associated with the offset, the second being the number of elements in the array, and the third being a descriptor of the element type.

&#42; Indicators pointing to the original type:

```
"ptr": (offset | uctypes.PTR, uctypes.UINT8),
```



That is, the value is a 2-element group, with the first element being the PTR mark OR with offset, and the second element being the scale element type.

&#42; Indicators for the type of agglomeration:

```
"ptr2": (offset | uctypes.PTR, {"b": 0 | uctypes.UINT8}),
```



That is, the value is a 2-element group, with the first element being the PTR mark OR with the offset, and the second element being a type descriptor for the pointed type.

&#42; Bit field:

```
"bitf0": offset | uctypes.BFUINT16 | lsbit << uctypes.BF_POS | bitsize << uctypes.BF_LEN,
```



That is, value is a scale value containing a given position domain (the type name is similar to the scale type but prefixed with "BF"), performs OR with the offset of the scale value containing the bit domain, and further performs "or" with the values of the bit position and bit length. The bit domain within the scale value shifts BF_POS and BF_LEN bits respectively. The bit domain position counts from the lowest effective bit of the scale (the position with 0), and is the number of rightmost digits in the field (in other words, it is the number of digits that the scale needs to shift to the right to extract the field).

In the above example, first the UINT16 value is extracted at offset 0 (this detail may be important when accessing hardware registers, requiring specific access size and alignment), then the rightmost bit is the range of lsbit bits of this UINT16, and length is the bitsize bits, which will be extracted.

Note that the bit-domain operation is independent of the target byte byte order, especially the above example will access the minimum valid byte of UINT16 in the small and large end structures. However, it depends on the minimum valid bit being numbered 0. Some targets may use different numbers in their native ABI, but "uctypes" always use the standardized numbers mentioned above.

## 3. API Description {#3-api描述}

### 3.1 Structure classes {#31-struct类}

```
class uctypes.struct(addr, descriptor, layout_type=NATIVE)
```



The "external data structure" object is instanced based on the structure address in memory, the descriptor (coded as a dictionary) and the layout type (see below).

Parameters

- addr: memory address
- descriptor: structure description
- layout_type: layout size end, optional parameter, default NATIVE

Return value

Structure class instance

### 3.2 sizeof

```
uctypes.sizeof(struct, layout_type=NATIVE)
```



Returns the size of the data structure in bytes. The struct parameter can be a structure class or a specific instanced structure object (or its cluster field).

Parameters

- struct: Description of a struct class or structure
- layout_type: layout size end, optional parameter, default NATIVE

Return value

Size of data structure

### 3.3 addressof

```
uctypes.addressof(obj)
```



Returns the address of the object. The parameter should be a byte, byte array or other object supporting the buffer protocol (the address of the buffer is actually returned).

Parameters

- obj: Objects that support the buffer protocol

Return value

Address of the object

### 3.4 bytes_at

```
uctypes.bytes_at(addr, size)
```



Capture memory as a byte object with a given address and size. Since the byte object is unchangeable, the memory is actually copied and copied into the byte object, so if the memory contents are later changed, the created object will retain its original value.

Parameters

- addr: given address
- size: given size

Return value

bytes object

### 3.5 bytearray_at

```
uctypes.bytearray_at(addr, size)
```



Capture memory of a given address and size as a bytearray object. Unlike the bytes_at() function above, memory is captured by reference, so it can also be written, and you will access the current value at the given memory address.

Parameters

- addr: given address
- size: given size

Return value

bytearray object

### 3.6 string_at

```
uctypes.string_at(addr, size=1048576)
```



Capture memory at the given address as a str object.string length not exceeding the specified size.

Parameters

- addr: given address
- size: Given size, optional parameter, default 1048576

Return value

str object

## 4. Definition of constants {#4-常量定义}

### 4.1 uctypes.LITTLE_ENDIAN

The layout type of the little-endian compression structure. (Packaging means that each field occupies the number of bytes defined in the descriptor, i.e. alignment is 1).

### 4.2 uctypes.BIG_ENDIAN

The layout type of the big-endian compression structure.

### 4.3 uctypes.NATIVE

Layout type of native structure - Data byte order and alignment corresponding to the ABI of the system running MicroPython.

### 4.4 uctypes.UINT8 uctypes.INT8 uctypes.UINT16 uctypes.INT16 uctypes.UINT32 uctypes.INT32 uctypes.UINT64 uctypes.INT64

Integer type of structure descriptor. Constants of 8, 16, 32 and 64 bit types are provided, including signed and unsigned.

### 4.5 uctypes.FLOAT32 uctypes.FLOAT64

The floating point type of the structure descriptor.

### 4.6 uctypes.VOID

VOID is an alias for UINT8, used to define C's void pointers conveniently: (uctypes.PTR, uctypes.VOID).

### 4.7 uctypes.PTR uctypes.ARRAY

Enter the pointer and array constants. Note that the structure has no explicit constant, it is implicit: a cluster type without PTR or ARRAY labels is a structure.

## 5. Structural descriptors and instanced structure objects {#5-结构描述符和实例化结构对象}

Given a structure descriptor dictionary and its layout type, you can use `uctypes.struct（）` The constructor function instances a specific instance of the structure at a given memory address. The memory address usually comes from one of the following sources:

&#42; Predefined addresses for accessing hardware registers on bare-metal systems. Find these addresses in the datasheets of specific MCUs/SoCs.

&#42; As a return value for calling certain FFI (external function interface) functions.

&#42;Comes from uctypes.addressof(), when you want to pass arguments to FFI functions, or access some data on I/O (e.g., data read from files or network sockets).

## 6. Structural objects {#6-结构对象}

The structure object allows access to a single field using the standard point expression: &#96;my_struct.substruct1.field1'. If the field is of the scale type, obtaining it will produce the original value (Python integer or floating point number) corresponding to the value contained in the field. Scale fields can also be assigned to.

If a field is an array, its elements can be accessed using the standard underscore operator &#91;&#93; - both reading and assigning.

If a field is a pointer, it can be de-referenced using the &#91;0&#93; syntax (equivalent to the C &#42; operator, although &#91;0&#93; also applies to C). It is also supported to use other integer values (but 0) for subscription pointers, which have the same semantics as in C.

In general, access structure fields usually follow C syntax, except for pointer dereferences when you need to use the &#91;0&#93; operator instead of &#42;.

## 7. Limitations {#7-限制}

- Accessing non-scale fields will result in allocating intermediate objects to represent them. This means that special attention should be paid to the structures that the layout needs to access when memory allocation is disabled (for example, from interrupts).
  - Avoid accessing nested structures. For example, instead of mcu_registers.peripheral_a.register1, define a separate layout descriptor for each peripheral, which is accessed as peripheral_a.register1. Or cache only specific peripherals: peripheral_a = mcu_registers.peripheral_a. If the register consists of multiple domains, a cache reference to a specific register is needed: reg_a = mcu_registers.peripheral_a.reg_a.
  - Avoid using other non-scale data, such as arrays. For example, use peripheral_a.register0 instead of peripheral_a.register &#91;0&#93;. Similarly, another method is to cache the intermediate value, for example register0 = peripheral_a.register &#91;0&#93;.
- `uctypes` The exact range of support is considered to be the detail of implementation, and it is generally recommended to split the structure definition into maximum values from several thousand bytes to tens of thousands of bytes. In most cases, this is a natural case, for example, defining all the MCU registers (extended to 32-bit address space) in one structure makes no sense, but rather defines external blocks through external blocks.
