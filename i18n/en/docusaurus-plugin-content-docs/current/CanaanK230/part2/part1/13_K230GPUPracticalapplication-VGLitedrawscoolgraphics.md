---
sidebar_position: 13
---

# Draw graphics with VGLite on the K230 GPU

## 1. Conceptual introduction {#1概念介绍}

### 1.1 Vector Graphics Basics {#11-矢量图基础}

Vector graphics are images represented by geometric elements based on mathematical equations such as points, lines or polygons, and unlike pixel-based bitmaps, they can be infinitely magnified without distortion. SVG is a typical vector graphics format, itself an XML text file describing the location of various graphical elements, which can be opened in a browser to see the rendered effect. If you have no knowledge of the VGLite API used by the K230 GPU, you can consider it a thinned version of SVG.

K230 GPU Supports Multiple 2D Graphics

- Straight line
- Quadratic Bessel curve
- Triple Bessel curve
- Circular curve (of course also fitted with triple Bessel curve)

Note: **These graphics are lines, and the GPU cannot draw lines directly, only a closed graph enclosed by these lines.**

### 1.2 GPU basics {#12-gpu-基础}

On the K230 SDK nuclear Linux, you interact with GPU primarily by calling VGLite API. VGLite will maintain a command line for GPU inside and submit to GPU hardware for rendering when drawing needs to be completed or queue full. The command line is defaulted on 65536. `vg_lite_set_command_buffer_size` The function is modified.

Note: **The VGLite API is not supported in multi-threaded contexts. If your application uses multi-threaded, please ensure that only one thread uses the VGLite API.**。

The K230 GPU is a memory-to-memory device, which does not have display output capabilities on its own, and can be used with DRM if display is required.

## 2. Using VGLite API {#2使用-vglite-api}

### 2.1 Preparation of the development environment {#21-开发环境准备}

The VGLite API consists of two parts, the header file and the library file, where the header file is located in

```
<K230 SDK>/src/little/buildroot-ext/package/vg_lite/inc/vg_lite.h
```

After the K230 SDK is fully compiled, the library files are placed in

```
<K230 SDK>/output/k230_evb_defconfig/little/buildroot-ext/target/usr/lib/libvg_lite.so
```

#### 2.2.1 make

The source file of the code is placed in `src` Create a Makefile and paste the following into it: `K230SDK` The environment variable is the path to the K230 SDK (or the first line of the `/path/to/k230_sdk` Change to the path where the K230 SDK is stored)`make` The command builds, and after completion of the build, an executable file is generated in the Makefile peer directory, which can be copied to run on little core linux, or used as a source file. `make install` Copy it to the K230 SDK, build a image under the K230 SDK directory, and flash to an SD card or eMMC boot.

```
K230SDK ?= /path/to/k230_sdk
BIN := test-vglite

CC := "$(K230SDK)/toolchain/Xuantie-900-gcc-linux-5.10.4-glibc-x86_64-V2.6.0/bin/riscv64-unknown-linux-gnu-gcc"
CXX := "$(K230SDK)/toolchain/Xuantie-900-gcc-linux-5.10.4-glibc-x86_64-V2.6.0/bin/riscv64-unknown-linux-gnu-g++"

CFLAGS += -I"$(K230SDK)/src/little/buildroot-ext/package/vg_lite/inc" -I"$(K230SDK)/output/k230_evb_defconfig/little/buildroot-ext/host/riscv64-buildroot-linux-gnu/sysroot/usr/include"
CFLAGS += -L"$(K230SDK)/output/k230_evb_defconfig/little/buildroot-ext/target/usr/lib"
CFLAGS += -lvg_lite -lvg_lite_util -ldrm
CFLAGS += -Wall -g

CXXFLAGS := $(CFLAGS)

SRCDIR := ./src
OBJDIR := ./objs
SRCS := $(wildcard $(SRCDIR)/*.c) $(wildcard $(SRCDIR)/*.cpp)
OBJS := $(patsubst $(SRCDIR)/%.c,$(OBJDIR)/%.o,$(filter %.c, $(SRCS))) \
        $(patsubst $(SRCDIR)/%.cpp,$(OBJDIR)/%.o,$(filter %.cpp, $(SRCS)))
DEPS := $(patsubst $(SRCDIR)/%.c,$(OBJDIR)/%.d,$(filter %.c, $(SRCS))) \
        $(patsubst $(SRCDIR)/%.cpp,$(OBJDIR)/%.d,$(filter %.cpp, $(SRCS)))

all: $(BIN)

$(OBJDIR):
	mkdir -p $(OBJDIR)

$(BIN): $(OBJS)
	$(CXX) $(CXXFLAGS) $(OBJS) -o $@

$(OBJDIR)/%.o: $(SRCDIR)/%.c | $(OBJDIR)
	$(CC) $(CFLAGS) -MMD -c $< -o $@

$(OBJDIR)/%.o: $(SRCDIR)/%.cpp | $(OBJDIR)
	$(CXX) $(CXXFLAGS) -MMD -c $< -o $@

-include $(DEPS)

clean:
	rm -rf $(OBJDIR) $(BIN)

install:
	cp $(BIN) "$(K230SDK)/output/k230_evb_defconfig/little/buildroot-ext/target/usr/bin"

uninstall:
	rm "$(K230SDK)/output/k230_evb_defconfig/little/buildroot-ext/target/usr/bin/$(BIN)"

.PHONY: all clean install
```

