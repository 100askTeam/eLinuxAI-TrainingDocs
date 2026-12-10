---
sidebar_position: 7
---

# K230 GPU API

## 1. Functional introduction {#1-功能介绍}

This module is mainly used to accelerate vector graphics drawing, can be used to draw menu pages, etc., supports accelerated partial lvgl drawing. The GPU has a series of drawing instructions, write the drawing instructions to memory, submit the address and the total length of the instructions to the GPU, and start drawing. This module supports polygon, quadratic Bessel curve, triple Bessel curve and elliptical curve fill drawing, support linear gradient fill, support color search table, support image synthesis and blending and BLIT.

## 2. Data flows {#2-数据流向}

GPU software drivers include device/dev/vg_liteThe kernel module driver vg_lite.ko and the user mode function library libvg_lite.so, which opens/dev/vg_liteThe kernel state driver is mainly implemented by vg_lite_hal.c, where functions in vg_lite.c call functions in vg_lite_hal.c through the vg_lite_kernel function to perform actual register operations.

Note: The driver does not check the physical addresses in the drawing instructions, and calls the VGLite API to indirectly read and write all physical addresses of DDR memory.

## 3. Software interface {#3-软件接口}

The software interface is described in the header file vg_lite.h in the package.

### 3.1 Main types and definitions {#31-主要类型及定义}

#### 3.1.1 Parameter types {#311-参数类型}

| Name             | Type definition               | Meaning                                                                                                                                                                                                                        |
|------------------|------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Int32_t          | int                    | 32-bit symbolized integer                                                                                                                                                                                                              |
| uint32_t         | Unsigned int           | 32-bit unsigned integer                                                                                                                                                                                                              |
| VG_LITE_S8       | enum vg_lite_format_t  | 8-bit symbolized integer coordinates                                                                                                                                                                                                           |
| VG_LITE_S16      | enum vg_lite_format_t  | 16-bit symbolized integer coordinates                                                                                                                                                                                                          |
| VG_LITE_S32      | enum vg_lite_format_t  | 32-bit symbolized integer coordinates                                                                                                                                                                                                          |
| vg_lite_float_t  | float                  | Single precision floating point number                                                                                                                                                                                                                |
| vg_lite_color_t  | uint32_t               | 32-bit color values Color values specify the colors used in various functions. Colors are formed by 8-bit RGBA channels. Red channels are at the lowest 8 bits of color values, followed by green and blue channels. Alpha channels are at the highest 8 bits of color values. For L8 target formats, RGB colors are converted to L8 using the default ITU-R BT.709 conversion rules. |

#### 3.1.2 Error types vg_lite_error_t {#312-错误类型-vg_lite_error_t}

| Enumeration                       | Description                 |
|----------------------------|----------------------|
| VG_LITE_GENERIC_IO         | Unable to communicate with kernel drivers   |
| VG_LITE_INVALID_ARGUMENT   | Illegal parameters             |
| VG_LITE_MULTI_THREAD_FAIL  | Multithread error           |
| VG_LITE_NO_CONTEXT         | No context error         |
| VG_LITE_NOT_SUPPORT        | Features not supported           |
| VG_LITE_OUT_OF_MEMORY      | No allocable drive heap memory |
| VG_LITE_OUT_OF_RESOURCES   | No allocable system heap memory |
| VG_LITE_SUCCESS            | Success                 |
| VG_LITE_TIMEOUT            | Timeout                 |
| VG_LITE_ALREADY_EXISTS     | The object already exists           |
| VG_LITE_NOT_ALIGNED        | Data alignment error         |

#### 3.1.3 Functional enumeration {#313-功能枚举}

| Enumeration                              | Description          |
|-----------------------------------|---------------|
| gcFEATURE_BIT_VG_BORDER_CULLING   | Border cut      |
| gcFEATURE_BIT_VG_GLOBAL_ALPHA     | Global Alpha     |
| gcFEATURE_BIT_VG_IM_FASTCLEAR     | Quick clearing      |
| gcFEATURE_BIT_VG_IM_INDEX_FORMAT  | Color index      |
| gcFEATURE_BIT_VG_PE_PREMULTIPLY   | Alpha channel pre-passage |
| gcFEATURE_BIT_VG_RADIAL_GRADIENT  | Radial gray scale      |
| gcFEATURE_BIT_VG_RGBA2_FORMAT     | RGBA2222 format  |

### 3.2 GPU control {#32-gpu控制}

