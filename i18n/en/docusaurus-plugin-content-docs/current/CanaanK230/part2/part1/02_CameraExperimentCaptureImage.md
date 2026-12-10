---
sidebar_position: 2
---
# Capture a camera frame

Hardware requirements:

- DshanPI-CanMV Development Board
- GC2093 camera
- Type-C data cable

Development environment:

- Ubuntu20.04

Location of the information: `09_RTSmart+Linux双系统资料\02_多媒体应用示例源码\01_sample_vi` 



## 1. Camera architecture {#1摄像头架构}

### 1.1 VICAP Modular Architecture {#11-vicap模块架构}

The VICAP module is an abstract description of the entire image acquisition processing unit.

The VICAP hardware consists of Sensor, VI, ISP, Dewarp four modules (as shown in Figure 1-1). Support up to three sensors simultaneously, MCM module through the ISP internally realize time reuse management of multiple sensors, multiple sensor output data through MCM memory interface write to DDR, then read through the read interface and loaded to ISP Pipeline for processing.

![The description has been automatically generated](../../../../../../../docs/CanaanK230/part2/part1/${images}/745a46d8e083d93521d0c5233bdaccdd.png)

<center>VICAP Hardware Architecture</center>

The VICAP software architecture is shown in the following diagram, from top to bottom: application interface layer, media interface layer, system framework layer, driver layer and hardware layer.

- Application Layer Interface: Provides an API interface in the form of kd_mapi_vicap_xxx and instructions for use. It is a further package of the function interface provided by the Media Interface Layer submodules, simplifying the application development process.
- Media interface layer: This layer consists of VICAP submodules, each of which provides its own media interface API package.
- Framework layer: This layer is responsible for controlling and managing the software functions and business logic of the entire VICAP system. By integrating the interfaces and functions provided by the individual submodules, it forms a complete set of VICAP system control logic and processes.
- Driver layer: The collection of kernel driver functions for each hardware module of VICAP.

Hardware layer: The collection of specific hardware modules of VICAP, including sensors.

![Graphical user interface, text, application description generated automatically](../../../../../../../docs/CanaanK230/part2/part1/${images}/250b6c36cbd4447bd8c734548fc3b890.png)

### 1.2 Sensor architecture {#12-sensor架构}

The Sensor module is one of the data sources for VICAP image capture, responsible for configuring the operational parameters and working mode of the image sensor unit.

The K230 platform supports many types of sensor interfaces, we will use the most common MIPI CSI interface Sensor as an example. The sensor and the main control platform hardware connection diagram is as follows:

![The description has been automatically generated](../../../../../../../docs/CanaanK230/part2/part1/${images}/e20100e34c268ad615e69966cb28e5a6.png)

The master controls the sensor's work by sending configuration registers via I2C interface, and the sensor sends image data to the master SOC via MIPI CSI interface.

The sensor module system is structured as shown in the following diagram:

![Graphical User Interface, Application, Email Description Auto-generated](../../../../../../../docs/CanaanK230/part2/part1/${images}/camera_sensor_arch.png)

Media interface layer, hardware driver layer, and hardware layer

- Media interface layer: Provides the kd_mpi_sensor_xxx interface to external modules to operate and access sensor devices.
- The driver layer: This layer consists of two parts, sensor_dev and sensor_drv.
- sensor_dev: registers device driver files and provides the implementation of file operation interfaces. By registering device files, nodes/dev/sensorxxProvides user-space programs with access to kernel drivers.
- sensor_drv: hardware driver for specific sensors, and packaging sensor-specific operations as a unified interface.
- Hardware layer: sensor module hardware, currently supporting up to three hardware sensors simultaneously.

## 2. Application compilation {#2应用程序编译}

### 2.1 New procedures {#21-新增程序}

#### 2.1.1 New Engineering Folders {#211-新建工程文件夹}

ink230_sdk/src/big/mpp/userapps/sampleNew Construction Projects

```
mkdir sample_vicap_100ask
```



#### 2.1.2 Modifying Makefile {#212-修改makefile}

Modificationk230_sdk/src/big/mpp/userapps/sampleMakefile file in the directory, add compilation rules for the sample_vicap_100ask project

```
@cd sample_vicap_100ask; make || exit 1
```

![image-20240822192701966](../../../../../../../docs/CanaanK230/part2/part1/${images}/image-20240822192701966.png)

