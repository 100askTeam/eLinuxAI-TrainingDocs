---
sidebar_position: 8
---

# Port a camera sensor to the K230

## 1. Overview {#1-概述}

This document describes the basic framework of the Camera Sensor for the K230 platform and how to add support for a new Camera Sensor.

The K230 platform supports many types of sensor interfaces, we will use the most common MIPI CSI interface Sensor as an example. The sensor and the main control platform hardware connection diagram is as follows:

![Camera Sensor Connection Diagram](../../../../../../../docs/CanaanK230/part2/part2/${images}/e20100e34c268ad615e69966cb28e5a6.png)

The master controls the sensor's work by sending configuration registers via I2C interface, and the sensor sends image data to the master SOC via MIPI CSI interface.

## 2. Camera Sensor Framework {#2-camera-sensor框架}

### 2.1 Framework overview {#21-框架简介}

The Camera Sensor framework is shown in Figure 2-1, with the sensor drive layer at the bottom.

![camera sensor frame](../../../../../../../docs/CanaanK230/part2/part2/${images}/camera_sensor_arch.png)

Figure 2-1 Camera sensor frame

Media interface layer, driver layer, and hardware layer

- Media interface layer: This layer provides the kd_mpi_sensor_xxx interface to external modules to operate and access sensor devices, and to the lower layer to operate specific sensor devices via ioctl
- The sensor driver layer: This layer includes sensor device drivers specific to the sensor public operation interface. The public operation interface is mainly ioctl operation command and sensor i2c read-write interface, sensor driver mainly provides device nodes and operation interface implementation.
- Hardware layer: corresponds to each specific sensor hardware

## 3. Sensor adaptation preparation {#3-sensor适配准备工作}

The user needs to do the following preparations before adapting the new sensor:

1. Obtain sensor datasheets and initialization sequences from official channels.
2. See Sensor datasheet and related application manuals, with particular attention to Sensor exposure, gain control methods, exposure and gain limitations in different modes, long exposure implementation methods, black level, bayer data output sequence, etc.
3. The sensor manufacturer requests the required pattern initialization sequence, and learns the data rate of each sequence, the total width and height of the sensor output, the exact frame rate, etc.
4. Confirm that the Sensor control interface is I2C, SPI or other interfaces, and the Sensor device address can be set by hardware. For scenarios with multiple cameras, sensors should avoid duplicating I2C bus. Sensor IO levels can be 1.8V or 3.3V for different scenarios, and the design needs to ensure that the sensor IO level is consistent with the GPIO supply voltage corresponding to the SOC. If the sensor level is 1.8V, the GPIOs used to control the sensor, such as Reset, I2C, PRDN, need to be powered with 1.8V.
5. Confirm the Sensor output data interface and protocol type. Currently only MIPI CSI interfaces are supported.
6. Confirm that the wdr mode is VC, DT or DOL, etc.
7. Confirm if you need to crop images in different time sequences.

## 4. Sensor adaptation examples {#4-sensor适配示例}

This section will describe in detail the steps to add support for a new camera sensor.

The driver ov5647 is used as an example here, and the corresponding driver file source path is as follows:

```
src/big/mpp/kernel/sensor/src/ov5647_drv.c
```

### 4.1 Define supported sensor types {#41-定义支持的sensor类型}

The Sensor type supported by the system is defined by the following enumerated variables:

