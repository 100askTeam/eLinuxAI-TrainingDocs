---
sidebar_position: 5
---
# Display images at different resolutions

Hardware requirements:

- DshanPI-CanMV Development Board
- Type-C Data Cable x2
- MIPI Display/HDMI Display

Development environment:

- Ubuntu20.04



Location of the information: `09_RTSmart+Linux双系统资料\02_多媒体应用示例源码\04_sample_vo*` 

## 1. Modifying the source code {#1修改源码}

### 1.1 Modifying the application memory size {#11-修改申请内存大小}

```
#define PRIVATE_POLL_SZE                        (480 * 800 * 4) + (1024 * 4)
#define PRIVATE_POLL_NUM                        (4)
```



### 1.2 Modifying image paths {#12-修改图像路径}

```
#define CONNECTOR_OSD_TEST_PICTURE        "disney_480x800_argb8888.yuv"
```



### 1.3 Modifying the position and size of overlays {#13-修改叠加的位置和大小}

```
    osd.act_size.width = 480;
    osd.act_size.height = 800;
    osd.offset.x = 0;
    osd.offset.y = 0;
```



### 1.4 Reading image files {#14-读取图像文件}

```
    void *read_addr = NULL;
    FILE *fd;
    int ret = 0;
    k_u32 read_size = osd.size;

    read_addr = malloc(read_size);
    if (!read_addr)
    {
        printf("alloc read addr failed\n");
    }
    // add picture
    fd = fopen(CONNECTOR_OSD_TEST_PICTURE, "rb");
    // get output image
    ret = fread(read_addr, read_size, 1, fd);
    if (ret <= 0)
    {
        printf("fread  picture_addr is failed ret is %d \n", ret);
    }
    memcpy(pic_vaddr, read_addr, read_size);
```



## 2. Operation and effect {#2运行及效果}

Transfer the displayed image to the development board

```
adb push disney_480x800_argb8888.yuv /sharefs/app
```

Examples of corresponding operations after transfer:

![image-20241024114731099](../../../../../../../docs/CanaanK230/part2/part1/${images}/image-20241024114731099.png)
