---
sidebar_position: 8
---
# Decode and display video

Hardware requirements:

- DshanPI-CanMV Development Board
- Type-C Data Cable x2
- MIPI screen/HDMI screen

Development environment:

- Ubuntu20.04



Location of the information: `09_RTSmart+Linux双系统资料\02_多媒体应用示例源码\07_sample_vdec*` 

## 1. Video Decoding {#1视频解码}

|          | H264                                                         | HEVC                     | JPEG                      |
| :------- | :----------------------------------------------------------- | :----------------------- | :------------------------ |
| Input format | H.264 Baseline;H.264 Main;H.264 High;H.264 High10;Support interlaced stream | HEVC (H.265) Main/Main10 | JPEG, baseline sequential |
| Output format | YUV420 NV12                                                  | YUV420 NV12              | YUV422 UYVY, YUV420 NV12  |
| Decoding channel | 4-way                                                          | 4-way                      | 4-way                       |

Note:H264/HEVC/JPEG4 routes are shared.

VDEC supports streaming:

- The K_VDEC_SEND_MODE_STREAM mode allows the user to send a code stream of any length to the decoder at any given time, and the decoder will then identify the frame code stream.H.264/H.265In this mode, the frame is sent to the receiver, and the frame is sent back to the receiver.H.264/H.265Code flow, and cannot expect to start decoding images immediately.

### 1.1 Typical applications of decoding {#11-解码典型应用举例}

![image-20241106175627249](../../../../../../../docs/CanaanK230/part2/part1/${images}/image-20241106175627249.png)

## 2. Application Layer Programming {#2应用层程序编译与解析}

### 2.1 New procedures {#21-新增程序}

#### 2.1.1 New Engineering Folders {#211-新建工程文件夹}

ink230_sdk/src/big/mpp/userapps/sampleNew Construction Projects

```
mkdir sample_vdec_100ask
```



#### 2.1.2 Modifying Makefile {#212-修改makefile}

Modificationk230_sdk/src/big/mpp/userapps/sampleMakefile file in the directory, add compilation rules for the sample_vdec_100ask project

```
@cd sample_vdec_100ask; make || exit 1
```

![image-20241022150739044](../../../../../../../docs/CanaanK230/part2/part1/${images}/image-20241022150739044.png)

```
@cd sample_vdec_100ask; make clean
```

![image-20241022150817309](../../../../../../../docs/CanaanK230/part2/part1/${images}/image-20241022150817309.png)



#### 2.1.3 Accessing the Engineering Directory {#213-进入工程目录}

```
cd sample_vdec_100ask/
```



#### 2.1.4 New source files {#214-新建源码文件}

