---
sidebar_position: 15
---

# Port LVGL to the K230

## 1.K230 GUI {#1k230-gui实战}

LVGL is a popular free open source embedded graphics library that can be used for graphical user interface (GUI) development on embedded systems.

### 1.1 Hardware environment {#11-硬件环境}

- K230-USIP-LP3-EVB-V1.1
- LCD modules

### 1.2. Overview {#12-概述}

k230 Use DRM as a display drive, and DRM (direct Rendering Manager) is a subsystem in the Linux kernel that supports complex GPU operations such as graphic rendering of hardware acceleration compared to outdated Framebuffer. lvgl can do GUI drawing based on interfaces provided by libdrm.

The SSDK has already ported the lvgl component and by default compiled a runable demo at `/usr/bin/lvgl_demo_widgets` In the little core linux terminal, type the following command: `lvgl_demo_widgets` Return to the car and experience.

### 1.3 lvgl Source Position {#13-lvgl源码位置}

The SDK already contains the port of lvgl, which is located in `src/little/buildroot-ext/package/lvgl` The source code is placed in the directory in the buildroot compilation of the SDK. `output/k230_evb_defconfig/little/buildroot-ext/build/lvgl-v8.3.7` The directory contains the lvgl source package pulled from GitHub and the port files in the src path mentioned earlier.

```sh
.
├── lv_conf.h
├── lv_drivers
│   ├── display
│   │   ├── drm.c
│   │   └── drm.h
│   ├── indev
│   │   ├── AD_touch.c
│   │   ├── AD_touch.h
│   │   ├── evdev.c
│   │   ├── evdev.h
│   │   ├── keyboard.h
│   │   ├── libinput.c
│   │   ├── libinput_drv.h
│   │   ├── mouse.h
│   │   └── mousewheel.h
│   └── lv_drivers.mk
├── lv_drv_conf.h
├── main.c
├── Makefile
└── mouse_cursor_icon.c
```

### 1.4 DRM drivers for lvgl {#14-lvgl的drm驱动}

The following nodes will appear after successful loading of the DRM driver in the kernel of llinux `/dev/dri/card0`。

#### 1.4.1 DRM configuration related {#141-drm配置相关}

In the header file `src/little/buildroot-ext/package/lvgl/port_src/lv_drv_conf.h` in

- Configuration macro definition `define USE_DRM 1` To enable DRM display driver  
- Configuration macro definition `define DRM_CARD  "/dev/dri/card0"` Specify DRM driver nodes

#### 1.4.2 DRM driver source code {#142-drm驱动源码具体介绍}

lvgl's drum driver is located `src/little/buildroot-ext/package/lvgl/port_src/lv_drivers/display/drm.c`。
The DRM is a file system that is used to protect the data.  
The following functions are used in lvgl:

- drm_init()        Initializes the drm.
- drm_get_sizes()  Gets the display resolution information.
- drm_flush()        Displays the drawing callback interface.

During the initialization process, the drm automatically acquires DRM resources, including connect id, plane id, crtc id, etc., and automatically matches the supported plane to the color format selected in the configuration file.

The drm driver enables dual buffering by default, but currently, without hardware acceleration, the dual buffer refresh rate is low, so note that the following code is refreshed in single buffer mode to show better results:

``` c
void drm_flush(lv_disp_drv_t *disp_drv, const lv_area_t *area, lv_color_t *color_p)
{
    ...
 if (!drm_dev.cur_bufs[0])
  drm_dev.cur_bufs[1] = &drm_dev.drm_bufs[1];
 else
  drm_dev.cur_bufs[1] = drm_dev.cur_bufs[0];
  drm_dev.cur_bufs[0] = fbuf;
    ...
}
```

### 1.5 Use of lvgl {#15-lvgl的使用}

lvgl master program file in `src/little/buildroot-ext/package/lvgl/port_src/main.c`

#### 1.5.1 lvgl configuration related {#151-lvgl配置相关}

The lvgl configuration file is located at: `src/little/buildroot-ext/package/lvgl/port_src/lv_conf.h`

Here are some common configurations:

- `#define LV_COLOR_DEPTH 32`           Set Color Depth
- `#define LV_COLOR_SCREEN_TRANSP 1`    Set screen transparency
- `#define LV_DPI_DEF 300`              Set Screen DPI
- `#define LV_USE_PERF_MONITOR 1`       Displays fps and CPU usage for debugging
- `#define LV_USE_MEM_MONITOR 1`        Displays memory usage for debugging
- `#define LV_USE_DEMO_WIDGETS  1`      Enable lvgl widgets demo

#### 1.5.2 Main steps in using lvgl {#152-lvgl使用的主要步骤}

1. LVGL initialization:

    `lv_init();`

1. Display drive initialization:

    ``` c
    drm_init();
    drm_get_sizes(&lcd_w, &lcd_h, &lcd_dpi);
    printf("lcd w,h,dpi:%d,%d,%d \n", lcd_w, lcd_h, lcd_dpi);

    uint32_t draw_buf_size = lcd_w * lcd_h * sizeof(lv_color_t) / 4; /*1/4 screen sized buffer has the same performance */
    static lv_disp_draw_buf_t disp_buf;
    lv_color_t *buf_2_1 = malloc(draw_buf_size);
    lv_color_t *buf_2_2 = malloc(draw_buf_size);
    lv_disp_draw_buf_init(&disp_buf, buf_2_1, buf_2_2, draw_buf_size);

    /*Initialize and register a display driver*/
    static lv_disp_drv_t disp_drv;
    lv_disp_drv_init(&disp_drv);
    disp_drv.draw_buf   = &disp_buf;
    disp_drv.flush_cb   = drm_flush;
    disp_drv.hor_res    = lcd_w;
    disp_drv.ver_res    = lcd_h;
    disp_drv.screen_transp = 1;
    lv_disp_drv_register(&disp_drv);
    ```

1. Touch drive:

    ``` c
    evdev_init();
    static lv_indev_drv_t indev_drv_1;
    lv_indev_drv_init(&indev_drv_1); /*Basic initialization*/
    indev_drv_1.type = LV_INDEV_TYPE_POINTER;

    /*This function will be called periodically (by the library) to get the mouse position and state*/
    indev_drv_1.read_cb = evdev_read;
    lv_indev_t *mouse_indev = lv_indev_drv_register(&indev_drv_1);
    ```

1. Demo routine:

    `lv_demo_widgets();`

For more detailed information on the use of lvgl, see the lvgl website: `https://lvgl.io` API documentation and examples: `https://docs.lvgl.io/8.3/index.html`。

You can also simplify development by using the drag-and-drop UI editor SquareLine Studio in lvgl: `https://squareline.io`。

### 1.6 Compiler {#16-编译}

Run under the SDK root directory `make` By default, all compilations are accepted.

### 1.7 Running lv_demo_widgets {#17-运行lv_demo_widgets}

 ```sh
lvgl_demo_widgets
 ```

After executing the above command, the configuration interface is displayed on the LCD screen and can be configured via touch screen as shown below:

![Display content](../../../../../../../docs/CanaanK230/part2/part1/${images}/lvgl_demo_widgets.png)

Of course, lvgl application development can also be done as a standalone project rather than compiled in the SDK, which can be referred to `https://github.com/lvgl/lv_port_linux_frame_buffer` The project replaces the port file in the SDK, then configures the K230 cross-compiler toolchain and corresponding libdrm references.