If no special statement is made, then before calling any API function, the application must be configured by calling [vg_lite_init](#3212-vg_lite_init) To initialize the GPU implicitly (globally), the function will fill the attribute table, reset the quick clear buffer, reset the synthesis target buffer, and allocate commands and segment buffers.

GPU drivers **Only supports one current context and one thread to issue commands to the GPU** The GPU driver does not support multiple concurrent contexts running in multiple threads/processes at the same time, because the GPU kernel driver does not support context switching. A GPU application can only use one context at a time to command GPU hardware. If a GPU application needs to switch context, it should call [vg_lite_close](#3213-vg_lite_close) The current context of the current thread is closed, and then the following can be called: [vg_lite_init](#3212-vg_lite_init) Initializes a new context in the current thread or in another thread/process.

If no special statement is given, all functions return [vg_lite_error_t](#312-错误类型-vg_lite_error_t)。

#### 3.2.1 Context initialization and control functions {#321-上下文初始化和控制函数}

##### 3.2.1.1 vg_lite_set_command_buffer_size

- Description

    This function is optional. If you need to change the size of the command buffer, it must be called before vg_lite_init. The command buffer size is 64KB by default, but this does not mean that a frame command must be smaller than 64KB. When the buffer is full, rendering submissions are sent directly to clear the buffer.

- Parameters

| Parameter name | Description           | Input/output |
|----------|----------------|-----------|
| size     | Command buffer length | Input      |

##### 3.2.1.2 vg_lite_init

- Description

    The function initializes the memory and data structure required for GPU mapping/fill functions, allocating memory for command buffers and nested buffers of specified size. The width and height of the nested buffer must be multiples of 16. Nested windows can be specified based on the amount of memory available in the system and the performance required. A smaller window can take less memory but may result in lower performance. The smallest window that can be nested is 16x16. If the height or width is less than 0, no nested buffer is created, and can be used for only fill scenarios.

    If this is the first context to access the hardware, the hardware will be opened and initialized. If a new context needs to be initialized, the current context must be closed by calling vg_lite_close. Otherwise, vg_lite_init returns an error.

- Parameters

| Parameter name            | Description                                                                                                               | Input/output |
|---------------------|--------------------------------------------------------------------------------------------------------------------|-----------|
| tessellation_width  | The width of the nested window. Must be an integer multiple of 16, minimum 16, maximum not greater than the frame width. If set to 0 for no tessellation, the GPU will only run blit. | Input      |
| tessellation_height | The height of the nested window. Must be an integer multiple of 16, minimum 16, maximum not greater than the frame width. If set to 0 for no tessellation, the GPU will only run blit. | Input      |

##### 3.2.1.3 vg_lite_close

- Description

    Removes all resources and releases all memory previously initialized by the vg_lite_init function. If this is the only context of activity, it also automatically shuts down hardware.

##### 3.2.1.4 vg_lite_finish

- Description

    This function explicitly submits the command buffer to the GPU and waits for it to complete.

##### 3.2.1.5 vg_lite_flush

- Description

    This function explicitly submits the command buffer to the GPU without waiting for it to complete.

#### 3.2.2 Pixel buffer {#322-像素缓冲区}

##### 3.2.2.1 Memory alignment requirements {#3221-内存对齐要求}

###### 3.2.2.1.1 Source image alignment requirements {#32211-源图像对齐要求}

The GPU hardware requires that the width of the rasterized image be a multiple of 16 pixels. This requirement applies to all image formats. Therefore, users need to padding any image width to a multiple of 16 pixels in order for the GPU hardware to work properly.

The byte alignment requirements for pixels depend on the specific pixel format.

| Image formats                    | Bits per pixel | Alignment requirements | Support as source image | Support as target image |
|-----------------------------|--------------|----------|----------------|------------------|
| VG_LITE_INDEX1              | 1            | 8B       | is             | No.               |
| VG_LITE_INDEX2              | 2            | 8B       | is             | No.               |
| VG_LITE_INDEX4              | 4            | 8B       | is             | No.               |
| VG_LITE_INDEX8              | 8            | 16B      | is             | No.               |
| VG_LITE_A4                  | 4            | 8B       | is             | No.               |
| VG_LITE_A8                  | 8            | 16B      | is             | is               |
| VG_LITE_L8                  | 8            | 16B      | is             | is               |
| VG_LITE_ARGB2222 Group          | 8            | 16B      | is             | is               |
| VG_LITE_RGB565 group            | 16           | 32B      | is             | is               |
| VG_LITE_ARGB1555 Group          | 16           | 32B      | is             | is               |
| VG_LITE_ARGB4444 group          | 16           | 32B      | is             | is               |
| VG_LITE_ARGB8888/XRGB8888Group | 32           | 64B      | is             | is               |

###### 3.2.2.1.2 Rendering target buffer alignment requirements {#32212-渲染目标缓冲区对齐要求}

The GPU hardware requires that the pixel buffer width be a multiple of 16 pixels. This requirement applies to all image formats. Therefore, users need to align any pixel buffer width to a multiple of 16 pixels for the GPU hardware to work correctly.

Please refer to the alignment note table 2: Summary of image source alignment later in this document.

The initial address alignment requirements for pixel buffers depend on whether the buffer layout format is flat or linear (vg_lite_buffer_layout_t enum).

&#92;- If the format is flat (4x4 flat), the start address and stride need to be 64 bytes aligned.

&#92;- If the format is linear, the start address and stride do not require alignment.

##### 3.2.2.2 Pixel cache {#3222-像素缓存}

GPU consists of two fully related high-speed caches. Each cache has eight lines and 64 bytes. In this case, a cache line can accommodate a 4x4 pixel Tile or a 16x1 pixel line.

#### 3.2.3 Enumeration types {#323-枚举类型}

##### 3.2.3.1 vg_lite_buffer_format_t

- This enumeration type specifies the color format used for the buffer.

    Note: For a summary of alignment requirements for image formats, see after the description of values [Memory alignment requirements](#3221-内存对齐要求)。

| vg_lite_buffer_format_t | Description                          | Support as a source | Support as a target | Alignment (bytes) |
|-------------------------|-------------------------------|------------|--------------|--------------|
| VG_LITE_ABGR8888        | 8bits per channel, alpha at low 8bits | is         | is           | 64           |
| VG_LITE_ARGB8888        |                               | is         | is           | 64           |
| VG_LITE_BGRA8888        |                               | is         | is           | 64           |
| VG_LITE_RGBA8888        |                               | is         | is           | 64           |
| VG_LITE_BGRX8888        |                               | is         | is           | 64           |
| VG_LITE_RGBX8888        |                               | is         | is           | 64           |
| VG_LITE_XBGR8888        |                               | is         | is           | 64           |
| VG_LITE_XRGB8888        |                               | is         | is           | 64           |
| VG_LITE_ABGR1555        |                               | is         | is           | 32           |
| VG_LITE_ARGB1555        |                               | is         | is           | 32           |
| VG_LITE_BGRA5551        |                               | is         | is           | 32           |
| VG_LITE_RGBA5551        |                               | is         | is           | 32           |
| VG_LITE_BGR565          |                               | is         | is           | 32           |
| VG_LITE_RGB565          |                               | is         | is           | 32           |
| VG_LITE_ABGR4444        |                               | is         | is           | 32           |
| VG_LITE_ARGB4444        |                               | is         | is           | 32           |
| VG_LITE_BGRA4444        |                               | is         | is           | 32           |
| VG_LITE_RGBA4444        |                               | is         | is           | 32           |
| VG_LITE_A4              | 4bits alpha, no RGB            | is         | No.           | 8            |
| VG_LITE_A8              | 8bits alpha, no RGB            | is         | is           | 16           |
| VG_LITE_ABGR2222        |                               | is         | is           | 16           |
| VG_LITE_ARGB2222        |                               | is         | is           | 16           |
| VG_LITE_BGRA2222        |                               | is         | is           | 16           |
| VG_LITE_RGBA2222        |                               | is         | is           | 16           |
| VG_LITE_INDEX_1         | 1-bit index format                | is         | No.           | 8            |
| VG_LITE_INDEX_2         | 2-bit index format                 | is         | No.           | 8            |
| VG_LITE_INDEX_4         | 4-bit index format                 | is         | No.           | 8            |
| VG_LITE_INDEX_8         | 8-bit index format                 | is         | No.           | 8            |

##### 3.2.3.2 vg_lite_buffer_image_mode_t

- Specifies how to render the image to the buffer.

| Enumeration                        | Description                 |
|-----------------------------|----------------------|
| VG_LITE_NORMAL_IMAGE_MODE   | Images drawn with mixed mode |
| VG_LITE_NONE_IMAGE_MODE     | Image input is ignored       |
| VG_LITE_MULTIPLY_IMAGE_MODE | Multiply images and draw colors   |

##### 3.2.3.3 vg_lite_buffer_layout_t

- Specifies the data layout of the buffer in memory.

| Enumeration           | Description                                                                                    |
|----------------|-----------------------------------------------------------------------------------------|
| VG_LITE_LINEAR | Linear (scan line) layout. Note: This layout does not require alignment of the buffer area.                                |
| VG_LITE_TILED  | Data is organized into 4x4 pixel nests. Note: For this layout, the initial address and span of the buffer must be aligned to 64 bytes. |

##### 3.2.3.4 vg_lite_buffer_transparency_mode_t

- Specifies the transparency mode of a buffer.

| Enumeration                      | Description                                                                                                                                           |
|---------------------------|------------------------------------------------------------------------------------------------------------------------------------------------|
| VG_LITE_IMAGE_OPAQUE      | Opaque image: All image pixels are copied to VG PE for rasterization.                                                                                        |
| VG_LITE_IMAGE_TRANSPARENT | Transparent image: Only non-transparent image pixels are copied to VG PE. Note: This mode is only effective if the image mode is VG_LITE_NORMAL_IMAGE_MODE or VG_LITE_MULTIPLY_IMAGE_MODE. |

#### 3.2.4 Structures {#324-结构体}

##### 3.2.4.1 vg_lite_buffer_t

- This structure defines the buffer layout for images or memory data used by the GPU.

| Field               | Type                               | Description           |
|--------------------|------------------------------------|----------------|
| width              | int32_t                            | Buffer area pixel width |
| height             | int32_t                            | Buffer pixel height |
| stride             | int32_t                            | Number of bytes per line   |
| tiled              | vg_lite_buffer_layout_t            | Linear or flat paving     |
| format             | vg_lite_buffer_format_t            | Color Type       |
| handle             | void \*                            | Memory handle       |
| memory             | void \*                            | Virtual address of the mapping |
| address            | uint32_t                           | Physical address       |
| yuv                | N/A                                | N/A            |
| image_mode         | vg_lite_buffer_image_mode_t        | Blit mode       |
| transparency_mode  | vg_lite_buffer_transparency_mode_t | Transparent mode       |

#### 3.2.5 Function {#325-函数}

##### 3.2.5.1 vg_lite_allocate

- Description

    This function is used to allocate memory before using the buffer in blit or draw functions.

    In order for hardware to access some memory, such as the source image or target buffer, it must first be allocated. [vg_lite_buffer_t](#3241-vg_lite_buffer_t) The structure needs to be initialized with the size (width and height) and format of the requested buffer. If stride is set to 0, this function will fill it. The only input parameter for this function is a pointer to the buffer structure. If the structure has all the required information, appropriate memory will be allocated to the buffer.

    This function calls the kernel to actually allocate memory. [vg_lite_buffer_t](#3241-vg_lite_buffer_t) The memory handles, logical addresses, and hardware addresses in the structure are filled by the kernel.

- Parameters

    [vg_lite_buffer_t](#3241-vg_lite_buffer_t) \*buffer: A pointer to a buffer area that holds the size and format of the allocated buffer area.

##### 3.2.5.2 vg_lite_free

- Description

    This function is used to clear a previously allocated buffer and free up memory in that buffer.

- Parameters

    [vg_lite_buffer_t](#3241-vg_lite_buffer_t) \*buffer: Pointer to the buffer structure filled by vg_lite_allocate.

##### 3.2.5.3 vg_lite_buffer_upload

- Description

    The function uploades pixel data to GPU memory. Note that the format of the data (pixels) to be uploaded must be the same as described in the buffer object. The input data memory buffer should contain enough data to upload to the GPU buffer pointed to by the input parameter "buffer ".

- Parameters

    vg_lite_buffer_t \*buffer: Pointer to the buffer structure filled by vg_lite_allocate.

    uint8_t \*data\[3\]: Pointer to pixel data.

    uint32_t stride\[3\]: The row spacing of pixel data.

##### 3.2.5.4 vg_lite_map

- Description

    This function is used to properly map memory for a specific buffer. It will be used to make the appropriate conversion of the physical address of the buffer required by the GPU.

    If you want to use a frame buffer directly as a target buffer, you need to use a [vg_lite_buffer_t](#3241-vg_lite_buffer_t) The structure wraps it and calls the kernel to map the logical or physical address provided to hardware-accessible memory. For example, if you know the logical address of the frame buffer, set the frame buffer with this address. [vg_lite_buffer_t](#3241-vg_lite_buffer_t) If you know the physical address, set the memory field to NULL, and then program the address field with the physical address.

- Parameters

    vg_lite_buffer_t \*buffer: pointing to the object [vg_lite_allocate](#3251-vg_lite_allocate) The pointer to the structure of the filled buffer.

##### 3.2.5.5 vg_lite_unmap

- Description

    This function unmaps the buffer area and frees any memory resources previously allocated by calling vg_lite_map.

- Parameters

    vg_lite_buffer_t \*buffer: pointing to the object [vg_lite_map](#3254-vg_lite_map) The pointer to the structure of the filled buffer.

##### 3.2.5.6 vg_lite_set_CLUT

- Description

    The function sets the color lookup table (CLUT) for indexed color images in context. Once CLUT is set (not empty), the pixel color of the image used for rendering indexed format images is obtained from the color lookup table (CLUT) based on the pixel's color index value.

- Parameters

    uint32_t count: Counts the colors in the color lookup table.

    For INDEX_1, the table may have up to two colors.

    For INDEX_2, the table may have up to four colors.

    For INDEX_4, the table may have up to 16 colors.

    For INDEX_8, the table can have up to 256 colors.

    uint32_t \*colors: The color lookup table (CLUT) to which the pointer points will be stored in context and programmed into the command buffer when needed. CLUT does not take effect until the command buffer is submitted to hardware. Colors are in ARGB format, with A at the top.

    Note: The driver does not validate CLUT content from the application.

### 3.3 Matrix {#33-矩阵}

#### 3.3.1 Structures {#331-结构体}

##### 3.3.1.1 vg_lite_matrix_t

- Description

    A 3x3 floating point matrix is defined.

#### 3.3.2 Function {#332-函数}

##### 3.3.2.1 vg_lite_identity

- Description

    The matrix is a unit matrix.

- Parameters

    vg_lite_matrix_t \*matrix: direction [vg_lite_matrix_t](#3311-vg_lite_matrix_t) The pointer to the structure that will be loaded unit matrix.

##### 3.3.2.2 vg_lite_perspective

- Description

    The matrix is a matrix.

- Parameters

    vg_lite_float_t px: Perspective transformation of the matrix.

    vg_lite_float_t py: Perspective transformation matrix

    vg_lite_matrix_t \*matrix: pointer to the perspective transform [vg_lite_matrix_t](#3311-vg_lite_matrix_t) Structure indicators.

##### 3.3.2.3 vg_lite_rotate

- Description

    Rotate a matrix to a specified angle.

- Parameters

    vg_lite_float_t degrees: The degrees of the rotation matrix (in angles), positive representing clockwise rotation.

    vg_lite_matrix_t \*matrix: Pointer to be rotated [vg_lite_matrix_t](#3311-vg_lite_matrix_t) Structure indicators.

##### 3.3.2.4 vg_lite_scale

- Description

    Scale the matrix vertically and horizontally.

- Parameters

    vg_lite_float_t scale_x: The horizontal scaling factor.

    vg_lite_float_t scale_y: Scale factor in vertical direction.

    vg_lite_matrix_t \*matrix: pointer to be scaled [vg_lite_matrix_t](#3311-vg_lite_matrix_t) Structure indicators.

##### 3.3.2.5 vg_lite_translate

- Description

    The matrix is a matrix.

- Parameters

    vg_lite_float_t x: Horizontal float.

    vg_lite_float_t y: Float in vertical direction.

    vg_lite_matrix_t \*matrix: pointer to be moved [vg_lite_matrix_t](#3311-vg_lite_matrix_t) Structure indicators.

### 3.4 BLITs for synthesis and mixing {#34-用于合成和混合的blits}

#### 3.4.1 Enumeration types {#341-枚举类型}

##### 3.4.1.1 vg_lite_blend_t

The list defines some of the mixed modes supported by VGLite API functions. S and D represent source and target color channels, Sa and Da represent source and target alpha channels.

Colors are displayed with 100% and 50% opacity.

| vg_lite_blend_t        | Description                     |
|------------------------|--------------------------|
| VG_LITE_BLEND_ADDITIVE | S+D                      |
| VG_LITE_BLEND_DST_IN   | Sa\*D                    |
| VG_LITE_BLEND_DST_OVER | (1-Da)\*S+D              |
| VG_LITE_BLEND_MULTIPLY | S\*(1-Da)+D\*(1-Sa)+S\*D |
| VG_LITE_BLEND_NONE     | S                        |
| VG_LITE_BLEND_SCREEN   | S+D-S\*D                 |
| VG_LITE_BLEND_SRC_IN   | Da\*S                    |
| VG_LITE_BLEND_SRC_OVER | S+(1-Sa)\*D              |
| VG_LITE_BLEND_SUBTRACT | D\*(1-Sa)                |

##### 3.4.1.2 vg_lite_filter_t

Specify sample filtering modes in the blit and draw APIs.

| vg_lite_filter_t          | Description                                          |
|---------------------------|-----------------------------------------------|
| VG_LITE_FILTER_POINT      | Only the most recent image pixels are taken.                          |
| VG_LITE_FILTER_LINEAR     | Use linear insertion along horizontal lines.                      |
| VG_LITE_FILTER_BI_LINEAR  | A 2x2 box is used around the image pixels and interpolation is performed. |

##### 3.4.1.3 vg_lite_global_alpha_t

Specifies the global alpha mode in blit APIs.

| vg_lite_global_alpha_t  | Description                                                   |
|-------------------------|--------------------------------------------------------|
| VG_LITE_NORMAL          | Use the originalsrc/dst Alpha value.                            |
| VG_LITE_GLOBAL          | Using globalsrc/dst alpha value to replace the originalsrc/dst Alpha value. |
| VG_LITE_SCALED          | The overallsrc/dst Alpha value and originalsrc/dst Multiply the alpha values.       |

#### 3.4.2 Structures {#342-结构体}

##### 3.4.2.1 vg_lite_rectangle_t

The structure defines the organization of a rectangular data.

| Field    | Type     | Description                |
|---------|----------|---------------------|
| x       | int32_t  | x coordinates, upper left corner as the origin |
| y       | int32_t  | Y coordinates, upper left corner as origin |
| width   | int32_t  | Width                |
| height  | int32_t  | Altitude                |

##### 3.4.2.2 vg_lite_point_t

The structure defines a 2D point.

| Field | Type     | Description  |
|------|----------|-------|
| x    | int32_t  | X coordinate |
| y    | int32_t  | Y coordinate |

##### 3.4.2.3 vg_lite_point4_t

The structure defines four two-dimensional points that make up the polygon. These points are defined by the structure vg_lite_point_t.

| Field              | Type          | Description        |
|-------------------|---------------|-------------|
| vg_lite_point\[4\]  | int32_t each  | Array of 4 points |

#### 3.4.3 Function {#343-函数}

##### 3.4.3.1 vg_lite_blit

- Description

    BLIT function. BLIT operations are performed through a source buffer and a target buffer. The source and target buffer structures are defined by the vg_lite_buffer_t structure. BLIT copies the source image to the target buffer area using a specified matrix, which may include pan, rotation, scale and perspective corrections. Note that vg_lite_buffer_t does not support overlapping sampling anti-aliasing, so the edges of the target buffer may not be smooth, especially in rotating matrices. Path rendering can be used to achieve high quality anti-glare (16X, 4X) rendering of the cover sample.

- Parameters

    vg_lite_buffer_t \*target: Points to the vg_lite_buffer_t structure that defines the target buffer. For valid target color formats for blit functions, see [Source image alignment requirements](#32211-源图像对齐要求)。

    vg_lite_buffer_t \*source: Points to the vg_lite_buffer_t structure of the source buffer. [vg_lite_buffer_format_t](#3231-vg_lite_buffer_format_t) All color formats in the list are valid source formats for the blit function.

    vg_lite_matrix_t \*matrix: refers to a vg_lite_matrix_t structure that defines a 3x3 transformation matrix of the source pixel to the target pixel. If the matrix is NULL, it is assumed to be a unit matrix, which means that the source pixel will be copied directly to the (0,0) position of the target pixel.

    vg_lite_blend_t Blend: Specifies one of the hybrid modes supported by hardware to be applied to each image pixel. Set this value to VG_LITE_BLEND_NONE if no mixing is required. Note: If "matrix" parameters are designated as rotation or visualization, and "blend" parameters are designated as VG_LITE_BLEND_NONE, VG_LITE_BLEND_SRC_IN or VG_LITE_BLEND_DST_IN, the driver will overwhelm the application 's settings for BLIT operations, and transparency mode will always be set to TRANSPARENT. This is due to some limitations in GPU hardware.

    vg_lite_color_t color: If not zero, this color value is used as the blended color. Before blending occurs, the blended color is multiplied by each source pixel. If you do not need a blended color, set the color parameter to 0.

    vg_lite_filter_t filter: Specifies the type of filter mode. All formats in the vg_lite_filter_t list are valid formats for this function.

##### 3.4.3.2 vg_lite_blit_rect

- Description

    BLIT Rectangle Function.

- Parameters

    vg_lite_buffer_t \*target: refer to vg_lite_blit.

    vg_lite_buffer_t \*source: vg_lite_blit.

    uint32_t \*rect: Specifies the rectangle area to BLIT.

    vg_lite_matrix_t \*matrix: refers to vg_lite_blit.

    vg_lite_blend_t \*blend: refers to vg_lite_blit.

    vg_lite_color_t color: Refers to vg_lite_blit.

    vg_lite_filter_t filter: Refers to vg_lite_blit.

##### 3.4.3.3 vg_lite_get_transform_matrix

- Description

    This function obtains a 3x3 homogeneous transformation matrix from the source and target coordinates.

- Parameters

    vg_lite_point4_t src: Pointer to a set of four two-dimensional points that make up the source polygon.

    vg_lite_point4_t dst: Pointer to a group of four two-dimensional points that form the target polygon.

    vg_lite_matrix_t \*mat: Output parameter, pointing to a 3x3 homogeneous matrix, transforming the source polygon into the target polygon.

##### 3.4.3.4 vg_lite_clear

- Description

    This function performs a clearing operation, clearing/filling a specified pixel buffer (a whole buffer or part of a rectangle in the buffer) with a distinct color.

- Parameters

    vg_lite_buffer_t \*target: refer to vg_lite_blit.

    vg_lite_rectangle_t \*rectangle: A pointer to the vg_lite_rectangle_t structure, specifying the area to be filled. If the rectangle is NULL, then the entire target buffer will be filled with the specified color.

    vg_lite_color_t color: The fill color, as specified in the vg_lite_color_t enumeration, which is used to fill the buffer area with color values. If the buffer area is L8 formatted, the RGBA color is converted to brightness values.

#### 3.4.4 Global Alpha function {#344-全局alpha函数}

##### 3.4.4.1 vg_lite_set_image_global_alpha

- Description

    This function will set the image/source global alpha and return a status error code.

- Parameters

    vg_lite_global_alpha_t alpha_mode: Global Alpha mode, see [vg_lite_global_alpha_t](#3413-vg_lite_global_alpha_t).

    uint32_t alpha_value: The global alpha value for the image/source to set.

##### 3.4.4.2 vg_lite_set_dest_global_alpha

- Description

    This function will set the target global alpha and return a state error code.

- Parameters

    vg_lite_global_alpha_t alpha_mode: Global Alpha mode, see [vg_lite_global_alpha_t](#3413-vg_lite_global_alpha_t).

    uint32_t alpha_value: The target global Alpha value to set.

### 3.5 Vector path control {#35-矢量路径控制}

#### 3.5.1 Enumeration types {#351-枚举类型}

##### 3.5.1.1 vg_lite_quality_t

Specify the level of hardware-assisted anti-aliasing.

| vg_lite_quality_t  | Description                                                 |
|--------------------|------------------------------------------------------|
| VG_LITE_HIGH       | High quality: 16x coverage sampling anti-scratch                         |
| *VG_LITE_UPPER*    | *High quality: 8x coverage sampling anti-scratch (cancelled from June 2020).* |
| VG_LITE_MEDIUM     | Medium quality: 4x coverage sampling anti-slip                        |
| VG_LITE_LOW        | Low quality: no anti-slip                                     |

#### 3.5.2 Structures {#352-结构体}

##### 3.5.2.1 vg_lite_hw_memory

The structure simply records the memory allocation information of the kernel.

| Field      | Type      | Description                                                                                            |
|-----------|-----------|-------------------------------------------------------------------------------------------------|
| handle    | void \*   | GPU memory object handle                                                                                 |
| memory    | void \*   | Logical address                                                                                        |
| address   | uint32_t  | GPU memory address                                                                                     |
| bytes     | uint32_t  | Size                                                                                            |
| property  | uint32_t  | The 0 is used to indicate path upload. 0: Disables path data upload (always embedded in the command buffer). 1: Enables automatic path data upload. |

##### 3.5.2.2 vg_lite_path_t

The structure describes the vector path data.

The path data consists of the operation code and coordinates. The format of the operation code is always VG_LITE_S8. For details on the operation code, refer to the section on the path data in this document. [Vector path operation code](#354-矢量路径操作码) Part of the

| Field             | Type                   | Description                                               |
|------------------|------------------------|----------------------------------------------------|
| bounding_box\[4\]  | vg_lite_float_t        | The path is enclosed by a box. \[0\] Left side \[1\] Top \[2\] Right side. \[3\] Bottom |
| quality          | vg_lite_quality_t      | Enumeration type of path quality, anti-wave level                     |
| format           | enum vg_lite_format_t  | Enumeration type in coordinate format                                 |
| uploaded         | vg_lite_hw_memory_t    | Structures with path data uploaded to GPU addressable memory        |
| path_length      | int32_t                | Number of bytes in path                                       |
| path             | void \*                | Path data pointer                                       |
| path_changed     | int32_t                | 0: unchanged; 1: changed.                                |

About coordinate format and how to align data.

| vg_lite_format_t  | Path Data Alignment |
|-------------------|--------------|
| VG_LITE_S8        | 8 bit        |
| VG_LITE_S16       | 2 bytes      |
| VG_LITE_S32       | 4 bytes      |

###### 3.5.2.2.1 Special notes for path objects {#35221-路径对象的特别说明}

- The end order has no effect, as it is aligned by the border.
- Multiple consecutive operations code should be packed according to the size of the specified data format. For example, for VG_LITE_S16, it should be packed at 2 bytes, and for VG_LITE_S32, at 4 bytes. Since the operation code is 8 bits (1 byte), for 16-bit (2 bytes) or 32-bit (4 bytes) data types:

...

The 8-bit operation code is &#92;&#60;opcode1_that_needs_data&#92;&#62;.

&#92;&#60;align_to_data_size&#92;&#62; (align data).

&#60;unk&#62;XQ101 Data &#60;unk&#62;align_to_data_size &#60;unk&#62; &#60;unk&#62;data_for_opcode1 &#60;unk&#62;

\<opcode2_that_doesnt_need_data\> \<opcode2_that_doesnt_need_data\>

\<opcode3_that_needs_data\>\</p\>\<p\>\<p\>

\<align_to_data_size

\<data_for_opcode3\> \<data_for_opcode3\>

...

Path data in arrays should always be 1,2, or 4 bytes aligned, depending on the format. For example, for 32 bits (4 byte) of data type.

...

\<opcode1_that_needs_data \>\<opcode1_that_needs_data\>?

\<pad to 4 bytes

&#92;&#60;4 byte data_for_opcode1&#92;&#62; (4 bytes).

\<opcode2_that_doesnt_need_data\> \<opcode2_that_doesnt_need_data\>

\<opcode3_that_needs_data\>

\<pad to 4 bytes

\<4 byte data_for_opcode3\>

...

For float types, the IEEE754 encoding specification is used, where the operation code is still an 8-bit signed integer, and may require special software handling.

#### 3.5.3 Function {#353-函数}

##### 3.5.3.1 vg_lite_path_calc_length

- Description

    This function calculates the length of the path command buffer (in bytes). The application can allocate a buffer to be used as a command buffer based on the length of the buffer calculated by this function.

- Parameters

    uint8_t \*cmd: Pointer to the array of operators used to build the path.

    uint32_t count: Number of operations.

    vg_lite_format_t format: Coordinate data format, all formats available for vg_lite_format_t are valid formats for this function.

##### 3.5.3.2 vg_lite_path_append

- Description

    This function is a path assembly command buffer, which creates the final GPU command for the path based on the input operation code (cmd) and coordinates (data).

- Parameters

    vg_lite_path_t \*path: Points to the vg_lite_path_t structure with a path defined.

    uint8_t \*cmd: Pointer to the array of operators used to build the path.

    void \*data: Points to the coordinate data array used to construct the path.

    uint32_t seg_count: Number of operations code.

##### 3.5.3.3 vg_lite_init_path

- Description

    This function initializes a path definition with the specified value.

- Parameters

    vg_lite_path_t \*path: Pointer to the vg_lite_path_t structure of the path object, to be initialized with the specified member value.

    vg_lite_format_t data_format: The coordinate data format. All formats in the vg_lite_format_t list are valid formats for this function.

    vg_lite_quality_t quality: The quality of the path object. All formats in the vg_lite_quality_t enumeration are valid formats for this function.

    uint32_t path_length: The length of the path data (in bytes).

    void \*path_data: Pointer to path data.

    vg_lite_float_t min_x, vg_lite_float_t min_y, vg_lite_float_t max_x, vg_lite_float_t max_y: The minimum and maximum x and y values, the enclosure box for the path.

##### 3.5.3.4 vg_lite_init_arc_path

- Description

    This function initializes an arc path definition with the specified value.

- Parameters

    vg_lite_path_t \*path: refers to the vg_lite_init_path.

    vg_lite_format_t data_format: Refers to the vg_lite_init_path.

    vg_lite_quality_t quality: Refers to the vg_lite_init_path.

    uint32_t path_length: Refers to vg_lite_init_path.

    void \*path_data: Refers to the vg_lite_init_path.

    vg_lite_float_t min_x, vg_lite_float_t min_y, vg_lite_float_t max_x, vg_lite_float_t max_y: References to vg_lite_init_path.

##### 3.5.3.5 vg_lite_upload_path

- Description

    This function is used to upload paths to GPU memory.

    Normally, the GPU driver copies any path data to a command buffer structure during execution. If there are many paths to render, this does take some time. Furthermore, in embedded systems, path data is usually unchanged, so it makes sense to upload path data to GPU memory in a form that is directly accessible by the GPU. This function would prompt the driver to allocate a buffer that would contain path data and the required header and footer data of the command buffer so that the GPU could directly access this data. When the path is used up, the buffer is released by calling vg_lite_clear_path.

- Parameters

    vg_lite_path_t \*path: Pointer to the vg_lite_path_t structure that contains the path to upload.

##### 3.5.3.6 vg_lite_clear_path

- Description

    This function will clear and reset the path member values. If the path has already been uploaded, it will free up the GPU memory allocated when uploading the path.

- Parameters

    vg_lite_path_t \*path: Points to the path defined by the vg_lite_path_t that is to be cleared.

#### 3.5.4 Vector path operation code {#354-矢量路径操作码}

The following code is a path plot command that can be used for vector path data.

A path operation is as follows:\[Operation code &#92;&#124; coordinates\] in the form of GPU. Operating code to VG_LITE_S8, and the coordinates are stored. vg_lite_format_t Specifies.

| Operation code | Parameters                               | Description                                                                                                                                                                                                                   |
|--------|------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 0x00   | None                               | END. Complete, close all open paths.                                                                                                                                                                                        |
| 0x02   | (x,y)                              | MOVE. Move to a given vertex. Close all open paths. &#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA0&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA1&#62;𝑎&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x9F&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA1&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA5&#62;=&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA5&#62; &#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA0&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA1&#62;𝑎&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x9F&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA1&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA6&#62;=&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA6&#62;                                                                                                                                                         |
| 0x03   | (Δx,Δy)                            | MOVE_REL. Moves to a given relative point. Closes all open paths. &#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA0&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA1&#62;𝑎&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x9F&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA1&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA5&#62;=&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA0&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA1&#62;𝑎&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x9F&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA1&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA5&#62;+Δ&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA5&#62; &#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA0&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA1&#62;𝑎&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x9F&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA1&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA6&#62;=&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA0&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA1&#62;𝑎&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x9F&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA1&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA6&#62;+Δ&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA6&#62;                                                                                                                                   |
| 0x04   | (x,y)                              | LINE. Draw a straight line to a given vertex. &#60;0xF0&#62;&#60;0x9D&#62;&#60;0x90&#62;&#60;0xBF&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x96&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x9B&#62;𝑒(&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA0&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA1&#62;𝑎&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x9F&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA1&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA5&#62;,&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA0&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA1&#62;𝑎&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x9F&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA6&#62;,&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA5&#62;,&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA6&#62;) &#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA0&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA1&#62;𝑎&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x9F&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA1&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA5&#62;=&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA5&#62; &#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA0&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA1&#62;𝑎&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x9F&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA1&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA6&#62;=&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA6&#62;                                                                                                                                               |
| 0x05   | (Δx,Δy)                            | LINE_REL. Draw a straight line to the vertex of the relative position. &#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA5&#62;=&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA0&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA1&#62;𝑎&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x9F&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA1&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA5&#62;+Δ&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA5&#62; &#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA6&#62;=&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA0&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA1&#62;𝑎&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x9F&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA6&#62;+Δ&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA6&#62; &#60;0xF0&#62;&#60;0x9D&#62;&#60;0x90&#62;&#60;0xBF&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x96&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x9B&#62;𝑒(&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA0&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA1&#62;𝑎&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x9F&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA1&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA5&#62;,&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA0&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA1&#62;𝑎&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x9F&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA1&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA6&#62;,&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA5&#62;,&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA6&#62;) &#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA0&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA1&#62;𝑎&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x9F&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA1&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA5&#62;=&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA5&#62; &#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA0&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA1&#62;𝑎&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x9F&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA1&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA6&#62;=&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA6&#62;                                                                                                               |
| 0x06   | (cx,cy) (x,y)                      | QUAD. Draws a quadratic curve to a given endpoint using the specified control points. &#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x84&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA2&#62;𝑎&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x91&#62;(&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA0&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA1&#62;𝑎&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x9F&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA1&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA5&#62;,&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA0&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA1&#62;𝑎&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x9F&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA1&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA6&#62;,&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x90&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA5&#62;,&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x90&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA6&#62;,&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA5&#62;,&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA6&#62;) &#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA0&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA1&#62;𝑎&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x9F&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA1&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA5&#62;=&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA5&#62; &#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA0&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA1&#62;𝑎&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x9F&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA1&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA6&#62;=&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA6&#62;                                                                                                                 |
| 0x07   | (Δcx,Δcy)  (Δx,Δy)                 | QUAD_REL. Draws a conic of a given relative position endpoint using the specified relative control point. cx=startx+ Zylx =starty+ Zylcy x=startx+ Zuad(startx,starty, cx, cy, x, y) Startx=x starty=y                                         |
| 0x08   | (cx1,cy1) (cx2,cy2) (x,y)          | CUBIC. Draws a cubic curve to a given endpoint using the specified control points. &#60;0xF0&#62;&#60;0x9D&#62;&#60;0x90&#62;&#60;0xB6&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA2&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x8F&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x96&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x90&#62;(&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA0&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA1&#62;𝑎&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x9F&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA1&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA5&#62;,&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA0&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA1&#62;𝑎&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x9F&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA1&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA6&#62;,&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x90&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA5&#62;1,&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x90&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA6&#62;1,&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x90&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA5&#62;2,&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x90&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA6&#62;2,&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA5&#62;,&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA6&#62;) &#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA0&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA1&#62;𝑎&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x9F&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA1&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA5&#62;=&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA5&#62; &#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA0&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA1&#62;𝑎&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x9F&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA1&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA6&#62;=&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA6&#62;                                                                                                       |
| 0x09   | (Δcx1,Δcy1)  (Δcx2,Δcy2)  (Δx,Δy)  | CUBIC_REL. Draws a cubic curve to the given relative position endpoint using the specified control point.  𝑐𝑥1= 𝑠𝑡𝑎𝑟𝑡𝑥+Δ𝑐𝑥1 𝑐𝑦1=𝑠𝑡𝑎𝑟𝑡𝑦+Δ𝑐𝑦1 𝑐𝑥2=𝑠𝑡𝑎𝑟𝑡𝑥+Δ𝑐𝑥2 𝑐𝑦2=𝑠𝑡𝑎𝑟𝑡𝑦+Δ𝑐𝑦2 𝑥=𝑠𝑡𝑎𝑟𝑡𝑥+Δ𝑥 𝑦=𝑠𝑡𝑎𝑟𝑡𝑦+Δ𝑦 𝐶𝑢𝑏𝑖𝑐(𝑠𝑡𝑎𝑟𝑡𝑥,𝑠𝑡𝑎𝑟𝑡𝑦,𝑐𝑥1,𝑐𝑦1,𝑐𝑥2,𝑐𝑦2,𝑥,𝑦) 𝑠𝑡𝑎𝑟𝑡𝑥=𝑥 𝑠𝑡𝑎𝑟𝑡𝑦=𝑦  |
| 0x0A   | (rh,rv,rot,x,y)                    | SCCWARC. Draws a small CCW arc line using the specified radius and rotation angle to the given endpoint.SCCWARC(rh, rv, rot, x, y) Startx=x Starty=y                                                                                                            |
| 0x0B   | (rh,rv,rot,x,y)                    | SCCWARC_REL. Draws a small CCW arc to a given relative endpoint using the specified radius and rotation angle. &#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA5&#62;=&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA0&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA1&#62;𝑎&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x9F&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA1&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA5&#62;+Δ&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA5&#62; &#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA6&#62;=&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA0&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA1&#62;𝑎&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x9F&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA1&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA6&#62;+Δ&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA6&#62; &#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x86&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x90&#62;&#60;0xB6&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x90&#62;&#60;0xB6&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x8A&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x90&#62;&#60;0xB4&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x85&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x90&#62;&#60;0xB6&#62;(&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x9F&#62;𝑔,&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x9F&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA3&#62;,&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x9F&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x9C&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA1&#62;,&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA5&#62;,&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA6&#62;) &#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA0&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA1&#62;𝑎&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x9F&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA1&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA5&#62;=&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA5&#62; &#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA0&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA1&#62;𝑎&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x9F&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA1&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA6&#62;=&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA6&#62;                                                                            |
| 0x0C   | (rh,rv,rot,x,y)                    | SCWARC. Draws a small CW arc to a given endpoint using the specified radius and rotation angle. &#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x86&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x90&#62;&#60;0xB6&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x8A&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x90&#62;&#60;0xB4&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x85&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x90&#62;&#60;0xB6&#62;(&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x9F&#62;𝑔,&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x9F&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA3&#62;,&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x9F&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x9C&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA1&#62;,&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA5&#62;,&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA6&#62;) &#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA0&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA1&#62;𝑎&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x9F&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA1&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA5&#62;=&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA5&#62; &#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA0&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA1&#62;𝑎&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x9F&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA1&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA6&#62;=&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA6&#62;                                                                                                               |
| 0x0D   | (rh,rv,rot,x,y)                    | SCWARC_REL. Draws a small CW arc to a given relative endpoint using the specified radius and rotation angle. &#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA5&#62;=&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA0&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA1&#62;𝑎&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x9F&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA1&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA5&#62;+Δ&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA5&#62; &#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA6&#62;=&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA0&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA1&#62;𝑎&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x9F&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA1&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA6&#62;+Δ&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA6&#62; &#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x86&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x90&#62;&#60;0xB6&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x8A&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x90&#62;&#60;0xB4&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x85&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x90&#62;&#60;0xB6&#62;(&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x9F&#62;𝑔,&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x9F&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA3&#62;,&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x9F&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x9C&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA1&#62;,&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA5&#62;,&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA6&#62;) &#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA0&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA1&#62;𝑎&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x9F&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA1&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA5&#62;=&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA5&#62; &#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA0&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA1&#62;𝑎&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x9F&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA1&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA6&#62;=&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA6&#62;                                                                               |
| 0x0E   | (rh,rv,rot,x,y)                    | LCCWARC. Draws a large CCW arc to a given endpoint using the specified radius and rotation angle. &#60;0xF0&#62;&#60;0x9D&#62;&#60;0x90&#62;&#60;0xBF&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x90&#62;&#60;0xB6&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x90&#62;&#60;0xB6&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x8A&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x90&#62;&#60;0xB4&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x85&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x90&#62;&#60;0xB6&#62;(&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x9F&#62;𝑔,&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x9F&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA3&#62;,&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x9F&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x9C&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA1&#62;,&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA5&#62;,&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA6&#62;) &#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA0&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA1&#62;𝑎&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x9F&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA1&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA5&#62;=&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA5&#62; &#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA0&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA1&#62;𝑎&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x9F&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA1&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA6&#62;=&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA6&#62;                                                                                                            |
| 0x0F   | (rh,rv,rot,x,y)                    | LCCWARC_REL. Draws a large CCW arc to a given relative endpoint using the specified radius and rotation angle. &#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA5&#62;=&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA0&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA1&#62;𝑎&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x9F&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA1&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA5&#62;+Δ&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA5&#62; &#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA6&#62;=&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA0&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA1&#62;𝑎&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x9F&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA1&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA6&#62;+Δ&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA6&#62; &#60;0xF0&#62;&#60;0x9D&#62;&#60;0x90&#62;&#60;0xBF&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x90&#62;&#60;0xB6&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x90&#62;&#60;0xB6&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x8A&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x90&#62;&#60;0xB4&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x85&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x90&#62;&#60;0xB6&#62;(&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x9F&#62;𝑔,&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x9F&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA3&#62;,&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x9F&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x9C&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA1&#62;,&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA5&#62;,&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA6&#62;) &#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA0&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA1&#62;𝑎&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x9F&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA1&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA5&#62;=&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA5&#62; &#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA0&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA1&#62;𝑎&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x9F&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA1&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA6&#62;=&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA6&#62;                                                                            |
| 0x10   | (rh,rv,rot,x,y)                    | LCWARC. Draws a large CW arc to a given endpoint using the specified radius and rotation angle. &#60;0xF0&#62;&#60;0x9D&#62;&#60;0x90&#62;&#60;0xBF&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x90&#62;&#60;0xB6&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x8A&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x90&#62;&#60;0xB4&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x85&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x90&#62;&#60;0xB6&#62;(&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x9F&#62;𝑔,&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x9F&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA3&#62;,&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x9F&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x9C&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA1&#62;,&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA5&#62;,&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA6&#62;) &#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA0&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA1&#62;𝑎&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x9F&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA1&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA5&#62;=&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA5&#62; &#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA0&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA1&#62;𝑎&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x9F&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA1&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA6&#62;=&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA6&#62;                                                                                                               |
| 0x11   | (rh,rv,rot,x,y)                    | LCWARC_REL. Draws a large CW arc to a given relative endpoint using the specified radius and rotation angle. &#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA5&#62;=&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA0&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA1&#62;𝑎&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x9F&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA1&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA5&#62;+Δ&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA5&#62; &#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA6&#62;=&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA0&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA1&#62;𝑎&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x9F&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA1&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA6&#62;+Δ&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA6&#62; &#60;0xF0&#62;&#60;0x9D&#62;&#60;0x90&#62;&#60;0xBF&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x90&#62;&#60;0xB6&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x8A&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x90&#62;&#60;0xB4&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x85&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x90&#62;&#60;0xB6&#62;(&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x9F&#62;𝑔,&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x9F&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA3&#62;,&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x9F&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x9C&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA1&#62;,&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA5&#62;,&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA6&#62;) &#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA0&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA1&#62;𝑎&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x9F&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA1&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA5&#62;=&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA5&#62; &#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA0&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA1&#62;𝑎&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0x9F&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA1&#62;&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA6&#62;=&#60;0xF0&#62;&#60;0x9D&#62;&#60;0x91&#62;&#60;0xA6&#62;                                                                               |

### 3.6 Vector-based drawing operations {#36-基于矢量的绘制操作}

#### 3.6.1 Enumeration types {#361-枚举类型}

##### 3.6.1.1 vg_lite_fill_t

This list is used to specify the fill rules to be used. For drawing any path, hardware supports nonzero and odd even fill rules.

To determine whether any point is contained within an object, imagine drawing a line from that point in any direction to infinity, so that it does not intersect any vertex of the path. For each edge crossed by the line, if the edge is crossed from left to right, add 1 to the counter, as seen by the observer walking infinitely from the line; if the edge is crossed from right to left, subtract 1. Thus, each region of the plane receives an integer value.

The nonzero fill rule says that if the sum is not zero, then a point is in the shape. The even/odd rule says that if the sum is odd, then a point is in the shape, regardless of the symbol.

| vg_lite_fill_t        | Description                                                             |
|-----------------------|------------------------------------------------------------------|
| VG_LITE_FILL_NON_ZERO | Non-zero fill rules. If a pixel intersects at least one path pixel, it will be drawn. |
| VG_LITE_FILL_EVEN_ODD | Even fill rules. If a pixel intersects with an odd path pixel, it is drawn.   |

##### 3.6.1.2 vg_lite_pattern_mode_t

Defines how areas outside the image pattern are filled into the path.

| vg_lite_pattern_mode_t  | Description                                     |
|-------------------------|------------------------------------------|
| VG_LITE_PATTERN_COLOR   | Fill the outside of the pattern with color.                   |
| VG_LITE_PATTERN_PAD     | The color of the pattern border is expanded to fill the area outside the pattern. |

#### 3.6.2 Structures {#362-结构体}

##### v3.6.2.1 g_lite_color_ramp_t

The structure defines the stop of the radial gradient. Five parameters provide the offset and color of the stop. Each stop is defined by a set of floating point values, which specify the offset and the sRGBA color and alpha value. The values of the color channel exist in the form of non-multiplied (R, G, B, alpha) quadrangles. All parameters are in the form of a matrix.\[0,1\] Red, green, blue, α values\[0,1\] Map to 8-bit pixel value\[0,255\]。

The maximum number of radial gradient stops is MAX_COLOR_RAMP_STOPS, which is 256.

| Field   | Type             | Description                    |
|--------|------------------|-------------------------|
| stop   | vg_lite_float_t  | Offset of color stop points      |
| red    | vg_lite_float_t  | Offset of red stop point      |
| green  | vg_lite_float_t  | Offset of green stop point      |
| blue   | vg_lite_float_t  | Offset of blue stop point      |
| alpha  | vg_lite_float_t  | Offset of Alpha Channel Stop Point |

##### 3.6.2.2 vg_lite_linear_gradient_t

The structure defines the organization of linear gradients in VGLite data. Linear gradients are applied to fill paths. It will generate a 256x1 image based on the settings.

| Field                  | Type              | Description                           |
|-----------------------|-------------------|--------------------------------|
| colors\[VLC_MAX_GRAD\]  | uint32_t          | Gradient color array                 |
| count                 | uint32_t          | Number of colors                       |
| stops\[VLC_MAX_GRAD\]   | uint32_t          | Color scale, 0 to 255               |
| matrix                | vg_lite_matrix_t  | Matrix structures for converting gradient color gradients   |
| image                 | vg_lite_buffer_t  | Image object structure representing the gradient of color. |

The maximum value of VLC_MAX_GRAD is 16, and the maximum value of VLC_GRADBUFFER_WIDTH is 256.

#### 3.6.3 Function {#363-函数}

##### 3.6.3.1 vg_lite_draw

- Description

    Perform hardware-accelerated 2D vector drawing operations.

    The size of the nested buffer is specified at the time of initialization. This size will be adjusted from kernel to the minimum alignment required for hardware. If you make the sequestered buffers smaller, It's a lot less than the distribution of memory. However, a path may be sent down to hardware several times, as the hardware will use the size of the embedded window provided to walk the target and therefore its performance may be reduced. It is good practice to set the size of an embedded buffer zone as the most common path size. For example, if all you're doing is rendering up to 24pt fonts, you can set the sequester buffer to 24x24.

- Parameters

    vg_lite_buffer_t \*target: Pointer to the vg_lite_buffer_t structure in the target buffer. All color formats in the vg_lite_buffer_format_t enumeration are valid target formats for the drawing function.

    vg_lite_path_t \*path: A pointer to the vg_lite_path_t structure, which contains the path data to be drawn. For details on the action code, see the section on the vg_lite_path_t structure in this document. [Vector path operation code](#354-矢量路径操作码) Part of the

    vg_lite_fill_t fill_rule: Specifies the enumeration value of vg_lite_fill_t for the path fill rule.

    vg_lite_matrix_t \*matrix: Pointer to the vg_lite_matrix_t structure, which defines the path's emulation transformation matrix. If the matrix is NULL, it is assumed to be a unit matrix. Note: vg_lite_draw does not support non-emulation transformation, so the perspective transformation matrix does not affect the path.

    vg_lite_blend_t blend: Selects a hardware-supported blend mode in the vg_lite_blend_t enumeration to be used for each pixel drawn. If blending is not required, set this value to VG_LITE_BLEND_NONE, i.e. 0.

    vg_lite_color_t color: The color to be used for each pixel in the path drawing.

##### 3.6.3.2 vg_lite_draw_gradient

- Description

    The function is used to fill paths with gradient colors according to specified fill rules. The specified paths will be converted according to the selected matrix and filled with gradient.

- Parameters

    vg_lite_buffer_t \*target: See vg_lite_draw.

    vg_lite_path_t \*path: See vg_lite_draw.

    vg_lite_fill_t fill_rule: See vg_lite_draw.

    vg_lite_matrix_t \*matrix: See vg_lite_draw.

    vg_lite_linear_gradient_t \*grad: Pointer to the vg_lite_linear_gradient_t structure, which contains the values used to fill the path.

    vg_lite_blend_t blend: See vg_lite_draw.

##### 3.6.3.3 vg_lite_draw_pattern

- Description

    This function fills a path with an image pattern. The path is converted according to the specified matrix and filled with the converted image pattern.

- Parameters

    vg_lite_buffer_t \*target: See vg_lite_draw.

    vg_lite_path_t \*path: See vg_lite_draw.

    vg_lite_fill_t fill_rule: See vg_lite_draw.

    vg_lite_matrix_t \*matrix0: Pointer to the vg_lite_matrix_t structure, which defines a 3x3 transform matrix of the path. If the matrix is NULL, it is assumed to be a unit matrix.

    vg_lite_buffer_t \*source: Pointer to the vg_lite_buffer_t structure that describes the source of the image mode.

    vg_lite_matrix_t \*matrix1: Points to a vg_lite_matrix_t structure, which defines the 3x3 transformation of the source pixel to the target pixel. If the matrix is NULL, it is assumed to be a unit matrix, which means that the source pixel will be copied directly to the 0,0 position of the target pixel.

    vg_lite_blend_t blend: See vg_lite_draw.

    vg_lite_pattern_mode_t pattern mode: Specifies the value of vg_lite_pattern_mode_t, which defines how to fill the areas outside the image pattern.

    vg_lite_color_t pattern_color: Specifies a 32bpp ARGB color (vg_lite_color_t) to be used for fills outside the image pattern area when pattern_mode is set to VG_LITE_PATTERN_COLOR.

    vg_lite_filter_t filter: Specifies the type of filter. All formats in the vg_lite_filter_t enumeration are valid formats for this function. A value of zero (0) indicates VG_LITE_FILTER_POINT.

#### 3.6.4 Linear gradient initialization and control functions {#364-线性渐变初始化和控制函数}

##### 3.6.4.1 vg_lite_init_grad

- Description

    This function sets the internal buffer of the initialized linear gradient object by default for rendering.

- Parameters

    vg_lite_linear_gradient_t \*grad: Pointer to the vg_lite_linear_gradient_t structure, which defines the gradient to be initialized. Use default value.

##### 3.6.4.2 vg_lite_set_grad

- Description

    This function is used to set the value of the member of the structure vg_lite_linear_gradient_t.

    Note: In case of incomplete or invalid input parameters, the following rules are used to set the default gradient color.

  1. If no valid stop points are specified (for example, due to an empty input array, out-of-range or out-of-order stops), implicitly define a 0 stop point with (R, G, B, α) color (0.0, 0&#92;.0, 0&#92;.0, 1&#92;.0) (opaque black) and a 1 stop point with color (1&#92;.0, 1&#92;.0, 1&#92;.0) (opaque white).
  1. If at least one valid breakpoint is specified, but no breakpoint with offset defined as zero is specified, an implicit breakpoint with offset 0 is added, colored the same as the first user-defined breakpoint.
  1. If at least one valid stop is specified, but no stop is defined with offset 1, an implicit stop is added with offset 1 and the same color as the last user-defined stop.

- Parameters

    vg_lite_linear_gradient_t \*grad: Points to the structure to be set for the vg_lite_linear_gradient_t.

    uint32_t count: The number of colors in the linear gradient. The maximum block count is defined by VLC_MAX_GRAD, which is 16.

    uint32_t \*colors: Specifies the color array for the gradient, in the ARGB8888 format, with Alpha at the highest.

    uint32_t \*stops: Pointer to the offset at which the gradient stops.

##### 3.6.4.3 vg_lite_update_grad

- Description

    This function is used to update or generate the value of an image object that will be rendered. The vg_lite_linear_gradient_t object has an image buffer used to render gradient patterns. This image buffer is created or updated with the corresponding gradient parameters.

- Parameters

    vg_lite_linear_gradient_t \*grad: Pointer to the vg_lite_linear_gradient_t structure, which contains the update value to be used for rendering the object.

##### 3.6.4.4 vg_lite_get_grad_matrix

- Description

    This function is used to get a pointer to the transform matrix of a gradient object, which allows an application to manipulate the matrix to facilitate the correct rendering of gradient paths.

- Parameters

    vg_lite_linear_gradient_t \*grad: Pointer to the vg_lite_linear_gradient_t structure containing the matrix to be retrieved.

##### 3.6.4.5 vg_lite_clear_grad

- Description

    The function is used to clear the value of a linear gradient object, freeing memory in the image buffer.

- Parameters

    vg_lite_linear_gradient_t \*grad: Points to the vg_lite_linear_gradient_t structure to be cleared.

## 4. Conditions of binding {#4-约束条件}

GPU drivers **Only supports one current context and one thread to issue commands to the GPU**.GPU Drivers **No support** Multiple concurrent contexts running in multiple threads/processes at the same time, because the GPU kernel driver does not support context switching. A GPU application can only use one context at a time to command GPU hardware. If a GPU application needs to switch context, it should call [vg_lite_close](#3213-vg_lite_close) The current context of the current thread is closed, and then the following can be called: [vg_lite_init](#3212-vg_lite_init) Initializes a new context in the current thread or in another thread/process.

## 5. Performance recommendations and best practices {#5-性能建议与最佳实践}

### 5.1 Cache vs Non-cache

When loading the vg_lite.ko module, the cached parameter configures whether cache is disabled (cache is enabled by default), whether the driver refreshes the CPU cache (D-cache and L2-cache) before submitting commands to the GPU hardware in cache mode, or whether the command buffer and display memory are set to non-cache when mapping to user state address space in non-cache mode. In general, cache mode has better performance, with the CPU writing to the command buffer and reading from the display memory faster.

Currently, refreshing the cache is done using the dcache.cipa command, which can only refresh one cache line at a time, 64Bytes, for larger buffers such as 1920x1080@ARGB32, which requires about 129600 cycles, most of which are uncommanded, and will cause some performance loss, while using the dcache.ciall command can refresh all cache, but may affect other processes so it is not used.

### 5.2 Memory usage {#52-内存使用}

The vg_lite.ko module loaded takes up about 130KB of memory, almost no more than the command buffer and display memory, and each memory allocated by vg_lite_hal_allocate_contiguous requires the corresponding page table resources and a 64B node in addition to the memory itself.

### 5.3 Drawing process {#53-绘制流程}

Using the VGLite API for operations

1. Call [vg_lite_init](#3212-vg_lite_init) Initialized GPU
1. If you need to use GPU memory, call [vg_lite_allocate](#3251-vg_lite_allocate) Allocation and mapping
1. Drawing with API
1. Call [vg_lite_finish](#3214-vg_lite_finish) or [vg_lite_flush](#3215-vg_lite_flush) Submit command for rendering, waiting for drawing to finish
1. Calls before the end of the process [vg_lite_close](#3213-vg_lite_close) Shutdown of GPU

## 6. Example {#6-示例}

The K230 SDK contains multiple GPU samples, the source code is located at `src/little/buildroot-ext/package/vg_lite/test/samples` Opening BR2_PACKAGE_VG_LITE_DEMOS in buildroot will build and add it to the generated system image (opened by default).

### 6.1 tiger

This is an example of drawing a tiger image, which will be generated in the current directory after running `tiger.png`。

![tiger.png](../../../../../../../docs/CanaanK230/part2/part3/images/tiger.png)

### 6.2 linearGrad

This is an example of a linear gradient image that will be generated in the current directory after running `linearGrad.png`。

![linearGrad.png](../../../../../../../docs/CanaanK230/part2/part3/images/linearGrad.png)

### 6.3 imgIndex

This is an example of a color search table that will be generated in the current directory when run. `imgIndex1.png`、`imgIndex2.png`、`imgIndex4.png` and `imgIndex8.png` Different numbers of color indices are used.

![imgIndex1.png](../../../../../../../docs/CanaanK230/part2/part3/images/imgIndex1.png)

![imgIndex2.png](../../../../../../../docs/CanaanK230/part2/part3/images/imgIndex2.png)

![imgIndex4.png](../../../../../../../docs/CanaanK230/part2/part3/images/imgIndex4.png)

![imgIndex8.png](../../../../../../../docs/CanaanK230/part2/part3/images/imgIndex8.png)

### 6.4 vglite_drm

This is an example of GPU + DRM display linkage,

Note: The video output driver is not supported by the **Not included** Initialization functionality, so you need to make sure that the screen is already in use before running, e.g. can run on big core `sample_vo.elf 3`。

### 6.5 vglite_cube

This is an example of a GPU + DRM display combination, drawing a constantly rotating square on the screen.

Note: The video output driver is not supported by the **Not included** Initialization functionality, so you need to make sure that the screen is already in use before running, e.g. can run on big core `sample_vo.elf 3`。