```
typedef enum {
    OV_OV9732_MIPI_1280X720_30FPS_10BIT_LINEAR = 0,
    OV_OV9286_MIPI_1280X720_30FPS_10BIT_LINEAR_IR = 1,
    OV_OV9286_MIPI_1280X720_30FPS_10BIT_LINEAR_SPECKLE = 2,

    OV_OV9286_MIPI_1280X720_60FPS_10BIT_LINEAR_IR = 3,
    OV_OV9286_MIPI_1280X720_60FPS_10BIT_LINEAR_SPECKLE = 4,

    OV_OV9286_MIPI_1280X720_30FPS_10BIT_LINEAR_IR_SPECKLE = 5,
    OV_OV9286_MIPI_1280X720_60FPS_10BIT_LINEAR_IR_SPECKLE  = 6,

    IMX335_MIPI_2LANE_RAW12_1920X1080_30FPS_LINEAR = 7,
    IMX335_MIPI_2LANE_RAW12_2592X1944_30FPS_LINEAR = 8,
    IMX335_MIPI_4LANE_RAW12_2592X1944_30FPS_LINEAR = 9,
    IMX335_MIPI_2LANE_RAW12_1920X1080_30FPS_MCLK_7425_LINEAR = 10,
    IMX335_MIPI_2LANE_RAW12_2592X1944_30FPS_MCLK_7425_LINEAR = 11,
    IMX335_MIPI_4LANE_RAW12_2592X1944_30FPS_MCLK_7425_LINEAR = 12,

    IMX335_MIPI_4LANE_RAW10_2XDOL = 13,
    IMX335_MIPI_4LANE_RAW10_3XDOL = 14,

    SC_SC035HGS_MIPI_1LANE_RAW10_640X480_120FPS_LINEAR = 15,
    SC_SC035HGS_MIPI_1LANE_RAW10_640X480_60FPS_LINEAR = 16,
    SC_SC035HGS_MIPI_1LANE_RAW10_640X480_30FPS_LINEAR = 17,

    OV_OV9286_MIPI_1280X720_30FPS_10BIT_MCLK_25M_LINEAR_SPECKLE = 18,
    OV_OV9286_MIPI_1280X720_30FPS_10BIT_MCLK_25M_LINEAR_IR = 19,
    OV_OV9732_MIPI_1280X720_30FPS_10BIT_MCLK_16M_LINEAR = 20,

    OV_OV5647_MIPI_1920X1080_30FPS_10BIT_LINEAR = 21,
    OV_OV5647_MIPI_2592x1944_10FPS_10BIT_LINEAR = 22,
    OV_OV5647_MIPI_640x480_60FPS_10BIT_LINEAR = 23,
    OV_OV5647_MIPI_CSI0_1920X1080_30FPS_10BIT_LINEAR = 24,

    SC_SC201CS_MIPI_1LANE_RAW10_1600X1200_30FPS_LINEAR = 25,
    SC_SC201CS_SLAVE_MODE_MIPI_1LANE_RAW10_1600X1200_30FPS_LINEAR = 26,

    OV_OV5647_MIPI_CSI1_1920X1080_30FPS_10BIT_LINEAR = 27,
    OV_OV5647_MIPI_CSI2_1920X1080_30FPS_10BIT_LINEAR = 28,

    XS9922B_MIPI_CSI0_1280X720_30FPS_YUV422_DOL3 = 29,

    XS9950_MIPI_CSI0_1280X720_30FPS_YUV422 = 30,
    XS9950_MIPI_CSI1_1280X720_30FPS_YUV422 = 31,
    XS9950_MIPI_CSI2_1280X720_30FPS_YUV422 = 32,
    XS9950_MIPI_CSI0_1920X1080_30FPS_YUV422 = 33,

    OV_OV9286_MIPI_1280X720_30FPS_10BIT_MCLK_25M_LINEAR_SPECKLE_V2 = 34,
    OV_OV9286_MIPI_1280X720_30FPS_10BIT_MCLK_25M_LINEAR_IR_V2 = 35,
    OV_OV9732_MIPI_1280X720_30FPS_10BIT_MCLK_16M_LINEAR_V2 = 36,

    OV_OV5647_MIPI_CSI0_1920X1080_30FPS_10BIT_LINEAR_V2 = 37,
    OV_OV5647_MIPI_CSI1_1920X1080_30FPS_10BIT_LINEAR_V2 = 38,
    OV_OV5647_MIPI_CSI2_1920X1080_30FPS_10BIT_LINEAR_V2 = 39,

    GC2053_MIPI_CSI0_1920X1080_30FPS_10BIT_LINEAR = 40,

    SENSOR_TYPE_MAX,
} k_vicap_sensor_type;
```

When the user needs to add a new sensor support type, first it needs to add the corresponding type definition here, **This type is the only mark that the application acquires sensor configuration**

### 4.2 Sensor drive adaptation {#42-sensor驱动适配}

The sensor driver is adapted to the most important part of the whole process, and the user can modify it by copying the existing sensor driver file, where the AE register configuration and calculation method for the sensor requires reference to the corresponding manual or professional assistance.

#### 4.2.1 Define sensor register configuration list {#421-定义sensor寄存器配置列表}

The sensor register configuration is defined by the data type k_sensor_reg_list:

```
typedef struct {
    k_u16 reg_addr;
    k_u8  reg_val;
} k_sensor_reg_list;
```

OV5647 register settings

```
static const k_sensor_reg ov5647_mipi2lane_1080p_30fps_linear[] = {
    //pixel_rate = 81666700
    {0x0103, 0x01},
    {0x0100, 0x00},
    {0x3034, 0x1a},
    {0x3035, 0x21},
    ...
    {0x3501, 0x02},
    {0x3502, 0xa0},
    {0x3503, 0x07},
    {0x350b, 0x10},
    {REG_NULL, 0x00},
};
```

