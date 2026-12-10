---
sidebar_position: 11
---

# Port an LCD to the K230

## 1. Overview {#1-概述}

This document mainly describes the basic LCD framework for the K230 platform and how to add support for a new LCD.

The K230 platform supports LCDs with MIPI-DSI interface. The hardware connection diagram between LCD and main control platform is as follows:

![LCD connection diagram](../../../../../../../docs/CanaanK230/part2/part2/${images}/LCD.png)

The master controller sends configuration information to the LCD via MIPI-DSI interface, and simultaneously transmits image data to the LCD.

## 2. LCD adaptation preparation {#2-lcd适配准备工作}

The following preparations are required by users before adapting to the new LCD:

1. LCD Datasheet and Initialization Sequence from Official Sources
2. LCD Datasheets are used to obtain the output time sequence of the LCD, specifically: pixelclock, vtotal, vactive, vpf, vbp, vsa, htotal, hactive, hfp, hbp, hsa etc.
3. The TxDPHY clock parameters are calculated in K230_Video Output_API Reference.

## 3. LCD adaptation examples {#3-lcd适配实例}

The driver source path for the hx8399 driver is as follows:

```
src/big/mpp/kernel/connector/src/hx8399.c
```

### 3.1 Define the LCD types supported {#31-定义支持的lcd类型}

insrc/big/mpp/include/comm/k_connector_comm.hThe document defines the following variables:

```
typedef enum {
    HX8377_V2_MIPI_4LAN_1080X1920_30FPS = 0,
    LT9611_MIPI_4LAN_1920X1080_30FPS = 1,
    ST7701_V1_MIPI_2LAN_480X800_30FPS = 2,
    ST7701_V1_MIPI_2LAN_480X854_30FPS = 3,
    LT9611_MIPI_ADAPT_RESOLUTION = 100,
    LT9611_MIPI_4LAN_1920X1080_60FPS,
    LT9611_MIPI_4LAN_1920X1080_50FPS,
    LT9611_MIPI_4LAN_1920X1080_25FPS,
    LT9611_MIPI_4LAN_1920X1080_24FPS,
    LT9611_MIPI_4LAN_1280X720_60FPS = 110,
    LT9611_MIPI_4LAN_1280X720_50FPS,
    LT9611_MIPI_4LAN_1280X720_30FPS,
    LT9611_MIPI_4LAN_640X480_60FPS = 120,
} k_connector_type;
```

When users need to add new LCD support types, they first need to add the definition of the corresponding type here, **This type is the only sign that the application acquires LCD configuration**

### 3.2 LCD driver adaptation {#32-lcd驱动适配}

LCD driver adapts to the most important part of the whole circuit, which the user can modify by copying the existing LCD driver file

#### 3.2.1 Add LCD initialization code {#321-添加lcd初始化代码}

```
k_s32 hx8399_init(void *ctx, k_connector_info *info)
{
    k_s32 ret = 0;
    struct connector_driver_dev* dev = ctx;

    ret |= hx8399_set_phy_freq(&info->phy_attr);
    ret |= hx8399_dsi_resolution_init(info);
    ret |= hx8399_dsi_resolution_init(&info->resolution, info->bg_color, info->intr_line);

    return ret;
}
```

1. hx8399_set_phy_freq initializes the TxDPHY output time sequence
2. hx8399_dsi_resolution_init initializes MIPI-DSI controller, including initialization firmware data for LCD
3. hx8399_dsi_resolution_init initialize display controller

#### 3.2.2 Realizing LCD operation interface {#322-实现lcd操作接口}

LCD's operation interface is defined by the data type k_connector_function, and the user can implement the relevant operation interface according to the actual situation, not all interfaces must be implemented.

```
typedef struct {
    k_s32 (*connector_power) (void *ctx, k_s32 on);
    k_s32 (*connector_init) (void *ctx, k_connector_info *info);
    k_s32 (*connector_get_chip_id) (void *ctx, k_u32 *chip_id);
    k_s32 (*connector_get_negotiated_data) (void *ctx, k_connector_negotiated_data *negotiated_data);
    k_s32 (*connector_conn_check)(void *ctx, k_s32 *conn);
} k_connector_function;
```

