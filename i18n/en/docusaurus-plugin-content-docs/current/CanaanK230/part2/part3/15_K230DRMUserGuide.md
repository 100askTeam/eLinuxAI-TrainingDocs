---
sidebar_position: 15
---

# K230 DRM user guide

## 1. DRM Overview {#1-drm简介}

DRM is the Linux kernel responsible for interacting with the graphics card management structure, user programs can easily use the API provided by DRM, to achieve display control, 3D rendering, video codec, GPU computing and other work

### 1.1 DRM architecture features {#11-drm架构特点}

DRM is the current mainstream graphical display framework in the Linux kernel, and compared to traditional FB architecture, it has the following characteristics:

1. DRM architecture natively supports multilayer synthesis, FB architecture natively does not support multilayer synthesis
1. Native DRM architecture supports VSYNC, DMA_BUF, Fence mechanism
1. DRM architecture unifies management of rendering and display drivers, simplifying software development and maintenance

### 1.2 DRM architecture {#12-drm架构组成}

In terms of overall architecture, DRM is divided into three main components:

- libdrm

    libdrm encapsulates the underlying interface and provides a common API interface to the user state

    libdrm also provides the modetest program, which queries detailed information about DRM devices and performs basic display testing.
- KMS

    KMS stands for kernel mode settings, mainly display resolution, color space, refresh rate, display buffer switching and multilayer synthesis
- GEM

    Stock management, responsible for stock allocation and release

## 2. Modetest instructions {#2-modetest使用说明}

modetest is a test program provided by libdrm that queries the details of DRM devices and performs basic display testing

### 2.1 Request K230 DRM details {#21-查询k230-drm详细信息}

The specific directives are as follows:

```sh
[root@canaan ~ ]#modetest -M canaan-drm
Encoders:
id      crtc    type    possible crtcs  possible clones
37      36      DSI     0x00000001      0x00000001

Connectors:
id      encoder status          name            size (mm)       modes   encoders
38      37      connected       DSI-1           68x120          1       37
  modes:
        index name refresh (Hz) hdisp hss hse htot vdisp vss vse vtot
  #0 1080x1920 30.00 1080 1310 1330 1350 1920 1925 1931 1939 78529 flags: ; type: preferred, driver
  props:
        1 EDID:
                flags: immutable blob
                blobs:

                value:
        2 DPMS:
                flags: enum
                enums: On=0 Standby=1 Suspend=2 Off=3
                value: 0
        5 link-status:
                flags: enum
                enums: Good=0 Bad=1
                value: 0
        6 non-desktop:
                flags: immutable range
                values: 0 1
                value: 0
        4 TILE:
                flags: immutable blob
                blobs:

                value:

CRTCs:
id      fb      pos     size
36      0       (0,0)   (1080x1920)
  #0 1080x1920 30.00 1080 1310 1330 1350 1920 1925 1931 1939 78529 flags: ; type: preferred, driver
  props:
        24 VRR_ENABLED:
                flags: range
                values: 0 1
                value: 0
        28 GAMMA_LUT:
                flags: blob
                blobs:

                value:
        29 GAMMA_LUT_SIZE:
                flags: immutable range
                values: 0 4294967295
                value: 256

Planes:
id      crtc    fb      CRTC x,y        x,y     gamma size      possible crtcs
31      0       0       0,0             0,0     0               0x00000001
  formats: NV12 NV21 NV16 NV61
  props:
        8 type:
                flags: immutable enum
                enums: Overlay=0 Primary=1 Cursor=2
                value: 0
32      0       0       0,0             0,0     0               0x00000001
  formats: AR24 AR12 AR15 RG24 RG16
  props:
        8 type:
                flags: immutable enum
                enums: Overlay=0 Primary=1 Cursor=2
                value: 1
33      0       0       0,0             0,0     0               0x00000001
  formats: AR24 AR12 AR15 RG24 RG16
  props:
        8 type:
                flags: immutable enum
                enums: Overlay=0 Primary=1 Cursor=2
                value: 2
34      0       0       0,0             0,0     0               0x00000001
  formats: AR24 AR12 AR15 RG24 RG16
  props:
        8 type:
                flags: immutable enum
                enums: Overlay=0 Primary=1 Cursor=2
                value: 0
35      0       0       0,0             0,0     0               0x00000001
  formats: AR24 AR12 AR15 RG24 RG16
  props:
        8 type:
                flags: immutable enum
                enums: Overlay=0 Primary=1 Cursor=2
                value: 0

Frame buffers:
id      size    pitch

[root@canaan ~ ]#

```