#### 4.2.2 Define sensor supported modes {#422-定义sensor支持的模式}

The mode parameter of the sensor is defined by the data type k_sensor_mode

```
typedef struct {
    k_u32 index;
    k_vicap_sensor_type sensor_type;
    k_sensor_size size;
    k_u32 fps;
    k_u32 hdr_mode;
    k_u32 stitching_mode;
    k_u32 bit_width;
    k_sensor_data_compress compress;
    k_u32 bayer_pattern;
    k_sensor_mipi_info mipi_info;
    k_sensor_ae_info ae_info;
    k_sensor_reg_list *reg_list;
} k_sensor_mode;
```

Supported OV5647 modes

```
static k_sensor_mode ov5647_mode_info[] = {
    {
        .index = 0,
        .sensor_type = OV_OV5647_MIPI_1920X1080_30FPS_10BIT_LINEAR,
        .size = {
            .bounds_width = 1920,
            .bounds_height = 1080,
            .top = 0,
            .left = 0,
            .width = 1920,
            .height = 1080,
        },
    ......
}
```

#### 4.2.3 Implementing sensor operation interface {#423-实现sensor操作接口}

The sensor's operation interface is defined by the data type k_sensor_function, and the user can implement the relevant operation interface according to the actual situation, not all interfaces must be implemented.

```
typedef struct {
    k_s32 (*sensor_power) (void *ctx, k_s32 on);
    k_s32 (*sensor_init) (void *ctx, k_sensor_mode mode);
    k_s32 (*sensor_get_chip_id)(void *ctx, k_u32 *chip_id);
    k_s32 (*sensor_get_mode)(void *ctx, k_sensor_mode *mode);
    k_s32 (*sensor_set_mode)(void *ctx, k_sensor_mode mode);
    k_s32 (*sensor_enum_mode)(void *ctx, k_sensor_enum_mode *enum_mode);
    k_s32 (*sensor_get_caps)(void *ctx, k_sensor_caps *caps);
    k_s32 (*sensor_conn_check)(void *ctx, k_s32 *conn);
    k_s32 (*sensor_set_stream)(void *ctx, k_s32 enable);
    k_s32 (*sensor_get_again)(void *ctx, k_sensor_gain *gain);
    k_s32 (*sensor_set_again)(void *ctx, k_sensor_gain gain);
    k_s32 (*sensor_get_dgain)(void *ctx, k_sensor_gain *gain);
    k_s32 (*sensor_set_dgain)(void *ctx, k_sensor_gain gain);
    k_s32 (*sensor_get_intg_time)(void *ctx, k_sensor_intg_time *time);
    k_s32 (*sensor_set_intg_time)(void *ctx, k_sensor_intg_time time);
    k_s32 (*sensor_get_exp_parm)(void *ctx, k_sensor_exposure_param *exp_parm);
    k_s32 (*sensor_set_exp_parm)(void *ctx, k_sensor_exposure_param exp_parm);
    k_s32 (*sensor_get_fps)(void *ctx, k_u32 *fps);
    k_s32 (*sensor_set_fps)(void *ctx, k_u32 fps);
    k_s32 (*sensor_get_isp_status)(void *ctx, k_sensor_isp_status *staus);
    k_s32 (*sensor_set_blc)(void *ctx, k_sensor_blc blc);
    k_s32 (*sensor_set_wb)(void *ctx, k_sensor_white_balance wb);
    k_s32 (*sensor_get_tpg)(void *ctx, k_sensor_test_pattern *tpg);
    k_s32 (*sensor_set_tpg)(void *ctx, k_sensor_test_pattern tpg);
    k_s32 (*sensor_get_expand_curve)(void *ctx, k_sensor_compand_curve *curve);
    k_s32 (*sensor_get_otp_data)(void *ctx, void *data);
} k_sensor_function;
```

Supported OV5647 modes

