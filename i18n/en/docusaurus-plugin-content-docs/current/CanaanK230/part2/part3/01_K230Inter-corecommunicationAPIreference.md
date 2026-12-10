---
sidebar_position: 1
---

# K230 inter-core communication API

## 1. Overview {#1-概述}

### 1.1. Overview {#11-概述}

This document describes the relevant aspects of K230 isomeric internuclear communication.

#### 1.1.1 Inter-nuclear communication implementation {#111-核间通讯实现原理}

![Low confidence description was generated automatically](../../../../../../../docs/CanaanK230/part2/part3/images/91c0f5a20c9460bd6c865a704f7b9404.png)



- Shared memory for the big little core to send specific content of communication messages
- Shared memory management is used to identify attributes of communication messages such as address, size, port number, etc.
- Mailbox implements a notification mechanism after sending a message in the little core by interruption

#### 1.1.2 Memory space usage {#112-内存空间使用}

The data shared memory area used by the little core is currently designed to be 1M space, with the sending and receiving of each 512KB space for the party involved in communication. The shared memory area used to maintain each kernel state is 4KB.

### 1.2 Functional description {#12-功能描述}

#### 1.2.1 IPCMSG

IPCMSG is a K230 little core component for communication in user state, mainly used to send control type messages. The module includes service add delete, message creation delete, disconnect, send messages and other functions. Support three message sending methods, sending asynchronous messages, sending synchronous messages, and sending messages that do not require the other party to reply. Synchronous messages support timeout mechanism, user can call API can be customized setting timeout time. Messages that need to be replied, if the response message is received after 60 seconds of sending, the reply message will be discarded.

#### 1.2.2 DATAFIFO

DATAFIFO is a core-to-core communication component used by the K230 little core when performing large data interactions (such as encoding data) in the user state. Internally, it mainly uses shared memory to complete data interactions, data is passed by pointers, data content is not copied, and data receipt and transmission notification relies on thread queries.

DATAFIFO Mainly comprises circuit opening, closing, data writing and reading, and other control commands

## 2. API references {#2-api-参考}

### 2.1 IPCMSG

The function module provides the following APIs:

