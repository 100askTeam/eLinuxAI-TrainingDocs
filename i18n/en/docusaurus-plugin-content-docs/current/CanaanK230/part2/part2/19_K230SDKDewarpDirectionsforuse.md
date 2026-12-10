---
sidebar_position: 19
---

# K230 SDK dewarp guide

## 1. Dewarp calibration introduction {#1-dewarp-标定介绍}

The dewarp calibration process produces a YAML file containing the camera matrix and distortion coefficients, which the K230 SDK builds through to generate a remap file, which is placed in the big core root file system. `/bin` The directory is the directory where the VICAP is configured. `k_vicap_dev_attr` Structure of the `dw_enable` Set to 1 to enable Dewarp, VICAP will search under the current path `<sensor_name>-<width>x<height>.bin` (e.g. for IMX335 full resolution, i.e. `imx335-2592x1944.bin` Files as Dewarp profiles for distortion correction.

### 1.1 Capture images {#11-抓取图像}

1. Rotate the board on the same plane and take at least 20 pictures
2. Select at least 10 photos covering all angles and save them to a fixed directory, preferably with larger variations

![Examples of calibration images](../../../../../../../docs/CanaanK230/part2/part2/${images}/calibration.png)

The sample_vicap.elf program can be used to capture and convert the saved YUV file to ffmpeg. png/bmp For an image format that is easy to read by OpenCV, refer to the following command:

```
ffmpeg -f rawvideo -pixel_format nv12 -video_size 2592x1944 -i dev_00_chn_00_2592x1944_0000.yuv420sp 0.png
```



### 1.3 Dewarp mode introduction {#13-dewarp-模式介绍}

There are several modes of dewarp, two of which are described here, lens correction and split screen.

#### Lens correction {#镜头校正}

The lens correction is actually using the Brown-Conrady distortion model. Input parameters include u0, v0, fx and fy in the camera internal matrix, k1, k2, p1, p2, k3, k4, k5 and k6 in the distortion coefficients, and fovRatio, which can be calibrated by the previous step table, and the correction effect is as follows

![Correction effect](../../../../../../../docs/CanaanK230/part2/part2/${images}/ldc.png)

#### Split screen {#分屏}

Split screen mode does not require camera calibration.

Each of the slicer images in the following figure is corrected to a small rectangular split screen image. Each small split screen image is calculated in a similar way. After calculating each small image, the corresponding coordinate array of each small image needs to be assembled into the coordinate array of the larger image. For example, the coordinate calculation process for one of the small images is shown below. The input parameters include CenterOffsetRatio, CircleOffsetRatio, maxRadius, image width and image height, which are the size of each small output image, and the centerX and centerY of the input image. The outputX and outputY are the coordinates relative to the output miniature image.

![Split screen](../../../../../../../docs/CanaanK230/part2/part2/${images}/splitscreen.png)

### 1.2 Implementation of calibration procedures {#12-执行标定程序}

Create an xml file containing the path to the image, e.g. `imx335-2592x1944-0.xml` The image is saved in the folder "images".

```
<?xml version="1.0"?>
<opencv_storage>
<images>
images/imx335-2592x1944-0/0.png
...
</images>
</opencv_storage>
```



Edited by `run.bat` The last argument is the path to the XML file you just created, the -o argument is the path to the YAML file where you saved the output, and then execute `run.bat`

## 2. Dewarp in conjunction with VICAP module {#2-dewarp-与-vicap-模块配合使用}

VICAP controls distortion correction by loading the Dewarp profile, which is generated after the K230 SDK is compiled and placed in the `<K230 SDK> src/big/mpp/userapps/src/sensor/config` The first eight bytes of the dewarp profile file are the split screen parameters, and all the contents after that are mapping tables, and VICAP loads the current sensor based on the filename.

### Lens correction mode {#镜头校正模式}

Note: **Open Dewarp requires an additional vb pool and resize the device property buf_size to sensor output buffer size, for reference `sample_vicap.c` in `sample_vicap_vb_init` The vb pool is a database that contains the vb pool.**

The YAML file generated in the previous step needs to be placed in `<K230 SDK>/src/big/mpp/userapps/src/sensor/dewarp` Under the directory, compile the K230 SDK.

If you have already compiled the K230 SDK, you can run it without having to recompile it completely, by placing the YAML file. `make mpp-apps` If you need to image, you need to run it. `make build-image`。

### Split screen mode {#分屏模式}

A program for generating split-screen mode profiles is built into the K230 SDK, source code is available at `<K230 SDK>/src/big/mpp/userapps/src/sensor/dewarp/k230dwmapgen/exe/split_screen.c` The K230 SDK will be completed after the compilation. `<K230 SDK>/src/big/mpp/userapps/src/sensor/build` Create a new directory `k230dwmapgen-splitscreen` The program runs and prints the configuration file through standard output, which can be redirected to the file if needed. This program is defaulted to 1280x720 camera configuration split screen, if you need to modify parameters you can modify its source code `CreateUpdateWarpPolarMap` Parameters of the function, recompilation and execution.