```
    .sensor_func = {
        .sensor_power = ov5647_sensor_power_on,
        .sensor_init = ov5647_sensor_init,
        .sensor_get_chip_id = ov5647_sensor_get_chip_id,
        .sensor_get_mode = ov5647_sensor_get_mode,
        .sensor_set_mode = ov5647_sensor_set_mode,
        .sensor_enum_mode = ov5647_sensor_enum_mode,
        .sensor_get_caps = ov5647_sensor_get_caps,
        .sensor_conn_check = ov5647_sensor_conn_check,
        .sensor_set_stream = ov5647_sensor_set_stream,
        .sensor_get_again = ov5647_sensor_get_again,
        .sensor_set_again = ov5647_sensor_set_again,
        .sensor_get_dgain = ov5647_sensor_get_dgain,
        .sensor_set_dgain = ov5647_sensor_set_dgain,
        .sensor_get_intg_time = ov5647_sensor_get_intg_time,
        .sensor_set_intg_time = ov5647_sensor_set_intg_time,
        .sensor_get_exp_parm = ov5647_sensor_get_exp_parm,
        .sensor_set_exp_parm = ov5647_sensor_set_exp_parm,
        .sensor_get_fps = ov5647_sensor_get_fps,
        .sensor_set_fps = ov5647_sensor_set_fps,
        .sensor_get_isp_status = ov5647_sensor_get_isp_status,
        .sensor_set_blc = ov5647_sensor_set_blc,
        .sensor_set_wb = ov5647_sensor_set_wb,
        .sensor_get_tpg = ov5647_sensor_get_tpg,
        .sensor_set_tpg = ov5647_sensor_set_tpg,
        .sensor_get_expand_curve = ov5647_sensor_get_expand_curve,
        .sensor_get_otp_data = ov5647_sensor_get_otp_data,
    },
```

#### 4.2.4 Defining sensor drive structures {#424-定义sensor驱动结构体}

The sensor driver structure is defined by struct sensor_driver_dev, which mainly includes sensor I2C configuration information, sensor driver name, and sensor action set

```
struct sensor_driver_dev {
    k_sensor_i2c_info i2c_info;
    k_u8 *sensor_name;
    k_sensor_function sensor_func;
    k_sensor_mode *sensor_mode;
    k_sensor_ae_info ae_info;
    k_s32 pwd_gpio;
    k_s32 reset_gpio;
};
```

The ov5647 driver structure definition and initialization is as follows:

```
struct sensor_driver_dev ov5647_sensor_drv = {
    .i2c_info = {
        .i2c_bus = NULL,
        .i2c_name = OV5647_IIC,
        .slave_addr = 0x36,
        .reg_addr_size = SENSOR_REG_VALUE_16BIT,
        .reg_val_size = SENSOR_REG_VALUE_8BIT,
    },
    .sensor_name = "ov5647",
    .sensor_func = {
        .sensor_power = ov5647_sensor_power_on,
        .sensor_init = ov5647_sensor_init,
        .sensor_get_chip_id = ov5647_sensor_get_chip_id,
        .sensor_get_mode = ov5647_sensor_get_mode,
        .sensor_set_mode = ov5647_sensor_set_mode,
        ......
    },
};
```

#### 4.2.5 Update sensor driver list {#425-更新sensor驱动列表}

Add the sensor driver structure defined in the previous section to the sensor_drv_list array in sensor_common.c. The list of sensors currently supported by the system is as follows:

```
struct sensor_driver_dev *sensor_drv_list[SENSOR_NUM_MAX] = {
    &ov9732_sensor_drv,
    &ov9286_sensor_drv,
    &imx335_sensor_drv,
    &sc035hgs_sensor_drv,
    &ov5647_sensor_drv,
};
```

### 4.3 Update sensor configuration information list {#43-更新sensor配置信息列表}

The sensor configuration information has a structure k_vicap_sensor_info defined:

```
typedef struct {
    const char *sensor_name; /*Sensor Name*/
    const char *calib_file; /*sensor calibration file name*/
    k_u16 width; /*Sensor output image width*/
    k_u16 height; /*sensor output image height*/
    k_vicap_csi_num csi_num; /*CSI bus number used for sensor hardware connection*/
    k_vicap_mipi_lanes mipi_lanes; /*Number of MIPI LANE used for sensor hardware connection*/
    k_vicap_data_source source_id; /*Data source ID*/
    k_bool is_3d_sensor; /*3D sensor*/

    k_vicap_mipi_phy_freq phy_freq; /*MIPI PHY speed*/
    k_vicap_csi_data_type data_type; /*CSI data type*/
    k_vicap_hdr_mode hdr_mode; /*HDR mode*/
    k_vicap_vi_flash_mode flash_mode; /*Flash mode selection*/
    k_vicap_vi_first_frame_sel first_frame;
    k_u16 glitch_filter;
    k_vicap_sensor_type sensor_type; /*Sensor type*/
} k_vicap_sensor_info;
```

