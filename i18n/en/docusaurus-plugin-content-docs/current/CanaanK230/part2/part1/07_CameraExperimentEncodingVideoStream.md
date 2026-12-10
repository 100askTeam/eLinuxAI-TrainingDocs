---
sidebar_position: 7
---
# Encode a camera video stream

Hardware requirements:

- DshanPI-CanMV Development Board
- Type-C Data Cable x2
- GC2093 camera

Development environment:

- Ubuntu20.04

  

Location of the information: `09_RTSmart+Linux双系统资料\02_多媒体应用示例源码\06_sample_venc_100ask` 

## 1. Video encoding architecture {#1视频编码架构}

![image-20241106175525675](../../../../../../../docs/CanaanK230/part2/part1/${images}/image-20241106175525675.png)

Typical encoding processes include receiving the input image, blocking and overlapping the image content, encoding the image, and outputting the code stream.

The encoding module consists of the VENC receive channel, encoding channel, 2D receive channel, 2D computing module. The encoding capability and 2D computing capability are shown in the table below.

The green arrows in the data encoding flowchart show the paths for the processes that perform 2D operations separately. The blue arrows show the paths for the processes that perform encoding operations separately. The purple arrows show the paths for the processes that perform 2D operations before encoding.

Table 1-1 Coding Capabilities

|              | H264                                                         | HEVC                                                    | JPEG                                                   |
| ------------ | ------------------------------------------------------------ | ------------------------------------------------------- | ------------------------------------------------------ |
| Input format     | YUV420 NV12 8bit, ARGB8888, BGRA8888                         | YUV420 NV12 8bit, ARGB8888, BGRA8888                    | YUV420 NV12 8bit, YUV422 UYVY 8bit, ARGB8888, BGRA8888 |
| Output format     | YUV420 H.264 Baseline Profile(BP) ; H.264 Main Profile(MP) ; H.264 High Profile(HP); H.264 High 10 Profile(HP) | YUV420 HEVC (H.265) Main ; HEVC (H.265) Main 10 Profile | YUV420 and YUV422 JPEG baseline sequential             |
| Maximum resolution   | 3840x2160                                                    | 3840x2160                                               | 8192x8192                                              |
| Bitrate control mode | CBR/VBR/FIXQP                                                | CBR/VBR/FIXQP                                           | FIXQP                                                  |
| GOP          | I/PFrame                                                        | I/PFrame                                                   | -                                                      |
| Code channel     | 4-way                                                          | 4-way                                                     | 4-way                                                    |

Note:H264/HEVC/JPEG4 routes are shared.

Table 1-2 2D Computing Power

| video input format               | video output format | Overlay data format               | Maximum resolution |
| --------------------------- | ------------- | -------------------------- | ---------- |
| I420/NV12/ARGB8888/BGRA8888 | Same input format    | ARGB8888/ARGB4444/ARGB1555 | 3840x2160  |

### 1.1 Code channels {#11-编码通道}

The encoding channel serves as a basic container, store multiple user settings of the encoding channel and manage multiple internal resources of the encoding channel. The encoding channel performs image overlay and encoding functions. The 2D module performs image overlay operations, and the encoder module performs image encoding, both of which can be used separately or in conjunction.

![encode channel](data:image/jpeg;base64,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)



## 2. Application Layer Programming {#2应用层程序编译与解析}

### 2.1 New procedures {#21-新增程序}

#### 2.1.1 New Engineering Folders {#211-新建工程文件夹}

ink230_sdk/src/big/mpp/userapps/sampleNew Construction Projects

```
mkdir sample_venc_100ask
```

#### 2.1.2 Modifying Makefile {#212-修改makefile}

Modificationk230_sdk/src/big/mpp/userapps/sampleMakefile file in the directory, add compilation rules for the sample_venc_100ask project

```
@cd sample_venc_100ask; make || exit 1
```

![image-20241018211707565](../../../../../../../docs/CanaanK230/part2/part1/${images}/image-20241018211707565.png)

```
@cd sample_venc_100ask; make clean
```

![image-20241018211812935](../../../../../../../docs/CanaanK230/part2/part1/${images}/image-20241018211812935.png)

#### 2.1.3 Accessing the Engineering Directory {#213-进入工程目录}

```
cd sample_venc_100ask/
```

#### 2.1.4 New source files {#214-新建源码文件}

```
vi sample_venc_100ask.c
```

Fill in the source code.

#### 2.1.5 Creating a new Makefile {#215-新建makefile文件}

