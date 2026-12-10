---
sidebar_position: 4
---
# Display an image on screen

Hardware requirements:

- DshanPI-CanMV Development Board
- Type-C Data Cable x2
- MIPI Display/HDMI Display

Development environment:

- Ubuntu20.04

Location of the information: `09_RTSmart+Linux双系统资料\02_多媒体应用示例源码\03_sample_vo*` 

## 1. Video output {#1视频输出}

The VO (Video Output) module actively reads video and graphic data from the corresponding memory location and outputs video and graphic data through the corresponding display device. The chip supports display/write back devices, video layers, and graphic layers.

LAYER layer support:

|            | LAYER0             | LAYER1             | LAYER2                    |
| ---------- | ------------------ | ------------------ | ------------------------- |
| Input format   | YUV420 NV12        | YUV420 NV12        | YUV420 NV12 YUV422 NV16 ? |
| Maximum resolution | 1920x1080          | 1920x1080          | 1920x1080                 |
| Overlay display   | Supports configurable overlay sequence | Supports configurable overlay sequence | Supports configurable overlay sequence        |
| Rotation   | √                  | √                  | -                         |
| Scaler     | √                  | -                  | -                         |
| Mirror     | √                  | √                  | -                         |
| Gray       | √                  | √                  | -                         |
| Independent switch   | √                  | √                  | √                         |

OSD layer support

|                    | OSD0                                                    | OSD1                                                    | OSD2                                                    | OSD3                                                    |
| ------------------ | ------------------------------------------------------- | ------------------------------------------------------- | ------------------------------------------------------- | ------------------------------------------------------- |
| Input format           | RGB888 RGB565 ARGB8888 Monochrome-8-bit RGB4444 RGB1555 | RGB888 RGB565 ARGB8888 Monochrome-8-bit RGB4444 RGB1555 | RGB888 RGB565 ARGB8888 Monochrome-8-bit RGB4444 RGB1555 | RGB888 RGB565 ARGB8888 Monochrome-8-bit RGB4444 RGB1555 |
| Maximum resolution         | 1920x1080                                               | 1920x1080                                               | 1920x1080                                               | 1920x1080                                               |
| Overlay display           | Supports configurable overlay sequence                                      | Supports configurable overlay sequence                                      | Supports configurable overlay sequence                                      | Supports configurable overlay sequence                                      |
| ARGB 265 Level ALPHA | √                                                       | √                                                       | √                                                       | √                                                       |
| Independent switch           | √                                                       | √                                                       | √                                                       | √                                                       |



## 2. Application compilation {#2应用程序编译}

### 2.1 New procedures {#21-新增程序}

#### 2.1.1 New Engineering Folders {#211-新建工程文件夹}

ink230_sdk/src/big/mpp/userapps/sampleNew Construction Projects

```
mkdir sample_vo_100ask
```

#### 2.1.2 Modifying Makefile {#212-修改makefile}

Modificationk230_sdk/src/big/mpp/userapps/sampleMakefile file in the directory, add compilation rules for the sample_vicap_100ask project

```
@cd sample_vo_100ask; make || exit 1
```

![image-20241023152648041](../../../../../../../docs/CanaanK230/part2/part1/${images}/image-20241023152648041.png)

```
@cd sample_vo_100ask; make clean
```

![image-20241023152708325](../../../../../../../docs/CanaanK230/part2/part1/${images}/image-20241023152708325.png)

#### 2.1.3 Accessing the Engineering Directory {#213-进入工程目录}

```
cd sample_vicap_100ask/
```



#### 2.1.4 New source files {#214-新建源码文件}

```
vi sample_vo_100ask.c
```

Fill in the source code.

2.1.5 New source terminal files

```
vi vo_test_case.h
```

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

After compilation, find the executable `sample_vo_100ask.elf` in `k230_sdk/src/big/mpp/userapps/sample/elf`.

Transfer executable to development board using ADB

```
adb push src/big/mpp/userapps/sample/elf/sample_vo_100ask.elf /sharefs/app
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
./sample_vo_100ask.elf
```

The effects of completion of implementation are as follows:

![image-20241023153026323](../../../../../../../docs/CanaanK230/part2/part1/${images}/image-20241023153026323.png)

Pressing the Return button exits the procedure.



## 3. Process analysis {#3程序解析}



### 3.1 Reset display device {#31-重置显示设备}

```
    // rst display subsystem
    kd_display_reset();
    // set hardware reset;
    kd_display_set_backlight();
```



### 3.2 Displaying images {#32-显示图像}

```
    sample_connector_osd_install_frame(ST7701_V1_MIPI_2LAN_480X800_30FPS);
```



#### 3.3.1 Setting Overlay Display Size {#331-设置叠加显示尺寸}

```
    osd.act_size.width = 320 ;
    osd.act_size.height = 240;
    osd.offset.x = 80;
    osd.offset.y = 280;
    osd.global_alptha = 0xff;
    osd.format = PIXEL_FORMAT_ARGB_8888;
```



#### 3.3.2 Display initialization {#332-显示屏初始化}

```
sample_connector_init(type);//LCD INIT
```



1. Get Connector Information

```
    ret = kd_mpi_get_connector_info(connector_type, &connector_info);
    if (ret) {
        printf("sample_vicap, the sensor type not supported!\n");
        return ret;
    }
```

2.Acquire connector device nodes

```
    connector_fd = kd_mpi_connector_open(connector_info.connector_name);
    if (connector_fd < 0) {
        printf("%s, connector open failed.\n", __func__);
        return K_ERR_VO_NOTREADY;
    }
```

3.Set Connector Power

```
    kd_mpi_connector_power_set(connector_fd, 1);
```



4. Initializing Connectors

```
    kd_mpi_connector_init(connector_fd, connector_info);
```