inuserapps/src/sensor/mpi_sensor.cThe configuration information corresponding to ov5647:

```
const k_vicap_sensor_info sensor_info_list[] = {
    {
        "ov5647",
        1920,
        1080,
        VICAP_CSI2,
        VICAP_MIPI_2LANE,
        VICAP_SOURCE_CSI2,
        K_TRUE,
        VICAP_MIPI_PHY_800M,
        VICAP_CSI_DATA_TYPE_RAW10,
        VICAP_LINERA_MODE,
        VICAP_FLASH_DISABLE,
        VICAP_VI_FIRST_FRAME_FS_TR0,
        0,
        OV_OV5647_MIPI_1920X1080_30FPS_10BIT_LINEAR,
    },
```

For each sensor configuration that is added, a corresponding configuration is added to the sensor_info_list structure.

### 4.4 Adding sensor profiles {#44-增加sensor配置文件}

The sensor configuration file for the current SDK version consists of xml files and json files, which are stored in the following paths:

```
src/big/mpp/userapps/src/sensor/config/
```

The following is the configuration file for ov5647:

```
ov5647.xml  ov5647_auto.json  ov5647_manual.json
```

For newly added sensors, support can be achieved by copying and modifying existing files, in which calibration and tuning parameters can be exported by modifying the relevant tools.

### 4.5 Porting existing sensor drivers {#45-现有sensor驱动的移植}

If you re-board, in general, you can modify the sensor reset, shutdown, CSI, I2C. Still canmv ov5647 example.

The ov5647 reset uses the GPIO0 of the K230, I2C uses the i2c3.

```
int ov5647_power_rest(k_s32 on)
{
    rt_kprintf("ov5647_power_rest OV5647_CAM_PIN is %d \n", OV5647_CAM_PIN);
    // rst
    kd_pin_mode(OV5647_CAM_PIN, GPIO_DM_OUTPUT);
    kd_pin_write(OV5647_CAM_PIN, GPIO_PV_HIGH);

    if (on)
    {
        rt_thread_mdelay(DELAY_MS_SENSOR_DEFAULT);
        kd_pin_write(OV5647_CAM_PIN, GPIO_PV_LOW);  //GPIO_PV_LOW  GPIO_PV_HIGH
        rt_thread_mdelay(DELAY_MS_SENSOR_DEFAULT);
        kd_pin_write(OV5647_CAM_PIN, GPIO_PV_HIGH);
    }
```

```
struct sensor_driver_dev ov5647_sensor_drv = {
    .i2c_info = {
        .i2c_bus = NULL,
        .i2c_name = OV5647_IIC, // "i2c3"
        .slave_addr = 0x36,
        .reg_addr_size = SENSOR_REG_VALUE_16BIT,
        .reg_val_size = SENSOR_REG_VALUE_8BIT,
    },
```

OV5647_AM_PIN and OV5647_IIC are defined inmpp/include/comm/k_board_config_comm.hThe header file configures variables in the drive based on the board type.

```
#elif defined(CONFIG_BOARD_K230_CANMV)
#define DISPLAY_LCD_RST_GPIO                            20
#define DISPLAY_LCD_BACKLIGHT_EN                        25
#define VICAP_IMX335_RST_GPIO                           46
#define VICAP_IMX335_MASTER_GPIO                        28
#define VICAP_OV9286_RST_GPIO                           23
#define OV5647_IIC "i2c3"
#define OV5647_CAM_PIN                                  0
```

If reset or i2c changes, they can be modified directly in the driver or in the header.

If the CSI is changed, for example from CSI0 to CSI1, it can be modifiedmpp/userapps/src/sensor/mpi_sensor.cin

```
    static const k_vicap_sensor_info sensor_info_list[] = {
        {
            "ov5647",
            1920,
            1080,
            VICAP_CSI0,
            VICAP_MIPI_2LANE,
            VICAP_SOURCE_CSI0,
            K_TRUE,
            VICAP_MIPI_PHY_800M,
            VICAP_CSI_DATA_TYPE_RAW10,
            VICAP_LINERA_MODE,
            VICAP_FLASH_DISABLE,
            VICAP_VI_FIRST_FRAME_FS_TR0,
            0,
            OV_OV5647_MIPI_CSI0_1920X1080_30FPS_10BIT_LINEAR_V2,
        },
    }
```

VICAP_CSI0 and VICAP_SOURCE_CSI0 are changed to VICAP_CSI1 and VICAP_SOURCE_CSI1.