#### 2.2.2 CMake

The source file of the code is placed in `src` Under Directory, create a `CMakeLists.txt` and paste the following into it, removing the third line `/path/to/k230_sdk` Change the directory to that containing the K230 SDK, and you can build using cmake.

```
cmake_minimum_required(VERSION 3.0)
project(test-vglite)
set(K230SDK /path/to/k230_sdk)

set(CMAKE_C_COMPILER "${K230SDK}/toolchain/Xuantie-900-gcc-linux-5.10.4-glibc-x86_64-V2.6.0/bin/riscv64-unknown-linux-gnu-gcc")
set(CMAKE_CXX_COMPILER "${K230SDK}/toolchain/Xuantie-900-gcc-linux-5.10.4-glibc-x86_64-V2.6.0/bin/riscv64-unknown-linux-gnu-g++")
set(CMAKE_C_FLAGS "-Wall")
set(CMAKE_CXX_FLAGS "-Wall")

include_directories(
    "${K230SDK}/output/k230_evb_defconfig/little/buildroot-ext/host/riscv64-buildroot-linux-gnu/sysroot/usr/include"
    "${K230SDK}/src/little/buildroot-ext/package/vg_lite/inc"
)

link_directories("${K230SDK}/output/k230_evb_defconfig/little/buildroot-ext/target/usr/lib")
link_libraries(vg_lite vg_lite_util drm)

file(GLOB SOURCES "src/*.c" "src/*.cpp")

add_executable(${PROJECT_NAME} ${SOURCES})

install(TARGETS ${PROJECT_NAME} DESTINATION "${K230SDK}/output/k230_evb_defconfig/little/buildroot-ext/target/usr/bin")
```

### 2.2 Display {#22-显示}

K230 EVB has a 1080x1920 screen that can be displayed on the small core linux using DRM to allow the GPU driver to load the DRM dumb buffer to reduce memory copies and achieve efficient rendering. The relevant GPU+DRM codes are available for reference `vglite_drm` This demo, the reader can `drm.c` Add to your own programs.

Note that up to K230 SDK v0.8, the DRM driver on Linux is still **I can't.** Independent work, requiring the configuration of the video output module on the SoC by the big core, can be performed by running on the big core `sample_vo.elf 3` to complete.

The second color format of DRM enumeration and `vg_lite_buffer_format_t` Not entirely consistent, e.g. `VGLITE_BGRA8888` The 32-bit color represented by red at the lower 8 bits and alpha at the higher 8 bits corresponds to the color in DRM. `DRM_FORMAT_ARGB8888`。

![vglite_drm demo Running results](../../../../../../../docs/CanaanK230/part2/part1/${images}/gpu-1.jpg)

The color of the screen after running vglite_drm is: R(255)G(128)B(16)

Typically, two buffers are needed to ping-pong the displays, but to simplify the demo code, only one is used here, and the reader can create a vertically synchronized double buffer for continuous rendering.