```
@cd sample_vicap_100ask; make clean
```

![image-20240822192716899](../../../../../../../docs/CanaanK230/part2/part1/${images}/image-20240822192716899.png)



#### 2.1.3 Accessing the Engineering Directory {#213-进入工程目录}

```
cd sample_vicap_100ask/
```



#### 2.1.4 New source files {#214-新建源码文件}

```
vi sample_vicap_100ask.c
```

Fill in the source code.



#### 2.1.5 Creating a new Makefile {#215-新建makefile文件}

```
vi Makefiel
```

Fill in the following:

```
include $(MPP_SRC_DIR)/userapps/sample/mpp.mk
include $(MPP_SRC_DIR)/userapps/sample/rt-smart.mk

CURRECT_DIR_NAME=$(shell basename `pwd`)
LOCAL_SRC_DIR = $(shell pwd)
BIN = $(MPP_SRC_DIR)/userapps/sample/elf/$(CURRECT_DIR_NAME).elf
LIBPATH = $(MPP_LIB_PATH)
LIBS = $(MPP_LIBS)

LOCAL_CFLAGS = -I$(LOCAL_SRC_DIR) \
                           -I$(LOCAL_SRC_DIR)/../sample_vo

SRCS = $(wildcard $(LOCAL_SRC_DIR)/*.c) \
           $(LOCAL_SRC_DIR)/../sample_vo/vo_test_case.c \
           $(LOCAL_SRC_DIR)/../sample_vo/vo_bind_test.c

OBJS = $(patsubst %.c,%.o,$(SRCS))

all: $(BIN)
        @-rm -f $(OBJS)
        @echo "${PWD}/Makefile all"

$(OBJS): %.o : %.c
        @echo CC $@
        @$(CC) $(CC_CFLAGS) $(LOCAL_CFLAGS) $(BSP_CFLGAS) $(RTSMART_CFLAGS) $(MPP_USER_CFLGAS) -c $< -o $@

$(BIN): $(OBJS)
        @echo LD $@
        @$(CC) -o $(BIN) $(LINKFLAG) -Wl,--whole-archive -Wl,--no-whole-archive -n --static $(OBJS) -L$(LIBPATH) -Wl,--start-group $(LIBS) -Wl,--end-group

clean:
        echo "${PWD}/Makefile clean"
        -rm -rf $(BIN)
        -rm -f $(OBJS)

.PHONY: all clean
~
```



### 2.2 Program compilation {#22-程序编译}

1. Enter the K230SDK directory

```
cd ~/k230_sdk
```

2. Docker Environment

```
sudo docker run -u root -it -v $(pwd):$(pwd) -v $(pwd)/toolchain:/opt/toolchain -w $(pwd) ghcr.io/kendryte/k230_sdk /bin/bash
```

3.Configure board-level models

```
make CONF=k230_canmv_dongshanpi_defconfig prepare_memory	
```

4. Compiler procedure

```
make mpp-apps
```

After compilation, find the executable `sample_vicap_100ask.elf` in `k230_sdk/src/big/mpp/userapps/sample/elf`.

> Note: ADB needs to exit the docker environment and enter in the terminal `exit` The docker environment is a virtual machine.

Transfer executable to development board using ADB

```
adb push src/big/mpp/userapps/sample/elf/sample_vicap_100ask.elf /sharefs/app
```



### 2.2 Program execution {#22-程序运行}

Use serial port software to access the big core serial Uart3 terminal on the development board.

> If the boot autostart is not closed, press q+return to exit the boot autostart.

1. Enter the executable directory

```
cd /sharefs/app
```

2. Operating procedures

```
./sample_vicap_100ask.elf -dev 0
```

The effects of completion of implementation are as follows:

![image-20240822194628638](../../../../../../../docs/CanaanK230/part2/part1/${images}/image-20240822194628638.png)

3. Input `d` Press Return to save the video frame, and the file will be saved in the current path with the file name: `dev_00_chn_00_1920x1080_0000.yuv420sp`

![image-20240822194736170](../../../../../../../docs/CanaanK230/part2/part1/${images}/image-20240822194736170.png)

4. Input `q` Press the Return button to exit the procedure.



## 3. Procedural analysis {#3-程序解析}

The code flowchart is shown below:

![image-20240822191948269](../../../../../../../docs/CanaanK230/part2/part1/${images}/image-20240822191948269.png)