#### 3.3.3 Creating a buffer pool {#333-创建缓冲池}

```
vo_creat_private_poll();//creat Memery Poll
```

1.Set the buffer configuration

```
	config.max_pool_cnt = 10;//Number of cache pools that can be accommodated in the whole system.
    config.comm_pool[0].blk_cnt = 20;
    config.comm_pool[0].blk_size = PRIVATE_POLL_SZE;          // osd0 - 3 argb 320 x 240
    printf("PRIVATE_POLL_SZE = %d\n",PRIVATE_POLL_SZE);
    config.comm_pool[0].mode = VB_REMAP_MODE_NOCACHE;//VB_REMAP_MODE_NOCACHE; 

    ret = kd_mpi_vb_set_config(&config);//Set MPP video cache pool properties
```

2. Initialization buffer

```
ret = kd_mpi_vb_init();//Initialize MPP video cache pool
```

3. Create a video buffer pool

```
	memset(&pool_config, 0, sizeof(pool_config));
    pool_config.blk_cnt = PRIVATE_POLL_NUM;
    pool_config.blk_size = PRIVATE_POLL_SZE;
    pool_config.mode = VB_REMAP_MODE_NONE;
    //Create a video cache pool and return a valid cache pool ID number.
    pool_id = kd_mpi_vb_create_pool(&pool_config);      // osd0 - 3 argb 320 x 240
```

4. Record buffer pool ID

```
    g_pool_id = pool_id;
```



#### 3.3.4 Display size calculated by format {#334-根据格式计算显示大小}

```
vo_creat_osd_test(osd_id, &osd);
```

1. Set Transparency

```
attr.global_alptha = info->global_alptha;
```

2.Set the size and step according to the format

```
    if (info->format == PIXEL_FORMAT_ABGR_8888 || info->format == PIXEL_FORMAT_ARGB_8888)
    {
        info->size = info->act_size.width  * info->act_size.height * 4;
        info->stride  = info->act_size.width * 4 / 8;
    }
```

3. Set the properties of the overlay display

```
    attr.stride = info->stride;
    attr.pixel_format = info->format;
    attr.display_rect = info->offset;
    attr.img_size = info->act_size;
    kd_mpi_vo_set_video_osd_attr(osd, &attr);//Set osd layer properties
```

4. Open the OSD layer

```
kd_mpi_vo_osd_enable(osd);//open osd layer
```



#### 3.3.4 Setting insert frame {#334-设置插入帧}

```
 	memset(&vf_info, 0, sizeof(vf_info));
    vf_info.v_frame.width = osd.act_size.width;
    vf_info.v_frame.height = osd.act_size.height;
    vf_info.v_frame.stride[0] = osd.act_size.width;
    vf_info.v_frame.pixel_format = osd.format;
    block = vo_insert_frame(&vf_info, &pic_vaddr);//将申请的缓冲区地址给pic_vaddr
```

1.Set frame size

```
if (vf_info->v_frame.pixel_format == PIXEL_FORMAT_ABGR_8888 || vf_info->v_frame.pixel_format == PIXEL_FORMAT_ARGB_8888)
        size = vf_info->v_frame.height * vf_info->v_frame.width * 4;
        
size = size + 4096;         // Forced 4K alignment
```

2. Get buffers based on buffer pool ID

```
 handle = kd_mpi_vb_get_block(g_pool_id, size, NULL);//Get a cache block in user mode
    if (handle == VB_INVALID_HANDLE)
    {
        printf("%s get vb block error\n", __func__);
        return K_FAILED;
    }
```

3. Get the physical address of the buffer

```
    phys_addr = kd_mpi_vb_handle_to_phyaddr(handle);//Get block phy Addr
    if (phys_addr == 0)
    {
        printf("%s get phys addr error\n", __func__);
        return K_FAILED;
    }
```

4. Get the virtual address of the buffer

```
virt_addr = (k_u32 *)kd_mpi_sys_mmap(phys_addr, size);//phy addr mmap to vir addr
```

5. Transmit the information obtained

```
	vf_info->mod_id = K_ID_VO; //video output device
    vf_info->pool_id = g_pool_id; 
    vf_info->v_frame.phys_addr[0] = phys_addr;
    if (vf_info->v_frame.pixel_format == PIXEL_FORMAT_YVU_PLANAR_420)
        vf_info->v_frame.phys_addr[1] = phys_addr + (vf_info->v_frame.height * vf_info->v_frame.stride[0]);
    *pic_vaddr = virt_addr;
```

#### 3.3.5 Filling display frames {#335-填充显示帧}

```
vo_osd_filling_color(&osd, pic_vaddr);
```

1. Get Virtual Address

```
k_u32 *temp_addr = (k_u32 *)pic_vaddr;
```

2. Fill in the value of the virtual address

```
 else if (osd->format == PIXEL_FORMAT_ARGB_8888)
    {
        for (i = 0; i < osd->size / sizeof(k_u32) ; i++)
        {
            //temp_addr[i] = 0x00FF00ff;//COLOR_BGRA_GREEN;
            temp_addr[i] = 0x0000FFFF;//COLOR_BGRA_RED;
            //temp_addr[i] = 0x0000FFFF;//COLOR_BGRA_BLUE;
        }
    }
```

#### 3.3.6 Video frame insertion in VO channel {#336-视频帧插入vo通道}

```
kd_mpi_vo_chn_insert_frame(osd_id + 3, &vf_info);
```

#### 3.3.7 Withdrawal and clean-up operations {#337-退出与清理操作}

```
    kd_mpi_vo_osd_disable(osd_id);//close osd layer
    kd_mpi_vb_release_block(block);//release user block
    kd_mpi_vb_destory_pool(g_pool_id);//destory video Memery pool
    kd_mpi_vb_exit();
```