## 3. Drawing {#3绘图}

### 3.1 Some preparations {#31-一些准备}

First, you need to initialize VGLite, call `vg_lite_init` It has two parameters. `tessellation_width` and `tessellation_height` The size of the window used for rendering, the larger the efficiency, if 0 means no vector drawing, only BLIT, usually set to the maximum buffer size.

Rendering requires buffers, which can be imported from DRM dumb, like this

```
vg_lite_buffer_t buffer;
int buf_fd;
memset(&buffer, 0, sizeof(buffer));
buf_fd = drm_get_dmabuf_fd(0);
if (buf_fd < 0) {
    perror("get fd");
    return buf_fd;
}
memset(&buffer, 0, sizeof(buffer));
buffer.width = width;
buffer.height = height;
buffer.format = VG_LITE_ARGB8888;
buffer.stride = buffer.width * 4;
buffer.memory = buffer.memory = drm_get_map(0);
if (vg_lite_map(&buffer, VG_LITE_MAP_DMABUF, buf_fd)) {
    perror("import dma-buf");
    return -1;
}
```

You can also allocate off-screen buffers from the GPU driver, as shown below.

```
vg_lite_buffer_t buffer;
memset(&buffer, 0, sizeof(buffer));
buffer.width = width;
buffer.height = height;
buffer.format = VG_LITE_ARGB8888;
if (vg_lite_allocate(&buffer)) {
    return -1;
}
```

Obviously allocating off-screen buffers is easier, you only need to configure the resolution and pixel format, while importing from DRM dumb requires you to calculate stride (the number of bytes per line of pixels) yourself, of course the advantage of importing from DRM dumb is that it can be used directly for display.

### 3.2 Polygons {#32-多边形}

The buffer is used to start drawing. A polygon is made up of several straight lines, for example a triangle, first you need to determine the coordinates of the three vertices of the triangle, for example `(0,0) (0,1) (1,0)` The whole process is as follows.

1. Move the brush to `(0,0)`
2. Draw a line to `(0,1)`
3. Draw a line to `(1,0)`
4. Draw a line to `(0,0)`
5. Closed graph

The K230 GPU API reference shows that the operator code for moving is 2, for straight lines is 4, and for closed paths is 0. `path_data` The array is as follows:

```
uint8_t path_data[] = {
    2, 0, 0, // Move to (0,0)
    4, 0, 1, // Line to (0,1)
    4, 1, 0, // Line to (1,0)
    4, 0, 0, // Line to (0,0)
0};
```

The path_data parameter is used to specify the path of the data that is being rendered.

1. 8bit symbolic integer
2. 16bit symbolic integer
3. 32bit Symbolic Integer
4. 32bit floating point

Performance decreases from top to bottom, but even 8bit signed integers do not mean that only the pixel range of -128 to 127 is covered, as a matrix transformation is required to calculate the final coordinates.

Now construct path and map to buffer

```
vg_lite_path_t path = {
    .bounding_box = {0., 1., 1., 0.}, // Enclosure of the graphic
    .quality = VG_LITE_HIGH, // Rendering quality
    .format = VG_LITE_S8, // Considering the coordinates are simple, 8bit is enough
    .uploaded = 0, // The path has not been uploaded to the GPU, so use 0
    .path_length = sizeof(path_data), // Path data length, in bytes
    .path = path_data, // The path data is here.
    .path_changed = 1, // Used to indicate that the path has been updated
    .pdata_internal = 0 // Indicates that path data is not allocated by the drive
};
```

With these variables set, render the image as follows.

1. Clear the buffer, i.e. fill it with a solid color, and it is ready to use. `vg_lite_clear` To complete
2. A transform matrix, for the matrix you can refer to the contents of the projection transform, here directly using a scaling matrix, enlarges the image 100 times, so that a line of final length 1 will use 100 pixels in the image
3. Call `vg_lite_draw` To render the path to the buffer
4. Finally, use `vg_lite_finish` Commit rendering

To facilitate error handling, use `CHECK_ERROR` Return to top `vg_lite_error_t` Function of

