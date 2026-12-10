---
sidebar_position: 6
---
# Preview a live camera feed

Hardware requirements:

- DshanPI-CanMV Development Board
- GC2093 camera
- Type-C Data Cable x2
- MIPI Display/HDMI Display

Development environment:

- Ubuntu20.04



Location of the information: `09_RTSmart+Linux双系统资料\02_多媒体应用示例源码\05_sample_vivo*` 

## 1. Data flow chart {#1数据流框图}

![image-20241024154139615](../../../../../../../docs/CanaanK230/part2/part1/${images}/image-20241024154139615.png)

The camera acquires data and sends it to the display device for display in the layer corresponding to the display device.



## 2. Application compilation {#2应用程序编译}

### 2.1 New procedures {#21-新增程序}

#### 2.1.1 New Engineering Folders {#211-新建工程文件夹}

ink230_sdk/src/big/mpp/userapps/sampleNew Construction Projects

```
mkdir sample_vivo_100ask
```

#### 2.1.2 Modifying Makefile {#212-修改makefile}

Modificationk230_sdk/src/big/mpp/userapps/sampleMakefile file in the directory, add compilation rules for the sample_vivo_100ask project

```
@cd sample_vivo_100ask; make || exit 1
```

![image-20241024154944074](../../../../../../../docs/CanaanK230/part2/part1/${images}/image-20241024154944074.png)

The sample_vivo_100ask project is a new cleanup rule:

```
@cd sample_vivo_100ask; make clean
```

![image-20241024155054677](../../../../../../../docs/CanaanK230/part2/part1/${images}/image-20241024155054677.png)

#### 2.1.3 Accessing the Engineering Directory {#213-进入工程目录}

```
cd sample_vivo_100ask
```



#### 2.1.4 New source files {#214-新建源码文件}

```
vi sample_vivo_100ask.c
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

SRCS = $(wildcard $(LOCAL_SRC_DIR)/*.c)\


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

After compilation, find the executable `sample_vivo_100ask.elf` in `k230_sdk/src/big/mpp/userapps/sample/elf`.

Transfer executable to development board using ADB

```
adb push src/big/mpp/userapps/sample/elf/sample_vivo_100ask.elf /sharefs/app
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
./sample_vivo_100ask.elf -dev 0
```

The results of the implementation are as follows:

![image-20241024155902343](../../../../../../../docs/CanaanK230/part2/part1/${images}/image-20241024155902343.png)

At this point, you can see the display screen showing the data captured by the camera in real time.

## 3. Process analysis {#3程序解析}

### 3.1 Setting camera properties {#31-设置摄像头属性}

```
        chn_count = 0;
        cur_dev =  atoi(argv[2]);;
        printf("cur_dev(%d), dev_count(%d)\n", cur_dev, dev_count);
        
        device_obj[cur_dev].dev_num = cur_dev; //Sensor Equipment Number
        device_obj[cur_dev].dev_enable = K_TRUE; //Whether to enable the device
        device_obj[cur_dev].ae_enable = K_TRUE;//default enable ae 自动曝光
        device_obj[cur_dev].awb_enable = K_TRUE;//default enable awb 自动白平衡
        device_obj[cur_dev].dnr3_enable = K_FALSE;//default disable 3ndr 3D降噪
        device_obj[cur_dev].hdr_enable = K_FALSE;//default disable hdr 高动态范围
        device_obj[cur_dev].dw_enable = K_FALSE;//default disable dw 宽动态模式
        
        //parse dev paramters
        printf("cur_chn(%d), chn_count(%d)\n", cur_chn ,chn_count); 
        device_obj[cur_dev].chn_num[cur_chn] = cur_chn; //Numbering of channel VI
        device_obj[cur_dev].chn_enable[cur_chn] = K_TRUE; //Whether to initiate the channel
        device_obj[cur_dev].preview[cur_chn] = K_TRUE;//default enable preview 通道的预览功能
        device_obj[cur_dev].sensor_type =  GC2093_MIPI_CSI2_1920X1080_30FPS_10BIT_LINEAR;//传感器类型
