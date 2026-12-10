---
sidebar_position: 6
---

# K230 FFT API

## 1. k230 fft introduction {#1-k230-fft介绍}

The FFT module of K230 is mainly used for hardware accelerated FFT, IFFT computations, and has the following characteristics:

Support 64, 128, 256, 512, 1024, 2048, 4096 dot fft, ifft computations.
Supports int16 calculation accuracy, i.e. the real and virtual input and output are both int16 format.
Supports standard axi4 slave interface, which is used for parameter configuration and data migration.
Input supports RIRI..., RRRR... (pure real), RRRR...IIII... format arrangement, output supports RIRI..., RRRR...IIII... format arrangement.
Using the base 2-time extract calculation, only one butterfly operator is internal.
The single clock domain design is used, with the bus clock acting as a computing clock to save cross-clock domain costs.
4096 pointsfft/ifftThe computation time is controlled within 1ms, including the total cost of data transfer, computing, interrupting interaction.
Supports interrupt mask, raw interrupt query.

## 2. API references {#2-api-参考}

The k230 FFT module provides the following APIs:

- [kd_mpi_fft_or_ifft](#21-kd_mpi_fft_or_ifft)
- [kd_mpi_fft_args_init](#22-kd_mpi_fft_args_init)
- [kd_mpi_fft_args_2_array](#23-kd_mpi_fft_args_2_array)
- [kd_mpi_fft](#24-kd_mpi_fft)
- [kd_mpi_ifft](#25-kd_mpi_ifft)

### 2.1 kd_mpi_fft_or_ifft

Description

fft or ifft calculates the core function.

Syntax

```c
int kd_mpi_fft_or_ifft(k_fft_args_st * fft_args);  
```

Parameters

| Parameter name | Description                                         | Input/output |
| -------- | -------------------------------------------- | --------- |
| fft_args | fft parameter  [k_fft_args_st](#31-k_fft_args_st) | Input/output |

Return value

| Return value | Description   |
| ------ | ------ |
| 0      | Success. |
| Nonzero   | Failure   |

Chip-specific differences

No

Requirements

- Header files: mpi_fft_api.h
- Library: libfft.a

Notes

No

Example

```c
int kd_mpi_fft(int point , k_fft_input_mode_e im,  k_fft_out_mode_e om,
                k_u32 timeout , k_u16 shift ,
                short *rx_in, short *iy_in, short *rx_out, short *iy_out)
{
    int ret = 0 ;
    k_fft_args_st fft_args;   
    ret = kd_mpi_fft_args_init(point, FFT_MODE , im, om, \
                 timeout,  shift,   rx_in, iy_in , &fft_args); ERET(ret);
    ret = kd_mpi_fft_or_ifft(&fft_args); ERET(ret);
    ret = kd_mpi_fft_args_2_array(&fft_args, rx_out, iy_out);ERET(ret);
    return 0;
}
```

Related topics

No

### 2.2 kd_mpi_fft_args_init

Description

fft_args initialization (auxiliary function)

Syntax

```c
int kd_mpi_fft_args_init( int point,  k_fft_mode_e mode,  k_fft_input_mode_e im, 
                          k_fft_out_mode_e om,    k_u32 timeout ,    k_u16 shift,
                          short *real, short *imag, k_fft_args_st *fft_args );
```

Parameters

| Parameter name | Description                                                    | Input/output |
| -------- | ------------------------------------------------------- | --------- |
| point    | Points, valid values 64, 128, 256, 512, 1024, 2048, 4096       | Input      |
| mode     | [k_fft_mode_e](#32-k_fft_mode_e)  FFT_MODE  IFFT_MODE  | Input      |
| im       | [k_fft_input_mode_e](#33-k_fft_input_mode_e)  Input mode | Input      |
| om       | [k_fft_out_mode_e](#34-k_fft_out_mode_e) Output mode      | Input      |
| time_out | Timeout                                                | Input      |
| shift    | Offset                                                    | Input      |
| rx_input | Enter real data                                            | Input      |
| iy_input | Enter virtual data                                            | Input      |
| fft_args | [k_fft_args_st](#31-k_fft_args_st) Variables to fill in        | Output      |

Return value

| Return value | Description   |
| ------ | ------ |
| 0      | Success. |
| Nonzero   | Failure   |

Chip-specific differences

No

Requirements

- Header files: mpi_fft_api.h
- Library: libfft.a

Notes

No

Example

```c++
int kd_mpi_fft(int point , k_fft_input_mode_e im,  k_fft_out_mode_e om,
                k_u32 timeout , k_u16 shift ,
                short *rx_in, short *iy_in, short *rx_out, short *iy_out)
{
    int ret = 0 ;
    k_fft_args_st fft_args;   
    ret = kd_mpi_fft_args_init(point, FFT_MODE , im, om, \
                 timeout,  shift,   rx_in, iy_in , &fft_args); ERET(ret);
    ret = kd_mpi_fft_or_ifft(&fft_args); ERET(ret);
    ret = kd_mpi_fft_args_2_array(&fft_args, rx_out, iy_out);ERET(ret);
    return 0;
}
```

Related topics

No

### 2.3 kd_mpi_fft_args_2_array

Description

Converts the fft output to an array (helper function, convenient for printing).

Syntax

```c
int kd_mpi_fft_args_2_array(k_fft_args_st * fft_args, short *rx, short *iy);    
```

Parameters

| Parameter name | Description                                       | Input/output |
| -------- | ------------------------------------------ | --------- |
| fft_args | [k_fft_args_st](#31-k_fft_args_st) Structure body | Input      |
| rx_out   | Real data                                   | Output      |
| iy_out   | Virtual data                                   | Output      |

Return value

| Return value | Description   |
| ------ | ------ |
| 0      | Success. |
| Nonzero   | Failure   |

Chip-specific differences

No

Requirements

- Header files: mpi_fft_api.h
- Library: libfft.a

Notes

No

Example

```c++
int kd_mpi_fft(int point , fft_input_mode_e im,  fft_out_mode_e om,
                k_u32 timeout , k_u16 shift ,          k_u16 dma_ch,
                short *rx_in, short *iy_in, short *rx_out, short *iy_out)
{
    int ret = 0 ;
    fft_args_st fft_args;   
    ret = kd_mpi_fft_args_init(point, FFT_MODE , im, om, \
                 timeout,  shift, dma_ch,  rx_in, iy_in , &fft_args); ERET(ret);
    ret = kd_mpi_fft_or_ifft(&fft_args); ERET(ret);
    ret = kd_mpi_fft_args_2_array(&fft_args, rx_out, iy_out);ERET(ret);
    return 0;
}
```

Related topics

No

### 2.4 kd_mpi_fft

Description

fft calculation,  

The core is packaged with three functions kd_mpi_fft_args_init, kd_mpi_fft_or_ifft, and kd_mpi_fft_args_2_arra, all of which are easy to use.

Syntax

```c
int kd_mpi_fft(int point , k_fft_input_mode_e im,  k_fft_out_mode_e om,
                k_u32 timeout , k_u16 shift ,         
                short *rx_in, short *iy_in, short *rx_out, short *iy_out);
```

Parameters

| Parameter name        | Description                          | Input/output |
|-----------------|-------------------------------|-----------|
| point_num   | Points, valid values 64, 128, 256, 512, 1024, 2048, 4096 | Input      |
| im          | [fft_input_mode_e](#33-k_fft_input_mode_e)  Input mode | Input    |
| om | [fft_out_mode_e](#34-k_fft_out_mode_e) Output mode | Input |
| time_out | Timeout | Input |
| shift | Offset | Input |
| rx_input | Enter real data | Input |
| iy_input | Enter virtual data | Input |
| rx_out | Real data of the calculated results | Output |
| iy_out | Virtual data of the calculation result | Output |

Return value

| Return value  | Description                            |
|---------|---------------------------------|
| 0       | Success.                          |
| Nonzero    | Failure |

Chip-specific differences

No

Requirements

- Header files: mpi_fft_api.h
- Library: libfft.a

Notes

No

Example

```c
static int fft_test(int point)
{

    test_build_fft_org_data(point, i_real, i_imag);    

    //soft_fft_ifft_calc(point);
    clock_gettime(CLOCK_MONOTONIC, &begain_time);
    kd_mpi_fft(point,   RIRI,RR_II_OUT, 0, 0x555,  i_real, i_imag, o_h_real, o_h_imag);
    clock_gettime(CLOCK_MONOTONIC, &fft_end);
    kd_mpi_ifft(point,  RIRI,RR_II_OUT, 0, 0xaaa,  o_h_real, o_h_imag, o_h_ifft_real, o_h_ifft_imag);
    clock_gettime(CLOCK_MONOTONIC, &ifft_end);
    display_calc_result(point);

    return 0;
}
```

Related topics

No

### 2.5 kd_mpi_ifft

Description

ifft calculation

The core is packaged with three functions kd_mpi_fft_args_init, kd_mpi_fft_or_ifft, and kd_mpi_fft_args_2_arra, all of which are easy to use.

Syntax

```c
int kd_mpi_ifft(int point , k_fft_input_mode_e im,  k_fft_out_mode_e om,
                k_u32 timeout , k_u16 shift ,         
                short *rx_in, short *iy_in, short *rx_out, short *iy_out);    
```

Parameters

| Parameter name  | Description                                                | Input/output |
| --------- | --------------------------------------------------- | --------- |
| point_num | Points, valid values 64, 128, 256, 512, 1024, 2048, 4096   | Input      |
| im        | [fft_input_mode_e](#33-k_fft_input_mode_e)  Input mode | Input      |
| om        | [fft_out_mode_e](#34-k_fft_out_mode_e) Output mode      | Input      |
| time_out  | Timeout                                            | Input      |
| shift     | Offset                                                | Input      |
| dma_ch    | dma channel  0-3 valid; other values are invalid                        | Input      |
| rx_input  | Enter real data                                        | Input      |
| iy_input  | Enter virtual data                                        | Input      |
| rx_out    | Real data of the calculated results                                    | Output      |
| iy_out    | Virtual data of the calculation result                                    | Output      |

Return value

| Return value | Description   |
| ------ | ------ |
| 0      | Success. |
| Nonzero   | Failure   |

Chip-specific differences

No

Requirements

- Header files: mpi_fft_api.h
- Library: libfft.a

Notes

No

Example

```c++
static int fft_test(int point)
{

    test_build_fft_org_data(point, i_real, i_imag);

    //soft_fft_ifft_calc(point);
    clock_gettime(CLOCK_MONOTONIC, &begain_time);
    kd_mpi_fft(point,   RIRI,RR_II_OUT, 0, 0x555,  i_real, i_imag, o_h_real, o_h_imag);
    clock_gettime(CLOCK_MONOTONIC, &fft_end);
    kd_mpi_ifft(point,  RIRI,RR_II_OUT, 0, 0xaaa,  o_h_real, o_h_imag, o_h_ifft_real, o_h_ifft_imag);
    clock_gettime(CLOCK_MONOTONIC, &ifft_end);
    display_calc_result(point);

    return 0;
}
```

Related topics

No

## 3. Data structure {#3数据结构}

The data types for this functional module are defined as follows:

- [k_fft_args_st](#31-k_fft_args_st)
- [k_fft_mode_e](#32-k_fft_mode_e)
- [k_fft_input_mode_e](#33-k_fft_input_mode_e)
- [k_fft_out_mode_e](#34-k_fft_out_mode_e)

### 3.1 k_fft_args_st

Description: fft ioctl parameters

Definition

```c
typedef union
{
    struct {
        volatile fft_point_e point:3; //2:0  0:64;1:128;2:256;3:512;4:1024;5:2048;6:4096
        volatile k_fft_mode_e mode:1;  //3 0:fft 1:ifft
        volatile k_fft_input_mode_e im:2; //5:4 0:RIRI....;1:RRRR....（2:RRRR...IIII..
        volatile k_fft_out_mode_e om:1; //6 0:RIRI....;1:RRRR...IIII...
        volatile k_u64 fft_intr_mask : 1;//7 0:not mask intr; 1:mask intr
        volatile k_u16 shift:12; //19:8  [11] Level 12 Right Move...[0] First Level Right Move
        volatile k_u32 fft_disable_cg : 1;//20 clock gating disable使能信号，write 1 disable fft clock gating
        volatile k_u32 reserv : 11 ;//31:21
        volatile k_u32 time_out:32;//63:32 表示fft使能后FFT模块计算超时的门限；该值写0表示不存在FFT超时上报中断功能
    }__attribute__ ((packed));
    volatile k_u64 cfg_value;
} __attribute__ ((packed)) k_fft_cfg_reg_st;


typedef struct {
    k_fft_cfg_reg_st reg;
    k_char rsv[4];
    k_u64 data[FFT_MAX_POINT*4/8]; // input and output;
}k_fft_args_st;
```

Members

| **Member name** | **Description**          |
| ------------ | ----------------- |
| reg          | Configuration of the fft register value |
| data         | Input and output data of fft |

Notes

No

### 3.2 k_fft_mode_e

Description: fft ioctl parameters

Definition

```c
typedef enum  {
    FFT_MODE = 0,
    IFFT_MODE,
}k_fft_mode_e;
```

Members

| **Member name** | **Description** |
| ------------ | -------- |
| FFT_MODE     | fft      |
| IFFT_MODE    | ifft     |

Notes

No

### 3.3 k_fft_input_mode_e

Description: fft ioctl parameters

Definition

```c
typedef enum {
    RIRI = 0,
    RRRR,
    RR_II,
} k_fft_input_mode_e;
```

Members

| **Member name** | **Description**       |
| ------------ | -------------- |
| RIRI         | RIRI format data   |
| RRRR         | RRRR pure real data |
| RR_II        | RR_II format data  |

Notes

No

### 3.4 k_fft_out_mode_e

Description: fft ioctl parameters

Definition

```c
typedef enum {
    RIRI_OUT = 0,
    RR_II_OUT,
} k_fft_out_mode_e;
```

Members

| **Member name** | **Description**      |
| ------------ | ------------- |
| RIRI_OUT     | RIRI format data  |
| RR_II_OUT    | RR_II format data |

Notes

No