### 3.1 Specify sensor configuration information {#31-指定sensor配置信息}

```
ret = kd_mpi_vicap_get_sensor_info(device_obj[dev_num].sensor_type, &device_obj[dev_num].sensor_info);
    if (ret) {
        printf("sample_vicap, the sensor type not supported!\n");
        return ret;
    }
    memcpy(&dev_attr.sensor_info, &device_obj[dev_num].sensor_info, sizeof(k_vicap_sensor_info));

    device_obj[dev_num].in_width = device_obj[dev_num].sensor_info.width; //1920
    device_obj[dev_num].in_height = device_obj[dev_num].sensor_info.height; //1080

    printf("sample_vicap, dev[%d] in size[%dx%d]\n", \
        dev_num, device_obj[dev_num].in_width, device_obj[dev_num].in_height);

    //vicap device attr set
    dev_attr.acq_win.h_start = 0; //Horizontal starting position of the capture window
    dev_attr.acq_win.v_start = 0; //Vertical starting position of the capture window
    dev_attr.acq_win.width = device_obj[dev_num].in_width; //Width of the capture window
    dev_attr.acq_win.height = device_obj[dev_num].in_height; //Height of the capture window
    dev_attr.mode = VICAP_WORK_ONLINE_MODE; //The device working mode is online mode

    dev_attr.pipe_ctrl.data = pipe_ctrl; //Set ISP-related control data
    dev_attr.pipe_ctrl.bits.af_enable = 0; //Disable autofocus
    dev_attr.pipe_ctrl.bits.ae_enable = device_obj[dev_num].ae_enable;
    dev_attr.pipe_ctrl.bits.awb_enable = device_obj[dev_num].awb_enable;
    dev_attr.pipe_ctrl.bits.dnr3_enable = device_obj[dev_num].dnr3_enable;
    dev_attr.pipe_ctrl.bits.ahdr_enable = device_obj[dev_num].hdr_enable;

    dev_attr.cpature_frame = 0; //Number of captured frames
    dev_attr.dw_enable = device_obj[dev_num].dw_enable;

    dev_attr.mirror = device_obj[cur_dev].sensor_mirror; //Set image Mode as Sensor image Mode in Device Object
```

### 3.2 Setting VICAP device properties {#32-设置vicap设备属性}

```
ret = kd_mpi_vicap_set_dev_attr(dev_num, dev_attr);//设置VICAP设备属性
```



### 3.3 Configuring the image buffer {#33-配置图像缓冲区}

```
    int chn_num = 0;
    //set default value
    if (!device_obj[dev_num].out_format[chn_num]) {
        device_obj[dev_num].out_format[chn_num] = PIXEL_FORMAT_YUV_SEMIPLANAR_420; //Capture image format for YUV420
    }

    if (!device_obj[dev_num].out_win[chn_num].width) {
        device_obj[dev_num].out_win[chn_num].width = device_obj[dev_num].in_width; //Capture image width
    }

    if (!device_obj[dev_num].out_win[chn_num].height) {
        device_obj[dev_num].out_win[chn_num].height = device_obj[dev_num].in_height; //Capture image height
    }

    if ( device_obj[dev_num].out_win[chn_num].h_start || device_obj[dev_num].out_win[chn_num].v_start) {
        device_obj[dev_num].crop_enable[chn_num] = K_TRUE;
    }

    printf("sample_vicap, dev_num(%d), chn_num(%d), in_size[%dx%d], out_offset[%d:%d], out_size[%dx%d]\n", \
        dev_num, chn_num, device_obj[dev_num].in_width, device_obj[dev_num].in_height, \
        device_obj[dev_num].out_win[chn_num].h_start, device_obj[dev_num].out_win[chn_num].v_start, \
        device_obj[dev_num].out_win[chn_num].width, device_obj[dev_num].out_win[chn_num].height);

    ret = sample_vicap_vb_init(device_obj);//配置缓冲区
```



### 3.4 Setting up VI channel configuration {#34-设置vi通道配置}