```



### 3.2 Reset and set display devices {#32-复位并设置显示设备}

```
    // rst display subsystem
    kd_display_reset();

    connector_type = ST7701_V1_MIPI_2LAN_480X800_30FPS;
    printf("connector_type = ST7701_V1_MIPI_2LAN_480X800_30FPS;");
```



### 3.3 Set the camera output format {#33-设置摄像头输出格式}

```
    k_u16 out_width = 800;
    out_width = VICAP_ALIGN_UP(out_width, 16);
    device_obj[cur_dev].out_win[cur_chn ].width = out_width;
    k_u16 out_height = 480;
    // out_height = VICAP_ALIGN_UP(out_height, 16);
    device_obj[cur_dev].out_win[cur_chn].height = out_height;
    
    int dev_num = 0;
    dev_attr.input_type = VICAP_INPUT_TYPE_SENSOR;//输入类型为sensor数据 
```



### 3.4 Retrieving sensor information based on sensor configuration {#34-根据sensor配置获取sensor信息}

```
    ret = kd_mpi_vicap_get_sensor_info(device_obj[dev_num].sensor_type, &device_obj[dev_num].sensor_info);
    if (ret) {
        printf("sample_vicap, the sensor type not supported!\n");
        return ret;
    }
    memcpy(&dev_attr.sensor_info, &device_obj[dev_num].sensor_info, sizeof(k_vicap_sensor_info));
```



### 3.5 Get Camera Input Width Height {#35-获取摄像头输入宽高}

```
 device_obj[dev_num].in_width = device_obj[dev_num].sensor_info.width; //1920
    device_obj[dev_num].in_height = device_obj[dev_num].sensor_info.height; //1080

    printf("sample_vicap, dev[%d] in size[%dx%d]\n", \
        dev_num, device_obj[dev_num].in_width, device_obj[dev_num].in_height);
```



### 3.6 Setting VI device properties {#36-设置vi设备属性}

```
    //vicap device attr set Sets the VI device properties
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

    ret = kd_mpi_vicap_set_dev_attr(dev_num, dev_attr);//设置VICAP设备属性
    if (ret) {
        printf("sample_vicap, kd_mpi_vicap_set_dev_attr failed.\n");
        return ret;
    }
```



### 3.7 Setting VI Default Output Properties {#37设置vi默认输出属性}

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
```



### 3.8 VO device initialization {#38-vo设备初始化}

```
    ret = sample_vicap_vo_init(connector_type);
    if (ret) {
        printf("sample_vicap_vo_init failed\n");
        return -1;
    }
```

#### 3.8.1 Get Connector Properties {#381-获取连接器属性}

```
    ret = kd_mpi_get_connector_info(connector_type, &connector_info);
    if (ret) {
        printf("sample_vicap, the sensor type not supported!\n");
        return ret;
    }
```

#### 3.8.2 Obtaining Connector Device Nodes {#382-获取连接器设备节点}

```
    connector_fd = kd_mpi_connector_open(connector_info.connector_name);
    if (connector_fd < 0) {
        printf("%s, connector open failed.\n", __func__);
        return K_ERR_VO_NOTREADY;
    }
```

#### 3.8.3 Powering on the connector {#383-打开connector-的电源}

```
    kd_mpi_connector_power_set(connector_fd, 1);
```

#### 3.8.4 Initialization connector equipment {#384-初始化连接器设备}

```
    kd_mpi_connector_init(connector_fd, connector_info);
```



### 3.9 Configuring buffers {#39-配置缓冲区}

```
 ret = sample_vicap_vb_init(device_obj);//配置缓冲区
    if (ret) {
        printf("sample_vicap_vb_init failed\n");
        return -1;
    }
```

#### 3.9.1 Setting Video Buffer Pool Properties {#391-设置视频缓冲池属性}