```
vi sample_vdec_100ask.c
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

LOCAL_CFLAGS = -I$(LOCAL_SRC_DIR) \
                           -I$(LOCAL_SRC_DIR)/../sample_vo

SRCS = $(wildcard $(LOCAL_SRC_DIR)/*.c) \
           $(LOCAL_SRC_DIR)/../sample_vo/vo_test_case.c \
          $(LOCAL_SRC_DIR)/../sample_vo/vo_bind_test.c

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

After compilation, find the executable `sample_vdec_100ask.elf` in `k230_sdk/src/big/mpp/userapps/sample/elf`.

Transfer executable to development board using ADB

```
adb push src/big/mpp/userapps/sample/elf/sample_vdec_100ask.elf /sharefs/app
```



### 2.2 Program execution {#22-程序运行}

Use serial software to access the big core serial terminal on the development board.

> If the boot autostart is not closed, press q+return to exit the boot autostart.

1. Enter the executable directory

```
cd /sharefs/app
```

2. Operating procedures

```
./sample_vdec_100ask.elf -i output-480-800.h264 // output-480-800.h265 output-480-800.jpeg
```

The impact of the implementation process is as follows:

2.1 Decoding the input file for playback:

![image-20241022151246698](../../../../../../../docs/CanaanK230/part2/part1/${images}/image-20241022151246698.png)

![image-20241022151558122](../../../../../../../docs/CanaanK230/part2/part1/${images}/image-20241022151558122.png)

2.2 Destruction after playback

![image-20241022151718564](../../../../../../../docs/CanaanK230/part2/part1/${images}/image-20241022151718564.png)

### 2.3 Procedure analysis {#23-程序解析}

The code flowchart is shown below:

![image-20241022155913648](../../../../../../../docs/CanaanK230/part2/part1/${images}/image-20241022155913648.png)

#### 2.3.1 Opening the input file {#231-打开输入文件}

```
FILE *input_file = fopen(argv[2], "rb");
```

#### 2.3.2 Initializing video buffers {#232-初始化视频缓冲区}

```
memset(&config, 0, sizeof(config));
config.max_pool_cnt = 2;
// Set Video Buffer Configuration
ret = kd_mpi_vb_set_config(&config);
```

#### 2.3.3 Create a video buffer pool {#233-创建视频缓冲区池}

```
k_vb_pool_config pool_config;
memset(&pool_config, 0, sizeof(pool_config));
pool_config.blk_cnt = INPUT_BUF_CNT;   // Set the number of blocks in the input buffer pool
pool_config.blk_size = STREAM_BUF_SIZE;  // Set the block size of the input buffer pool
pool_config.mode = VB_REMAP_MODE_NOCACHE;  // Set the mapping mode for the input buffer pool
g_vdec_conf[ch].input_pool_id = kd_mpi_vb_create_pool(&pool_config); // Create an input buffer pool
vdec_debug("input_pool_id %d\n", g_vdec_conf[ch].input_pool_id);

memset(&pool_config, 0, sizeof(pool_config));
pool_config.blk_cnt = OUTPUT_BUF_CNT;  // Set the number of blocks in the output buffer pool
pool_config.blk_size = FRAME_BUF_SIZE;  // Set the block size of the output buffer pool
pool_config.mode = VB_REMAP_MODE_NOCACHE;  // Set the mapping mode for the output buffer pool
g_vdec_conf[ch].output_pool_id = kd_mpi_vb_create_pool(&pool_config); // Create an output buffer pool
```

#### 2.3.4 Creating a video decoding channel {#234-创建视频解码通道}

```
ret = kd_mpi_vdec_create_chn(ch, &attr);
```

#### 2.3.5 Setting Video Decoder Channel Properties {#235-设置视频解码通道属性}

```
attr.pic_width = MAX_WIDTH; // Set the maximum width of the image
attr.pic_height = MAX_HEIGHT; // Set the maximum height of the image
attr.frame_buf_cnt = OUTPUT_BUF_CNT; // Set the number of frame buffers
attr.frame_buf_size = FRAME_BUF_SIZE; // Set Frame Buffer Size
attr.stream_buf_size = STREAM_BUF_SIZE; // Set the stream buffer size
```

#### 2.3.6 Determine video type by file extension {#236-根据文件扩展名确定视频类型}

```
    char *ptr = strrchr(argv[2], '.');
    if (ptr!= NULL) {
        if (strcmp(ptr, ".h264") == 0 || strcmp(ptr, ".264") == 0) {
            type = K_PT_H264;
            vdec_debug("file type is H264\n");
        } else if (strcmp(ptr, ".jpeg") == 0 || strcmp(ptr, ".mjpeg") == 0 || strcmp(ptr, ".jpg") == 0) {
            type = K_PT_JPEG;
            vdec_debug("file type is JPEG\n");
        } else if (strcmp(ptr, ".h265") == 0 || strcmp(ptr, ".hevc") == 0 || strcmp(ptr, ".265") == 0) {
            type = K_PT_H265;
            vdec_debug("file type is H265\n");
        } else {
            vdec_debug("Error input type\n");
            return -1;
        }
    }
```

#### 2.3.7 Starting the video decoding channel {#237-启动视频解码通道}

```
ret = kd_mpi_vdec_start_chn(ch);
```

#### 2.3.8 Binding video decoding to the display layer {#238-将视频解码绑定到显示层}

```
sample_vdec_bind_vo(BIND_VO_LAYER);
```



