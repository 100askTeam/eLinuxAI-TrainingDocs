---
sidebar_position: 22
---

# K230 ISP Tuning Tool user guide

## 1. Modular software architecture {#1-模块软件架构}

![arch](../../../../../../../docs/CanaanK230/part2/part2/${images}/28a799580bb5670cb8d29dc709a4dcc6.png)

Figure 1-1

## 2. Connecting and enabling the Tuning Tool {#2-tuning-tool的连接及启用}

### 2.1 Tool access path {#21-工具获取路径}

| **File name**                                       | **Storage location**                                                 | **Function**                        |
| ------------------------------------------------ | ------------------------------------------------------------ | ------------------------------- |
| PC tuning-tool software package (K230 ISP Tuning Tool.exe) | Source Packages for relaesek230_sdk/tools/tuning-tool-client/K230_ISP_Tuning_Tool_20240129.7z | PC-side tools for image dump, ISP debugging, etc. |
| t_server_c-6.1.0                                 | /mnt/filesystem                                           | tuning server executable         |
| sample_sys_init.elf                              | Big Core File System /sdcard/app                                     | Big Core Server                      |

### 2.2 Startup process {#22-启动流程}

1. Board-side little core configuration IP
2. The little core waits for sharefs to start, then starts sample_sys_init.elf on the big core and runs it `/sharefs/app/sample_sys_init.elf` That's it.
3. The little core starts the tuning server and runs. `/mnt/t_server_c-6.1.0`, with additional parameters to be added as practical, using `-?` Parameters View Help
4. Start the tuning tool on the PC and connect the K230.

## 3. Tuning Tool Interface Introduction {#3-tuning-tool界面介绍}

![Graphical user interface, text, application, email Description generated automatically](../../../../../../../docs/CanaanK230/part2/part2/${images}/011.png)

Figure 3-1

The basic operation UI of the tuning tool is shown in Figure 3-1.

(1) Menu operation area: file operation, window management, etc.

(2) Toolbar area: supports key functions operation

