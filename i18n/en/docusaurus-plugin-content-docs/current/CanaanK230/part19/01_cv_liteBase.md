---
sidebar_position: 1
boards: [CanMV_V3]
---
# The cv_lite module

## Overview {#概述}

cv_lite is a lightweight image processing module for specific tasks, implemented in the background based on OpenCV, providing accelerated versions of some common tasks as an openmv extension. `image` It is important to note that it is not a complete OpenCV library, only providing accelerated versions of some tasks.

For common data formats in the cv_lite module, here are some instructions:

- **Input data format**：`ulab.numpy.ndarray` Type, generally adopted `image.to_numpy_ref()` Access.
- **ndarray Returns to image instance** General use: `img = image.Image(image_width, image_height, image.GRAYSCALE, alloc=image.ALLOC_REF, data=np_data)` Implemented, the image type and dataset must match.
- **Zero copy** The above two operations do not reallocate memory, they use the same physical memory, and therefore take less time.
- **Mixed use with openmv**:rgb888 for data to be compared with openmv `image` Modules are mixed and available `to_rgb565()` Convert it before using.

## cv_lite Introduction {#cv_lite-介绍}

In the previous image processing cases, the processing process was based on the openmv port implementation, and you can find that some cases are not very fast.

To this end, CanMV K230 officially introduces the concept of cv_lite for certain specific scenarios: to achieve a light image processing module based on OpenCV at the bottom of certain tasks, providing an accelerated version of a common task as an openmv `image` Method supplementation in the module.

## Principle {#原理}

The core idea of cv_lite is: **Using the OpenCV C/C++ Implements partial replacement of MicroPython layer processing logic and efficient data transfer between openmv image object and ulab.numpy array through zero copy memory sharing** The OpenCV 3.0 is a new version of the OpenCV 2.0, which is a re-engineered version of the OpenCV 1.0, which was released in 2006.

### Algorithmic layer: efficient implementation based on OpenCV {#算法层基于-opencv-的高效实现}

OpenMV `image` The module stores images in RGB565 format by default, which is the default. `find_blobs`、`find_circles`、`find_rectangles`、`find_edges` When called in the MicroPython environment, additional costs are introduced. cv_lite is achieved with a long-term optimization (to quantification, SIMD, etc.) of OpenCV directly at the bottom:

- `find_blobs`: based on Connected Components;
- `find_circles`: Based on Hough Circles;
- `find_rectangles`: Fitting to polygons based on contour extraction;
- `find_edges`: Canny/Sobel-based edge detection;
- Reuse OpenCV equivalents for morphology operations, filtering, white balance, histogram statistics, and more.

Thus, on the same task, cv_lite usually achieves higher frame rates (see "Speed Comparison" below).

### Data layer: RGB888 + ulab.numpy Zero copy {#数据层rgb888--ulabnumpy-零拷贝}

The interface of the cv_lite `ulab.numpy.ndarray`(RGB888) as input and output instead of the openmv native RGB565 `image` objects, sharing the same physical memory through zero copy:

- **image → ndarray**：`image.to_numpy_ref()` Returns an ndarray referenced by the sensor buffer, without duplicating pixel data;
- **ndarray → image**：`image.Image(w, h, image.GRAYSCALE, alloc=image.ALLOC_REF, data=np_data)` It `ALLOC_REF` The method directly refers to ndarray memory to construct the image object, which is also not duplicated.

This avoids the cost of format conversion between RGB565 and RGB888, and the memory copying of big data, so that the data always shares the same memory over the entire "acquire → cv_lite process → display/draw" link, with low time consuming.

### Collaboration layer: collaboration with openmv division of work {#协作层与-openmv-分工配合}

cv_lite is not a complete OpenCV library, only provides accelerated versions of some common tasks as openmv `image` Module supplementation. In practical use, it is usually combined as follows:

- Image capture and display still using openmv `sensor` / `Display` Interfaces;
- cv_lite: input pass `to_numpy_ref()` Obtained and processed by `ALLOC_REF` Repackage image;
- If you need to pass the RGB888 output after cv_lite to an openmv method that only supports RGB565, call `to_rgb565()` Conversion.

By dividing work into "openmv for display capture, cv_lite for accelerated processing", the convenience of the openmv ecosystem is retained while OpenCV-level performance is achieved on critical tasks.

## Speed comparison {#速度对比}

The frame rate is compared with openmv processing RGB565 color map and cv_lite processing RGB888 color map, and the frame rate is compared as shown in the table below. The frame rate below is measured only when processing a fixed scene, the actual frame rate will be affected by the complexity of the scene (such as the number of circles, etc.), please refer to the actual measurement of the specific scene.

| Mandate | Input resolution | cv_lite Processing frame rate (fps) | OpenMV Processing Frame Rate (fps) |
| --- | --- | --- | --- |
| Grayscale chart find_blobs | 480x640 | 90 | 57 |
| Color chart find_blobs | 480x640 | 80 | 44 |
| Grayscale chart find_circles | 480x640 | 24 | 1.2 |
| Find_circles | 480x640 | 24 | 1.2 |
| Grayscale chart find_rectangles | 480x640 | 40 | 8 |
| Colourchart find_rectangles | 480x640 | 38 | 4.6 |
| Grayscale chart find_edges | 480x640 | 57 | 11 |
| Find_edges | 480x640 | 53 | Supports grayscale maps only |
| Grayscale binarization | 480x640 | 90 | 90 |
| Color graph binarization | 480x640 | 90 | 40 |
| Color graph mean filter | 480x640 | 26 | 19 |
| Color Tugao filter | 480x640 | 12 | 4 |

In addition to the above examples, cv_lite also adds an interface for software-processed morphological operations, white balance, exposure adjustment and histogram statistics on RGB888 images:

| Mandate | Input resolution | cv_lite Processing frame rate (fps) |
| --- | --- | --- |
| Corrosion | 480x640 | 90 |
| Inflation | 480x640 | 32 |
| Open operation | 480x640 | 31 |
| Closed-operation calculus | 480x640 | 32 |
| Morphological gradient | 480x640 | 12 |
| Top hat transform | 480x640 | 12 |
| Black hat transform | 480x640 | 12 |
| Grayscale World White Balance | 480x640 | 47 |
| White Patch White Balance | 480x640 | 22 |
| Exposure adjustment | 480x640 | 65 |
| RGB888 Image Histogram Statistics | 480x640 | 77 |

## Contents of this chapter {#本章内容}

This chapter will cover some common use cases of cv_lite, and subsequent sections will be organized as follows:

- Circle detection find_circles
- Edge detection find_edges
- Rectangle detection find_rectangles
- Find_blobs : Find Blobs
- Rectangle corner detection
- PnP range measurement based on color blocks
- PnP distance measurement based on corner points
