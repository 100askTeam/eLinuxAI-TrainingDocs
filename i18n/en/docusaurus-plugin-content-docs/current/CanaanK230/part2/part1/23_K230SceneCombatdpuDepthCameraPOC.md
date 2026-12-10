---
sidebar_position: 23
---

# K230 DPU depth camera proof of concept

## 1.K230 dpu depth camera {#1k230-dpu深度相机}

The K230 device is simulated into a depth camera, the internal dpu module processes depth map real-time transfer to PC computer, support multiple data transfer formats, support multiple K230 devices, supportstream/snapThe video streams are recorded at 720p@10fps.

### 1.1 Hardware environment {#11-硬件环境}

- K230-USIP-LP3-EVB-V1.0/K230-USIP-LP3-EVB-V1.1/CanMV-k230-V1.0/CanMV-k230-V1.1 :: 1
- The sensor module is one
- Windows PC Software
- Two typeC cables

## 2. Overview {#2概述}

dpu depth camera POC supports the following functions:

- PC supports multiple image capture formats: color map, depth map, scatter map, infrared map, etc.
- Supportstream/snapCapture mode: Capture a real-time data stream or a frame image.
- PC side can connect multiple k230 devices, support multiple k230 device image capture simultaneously.
- Transmission performance: stream mode per k320 device performance up to 720p @ 10fps.
- Frame rate control: Set the number of frames per second transmitted.

## 3. Use instructions {#3使用说明}

1. Compile flash image: compile commands as follows `make CONF=k230_evb_dpu_depth_camera_defconfig` The image is generated in the `output/k230_evb_dpu_depth_camera_defconfig/images/sysimage-sdcard.img` Flash the image, and automatically run the dpu depth camera program after launch.
2. Update the k230 device uvc driver to “WinUSB” driver on PC: refer to the next chapter.
3. PC-side execution: first willk230_sdk/src/common/cdk/user/thirdparty/windows_uvc/lib_uvc/bin/x64/releaseDownload the directory file to PC, and then execute the folder run.bat file, can be modified by modifying the content of batch file, to perform different functions. run.bat file uses test_uvc.exe command to perform different functions, test_uvc.exe execute the command as follows

```
Usage: grab stream frame Usage: %s -s 0 -m 0 -f ./bin/0702/H1280W720.bin -t 0 -a 19 -b 20 -n "0701".
       snap frame  Usage: %s -s 1 -m 1 -f ./bin/0702/H1280W720.bin -t 0.
       transfer file Usage: % s -m 2 -i ./bin/H1280W720_conf.bin -o /sharefs/H1280W720_conf.bin.
          -s <local filepathname>: save frame data to local file
          -m <work mode>: work mode. 0:grab data,  1:snap data, 2:tranfer file
          -i <local filepathname>: transfer local filename.
          -o <remote filepathname>: k230 receive filename.
          -f <ref/cfg filepathname>: k230 update ref/cfg file.
          -t <dpu image mode>: dpu image mode.
          -r <fps>: set fps.
          -a <sensor type0>:sensor type0,default is 20,see vicap doc.
          -b <sensor type1>:sensor type1,default is 19,see vicap doc.
          -n <init serialnumber>:init seialnumber,default is 0701.
          -d <gdma rotate>:0: Rotate 0, 1: Rotate 90, 2: Rotate 180, 3:Rotate 270. evb Rotate 90 and canmv Rotate 270.
```

## 4. Update drivers {#4更新驱动}

setk230_sdk/src/common/cdk/user/thirdparty/windows_uvc/lib_uvc/bin/x64/releaseAfter downloading the directory file to your PC, please update the uvc driver under Windows before running the batch script.

- Make sure the k230 little core boots properly and emulate it as a usb device. Connect the k230 otg port to the computer's usb port with a typeC cable.
- Double-click the zadig-2.8.exe software in the release directory, open it and click on the menu bar: Options-&#62;List All Devices, select the item. ![dpu](../../../../../../../docs/CanaanK230/part2/part1/${images}/uvc_1.png) ![dpu](../../../../../../../docs/CanaanK230/part2/part1/${images}/uvc_2.png)
- Select the K230 uvc device from the drop-down list, named "UVC Camera (interface 0)". ![dpu](../../../../../../../docs/CanaanK230/part2/part1/${images}/uvc_3.png)
- If the Windows driver for the device has not been updated, Windows will install the "usbvideo" driver by default, which you need to replace with the "WinUSB" driver. Click the "Replace Driver" button to replace the driver. ![dpu](../../../../../../../docs/CanaanK230/part2/part1/${images}/uvc_4.png) ![dpu](../../../../../../../docs/CanaanK230/part2/part1/${images}/uvc_5.png) ![dpu](../../../../../../../docs/CanaanK230/part2/part1/${images}/uvc_6.png)
- As shown in the picture above, the "WinUSB" driver has been successfully installed. Then select the K230 uvc device named "UVC Camera (interface 0)" from the drop-down list, and the current installed driver will be displayed as "WinUSB". ![dpu](../../../../../../../docs/CanaanK230/part2/part1/${images}/uvc_7.png)

## 5. Function Demonstration {#5功能演示}

- Get k230 device depth map and color map Modify run.bat to the following command, replace H1280W720.bin with the file that matches the sensor module../dataReal-time depth map and color map images are generated under the folder.

  ```
  test_uvc.exe -m 0 -s 1 -a 36 -b 35 -f "./bin/canmv/05/H1280W720.bin" -t 0 -n "2405-05"
  ```

- To capture a depth map and color map of the k230 device every second, please replace H1280W720.bin with the file that matches the sensor module../dataDepth map and color map images are generated every second under the folder.

  ```
  test_uvc.exe -m 1 -s 1 -a 36 -b 35 -f "./bin/canmv/05/H1280W720.bin" -t 0 -n "2405-05"
  ```

- Frame rate control, set to transmit 2 frames per second.

  ```
  test_uvc.exe -m 1 -s 1 -a 36 -b 35 -f "./bin/canmv/05/H1280W720.bin" -t 0 -n "2405-05" -r 2
  ```