```
vg_lite_matrix_t matrix;
CHECK_ERROR(vg_lite_clear(&buffer, NULL, 0xffff0000)); // Fill the entire buffer with blue
vg_lite_identity(&matrix); // Unit matrix initialization
vg_lite_translate(buffer.width / 2., buffer.height / 2., &matrix); // Move to buffer Middle position
vg_lite_scale(100., 100., &matrix); // x y d 100 times in all directions
CHECK_ERROR(vg_lite_draw(
    &buffer, &path,
    VG_LITE_FILL_NON_ZERO, //  Fill rules, pixels are drawn whenever they are overlaid
    &matrix,
    VG_LITE_BLEND_NONE, // Color blending rule, None means ignoring transparency direct overlay
    0xff0000ff // RGBA color, this value represents opaque red
));
CHECK_ERROR(vg_lite_finish()); // Commit to GPU
```

The complete reference code can be found in vglite_drm, and the effects are drawn below.

![Drawing simple triangles](../../../../../../../docs/CanaanK230/part2/part1/${images}/gpu-2.jpg)

It is easy to see that the coordinate system is x-right and y-below, which is also the coordinate system used by SVG.

It's worth noting that I just said `vg_lite_draw` The "render" is in quotation marks, because there is no real rendering, just writing the render instructions, and the final rendering calls `vg_lite_finish` This is a performance benefit, and can be called multiple times in real use `vg_lite_draw` And then the final actual display before execution `vg_lite_finish` Because `vg_lite_finish` The system calls are costly, while the `vg_lite_draw` No, it can be implemented very quickly.

When the rendering is complete, the result can be displayed on the screen or saved as an image. Note that the image is saved with the CPU to read data, so make sure that `vg_lite_buffer_t::memory` Readable if the reader uses the above DRM code to create it `vg_lite_buffer_t` The DRM dumb is not a DRM dumb.

### 3.3 Curves {#33-曲线}

K230 GPU supports three curves, respectively

1. Quadratic Bessel curve
2. Triple Bessel curve
3. Elliptical curve

Of course, elliptical curves can be fitted with triple Bessel curves, which can be considered essentially the same type of curve as polygons, with only modifications to the code and data.

We try to change the bottom of the triangle we just drew into a Bessel curve, and place the center in `(1,1)` The above is a simple example of a circle. `path_data` Replace with

```
uint8_t path_data[] = {
    2, 0, 0,
    4, 0, 1,
    6, 1, 1, 1, 0, // Secondary Bessel curve, control point (1,1), drawn to (1,0)
    4, 0, 0,
0};
```

Of course, to better observe this curve, we'll zoom a bit more, say 500 times, and also shift a little bit less, so that the pattern looks like it's in the middle of the screen.

```
vg_lite_translate(buffer.width / 2., buffer.height / 2., &matrix);
vg_lite_scale(500., 500., &matrix);
```

The final drawing looks like this.

![The approximate circular angle fan](../../../../../../../docs/CanaanK230/part2/part1/${images}/gpu-3.jpg)

### 3.4 Bitmap fill {#34-位图填充}

When not satisfied with a solid color fill, you can fill with a bitmap, and the bitmap file will be rendered to the target location, of course the bitmap must be `vg_lite_buffer_t` If necessary, the JPEG/PNG The index of the file is the same as the index of the file. `vg_lite_blit` or `vg_lite_draw_pattern` Come on, come on.

### 3.5 Gradient {#35-渐变}

For the VGLite implementation, the gradient itself is a special bitmap fill, `linear_grad` The function will allocate a 1x256 buffer for BLIT, of course the user can ignore the above details and use it as it is, see `linearGrad` The process can be divided into several calls.

1. `vg_lite_init_grad` Initialize a gradient
2. `vg_lite_set_grad` Set color and stop points, up to 16 stop points supported
3. `vg_lite_update_grad` Update gradient
4. `vg_lite_get_grad_matrix` Get a transform matrix pointer for gradient
5. The transform matrix is used to adjust the gradient, for example rotate and scale, the default length is 256 pixels from left to right, if gradients in other directions are required, this matrix is used
6. `vg_lite_draw_gradient` Drawing gradients