```
vi Makefile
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

LOCAL_CFLAGS = -I$(LOCAL_SRC_DIR)

SRCS = $(wildcard $(LOCAL_SRC_DIR)/*.c)

OBJS = $(patsubst %.c,%.o,$(SRCS))

all: $(BIN)
        @-rm -f $(OBJS)
        echo "${PWD}/Makefile all"

$(OBJS): %.o : %.c
        @$(CC) $(CC_CFLAGS) $(LOCAL_CFLAGS) $(BSP_CFLGAS) $(RTSMART_CFLAGS) $(MPP_USER_CFLGAS) -c $< -o $@

$(BIN): $(OBJS)
        $(CC) -o $(BIN) $(LINKFLAG) -Wl,--whole-archive -Wl,--no-whole-archive -n --static $(OBJS) -L$(LIBPATH) -Wl,--start-group $(LIBS) -Wl,--end-group

clean:
        echo "${PWD}/Makefile clean"
        -rm -rf $(BIN)
        -rm -f $(OBJS)

.PHONY: all clean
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

After compilation, find the executable `sample_venc_100ask.elf` in `k230_sdk/src/big/mpp/userapps/sample/elf`.

Transfer executable to development board using ADB

```
adb push src/big/mpp/userapps/sample/elf/sample_venc_100ask.elf /sharefs/app
```

### 2.3 Program execution {#23-程序运行}

Use serial software to access the big core serial terminal on the development board.

> If the boot autostart is not closed, press q+return to exit the boot autostart.

1. Enter the executable directory

```
cd /sharefs/app
```

2. Operating procedures

```
./sample_venc_100ask.elf 0 -o out.h265
```

The effects of completion of implementation are as follows:

![image-20241021102839994](../../../../../../../docs/CanaanK230/part2/part1/${images}/image-20241021102839994.png)

3. Input `q` Press the Return button to exit the procedure.



After the run is complete, you will see it under the current directory `out.h265` In the file, this code stream file can be pulled from the development board via ADB and can be executed in Ubuntu or Windows:

```
adb pull /sharefs/app/out.h265
```



### 2.4 Procedure analysis {#24-程序解析}

The code flowchart is shown below:

![image-20241024154711051](../../../../../../../docs/CanaanK230/part2/part1/${images}/image-20241024154711051.png)

#### 2.4.1 Initializing video input devices {#241-初始化视频输入设备}

```
// Initialized video input device property array
memset(&dev_attr, 0, sizeof(k_vicap_dev_attr));
// Initialized video input channel property structure
memset(&chn_attr, 0, sizeof(k_vicap_chn_attr));
// Initialized sensor information structure
memset(&sensor_info, 0, sizeof(k_vicap_sensor_info));
// Set Sensor Type
sensor_info.sensor_type = GC2093_MIPI_CSI2_1920X1080_30FPS_10BIT_LINEAR;
ret = kd_mpi_vicap_get_sensor_info(sensor_info.sensor_type, &sensor_info);
```

#### 2.4.2 Setting Video Input Device Properties {#242-设置视频输入设备属性}

```
dev_attr.acq_win.width = sensor_info.width;   // 480
dev_attr.acq_win.height = sensor_info.height; // 800
dev_attr.mode = VICAP_WORK_ONLINE_MODE;
```

#### 2.4.3 Initializing video input devices {#243-初始化视频输入设备}

```
ret = kd_mpi_vicap_init(vicap_dev);
```

#### 2.4.4 Initializing video buffers {#244-初始化视频缓冲区}

```
sample_vb_init(K_FALSE); 
```

#### 2.4.5 Setting Video Input Channel Properties {#245-设置视频输入通道属性}

```
attr.venc_attr.pic_width = width;  // Wide
attr.venc_attr.pic_height = height; // High
attr.venc_attr.stream_buf_size = STREAM_BUF_SIZE; // Flow buffer size
attr.venc_attr.stream_buf_cnt = OUTPUT_BUF_CNT;  // Number of flow buffers

attr.rc_attr.rc_mode = rc_mode;  
attr.rc_attr.cbr.src_frame_rate = 30;
attr.rc_attr.cbr.dst_frame_rate = 30;
attr.rc_attr.cbr.bit_rate = bitrate;

attr.venc_attr.type = type;   // Code type
attr.venc_attr.profile = profile;
```

#### 2.4.6 Creating a video encoder channel {#246-创建视频编码器通道}

```
ret = kd_mpi_venc_create_chn(ch, &attr);
```

#### 2.4.7 Initialization of encoder channels {#247-启动编码器通道}

```
ret = kd_mpi_venc_start_chn(ch);
```

#### 2.4.8 Linking video inputs and encoders {#248-绑定视频输入和编码器}

```
static void sample_vi_bind_venc(k_u32 chn_id)
{
    k_mpp_chn venc_mpp_chn;
    k_mpp_chn vi_mpp_chn;
    k_s32 ret;

#ifdef ENABLE_VDSS
    vi_mpp_chn.mod_id = K_ID_VICAP;
#else
    vi_mpp_chn.mod_id = K_ID_VI;
#endif

    venc_mpp_chn.mod_id = K_ID_VENC;  // Video Encoder Channel Module ID
    venc_mpp_chn.dev_id = 0;	      // Video encoder channel device ID
    venc_mpp_chn.chn_id = chn_id;     // Video Encoder Channel ID

    vi_mpp_chn.dev_id = chn_id;
    vi_mpp_chn.chn_id = chn_id;
    ret = kd_mpi_sys_bind(&vi_mpp_chn, &venc_mpp_chn);
    if (ret)
    {
        printf("kd_mpi_sys_bind failed:0x%x\n", ret);
    }

    return;
}
```

#### 2.4.9 Starting video input devices {#249-启动视频输入设备}

```
void sample_vicap_start(k_u32 ch)
{
#ifdef ENABLE_VDSS
    k_s32 ret;
    ret = kd_mpi_vdss_start_pipe(0, ch);
    CHECK_RET(ret, __func__, __LINE__);
#else
    k_s32 ret;

    ret = kd_mpi_vicap_start_stream(VICAP_DEV_ID_0);
    CHECK_RET(ret, __func__, __LINE__);
#endif
}
```

#### 2.4.10 Creating an output thread {#2410-创建输出线程}

```
pthread_create(&g_venc_conf.output_tid, NULL, output_thread, &info);
```