```
    config.comm_pool[k].blk_cnt = VICAP_OUTPUT_BUF_NUM; //Number of buffer zones
    config.comm_pool[k].mode = VB_REMAP_MODE_NOCACHE; //No cache remapping

    k_u16 out_width = dev_obj[i].out_win[j].width; //Output width
    k_u16 out_height = dev_obj[i].out_win[j].height; //Output height


    config.comm_pool[k].blk_size = VICAP_ALIGN_UP((out_width * out_height * 3 / 2) + 4096, VICAP_ALIGN_1K);//计算每个缓冲区的大小，并且进行对齐

    dev_obj[i].buf_size[j] = config.comm_pool[k].blk_size;//每个缓冲区大小
    printf("%s, dev(%d) chn(%d) pool(%d) buf_size(%d) blk_cnt(%d)\n", __func__, i, j, k ,dev_obj[i].buf_size[j], config.comm_pool[k].blk_cnt);
    
    ret = kd_mpi_vb_set_config(&config); //Setting MPP Video Cache Pool Properties
```



#### 3.9.2 Setting additional information for the buffer pool {#392-设置缓冲池附加信息}

```
    memset(&supplement_config, 0, sizeof(supplement_config));
    supplement_config.supplement_config |= VB_SUPPLEMENT_JPEG_MASK;

    ret = kd_mpi_vb_set_supplement_config(&supplement_config);
    if (ret) {
        printf("vb_set_supplement_config failed ret:%d\n", ret);
        return ret;
    }
```



#### 3.9.3 Initializing the video buffer pool {#393-初始化视频缓冲池}

```
    ret = kd_mpi_vb_init();//初始化 MPP 视频缓存池
    if (ret) {
        printf("vb_init failed ret:%d\n", ret);
        return ret;
    }
```



### 3.10 Allow VI channel dump {#310-允许vi通道dump}

```
    kd_mpi_vicap_set_dump_reserved(dev_num, chn_num, K_TRUE);//设置是否开启快速dump 模式
```



### 3.11 Setting VI Channel Properties {#311-设置vi通道属性}

```
    memset(&chn_attr, 0, sizeof(k_vicap_chn_attr));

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



### 3.12 Get Connector Information {#312-获取连接器信息}

```
    ret = kd_mpi_get_connector_info(connector_type, &connector_info);
    if (ret) {
        printf("sample_vicap, the sensor type not supported!\n");
        return ret;
    }
    display_width = connector_info.resolution.hdisplay;
    display_height = connector_info.resolution.vdisplay;
    display_width = VICAP_ALIGN_UP(display_width, 16);
```



### 3.13 Binding VI and VO channels {#313-绑定vi和vo通道}

```
    k_s32 vo_chn = K_VO_DISPLAY_CHN_ID1;
    k_vo_layer layer = K_VO_LAYER1;
    k_u16 rotation = device_obj[dev_num].rotation[chn_num];
    printf("sample_vicap, vo_count(%d), dev(%d) chn(%d) bind vo chn(%d) layer(%d) rotation(%d)\n", vo_count, dev_num, chn_num, vo_chn, layer, rotation);
    sample_vicap_bind_vo(dev_num, chn_num, vo_chn);
```



### 3.14 Setting layer information {#314-设置图层信息}

```
    layer_conf.enable[vo_count] = K_TRUE;
    layer_conf.width[vo_count] = chn_attr.out_win.width;
    layer_conf.height[vo_count] = chn_attr.out_win.height;
    layer_conf.rotation[vo_count] = 1;
    layer_conf.layer[vo_count] = layer;
```



### 3.15 Layer initialization {#315-图层初始化}

```
    ret = sample_vicap_vo_layer_init(&layer_conf, display_width, display_height);
    if (ret) {
        printf("sample_vicap, vo layer init failed.\n");
        goto app_exit;
    }