- [kd_ipcmsg_add_service](#211-kd_ipcmsg_add_service)
- [kd_ipcmsg_del_service](#212-kd_ipcmsg_del_service)
- [kd_ipcmsg_try_connect](#213-kd_ipcmsg_try_connect)
- [kd_ipcmsg_connect](#214-kd_ipcmsg_connect)
- [kd_ipcmsg_disconnect](#215-kd_ipcmsg_disconnect)
- [kd_ipcmsg_is_connect](#216-kd_ipcmsg_is_connect)
- [kd_ipcmsg_send_only](#217-kd_ipcmsg_send_only)
- [kd_ipcmsg_send_async](#218-kd_ipcmsg_send_async)
- [kd_ipcmsg_send_sync](#219-kd_ipcmsg_send_sync)
- [kd_ipcmsg_run](#2110-kd_ipcmsg_run)
- [kd_ipcmsg_create_message](#2111-kd_ipcmsg_create_message)
- [kd_ipcmsg_create_resp_message](#2112-kd_ipcmsg_create_resp_message)
- [kd_ipcmsg_destory_message](#2113-kd_ipcmsg_destroy_message)

#### 2.1.1 kd_ipcmsg_add_service

Description

Add a service

Syntax

k_s32 kd_ipcmsg_add_service(const k_char\* pszServiceName, const [k_ipcmsg_connect_s](#314-k_ipcmsg_connect_s)* pstConnectAttr);

Parameters

| **Parameter name**         | **Description**                          | **Input/output** |
|-----------------|-------------------------------|-----------|
| pszServiceName  | The name pointer of the service.            | Input      |
| pstConnectAttr  | The property tree of the connecting end server.  | Input      |

Return value

| **Return value**   | **Description**                            |
|---------|---------------------------------|
| 0       | Success.                          |
| Nonzero    | Failure. The value is [Error code](#41-ipcmsg) |

Chip-specific differences

No

Requirements

- Header files: k_comm_ipcmsg.h k_ipcmsg.h
- Library: libipcmsg.a

Notes

The client and service are the same.

The same port number is used to communicate, so a service can correspond to a client.

Example

No

Related topics

[kd_ipcmsg_del_service](#212-kd_ipcmsg_del_service)

#### 2.1.2 kd_ipcmsg_del_service

Description

Delete a service

Syntax

k_s32 kd_ipcmsg_del_service(const k_char* pszServiceName);

Parameters

| **Parameter name**         | **Description**                                                              | **Input/output** |
|-----------------|-------------------------------------------------------------------|-----------|
| pszServiceName  | The name pointer of the service. Maximum length of service name: K_IPCMSG_MAX_SERVICENAME_LEN. | Input      |

Return value

| **Return value**   | **Description**                            |
|---------|---------------------------------|
| 0       | Success.                          |
| Nonzero    | Failure. The value is [Error code](#41-ipcmsg) |

Chip-specific differences

No

Requirements

- Header files: k_comm_ipcmsg.h k_ipcmsg.h
- Library: libipcmsg.a

Notes

No

Example

No

Related topics

[kd_ipcmsg_create_resp_message](#2112-kd_ipcmsg_create_resp_message)

#### 2.1.3 kd_ipcmsg_try_connect

Description

Non-blocking connections

Syntax

k_s32 kd_ipcmsg_try_connect(k_s32\* ps32Id, const k_char\* pszServiceName, [k_ipcmsg_handle_fn_ptr](#316-k_ipcmsg_handle_fn_ptr) pfnMessageHandle);

Parameters

| **Parameter name**           | **Description**                | **Input/output** |
|-------------------|---------------------|-----------|
| ps32Id            | Message communication ID pointer.  | Output      |
| pszServiceName    | Service name pointer.      | Input      |
| pfnMessageHandle  | Message processing callback function.  | Input      |

Return value

| **Return value**   | **Description**                            |
|---------|---------------------------------|
| 0       | Success.                          |
| Nonzero    | Failure. The value is [Error code](#41-ipcmsg) |

Chip-specific differences

No

Requirements

- Header files: k_comm_ipcmsg.h k_ipcmsg.h
- Library: libipcmsg.a

Notes

No

Example

No

Related topics

[kd_ipcmsg_connect](#214-kd_ipcmsg_connect)

[kd_ipcmsg_disconnect](#215-kd_ipcmsg_disconnect)

#### 2.1.4 kd_ipcmsg_connect

Description

Blocking connections

Syntax

k_s32 kd_ipcmsg_connect(k_s32\* ps32Id, const k_char\* pszServiceName, [k_ipcmsg_handle_fn_ptr](#316-k_ipcmsg_handle_fn_ptr) pfnMessageHandle);

Parameters

| **Parameter name**           | **Description**                | **Input/output** |
|-------------------|---------------------|-----------|
| ps32Id            | Message communication ID pointer.  | Output      |
| pszServiceName    | Service name pointer.      | Input      |
| pfnMessageHandle  | Message processing functions.      | Input      |

Return value

| **Return value**   | **Description**                            |
|---------|---------------------------------|
| 0       | Success.                          |
| Nonzero    | Failure. The value is [Error code](#41-ipcmsg) |

Chip-specific differences

No

Requirements

- Header files: k_comm_ipcmsg.h k_ipcmsg.h
- Library: libipcmsg.a

Notes

No

Example

No

Related topics

[kd_ipcmsg_try_connect](#213-kd_ipcmsg_try_connect)

[kd_ipcmsg_disconnect](#215-kd_ipcmsg_disconnect)

#### 2.1.5 kd_ipcmsg_disconnect

Description

Disconnect

Syntax

k_s32 kd_ipcmsg_disconnect(k_s32 s32Id);

Parameters

| **Parameter name**   | **Description**           | **Input/output** |
|-----------|----------------|-----------|
| s32Id     | Message communication ID.  | Input      |

Return value

| **Return value**   | **Description**                            |
|---------|---------------------------------|
| 0       | Success.                          |
| Nonzero    | Failure. The value is [Error code](#41-ipcmsg) |

Chip-specific differences

No

Requirements

- Header files: k_comm_ipcmsg.h k_ipcmsg.h
- Library: libipcmsg.a

Notes

No

Example

No

Related topics

[kd_ipcmsg_try_connect](#213-kd_ipcmsg_try_connect)

[kd_ipcmsg_connect](#214-kd_ipcmsg_connect)

#### 2.1.6 kd_ipcmsg_is_connect

Description

Whether the message communication is connected.

Syntax

k_bool kd_ipcmsg_is_connect(k_s32 s32Id);

Parameters

| **Parameter name**   | **Description**           | **Input/output** |
|-----------|----------------|-----------|
| s32Id     | Message communication ID.  | Input      |

Return value

| **Return value**    | **Description**         |
|----------|--------------|
| K_TRUE   | Connection status.   |
| K_FALSE  | Non-connected state. |

Chip-specific differences

No

Requirements

- Header files: k_comm_ipcmsg.h k_ipcmsg.h
- Library: libipcmsg.a

Notes

No

Example

No

Related topics

#### 2.1.7 kd_ipcmsg_send_only

Description

Only sends messages to the peer, does not receive return values from the peer

Syntax

k_s32 kd_ipcmsg_send_only(k_s32 s32Id, [k_ipcmsg_message_s](#315-k_ipcmsg_messsage_s) *pstRequest);

Parameters

| **Parameter name**     | **Description**                | **Input/output** |
|-------------|---------------------|-----------|
| s32Id       | Message service ID.       | Input      |
| pstRequest  | The pointer to the message structure.  | Input      |

Return value

| **Return value**  | **Description**                        |
|-------------|---------------------------------|
| 0           | Success.                          |
| Nonzero        | Failure. The value is [Error code](#41-ipcmsg) |

Chip-specific differences

No

Requirements

- Header files: k_comm_ipcmsg.h k_ipcmsg.h
- Library: libipcmsg.a

Notes

No

Example

No

Related topics

#### 2.1.8 kd_ipcmsg_send_async

Description

Send asynchronous messages. This interface is a non-blocking interface, returning the message to the right end after sending it, without waiting for the message command to be processed.

If this interface is called to send a reply message, no end-to-end response is required, otherwise the end-to-end response is required

Syntax

k_s32 kd_ipcmsg_send_async(k_s32 s32Id, [k_ipcmsg_message_s](#315-k_ipcmsg_messsage_s)* pstMsg, k_ipcmsg_resphandle_fn_ptr pfnRespHandle);

Parameters

| **Parameter name**        | **Description**                                                                   | **Input/output** |
|----------------|------------------------------------------------------------------------|-----------|
| s32Id          | Message service ID.                                                          | Input      |
| pstMsg         | Message indicator.                                                             | Input      |
| pfnRespHandle  | The function to process message responses. It can be NULL when sending a response message, but otherwise it is not allowed to be NULL. | Input      |

Return value

| **Return value**   | **Description**                            |
|---------|---------------------------------|
| 0       | Success.                          |
| Nonzero    | Failure. The value is [Error code](#41-ipcmsg) |

Chip-specific differences

No

Requirements

- Header files: k_comm_ipcmsg.h k_ipcmsg.h
- Library: libipcmsg.a

Notes

No

Example

No

Related topics

#### 2.1.9 kd_ipcmsg_send_sync

Description

Send synchronous messages. This interface blocks waiting for the end message command to be processed before returning.

Syntax

k_s32 kd_ipcmsg_send_sync(k_s32 s32Id, [k_ipcmsg_message_s](#315-k_ipcmsg_messsage_s)* pstMsg, [k_ipcmsg_message_s](#315-k_ipcmsg_messsage_s)** ppstMsg, k_s32 s32TimeoutMs);

Parameters

| **Parameter name**       | **Description**                    | **Input/output** |
|---------------|-------------------------|-----------|
| s32Id         | Message service ID.           | Input      |
| pstMsg        | Message indicator.              | Input      |
| ppstMsg       | The pointer of the pointer to reply to the message.  | Output      |
| s32TimeoutMs  | Timeout. Unit: ms.    | Input      |

Return value

| **Return value**   | **Description**                            |
|---------|---------------------------------|
| 0       | Success.                          |
| Nonzero    | Failure. The value is [Error code](#41-ipcmsg) |

Chip-specific differences

No

Requirements

- Header files: k_comm_ipcmsg.h k_ipcmsg.h
- Library: libipcmsg.a

Notes

If this interface timeouts, internal calls will be made [kd_ipcmsg_destory_message](#2113-kd_ipcmsg_destroy_message)&#42;ppstMsg

The interface is time-out and the message is destroyed once, since the same message cannot be destroyed repeatedly.

Handling of reply messages

Example

No

Related topics

#### 2.1.10 kd_ipcmsg_run

Description

Message processing functions

Syntax

k_void kd_ipcmsg_run(k_s32 s32Id);

Parameters

| **Parameter name**   | **Description**           | **Input/output** |
|-----------|----------------|-----------|
| s32Id     | Message service ID.  | Input      |

Return value

| **Return value**   | **Description** |
|---------|------|
| void    | No   |

Chip-specific differences

No

Requirements

- Header files: k_comm_ipcmsg.h k_ipcmsg.h
- Library: libipcmsg.a

Notes

No

Example

No

Related topics

#### 2.1.11 kd_ipcmsg_create_message

Description

Create a message

Syntax

[k_ipcmsg_message_s *](#315-k_ipcmsg_messsage_s)kd_ipcmsg_create_message(k_u32 u32Module, k_u32 u32CMD, k_void*
pBody, k_u32 u32BodyLen);

Parameters

| **Parameter name**     | **Description**                                                       | **Input/output** |
|-------------|------------------------------------------------------------|-----------|
| u32Module   | Module ID. Created by the user, used to distinguish different messages from different modules.          | Input      |
| u32CMD      | u32CMD Command ID. Created by the user to distinguish different commands under the same module. | Input      |
| pBody       | Message body pointer                                                 | Input      |
| u32BodyLen  | Message body size                                                 | Input      |

Return value

| **Return value**                 | **Description**             |
|-----------------------|------------------|
| k_ipcmsg_message_s*  | Message structure pointer. |
| null                  | Message creation failed     |

Chip-specific differences

No

Requirements

- Header files: k_comm_ipcmsg.h k_ipcmsg.h
- Library: libipcmsg.a

Notes

No

Example

No

Related topics

[kd_ipcmsg_destory_message](#2113-kd_ipcmsg_destroy_message)

#### 2.1.12 kd_ipcmsg_create_resp_message

Description

Create a reply message

Syntax

[k_ipcmsg_message_s](#315-k_ipcmsg_messsage_s)\* kd_ipcmsg_create_resp_message([k_ipcmsg_message_s](#315-k_ipcmsg_messsage_s)\* pstRequest, k_s32 s32RetVal, k_void* pBody, k_u32 u32BodyLen);

Parameters

| **Parameter name**     | **Description**                    | **Input/output** |
|-------------|-------------------------|-----------|
| pstRequest  | The pointer to the requested message.        | Input      |
| s32RetVal   | Returns the value.            | Input      |
| pBody       | The message body pointer for the reply message.  | Input      |
| u32BodyLen  | The message body size of the reply message.  | Input      |

Return value

| **Return value**                 | **Description**             |
|-----------------------|------------------|
| k_ipcmsg_message_s*  | Message structure pointer. |
| null                  | Message creation failed     |

Chip-specific differences

No

Requirements

- Header files: k_comm_ipcmsg.h k_ipcmsg.h
- Library: libipcmsg.a

Notes

No

Example

No

Related topics

[kd_ipcmsg_destory_message](#2113-kd_ipcmsg_destroy_message)

#### 2.1.13 kd_ipcmsg_destroy_message

Description

Destruction of messages

Syntax

k_void kd_ipcmsg_destroy_message([k_ipcmsg_message_s](#315-k_ipcmsg_messsage_s)* pstMsg);

Parameters

| **Parameter name**   | **Description**        | **Input/output** |
|-----------|-------------|-----------|
| pstMsg    | Message indicator.  | Input      |

Return value

| **Return value**   | **Description** |
|---------|------|
| k_void  | No   |

Chip-specific differences

No

Requirements

- Header files: k_comm_ipcmsg.h k_ipcmsg.h
- Library: libipcmsg.a

Notes

No support for repeated destruction of the same message, otherwise it will lead to system anomalies.

Example

No

Related topics

[kd_ipcmsg_create_message](#2111-kd_ipcmsg_create_message)

[kd_ipcmsg_create_resp_message](#2112-kd_ipcmsg_create_resp_message)

### 2.2 DATAFIFO

The function module provides the following APIs:

- [kd_datafifo_open](#221-kd_datafifo_open)
- [kd_datafifo_open_by_addr](#222-kd_datafifo_open_by_addr)
- [kd_datafifo_close](#223-kd_datafifo_close)
- [kd_datafifo_read](#224-kd_datafifo_read)
- [kd_datafifo_write](#225-kd_datafifo_write)
- [kd_datafifo_cmd](#226-kd_datafifo_cmd)

#### 2.2.1 kd_datafifo_open

Description

Open the data path.

Syntax

k_s32 kd_datafifo_open([k_datafifo_handle](#321-k_datafifo_handle)\* Handle, [k_datafifo_params_s](#325-k_datafifo_params_s)\* pstParams)

Parameters

| **Parameter name**    | **Description**                | **Input/output** |
|------------|---------------------|-----------|
| Handle     | Data Pass Handle.      | Output      |
| pstParams  | Data path parameter pointer.  | Input      |

Return value

| **Return value**   | **Description**                                |
|---------|-------------------------------------|
| 0       | Success.                              |
| Nonzero    | Failure. The value is [Error code](#42-datafifo)。 |

Chip-specific differences

No

Requirements

- Header files: k_datafifo.h
- Library: libdatafifo.a

Notes

No

Example

No

#### 2.2.2 kd_datafifo_open_by_addr

Description

Open data paths through physical addresses.

Syntax

k_s32 kd_datafifo_open_by_addr([k_datafifo_handle](#321-k_datafifo_handle) \*Handle, [k_datafifo_params_s](#325-k_datafifo_params_s) *pstParams, k_u64 u64Phyaddr)

Parameters

| **Parameter name**     | **Description**                  | **Input/output** |
|-------------|-----------------------|-----------|
| Handle      | Data Pass Handle.        | Output      |
| pstParams   | Data path parameter pointer.    | Input      |
| u32PhyAddr  | The physical address of the data cache.  | Input      |

Return value

| **Return value**   | **Description**                                |
|---------|-------------------------------------|
| 0       | Success.                              |
| Nonzero    | Failure. The value is [Error code](#42-datafifo)。 |

Chip-specific differences

No

Requirements

- Header files: k_datafifo.h
- Library: libdatafifo.a

Notes

No

Example

No

#### 2.2.3 kd_datafifo_close

Description

Close the data channel.

Syntax

k_s32 kd_datafifo_close([k_datafifo_handle](#321-k_datafifo_handle) Handle)

Parameters

| **Parameter name**   | **Description**            | **Input/output** |
|-----------|-----------------|-----------|
| Handle    | Data Pass Handle.  | Input      |

Return value

| **Return value**   | **Description**                                |
|---------|-------------------------------------|
| 0       | Success.                              |
| Nonzero    | Failure. The value is [Error code](#42-datafifo)。 |

Chip-specific differences

No

Requirements

- Header files: k_datafifo.h
- Library: libdatafifo.a

Notes

When DataFifo is closed, to ensure that both read and write data are released properly, the user needs to ensure that the read end reads the data in DataFifo, and the write end writes the data, and requires an additional call after that. [kd_datafifo_write](#225-kd_datafifo_write) (Handle, NULL) Triggers write-side data release and read pointer update

Example

No

#### 2.2.4 kd_datafifo_read

Description

Read data.

Syntax

k_s32 kd_datafifo_read([k_datafifo_handle](#321-k_datafifo_handle) Handle, void** ppData)

Parameters

| **Parameter name**   | **Description**                    | **Input/output** |
|-----------|-------------------------|-----------|
| Handle    | Data Pass Handle.          | Input      |
| ppData    | The pointer of the data pointer read.  | Output      |

Return value

| **Return value**   | **Description**                                |
|---------|-------------------------------------|
| 0       | Success.                              |
| Nonzero    | Failure. The value is [Error code](#42-datafifo)。 |

Chip-specific differences

No

Requirements

- Header files: k_datafifo.h
- Library: libdatafifo.a

Notes

No

Example

No

#### 2.2.5 kd_datafifo_write

Description

Write data.

Syntax

k_s32 kd_datafifo_write([k_datafifo_handle](#321-k_datafifo_handle) Handle, void* pData)

Parameters

| **Parameter name**   | **Description**            | **Input/output** |
|-----------|-----------------|-----------|
| Handle    | Data Pass Handle.  | Input      |
| pData     | Write data.    | Input      |

Return value

| **Return value**   | **Description**                                |
|---------|-------------------------------------|
| 0       | Success.                              |
| Nonzero    | Failure. The value is [Error code](#42-datafifo)。 |

Chip-specific differences

No

Requirements

- Header files: k_datafifo.h
- Library: libdatafifo.a

Notes
When pData is NULL, the data release callback function is triggered on the write side, while the read end pointer on the write side is updated.

Example

No

#### 2.2.6 kd_datafifo_cmd

Description

Other operations.

Syntax

k_s32 kd_datafifo_cmd([k_datafifo_handle](#321-k_datafifo_handle) Handle, [k_datafifo_cmd_e](#326-k_datafifo_cmd_e) enCMD, void* pArg)

Parameters

| **Parameter name**   | **Description**                  | **Input/output** |
|-----------|-----------------------|-----------|
| Handle    | Data Pass Handle.        | Input      |
| enCMD     | Operate commands.            | Input      |
| pArg      | Parameters, see &#91;note&#93;.  | **Input/output** |

Return value

| **Return value**  | **Description**                            |
|-------------|-------------------------------------|
| 0           | Success.                              |
| Nonzero        | Failure. The value is [Error code](#42-datafifo)。 |

Chip-specific differences

No

Requirements

- Header files: k_datafifo.h
- Library: libdatafifo.a

Notes
Control commands and corresponding parameters:

| Order                                     | Parameters and description                                                                                                                                                                                               |
|------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| DATAFIFO_CMD_GET_PHY_ADDR                | Returns the physical address of DATAFIFO, type k_u64.                                                                                                                                                                      |
| DATAFIFO_CMD_READ_DONE                   | When the reader end uses the data, this header pointer must be called to update the reader end.                                                                                                                                                       |
| DATAFIFO_CMD_WRITE_DONE                  | After writing the data, you need to call this updated end-of-writing pointer. No return value, and parameters can be NULL.                                                                                                                                |
| DATAFIFO_CMD_SET_DATA_RELEASE \_CALLBACK | Data release callback function.                                                                                                                                                                                         |
| DATAFIFO_CMD_GET_AVAIL_WRITE\_ LEN       | Returns the number of writeable data, k_u32 type. Note: Because of the need to retain one data item for auxiliary buffer management, the actual length of data available for caching is one data item (u32CacheLineSize) less than the length of the configured DATAFIFO (u32EntriesNum&#42; u32CacheLineSize). |
| DATAFIFO_CMD_GET_AVAIL_READ_L EN         | Returns the number of readable data, k_u32 type                                                                                                                                                                           |

Example

No

## 3. Data types {#3-数据类型}

### 3.1 IPCMSG

The module has the following data types

- [K_IPCMSG_MAX_CONTENT_LEN](#311-k_ipcmsg_max_content_len)
- [K_IPCMSG_PRIVDATA_NUM](#312-k_ipcmsg_privdata_num)
- [K_IPCMSG_INVALID_MSGID](#313-k_ipcmsg_invalid_msgid)
- [k_ipcmsg_connect_s](#314-k_ipcmsg_connect_s)
- [k_ipcmsg_message_s](#315-k_ipcmsg_messsage_s)
- [k_ipcmsg_handle_fn_ptr](#316-k_ipcmsg_handle_fn_ptr)

#### 3.1.1 K_IPCMSG_MAX_CONTENT_LEN

Description

Define the maximum length of the message body.

Definition

```C
#define K_IPCMSG_MAX_CONTENT_LEN (1024)
```

Notes

No

Related data types and interfaces

No

The module has the following data types

#### 3.1.2 K_IPCMSG_PRIVDATA_NUM

Description

Define the maximum number of private data in the message body.

Definition

```C
#define K_IPCMSG_MAX\_ PRIVDATA_NUM (8)
```

Notes

No

Related data types and interfaces

No

#### 3.1.3 K_IPCMSG_INVALID_MSGID

Description

Define invalid message ID.

Definition

```C
#define K_IPCMSG_INVALID_MSGID (0xFFFFFFFFFFFFFFFF)
```

Notes

No

Related data types and interfaces

No

#### 3.1.4 k_ipcmsg_connect_s

Description

Define the module ID enumeration type.

Definition

```C

typedef struct IPCMSG_CONNECT_S

{

k_u32 u32RemoteId;

k_u32 u32Port;

k_u32 u32Priority;

} k_ipcmsg_connect_s;
```

Members

| **Member name** | **Description**                                                             |
|--------------|----------------------------------------------------------------------|
| u32RemoteId  | The enumeration value of the remote CPU connected to the server. 0: little core ; 1: big core                        |
| u32Port      | Custom port number range for message communication:\[0, 512\]                        |
| u32Priority  | Priority for delivery of messages. Range: 0: normal priority; 1: high priority. Default is 0 |

Notes

No

Related data types and interfaces

[kd_ipcmsg_add_service](#211-kd_ipcmsg_add_service)

#### 3.1.5 k_ipcmsg_messsage_s

Description

Define the message structure.

Definition

``` C

typedef struct IPCMSG_MESSAGE_S

{

k_bool bIsResp; /**<Identify the response messgae*/

k_u64 u64Id; /**<Message ID*/

k_u32 u32Module; /**<Module ID, user-defined*/

k_u32 u32CMD; /**<CMD ID, user-defined*/

k_s32 s32RetVal; /**<Retrun Value in response message*/

k_s32 as32PrivData[K_IPCMSG_PRIVDATA_NUM]; /**<Private data, can be modify directly after ::kd_ipcmsg_create_message or ::kd_ipcmsg_create_resp_message*/

void* pBody; /**<Message body*/

k_u32 u32BodyLen; /**<Length of pBody*/

} k_ipcmsg_message_t;
```

Members

| **Member name**     | **Description**                                                      |
|---------------|-----------------------------------------------------------|
| bIsResp       | Indicates whether the message is a response to a message: K_TURE: reply; K_FALSE: no response. |
| u64Id         | Message ID.                                                 |
| u32Module     | Module ID.                                                 |
| u32CMD        | CMD ID。                                                  |
| s32RetVal     | Returns the value.                                                  |
| as32PrivData  | Private data.                                                |
| pBody         | Message body pointer.                                              |
| u32BodyLen    | Message body length, bytes                                      |

Notes

No

Related data types and interfaces

- [kd_ipcmsg_send_only](#217-kd_ipcmsg_send_only)
- [kd_ipcmsg_send_async](#218-kd_ipcmsg_send_async)
- [kd_ipcmsg_send_sync](#219-kd_ipcmsg_send_sync)
- [kd_ipcmsg_create_message](#2111-kd_ipcmsg_create_message)
- [kd_ipcmsg_create_resp_message](#2112-kd_ipcmsg_create_resp_message)
- [kd_ipcmsg_destory_message](#2113-kd_ipcmsg_destroy_message)

#### 3.1.6 k_ipcmsg_handle_fn_ptr

Description

Define Message Response Handling Function

Definition

```C
typedef void (*k_ipcmsg_handle_fn_ptr)(k_s32 s32Id, k_ipcmsg_message_s* pstMsg);
```

Members

| **Member name** | **Description**   |
|--------------|------------|
| s32Id        | Message Service ID |
| pstMsg       | Message body pointer |

Notes

No

Related data types and interfaces

- [kd_ipcmsg_try_connect](#213-kd_ipcmsg_try_connect)
- [kd_ipcmsg_connect](#214-kd_ipcmsg_connect)

### 3.2 DATAFIFO

This module has the following data structure

- [k_datafifo_handle](#321-k_datafifo_handle)
- [K_DATAFIFO_INVALID_HANDLE](#322-k_datafifo_invalid_handle)
- [K_DATAFIFO_RELEASESTREAM_FN_PTR](#323-k_datafifo_releasestream_fn_ptr)
- [K_DATAFIFO_OPEN_MODE_E](#324-k_datafifo_open_mode_e)
- [k_datafifo_params_s](#325-k_datafifo_params_s)
- [k_datafifo_cmd_e](#326-k_datafifo_cmd_e)

#### 3.2.1 k_datafifo_handle

Description

Define the DATAFIFO handle

Definition

```C
typedef K_U32 K_DATAFIFO_HANDLE;
```

Members

| **Member name** | **Description**   |
|--------------|------------|
| s32Id        | Message Service ID |
| pstMsg       | Message body pointer |

Notes

No

Related data types and interfaces

No

#### 3.2.2 K_DATAFIFO_INVALID_HANDLE

Description

Defines the data pass invalid handle.

Definition

```C
#define K_DATAFIFO_INVALID_HANDLE (-1)
```

Notes

No

Related data types and interfaces

No

#### 3.2.3 K_DATAFIFO_RELEASESTREAM_FN_PTR

Description

Define the data pass code stream release function.

Definition

```C
typedef void (*K_DATAFIFO_RELEASESTREAM_FN_PTR)(void* pStream);
```

Notes

No

Related data types and interfaces

No

#### 3.2.4 K_DATAFIFO_OPEN_MODE_E

Description

Define the data path open mode.

Definition

```C

typedef struct k_DATAFIFO_PARAMS_S

{

k_u32 u32EntriesNum; /**< The number of items in the ring buffer*/

k_u32 u32CacheLineSize; /**< Item size*/

k_bool bDataReleaseByWriter; /**<Whether the data buffer release by writer*/

K_DATAFIFO_OPEN_MODE_E enOpenMode; /**<READER or WRITER*/

} k_datafifo_params_s;
```

Members

| **Member name**    | **Description**             |
|-----------------|----------------------|
| DATAFIFO_READER | Read roles, read data only |
| DATAFIFO_WRITER | Write roles, write data only |

Notes

No

Related data types and interfaces

No

#### 3.2.5 k_datafifo_params_s

Description

Define data path configuration parameters

Definition

```C
typedef struct k_DATAFIFO_PARAMS_S

{

k_u32 u32EntriesNum; /**< The number of items in the ring buffer*/

k_u32 u32CacheLineSize; /**< Item size*/

k_bool bDataReleaseByWriter; /**<Whether the data buffer release by writer*/

K_DATAFIFO_OPEN_MODE_E enOpenMode; /**<READER or WRITER*/

} k_datafifo_params_s;
```

Members

| **Member name**          | **Description**                 |
|-----------------------|--------------------------|
| u32EntriesNum         | The number of data in the Cycling Buffer. |
| u32CacheLineSize      | The size of each data item.       |
| bDataReleaseByWriter  | Whether the writer must release the data. |
| enOpenMode            | The role of opening the passage.         |

Notes

u32EntriesNum and u32CacheLineSize are not limited to a range of values, so as long as MMZ memory is large enough, DATAFIFO can be created successfully. Therefore, it is necessary for the user to ensure that these two parameters are within a reasonable range.

Related data types and interfaces

No

#### 3.2.6 k_datafifo_cmd_e

Description

Define the control type of the data path

Definition

```C
typedef enum k_DATAFIFO_CMD_E

{

DATAFIFO_CMD_GET_PHY_ADDR, /**<Get the physic address of ring buffer*/

DATAFIFO_CMD_READ_DONE, /**<When the read buffer read over, the reader should call this function to notify the writer*/

DATAFIFO_CMD_WRITE_DONE, /**<When the writer buffer is write done, the writer should call this function*/

DATAFIFO_CMD_SET_DATA_RELEASE_CALLBACK, /**<When bDataReleaseByWriter is K_TRUE, the writer should call this to register release callback*/

DATAFIFO_CMD_GET_AVAIL_WRITE_LEN, /**<Get available write length*/

DATAFIFO_CMD_GET_AVAIL_READ_LEN /**<Get available read length*/

} k_datafifo_cmd_e;
```

Members

| **Member name**                                | **Description**                                                                                                                                                                                                        |
|------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| DATAFIFO_CMD_GET_PHY_ADDR                | Returns the physical address of DATAFIFO, type k_u64.                                                                                                                                                                       |
| DATAFIFO_CMD_READ_DONE                   | When the reader end uses the data, this header pointer must be called to update the reader end.                                                                                                                                                        |
| DATAFIFO_CMD_WRITE_DONE                  | After writing the data, you need to call this updated end-of-writing pointer. No return value, and parameters can be NULL.                                                                                                                                 |
| DATAFIFO_CMD_SET_DATA_RELEASE \_CALLBACK | Data release callback function.                                                                                                                                                                                          |
| DATAFIFO_CMD_GET_AVAIL_WRITE\_ LEN       | Returns the number of writeable data, k_u32 type. Note: Because of the need to retain one data item for auxiliary buffer management, the actual length of data available for caching is one data item (u32CacheLineSize) less than the length of the configured DATAFIFO (u32EntriesNum&#42; u32CacheLineSize). |
| DATAFIFO_CMD_GET_AVAIL_READ_L EN         | Returns the number of readable data, k_u32 type                                                                                                                                                                            |

Notes

No

Related data types and interfaces

No

## 4. Error code {#4-错误码}

### 4.1 IPCMSG

Table 41

| Error code    | Macro definition              | **Description**         |
|-------------|---------------------|--------------|
| 0x1901      | K_IPCMSG_EINVAL     | Invalid configuration parameters |
| 0x1902      | K_IPCMSG_ETIMEOUT   | Timeout error     |
| 0x1903      | K_IPCMSG_ENOOP      | Drive open failed |
| 0x1904      | K_IPCMSG_EINTER     | Internal error     |
| 0x1905      | K_IPCMSG_ENULL_PTR  | Empty pointer error   |
| 0x00000000  | K_SUCCESS           | Success         |
| 0xFFFFFFFF  | K_FAILURE           | Failure         |
| 0x1901      | K_IPCMSG_EINVAL     | Invalid configuration parameters |
| 0x1902      | K_IPCMSG_ETIMEOUT   | Timeout error     |

### 4.2 DATAFIFO

Table 42

| Error code    | Macro definition                           | **Description**         |
|-------------|----------------------------------|--------------|
| 0x1A01      | K_DATAFIFO_ERR_EINVAL_PARAM ETER | Invalid configuration parameters |
| 0x1A02      | K_DATAFIFO_ERR_NULL_PTR          | Empty pointer error   |
| 0x1A03      | K_DATAFIFO_ERR_NOMEM             | Memory allocation failed |
| 0x1A04      | K_DATAFIFO_ERR_DEV_OPT           | Equipment operation failure |
| 0x1A05      | K_DATAFIFO_ERR_NOT_PERM          | Operation not allowed   |
| 0x1A06      | K_DATAFIFO_ERR_NO_DATA           | No readable data |
| 0x1A07      | K_DATAFIFO_ERR_NO_SPACE          | No write space |
| 0x1A08      | K_DATAFIFO_ERR_READ              | Read error       |
| 0x1A09      | K_DATAFIFO_ERR_WRITE             | Writing error       |
| 0x00000000  | K_SUCCESS                        | Success         |
| 0xFFFFFFFF  | K_FAILURE                        | Failure         |

## 5. Debugging information {#5-调试信息}

### 5.1 ipcm

Debugging Information

``` text
msh /bin\>cat /proc/ipcm

*---REMOTE NODE: ID=0, STATE: READY

\|-RECV BUFFER, PHYS\<0x0000000000180000, 0x00079000\>

\|-SEND BUFFER, PHYS\<0x0000000000100000, 0x00080000\>

\|-Port \| State \| Send Count \| Recv Count \| Max Send Len \| Max Recv Len

1 Connected 15 15 320 608

*---LOCAL NODE: ID=1, STATE: ALIVE
```

Debugging information analysis

Logs the current usage of the ipcm module

Parameter description

| **Parameters**         | **Description**          |                            |
|--------------|---------------|----------------------------|
| REMOTE NODE  | ID            | ID of the remote processor           |
|              | STATE         | The state of the remote processor.         |
|              | RECV BUFFER   | Physical address space of the receiving buffer   |
|              | SEND BUFFER   | The physical address range of the sending buffer. |
|              | Port          | Port number                     |
|              | State         | Port connection status               |
|              | Send Count    | Number of sendings                   |
|              | Recv Count    | Number of receipts                   |
|              | Max Send len  | Maximum data length sent         |
|              | Max Recv len  | Maximum length of data received         |