The LCD supports the following operations.

```
    .connector_func = {
        .connector_power = hx8399_power_on,
        .connector_init = hx8399_init,
        .connector_get_chip_id = hx8399_get_chip_id,
        .connector_conn_check = hx8399_conn_check,
    },
```

#### 3.2.3 Define LCD driver structure {#323-定义lcd驱动结构体}

LCD driver structure defined by struct connector_driver_dev, mainly consisting of LCD driver name, GPIO reset signal and LCD operation set

```
struct connector_driver_dev
{
    struct rt_device  parent;
    struct rt_mutex   connector_mutex;
    k_u8 *connector_name;
    k_connector_function connector_func;

    k_s32 backlight_gpio;
    k_s32 reset_gpio;

    void *driver_data;
};
```

The LCD driver structure definition and initialization is as follows:

```
struct connector_driver_dev hx8399_connector_drv = {
    .connector_name = "hx8399",
    .connector_func = {
        .connector_power = hx8399_power_on,
        .connector_init = hx8399_init,
        .connector_get_chip_id = hx8399_get_chip_id,
        .connector_conn_check = hx8399_conn_check,
    },
};
```

#### 3.2.4 Update the LCD driver list {#324-更新lcd驱动列表}

Add the LCD driver structure defined in the previous section to the connector_drv_list array. The current system supported LCDs list is as follows:

```
src/big/mpp/kernel/connector/src/connector_comm.c
extern struct connector_driver_dev hx8399_connector_drv;
extern struct connector_driver_dev lt9611_connector_drv;

struct connector_driver_dev *connector_drv_list[CONNECTOR_NUM_MAX] = {
    &hx8399_connector_drv,
    &lt9611_connector_drv,
};
```

### 3.3 Update the LCD configuration information list {#33-更新lcd配置信息列表}

LCD configuration information has a structure k_connector_info defined:

```
typedef struct
{
    k_u32 n;
    k_u32 m;
    k_u32 voc;
    k_u32 hs_freq;
} k_connectori_phy_attr;


typedef struct {
    const char *connector_name;
    k_u32 screen_test_mode;
    k_u32 dsi_test_mode;
    k_u32 bg_color;
    k_u32 intr_line;
    k_dsi_lan_num lan_num;
    k_dsi_work_mode work_mode;
    k_vo_dsi_cmd_mode cmd_mode;
    k_connectori_phy_attr phy_attr;
    k_vo_display_resolution resolution;
    k_connector_type type;
} k_connector_info;
```

The following is the configuration information for HX8399:

```
src/big/mpp/userapps/src/connector/mpi_connector.c
const k_connector_info connector_info_list[] = {
    {
        "hx8399",
        0,
        0,
        BACKGROUND_BLACK_COLOR,
        11,
        K_DSI_4LAN,
        K_BURST_MODE,
        K_VO_LP_MODE,
        {15, 295, 0x17, 0x96},
        {74250, 445500, 1160, 1080, 20, 20, 40, 2134, 1920, 5, 8, 206},
        HX8377_V2_MIPI_4LAN_1080X1920_30FPS,
    },
```

For each LCD configuration mode added by the user, a corresponding configuration mode must be added to the sensor_info_list structure.

Here is a example of the HX8399 LCD:

1. {15, 295, 0x17, 0x96} The parameters are referred to in the document K230_Video Output_API Reference, and then the TxDPHY clock parameters are calculated.
2. {74250, 445500, 1160, 1080, 20, 20, 40, 2134, 1920, 5, 8, 206} Parameters refer to LCD datasheet
3. HX8377_V2_MIPI_4LAN_1080X1920_30FPS, which means we're here.src/big/mpp/include/comm/k_connector_comm.hk_connector_type defined in the file