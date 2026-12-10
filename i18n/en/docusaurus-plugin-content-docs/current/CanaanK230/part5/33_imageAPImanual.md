---
sidebar_position: 33
---
# 3.9 image processing API

Transplantation `openmv` and `openmv` Same function, please refer for details [Official documents](https://docs.openmv.io/library/omv.image.html). The following sections cover differences from the official API and newly added APIs.

## 1. Class `Image` {#1-类-image}

Image objects are the basic objects for machine vision operations. image supports creation from Micropython gc, mmz, heap, vb areas, and REF is for generating images directly in reference object memory. Unused image objects are automatically released when gc retrieve is executed, or the user can manually release them, at which time the requested image memory is immediately returned to the system.

Image supported formats:

- BINARY
- GRAYSCALE
- RGB565
- BAYER
- YUV422
- JPEG
- PNG
- ARGB8888 (new format)
- RGB888 (new format)
- RGBP888 (new format)
- YUV420 (new format)

Image supported allocation regions:

- ALLOC_MPGC: Micropython-managed memory
- ALLOC_HEAP: System heap memory
- ALLOC_MMZ: Multimedia memory
- ALLOC_VB: Video buffer
- ALLOC_REF: No memory allocated, use reference object memory

### 1.1 Constructive functions {#11-构造函数}

```
class image.Image(path, alloc=ALLOC_MMZ, cache=True, phyaddr=0, virtaddr=0, poolid=0, data=None)
```



Create an image object from a file in the path, supportedbmp/pgm/ppm/jpg/jpegFormat image files.

```
class image.Image(w, h, format, alloc=ALLOC_MMZ, cache=True, phyaddr=0, virtaddr=0, poolid=0, data=None)
```



Creates an image object with a specified size format.

- w: Image width
- h: Image height
- format: image format
- alloc: memory location for image creation, optional parameter, default ALLOC_MMZ
- cache: Enables memory cache, optional parameter, default True
- phyaddr: Physical memory address of image data, valid only for VB region
- virtaddr: Virtual memory address for image data, created only in the VB area
- poolid: VB poolid, valid only for VB region, optional parameter
- data: reference object, used to initialize image data, optional parameter

Examples:

```
# Create an ARGB8888 640*480 image in the MMZ region:
img = image.Image(640,480,image.ARGB8888)
# Create a YUV420 640*480 image in the VB area:
img = image.Image(640,480,image.YUV420,alloc=image.ALLOC_VB,phyaddr=xxx,virtaddr=xxx,poolid=xxx)
# Using REF to create an RGB888 640*480 image:
img = image.Image(640,480,image.RGB888,alloc=image.ALLOC_REF,data=buffer_obj)
img = image.Image(640,480,image.RGB888,alloc=image.ALLOC_REF,data=ulab_obj)
# Free up image memory instantly
del img
gc.collect()
```



### 1.2 Functions {#12-函数}

#### 1.2.1 New functions {#121-新增函数}

##### 1.2.2 `phyaddr`

```
image.phyaddr()
```



Gets the physical memory address of the image data.

##### 1.2.3 `virtaddr`

```
image.virtaddr()
```



Gets the virtual memory address for image data.

##### 1.3.4 `poolid`

```
image.poolid()
```



The VB poolid for the image data.

##### 1.2.5 `to_rgb888`

```
image.to_rgb888(x_scale=1.0[, y_scale=1.0[, roi=None[, rgb_channel=-1[, alpha=256[, color_palette=None[, alpha_palette=None[, hint=0[, alloc=ALLOC_MMZ, cache=True, phyaddr=0, virtaddr=0, poolid=0]]]]]]]])
```



Converts the image format to RGB888, returning a new image object. In addition to native supported formats, additional ones are added. `RGB888` Format supported, other formats not supported.

##### 1.2.6 `copy_from`

```
image.copy_from(src_img)
```



Copy the src_img to the image.

##### 1.2.7 `copy_to`

```
image.copy_to(dst_img)
```



Copy the image to dst_img.

##### 1.2.8 `to_numpy_ref`

```
image.to_numpy_ref()
```



The image class is converted to a numpy class, and after conversion, numpy and image point to the same block of data, and image cannot be deleted until numpy is used, format support `GRAYSCALE`、`RGB565`、`ARGB8888`、`RGB888`、`RGBP888`。

##### 1.2.9 `draw_string_advanced`

```
image.draw_string_advanced(x,y,char_size,str,[color, font])
```



`draw_string` The upgraded version of the system supports Chinese display and users can access it through the `font` Custom font files

#### 1.3 Differing functions {#13-差异函数}

##### 1.3.1 Image Transformation API {#131-图像变换api}

- `to_bitmap`
- `to_grayscale`
- `to_rgb565`
- `to_rainbow`
- `to_ironbow`
- `to_jpeg`
- `to_png`
- `copy`
- `crop`
- `scale`

API above. `crop` If the parameter is invalid, the newly added allocation method parameter always returns a new image object, the image object's allocation parameter references the constructor function.

`compress` and `compressed` Adding a new allocation parameter always returns a new image object. `compress_for_ide` and `compressed_for_ide` Adding a new allocation parameter always returns a new image object.

Additional to the native support formats `RGB888` Format supported, other formats not supported.

##### 1.3.2 Graphics API {#132-画图api}

Additional to the native support formats `ARGB8888`、`RGB888` Format supported, other formats not supported.

##### 1.3.3 BINARY API

`binary` Adding a new distribution method parameter, valid only when copy=True.

##### 1.3.4 POOL API

`mean_pooled` and `midpoint_pooled` New distribution method parameters added.

#### 1.4 Other image algorithm APIs {#14-其它图像算法api}

Only supports native formats, `RGB888` The format needs to be converted before it can be used.