The above information is the K230 DRM detailed information, which is summarized below:

| Module ID | Module Name | Module description |
| --- | --- | --- |
| 37 | Encoder | No |
| 38 | Connector | No |
| 36 | CRTC | Resolution support: 1080x1920 |
| 31 | video layer |  Color space support: NV12, NV21, NV16, NV61 |
| 32 | OSD layer |  Color space support: AR24, AR12, AR15, RG24, RG16 |
| 33 | OSD layer |  Color space support: AR24, AR12, AR15, RG24, RG16 |
| 34 | OSD layer |  Color space support: AR24, AR12, AR15, RG24, RG16 |
| 35 | OSD layer |  Color space support: AR24, AR12, AR15, RG24, RG16 |

AR24 represents ARGB8888

AR12 represents ARGB4444

AR15 represents ARGB1555

RG24 represents RGB888

RG16 represents RGB565

### 2.2 Video layer outputs smpte color bar, color space is NV12 {#22-video图层输出smpte彩条颜色空间为nv12}

The specific directives are as follows:

```sh
modetest -M canaan-drm -D 0 -a -s 38@36:1080x1920-30 -P 31@36:1080x1920@NV12 -v -F smpte
```

The following figure shows the LCD display content:

![Display content](../../../../../../../docs/CanaanK230/part2/part3/images/modetest_video_nv12_smpte.png)

### 2.3 OSD layer output tile bars, color space AR24, i.e. ARGB8888 {#23-osd图层输出tiles彩条颜色空间为ar24即argb8888}

The specific instructions are as follows:

```sh
modetest -M canaan-drm -D 0 -a -s 38@36:1080x1920-30 -P 32@36:1080x1920@AR24 -v -F tiles
```

The following figure shows the LCD display content:

![Display content](../../../../../../../docs/CanaanK230/part2/part3/images/modetest_osd_ar24_tiles.png)

### 2.4 OSD layer output tile strips, color space is RG16, i.e. RGB565 {#24-osd图层输出tiles彩条颜色空间为rg16即rgb565}

The specific directives are as follows:

```sh
modetest -M canaan-drm -D 0 -a -s 38@36:1080x1920-30 -P 32@36:1080x1920@RG16 -v -F tiles
```

The following figure shows the LCD display content:

![Display content](../../../../../../../docs/CanaanK230/part2/part3/images/modetest_osd_rg16_tiles.png)

## 3. DRM API Introduction {#3-drm-api介绍}

### 3.1 Opening DRM devices {#31-打开drm设备}

```c
    fd = open("/dev/dri/card0", O_RDWR | O_CLOEXEC);
    if (fd < 0) {
        fprintf(stderr, "open card0 error \n");
        return -1;
    }

```

### 3.2 Retrieving DRM resources {#32-检索drm资源}

```c
drmModeResPtr drmModeGetResources(int fd);

typedef struct _drmModeRes {

        int count_fbs;
        uint32_t *fbs;

        int count_crtcs;
        uint32_t *crtcs;

        int count_connectors;
        uint32_t *connectors;

        int count_encoders;
        uint32_t *encoders;

        uint32_t min_width, max_width;
        uint32_t min_height, max_height;
} drmModeRes, *drmModeResPtr;

```

Examples of code calls are as follows:

```c
    res = drmModeGetResources(fd);
    if (res == NULL) {
        fprintf(stderr, "drmModeGetResources error \n");
        return -1;
    }
    conn_id = res->connectors[0];
    crtc_id = res->crtcs[0];

```

### 3.3 Enabling or disabling DRM-related features {#33-使能或者禁止drm相关特性}

```c
int drmSetClientCap(int fd, uint64_t capability, uint64_t value);
```

Examples of code calls are as follows:

```c
    ret = drmSetClientCap(fd, DRM_CLIENT_CAP_UNIVERSAL_PLANES, 1);
    if (ret) {
        fprintf(stderr, "drmSetClientCap DRM_CLIENT_CAP_UNIVERSAL_PLANES error \n");
        return -1;
    }

    ret = drmSetClientCap(fd, DRM_CLIENT_CAP_ATOMIC, 1);
    if (ret) {
        fprintf(stderr, "drmSetClientCap DRM_CLIENT_CAP_ATOMIC error \n");
        return -1;
    }
```

### 3.4 Retrieving layer resources {#34-检索图层资源}

```c
drmModePlaneResPtr drmModeGetPlaneResources(int fd);

typedef struct _drmModePlaneRes {
        uint32_t count_planes;
        uint32_t *planes;
} drmModePlaneRes, *drmModePlaneResPtr;

```

Examples of code calls are as follows:

```c
    plane_res = drmModeGetPlaneResources(fd);
    if (plane_res == NULL) {
        fprintf(stderr, "drmModeGetPlaneResources error \n");
        return -1;
    }
    plane_id = plane_res->planes[1];

```

In K230 DRM, the layer correspondence is as follows:

plane_res-&#62;planes&#91;0&#93; Displays the video layer

plane_res-&#62;planes&#91;1&#93; ~ plane_res-&#62;planes&#91;4&#93; Displays OSD layers

### 3.5 Obtaining Connector {#35-获得connector}

```c
drmModeConnectorPtr drmModeGetConnector(int fd, uint32_t connector_id);

typedef struct _drmModeConnector {
        uint32_t connector_id;
        uint32_t encoder_id; /**< Encoder currently connected to */
        uint32_t connector_type;
        uint32_t connector_type_id;
        drmModeConnection connection;
        uint32_t mmWidth, mmHeight; /**< HxW in millimeters */
        drmModeSubPixel subpixel;

        int count_modes;
        drmModeModeInfoPtr modes;

        int count_props;
        uint32_t *props; /**< List of property ids */
        uint64_t *prop_values; /**< List of property values */

        int count_encoders;
        uint32_t *encoders; /**< List of encoder ids */
} drmModeConnector, *drmModeConnectorPtr;

```

Examples of code calls are as follows:

```c
    conn = drmModeGetConnector(fd, conn_id);
    if (conn == NULL) {
        fprintf(stderr, "drmModeGetConnector error \n");
        return -1;
    }

```

### 3.6 Application of DRM DUMB buffers {#36-申请drm-dumb缓冲区}

Examples of code calls are as follows:

```c
    creq.width = 1080;
    creq.height = 1920;
    creq.bpp = 32;
    creq.fourcc = DRM_FORMAT_ARGB8888;
    ret = drmIoctl(fd, DRM_IOCTL_MODE_CREATE_DUMB, &creq);
    if (ret < 0) {
        fprintf(stderr, "cannot create dumb buffer (%d): %m\n",
            errno);
        return -errno;
    }

```

### 3.7 Submitting a DRM request {#37-提交drm请求}

Examples of code calls are as follows:

```c
int drmModeAtomicCommit(int fd,
                   drmModeAtomicReqPtr req,
                   uint32_t flags,
                   void *user_data);

```

## 4. Notes {#4-注意事项}

1. K230 DRM development testing depends on LCD screen

1. The module IDs in the K230 DRM are not fixed, please develop and test according to the actual module IDs.