```

    chn_attr.out_win.width = device_obj[dev_num].out_win[chn_num].width; //Set the output image width
    chn_attr.out_win.height = device_obj[dev_num].out_win[chn_num].height; //Set the output image height

    if (device_obj[dev_num].crop_enable[chn_num]) { //If you set the cropping parameters
        chn_attr.crop_win.width = device_obj[dev_num].crop_win[chn_num].width;  //chn_attr.out_win;1166;// 
        chn_attr.crop_win.height = device_obj[dev_num].crop_win[chn_num].height; //1944;//
        chn_attr.crop_win.h_start =device_obj[dev_num].out_win[chn_num].h_start;  //713;
        chn_attr.crop_win.v_start =device_obj[dev_num].out_win[chn_num].v_start;  //0;//
    } else {
        chn_attr.crop_win.width = device_obj[dev_num].in_width;
        chn_attr.crop_win.height = device_obj[dev_num].in_height;
    }

    chn_attr.scale_win = chn_attr.out_win;
    chn_attr.crop_enable = device_obj[dev_num].crop_enable[chn_num];
    chn_attr.scale_enable = K_FALSE; //Zoom Out
    chn_attr.chn_enable = K_TRUE; //Channel enabling

    chn_attr.pix_format = device_obj[dev_num].out_format[chn_num];//图像格式
    chn_attr.buffer_num = VICAP_OUTPUT_BUF_NUM;//缓冲区数量
    chn_attr.buffer_size = device_obj[dev_num].buf_size[chn_num];//缓冲区大小

    printf("sample_vicap, set dev(%d) chn(%d) attr, buffer_size(%d), out size[%dx%d]\n", \
        dev_num, chn_num, chn_attr.buffer_size, chn_attr.out_win.width, chn_attr.out_win.height);

    printf("sample_vicap out_win h_start is %d ,v_start is %d \n", chn_attr.out_win.h_start, chn_attr.out_win.v_start);

    ret = kd_mpi_vicap_set_chn_attr(dev_num, chn_num, chn_attr);//设置VICAP设备通道属性
```



### 3.5 VI device initialization {#35-vi设备初始化}

```
 ret = kd_mpi_vicap_init(dev_num);//VICAP设备初始化
```



### 3.6 Starting VI device output data video stream {#36-启动vi设备输出数据视频流}

```
ret = kd_mpi_vicap_start_stream(dev_num);//启动VICAP设备输出数据流
```



### 3.7 Retrieving a frame of data from the VI channel {#37-从vi通道获取一帧数据}

```
printf("sample_vicap... dump frame.\n");
            int dev_num = 0;
            int chn_num = 0;
            printf("sample_vicap, dev(%d) chn(%d) dump frame.\n", dev_num, chn_num);

            memset(&dump_info, 0 , sizeof(k_video_frame_info));
            uint64_t start = get_ticks(); //Get current timestamp
            //Dump vicap data according to specified device and output channel
            ret = kd_mpi_vicap_dump_frame(dev_num, chn_num, VICAP_DUMP_YUV, &dump_info, 1000);
            if (ret) {
                printf("sample_vicap, dev(%d) chn(%d) dump frame failed.\n", dev_num, chn_num);
                continue;
            }
            uint64_t end = get_ticks();//获取结束时间
            printf("dump cost %lu us\n", (end - start) / 27);
```



### 3.8 Saving a frame of data {#38-保存一帧数据}

```
virt_addr = kd_mpi_sys_mmap(dump_info.v_frame.phys_addr[0], data_size);//memory 存储映射接口，将物理地址映射到虚拟地址
            if (virt_addr) {
                memset(filename, 0 , sizeof(filename));

                snprintf(filename, sizeof(filename), "dev_%02d_chn_%02d_%dx%d_%04d.%s", \
                    dev_num, chn_num, dump_info.v_frame.width, dump_info.v_frame.height, dump_count, suffix);//生成文件名

                printf("save dump data to file(%s)\n", filename);
                FILE *file = fopen(filename, "wb+");
                if (file) {
                    if (device_obj[dev_num].dalign && lbit) {
                        for (k_u32 index = 0; index < data_size; index += 2) {
                            k_u16 raw_data = (virt_addr[index + 1] << 8 ) | virt_addr[index];
                            raw_data = raw_data << lbit;
                            fwrite(&raw_data, sizeof(raw_data), 1, file);//保存文件
                        }
                    } else {
                        fwrite(virt_addr, 1, data_size, file);
                    }
                    fclose(file);//关闭文件
                } else {
                    printf("sample_vicap, open dump file failed(%s)\n", strerror(errno));
                }

```