```



#### 3.15.1 Setting the Rotation Property {#3151-设置旋转属性}

```
    for (int i = 0; i < MAX_VO_LAYER_NUM; i++) {
        if (layer_conf->enable[i]) {
            rotation = layer_conf->rotation[i];
            switch (rotation) {
            case 0:
                info[i].act_size.width = layer_conf->width[i];
                info[i].act_size.height = layer_conf->height[i];
                info[i].func = K_ROTATION_0;
                break;
            case 1:
                info[i].act_size.width = layer_conf->height[i];
                info[i].act_size.height = layer_conf->width[i];
                info[i].func = K_ROTATION_90;
                break;
            case 2:
                info[i].act_size.width = layer_conf->width[i];
                info[i].act_size.height = layer_conf->height[i];
                info[i].func = K_ROTATION_180;
                break;
            case 3:
                info[i].act_size.width = layer_conf->height[i];
                info[i].act_size.height = layer_conf->width[i];
                info[i].func = K_ROTATION_270;
                break;
            case 4:
                info[i].act_size.width = layer_conf->width[i];
                info[i].act_size.height = layer_conf->height[i];
                info[i].func = 0;
                break;
            default:
                printf("invalid roation paramters.\n");
                return -1;
            }
            total_height += info[i].act_size.height;
            margin = ((display_height - total_height) / (i+2));
	    if ((total_height > display_height) || (info[i].act_size.width > display_width)) {
                printf("%s, the preview window size[%dx%d] exceeds the display window size[%dx%d].\n", \
                    __func__, info[i].act_size.width, total_height, display_width, display_height);
                return -1;
            }
            printf("%s, width(%d), height(%d), margin(%d), total_height(%d)\n", \
                __func__, info[i].act_size.width, info[i].act_size.height, margin, total_height);
        }
    }
```

#### 3.15.2 Setting layer properties {#3152-设置图层属性}

```
    for (int i = 0; i < MAX_VO_LAYER_NUM - 1; i++) {
        if (layer_conf->enable[i]) {
            info[i].offset.x = (display_width - info[i].act_size.width)/2;
            info[i].offset.y = margin + relative_height;
            printf("%s, layer(%d), offset.x(%d), offset.y(%d), relative_height(%d)\n", __func__, layer_conf->layer[i], info[i].offset.x, info[i].offset.y, relative_height);
            relative_height += info[i].act_size.height + margin;

            info[i].format = PIXEL_FORMAT_YVU_PLANAR_420;
            info[i].global_alptha = 0xff;

            vo_creat_layer_test(layer_conf->layer[i], &info[i]);
        }
    }
```

1. Check the layer sequence number

```
    if ((chn_id >= K_MAX_VO_LAYER_NUM) || ((info->func & K_VO_SCALER_ENABLE) && (chn_id != K_VO_LAYER0))
            || ((info->func != 0) && (chn_id == K_VO_LAYER2)))
    {
        printf("input layer num failed \n");
        return -1 ;
    }

```

2.Set property information

```
// set offset
    attr.display_rect = info->offset;
    // set act
    attr.img_size = info->act_size;
    // sget size
    info->size = info->act_size.height * info->act_size.width * 3 / 2;
    //set pixel format
    attr.pixel_format = info->format;
    if (info->format != PIXEL_FORMAT_YVU_PLANAR_420)
    {
        printf("input pix format failed \n");
        return -1;
    }
    // set stride
    attr.stride = (info->act_size.width / 8 - 1) + ((info->act_size.height - 1) << 16);
    // set function
    attr.func = info->func;
    // set scaler attr
    attr.scaler_attr = info->attr;
```

3. Set the properties to the corresponding layer

```
    kd_mpi_vo_set_video_layer_attr(chn_id, &attr);
```

4. Enable corresponding layers

```
    kd_mpi_vo_enable_video_layer(chn_id);
```



### 3.16 VI equipment initialization {#316-vi设备初始化}

```
ret = kd_mpi_vicap_init(dev_num);//VICAP设备初始化
    if (ret) {
        printf("sample_vicap, vicap dev(%d) init failed.\n", dev_num);
        goto app_exit;
    }
```



### 3.17 Starting VI devices {#317-启动vi设备}

```
    ret = kd_mpi_vicap_start_stream(dev_num);//启动VICAP设备输出数据流
    if (ret) {
        printf("sample_vicap, vicap dev(%d) start stream failed.\n", dev_num);
        goto app_exit;
    }
```