| Button                                                         | Description                                         |
| ------------------------------------------------------------ | -------------------------------------------- |
| ![Graphical User Interface,Text,Application,Email Description is automatically generated](https://www.kendryte.com/k230/zh/dev/_images/111.png) | Export settings to a file                             |
| ![Graphical User Interface,Text,Application,Email Description is automatically generated](https://www.kendryte.com/k230/zh/dev/_images/121.png) | Import settings from a file                               |
| ![Graphical User Interface,Text,Application,Email Description is automatically generated](https://www.kendryte.com/k230/zh/dev/_images/101.png) | Shoot an image or video                               |
| ![Graphical User Interface,Text,Application,Email Description is automatically generated](https://www.kendryte.com/k230/zh/dev/_images/131.png) | Send local raw images or videos to debugging servers for ISP processing |
| ![Graphical User Interface,Text,Application,Email Description is automatically generated](https://www.kendryte.com/k230/zh/dev/_images/091.png) | Video Preview                                     |
| ![Graphical User Interface,Text,Application,Email Description is automatically generated](https://www.kendryte.com/k230/zh/dev/_images/141.png) | Configuration register                                   |
| ![Graphical User Interface,Text,Application,Email Description is automatically generated](https://www.kendryte.com/k230/zh/dev/_images/021.png) | Configure Connection to Debugging Server                           |
| ![Graphical User Interface,Text,Application,Email Description is automatically generated](https://www.kendryte.com/k230/zh/dev/_images/151.png) | Modifying preferences                                   |
| ![Graphical User Interface,Text,Application,Email Description is automatically generated](https://www.kendryte.com/k230/zh/dev/_images/191.png) | Adjust multiple parameters in one batch                     |
| ![Graphical User Interface,Text,Application,Email Description is automatically generated](https://www.kendryte.com/k230/zh/dev/_images/161.png) | Provide access to additional components                         |

(3) Engineering management area: select and manage different projects

(4) Functional area: switching the UI for ISP modules

(5) Debugging area: parameters used to debug a module

(6) Reflection area: logs for printing part parameters sent and received

### 3.1 Connecting the board tuning-server {#31-连接板端tuning-server}

#### 3.1.1 Connecting to the board using HTTP tuning-server {#311-使用http方式连接板端tuning-server}

SDK supports HTTP connection by default, click the Configuration Connection Debugging Server button in the toolbar![Graphical user interface, text, application description generated automatically](https://www.kendryte.com/k230/zh/dev/_images/021.png) Figure 3-2 will pop up.

![Graphical user interface, text, application, email Description generated automatically](../../../../../../../docs/CanaanK230/part2/part2/${images}/031.png)

Figure 3-2

Choose HTTP mode, ensure that the PC and board connected network is in the same network segment, enter the IP of the board in the "Host" input box, enter the fixed port 34567 in the "Port" input box, click the "OK" button after configuration is completed, if the board tuning-server has started, the connection will be automatically completed. Any switching of the module of the ④ area in Figure 3-1, you will see the function of the tuning-server end print.

### 3.2 Creating/Selecting Projects {#32-创建选择工程}

If the project that needs to be debugged is already in the ③ area of Figure 3-1, click on the project to start ISP debugging. If the project that needs to be debugged has not been created yet, it must be created first.

#### 3.2.1 Creating a debugging project {#321-创建调试工程}

As shown in Figure 3-3, click File-&#62;New-&#62;Project..., and the project creation wizard window pops up, as shown in Figure 3-4. ![Graphical user interface, text, application, email Description generated automatically](../../../../../../../docs/CanaanK230/part2/part2/${images}/New_Project_01.png)

Figure 3-3

![Graphical user interface, text, application, email Description generated automatically](../../../../../../../docs/CanaanK230/part2/part2/${images}/New_Project_02.png)

Figure 3-4

Click on the "ISP" directory, display "ISP Project Wizard", click on "ISP Project Wizard", then click on the "Next" button, and the creation project window pops up, as shown in Figure 3-5. ![Graphical user interface, text, application, email Description generated automatically](../../../../../../../docs/CanaanK230/part2/part2/${images}/061.png)

Figure 3-5

Enter the project name and specify the project address, click the "Finish" button to complete the project creation, the project will be displayed in the area ③ in Figure 3-1. Click the project to start ISP debugging.

### 3.3 Online Debugging Interface and Function Description {#33-在线调试界面及功能描述}

This section only briefly introduces some of the main functions of the tuning tool interface debugging module, specific debugging strategies and steps are described in detail in the image optimization documentation.

The ISP function module is shown in Figure 3-6.

![Graphical user interface, text, application, email Description generated automatically](../../../../../../../docs/CanaanK230/part2/part2/${images}/071.png)

Figure 3-6

#### 3.3.1 Bypass Settings

Enabling control of all ISP function modules.

#### 3.3.2 Auto Focus Control (Focus Control)

Focus control debugging module.

When Auto Mode View is selected, the interface list displays Auto Focus Control; when Manual Mode View is selected, the interface list displays Focus Control.

#### 3.3.3 Auto Exposure Control (Exposure Control)

Exposure control debugging module.

When Auto Mode View is selected, the interface list displays Auto Exposure Control; when Manual Mode View is selected, the interface list displays Exposure Control.

Auto exposure control parameters, control of image brightness and convergence rate when adjusting AE, etc.

Supports setting ROI window. To enable ROI mode, you need to select FIX mode in semMode and enable AE to enable ROI mode.

#### 3.3.4 Auto White Balance (White Balance)

White balance control debugging module.

When Auto Mode View is selected, the interface list displays Auto White Balance; when Manual Mode View is selected, the interface list displays White Balance.

#### 3.3.5 Exposure Statics

Not supported yet.

#### 3.3.6 Auto Focus Measurement

Not supported yet.

#### 3.3.7 High Dynamic Range

Multiple exposure wide dynamic range, adjustable exposure ratio between exposures, fusion range.

#### 3.3.8 Compand

Data stretching and compressing modules, with action curves.

#### 3.3.9 Black Level Subtraction

Black level correction is provided in connection with the sensor, and can be set for four channels: R, Gr, Gb, B.

#### 3.3.10 RGB Infrared Radiation

Not supported yet.

#### 3.3.11 Lens Shading Correction

Lens shadow correction is provided, with calibration factors generated by calibration tools.

#### 3.3.12 Digital Gain

Use to control and size the ISP Digital Gain capability.

#### 3.3.13 Wide Dynamic Range

Provides adjustments to the overall and local contrast of the image.

#### 3.3.14 Green Equilibrate

The unbalance of the Gr and Gb channels is calibrated, and different green balance intensities can be set.

#### 3.3.15 Defect Pixel Cluster Correction

Provides pixel bad spot detection and calibration functionality, with the option set to set different calibration methods.

#### 3.3.16 DeNoising Prefilter

Bilateral filter noise reduction module.

#### 3.3.17 3D Noise Reduction

The intensity of image noise reduction is adjusted by adjusting the parameter configuration.

#### 3.3.18 Demosaic

It converts raw Bayer format images to RGB by interpolation, and provides de-molding, de-purple border, sharpening and noise reduction processing.

The module also contains a CAC submodule for calibration of chromatic aberrations introduced primarily by the lens, and calibration parameters generated by the calibration tool.

#### 3.3.19 Color Correction Matrix

Color reduction matrix. Calibration of color deviations is done by adjusting the 3x3 CCM matrix and the offset.

#### 3.3.20 Gamma Correction

Support for customer-defined gamma, under which the gamma index can be changed.

#### 3.3.21 Edge Enhance

Used to enhance image clarity. By setting the appropriate parameters, image clarity can be enhanced while noise gain is suppressed.

The module also contains the CA and DCI submodules.

CA module is used to adjust the saturation of the image. According to the image brightness or the original saturation change, adjust the saturation, achieve the purpose of locally adjust the saturation, make the bright areas of the color more vivid and eliminate the color noise in dark areas or low saturation areas.

The DCI module enables dynamic contrast adjustment of the image.

#### 3.3.22 Color Processing

Color processing module, which adjusts the contrast, brightness, saturation and hue of an image, setting different color preferences or styles.

### 3.4 Shooting images {#34-拍摄图像}

#### 3.4.1 Setting image format and size {#341-设置图像格式和大小}

Click the Preview button in the toolbar![Graphical user interface, text, application description generated automatically](https://www.kendryte.com/k230/zh/dev/_images/091.png) Figure 3-7 will pop up.

![Graphical user interface, text, application, email Description generated automatically](../../../../../../../docs/CanaanK230/part2/part2/${images}/081.png)

Figure 3-7

In the Output Format field, select the image format to be captured: If you want to capture a YUV image, which currently only supports 8bit yuvNV12 format data, select "YUV420 Semi_Planar"; If you want to capture raw data images, select the appropriate bitwidth option depending on the raw data bitwidth of the ISP access.

As shown in Figure 3-8, the correct image size is set in the Output Size column. ![Graphical user interface, text, application, email Description generated automatically](../../../../../../../docs/CanaanK230/part2/part2/${images}/171.png)

Figure 3-8

Click the "OK" button to complete the settings.

#### 3.4.2 Acquisition of images {#342-采集图像}

Click the shoot button in the toolbar![Graphical user interface, text, application description generated automatically](https://www.kendryte.com/k230/zh/dev/_images/101.png) Figure 3-9 will pop up.

![Graphical user interface, text, application, email Description generated automatically](../../../../../../../docs/CanaanK230/part2/part2/${images}/181.png)

Figure 3-9

The image file is saved in the Save Path field. If you are taking a single frame image, click the Capture button directly; if you are taking a multiframe image, set the number of frames to be captured in the Snapshot Num option and set the Output as One File option (checked or unchecked) according to the number of files you want to output. After completing the above configuration, click the Capture button to start shooting.

### 3.5 Importing and exporting parameters {#35-参数的导入与导出}

#### 3.5.1 Parameter import {#351-参数导入}

The tool default supports import parameter files are standard xml and json format, divided into calibration parameters and tuning parameters two parts, support PC local import.

Click the Import button in the toolbar![Graphical user interface, text, application description generated automatically](https://www.kendryte.com/k230/zh/dev/_images/121.png) Figure 3-10 will pop up.

![Graphical user interface, text, application, email Description generated automatically](../../../../../../../docs/CanaanK230/part2/part2/${images}/import.png)

Figure 3-10

In the window shown in Figure 3-10, select the xml or json parameter file to be imported and click the "Open" button to start importing.

#### 3.5.2 Parameter export {#352-参数导出}

The default export method of the tool is to summarize the online debugging parameters in a json file.

Click the Export button in the toolbar![Graphical user interface, text, application description generated automatically](https://www.kendryte.com/k230/zh/dev/_images/111.png) Figure 3-11 will pop up.

![Graphical user interface, text, application, email Description generated automatically](../../../../../../../docs/CanaanK230/part2/part2/${images}/export.png)

Figure 3-11

In the window shown in Figure 3-11, select the json parameter file to be exported and click the "Save" button to start the export.