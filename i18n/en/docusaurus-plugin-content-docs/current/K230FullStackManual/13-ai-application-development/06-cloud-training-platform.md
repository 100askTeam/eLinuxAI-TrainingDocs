---
sidebar_position: 6
title: "Use the cloud model training platform"
description: "K230 AI - Using Cloud Model Training Platform"
toc_max_heading_level: 3
---

# Use the cloud model training platform

> Adapted from the K230 Development Manual, version 1.0 (November 30, 2024). The text, tables, sample code, and figures come from the original manual.

## Cloud Training Platform {#云训练平台简介}

Canaan Developer Community (https://developer.canaan-creative.com/The model training module is designed to simplify the development process, and to provide a more efficient and effective approach to the development of the model. Develop an efficient open training platform. Users can focus more on the implementation of visual scenarios, and complete the entire process from data markup to deployment packages faster, on a development board with the latest generation SOC product K230 in the Canaan Kendryte® AIoT chip series. The platform now supports both image classification and image detection tasks.

![K230 Embedded AI Full Stack Development Guide - 293](../../../../../../docs/K230FullStackManual/images/image-293.png)

The model training platform connects users and board developers, through the creation of projects to manage the AI landing process under specific scenarios, import data after the user needs to create tasks and configure training parameters, and then one-click start training, after training is completed to get deployment resource pack. Deployment resource pack can be combined with K230 SDK, complete the subsequent development board development work, realize model deployment.

Please go to the homepage [Community Model Training Platform](https://developer.canaan-creative.com/model/training) Account registration is completed and the user logs into the system to access the model training interface.

![K230 Embedded AI Full Stack Development Guide - 294](../../../../../../docs/K230FullStackManual/images/image-294.png)

## Implement image classification tasks {#实现图像分类任务}

1.  **Creating a Dataset**

Click on the Dataset option and click on the Create Dataset button.![K230 Embedded AI Full Stack Development Guide - 295](../../../../../../docs/K230FullStackManual/images/image-295.png)

Select the annotation type, click on &quot; Image Classification &quot; and fill in the dataset name, which can be customised here.

![K230 Embedded AI Full Stack Development Guide - 296](../../../../../../docs/K230FullStackManual/images/image-296.png)

Click the "Configure" button to enter the dataset configuration interface.

![K230 Embedded AI Full Stack Development Guide - 297](../../../../../../docs/K230FullStackManual/images/image-297.png)

The data set can then be configured, **Recommended upload dataset zip package** The way.

![K230 Embedded AI Full Stack Development Guide - 298](../../../../../../docs/K230FullStackManual/images/image-298.png)

Click on "Zip format description" to learn how to prepare the dataset

![K230 Embedded AI Full Stack Development Guide - 299](../../../../../../docs/K230FullStackManual/images/image-299.png)

If you are not sure about the format of the dataset zip, you can visit the Caran d &apos; Ache Developer Community Download Centre: [https://developer.canaan-creative.com/resource](https://developer.canaan-creative.com/resource) Select the corresponding dataset zip sample to download.

![K230 Embedded AI Full Stack Development Guide - 300](../../../../../../docs/K230FullStackManual/images/image-300.png)

Here, I use the example of a vegetable classification dataset zip package uploaded to the Cloud Training Platform.

![K230 Embedded AI Full Stack Development Guide - 301](../../../../../../docs/K230FullStackManual/images/image-301.png)

1.  **Create training tasks**

Click the "Training" button

![K230 Embedded AI Full Stack Development Guide - 302](../../../../../../docs/K230FullStackManual/images/image-302.png)

Fill in any task name, select K230, nncase version 2.9.0, set the number and volume of an iterative number, set the learning rate, and click to confirm.

![K230 Embedded AI Full Stack Development Guide - 303](../../../../../../docs/K230FullStackManual/images/image-303.png)

When the cloud server training resources are available, the task enters the training phase. Click Training Record and select Details as shown in the following figure:

![K230 Embedded AI Full Stack Development Guide - 304](../../../../../../docs/K230FullStackManual/images/image-304.png)

The training status of the mission can be viewed as shown in the figure below:

![K230 Embedded AI Full Stack Development Guide - 305](../../../../../../docs/K230FullStackManual/images/image-305.png)

After the training, you can download the deployment package, which will be sent to your registered email address. Of course, you can also click on the “Training Record” option and click on “Download Material” to download the deployment resource package.

![K230 Embedded AI Full Stack Development Guide - 306](../../../../../../docs/K230FullStackManual/images/image-306.png)

After unzipping the deployment package, the contents are as follows:

![K230 Embedded AI Full Stack Development Guide - 307](../../../../../../docs/K230FullStackManual/images/image-307.png)

Table of contents:

```text
|-cls_result # This directory contains the correct example images of the category|-*.kmodel # kmodel used for the development board deployment|-deploy_config.json # Deployment configuration file|-cpp_deployment_source.zip # C++ deployment resource|-mp_deployment_source.zip # MicroPython deployment resource
```

1.  **Compile and run classification tasks**

**3.1 Unzipping the Deployment Resource Pack File**

Unzip the cpp&#92;_deployment&#92;_source.zip from the deployment resource package and move it to the cpp&#92;_deployment&#92;_source folder.

![K230 Embedded AI Full Stack Development Guide - 308](../../../../../../docs/K230FullStackManual/images/image-308.png)

**3.2 Copying the sample code to Ubuntu**

Transfer example&#92;_code &#92;_k230 to k230 under _sdk directory in Ubuntu Virtual Machinesrc/big/nncaseDown.

**3.3 Modifying the source code in the k230&#92;_deploy folder to fit the corresponding screen and camera**

1.  Modification **vi\_vo.h** Documents
2.  Here we directly modify the CANMV configuration, changing the channel of the display and the width and height of the OSD overlay.

```text
#if defined(CONFIG_BOARD_K230_CANMV)
#define SENSOR_CHANNEL (3)    
#define SENSOR_HEIGHT (720)  
#define SENSOR_WIDTH (1280)   
#define ISP_CHN0_WIDTH  (960)
#define ISP_CHN0_HEIGHT (540)
#define ISP_INPUT_WIDTH (1920)
#define ISP_INPUT_HEIGHT (1080)
#define vicap_install_osd                   (1)
#define osd_id                              K_VO_OSD3
#define osd_width                           (540)
#define osd_height                          (960)
```

![K230 Embedded AI Full Stack Development Guide - 309](../../../../../../docs/K230FullStackManual/images/image-309.png)

1.  The display is called NT33516.

```text
#if defined(CONFIG_BOARD_K230_CANMV)
k_connector_type connector_type = NT35516_MIPI_2LAN_540X960_30FPS;
```

![K230 Embedded AI Full Stack Development Guide - 310](../../../../../../docs/K230FullStackManual/images/image-310.png)

1.  Because our screen resolution is better in landscape mode, we added CANMV configuration after the K230D, so that we can rotate the screen in landscape mode when compiling.

```text
#if defined(CONFIG_BOARD_K230D_CANMV) || defined(CONFIG_BOARD_K230_CANMV)
info.act_size.width = ISP_CHN0_HEIGHT;//1080;//640;//1080;
info.act_size.height = ISP_CHN0_WIDTH;//1920;//480;//1920;
info.format = PIXEL_FORMAT_YVU_PLANAR_420;
info.func = K_ROTATION_90;
```

![K230 Embedded AI Full Stack Development Guide - 311](../../../../../../docs/K230FullStackManual/images/image-311.png)

1.  Modifying the camera we use to GC2093

```text
#if defined(CONFIG_BOARD_K230_CANMV)
sensor_type = GC2093_MIPI_CSI2_1920X1080_30FPS_10BIT_LINEAR;
```

![K230 Embedded AI Full Stack Development Guide - 312](../../../../../../docs/K230FullStackManual/images/image-312.png)

1.  Modification **main.c** Main procedure

Finding a function **video\_proc\_cls** This function is used for video stream classification tasks, and since the overlapping ost frame also needs to be rotated, CANMV configuration is also needed after K230D.

```text
#if defined(CONFIG_BOARD_K230D_CANMV) || defined(CONFIG_BOARD_K230_CANMV)
       {
           ScopedTiming st("osd draw", atoi(argv[3]));
           cv::rotate(osd_frame, osd_frame, cv::ROTATE_90_COUNTERCLOCKWISE);
           Utils::draw_cls_res(osd_frame, results, {osd_height, osd_width}, {SENSOR_WIDTH, SENSOR_HEIGHT});
            cv::rotate(osd_frame, osd_frame, cv::ROTATE_90_CLOCKWISE);
        }
```

![K230 Embedded AI Full Stack Development Guide - 313](../../../../../../docs/K230FullStackManual/images/image-313.png)

**3.4 Compiling executable programs**

&#42;&#42;Note:&#42;&#42; If the Kmodel model conversion environment has been activated, ignore steps 1 and 2.

1.  Create a new terminal in Ubuntu and go to the k230&#92;_SDK directory

```text
cd k230_sdk/
```

![K230 Embedded AI Full Stack Development Guide - 314](../../../../../../docs/K230FullStackManual/images/image-314.png)

1.  Activate Kmodel Model Transformation Environment

```text
sudo docker run -u root -it -v $(pwd):$(pwd) -v $(pwd)/toolchain:/opt/toolchain -w $(pwd) ghcr.io/kendryte/k230_sdk /bin/bash
```

![K230 Embedded AI Full Stack Development Guide - 315](../../../../../../docs/K230FullStackManual/images/image-315.png)

1.  Since we previously modified the source code for the configuration of K230&#92;_CANMV, we need to prepare the environment for K230&#92;_CANMV

```text
make CONF=k230_canmv_defconfig prepare_memory
```

1.  Compile multimedia-related source code.

```text
make mpp
```

1.  Enter the source directory for the image classification task.

```text
cd src/big/nncase/example_code_k230/
```

1.  Compile executable programs for image classification.

```text
./build_app.sh
```

1.  Exit the docker environment.

```text
exit
```

**3.5 Running executable programs**

1.  Go to the source directory and use adb to transfer the compiled program to the development board.

```text
cd src/big/nncase/example_code_k230/
adb push k230_bin/main.elf /sharefs
```

1.  The kmodel model file and the deploy&#92;_config.json deployment configuration file from the deployment resource pack are transferred to the development board. Here, I transfer the model file and the configuration file to the Ubuntu end in the example&#92;_code&#92;_k230 directory.

```text
adb push deploy_config.json /sharefs
adb push *.kmodel /sharefs
```

&#42;&#42;Note:&#42;&#42; of which\*.kmodel needs to be replaced with your actual kmodel model file name.

1.  Open serial port B on the development board and access the serial port of the rt-smart big core system. Since the rt-smart system has a boot program, you can enter q + return to end the boot program.
2.  Enter the executable directory in the development board

```text
cd /sharefs/
```

1.  Video Stream inference

```text
./main.elf deploy_config.json None 0
```

The camera will then show the result on the screen in real time.

## Achievement of target detection tasks {#实现目标检测任务}

1.  **Creating a Dataset**

Click on the Data Set option and click on the Create Data Set button.![K230 Embedded AI Full Stack Development Guide - 316](../../../../../../docs/K230FullStackManual/images/image-316.png)

Select the annotation type, click on “Target detection”, and fill in the dataset name, which can be customised here.

![K230 Embedded AI Full Stack Development Guide - 317](../../../../../../docs/K230FullStackManual/images/image-317.png)

Click the "Configure" button to enter the dataset configuration interface.

![K230 Embedded AI Full Stack Development Guide - 318](../../../../../../docs/K230FullStackManual/images/image-318.png)

The data set can then be configured, **Recommended upload dataset zip package** The way.

![K230 Embedded AI Full Stack Development Guide - 319](../../../../../../docs/K230FullStackManual/images/image-319.png)

Click on "Zip format description" to learn how to prepare the dataset

![K230 Embedded AI Full Stack Development Guide - 320](../../../../../../docs/K230FullStackManual/images/image-320.png)

If you are not sure about the format of the dataset zip, you can visit the Caran d &apos; Ache Developer Community Download Centre: [https://developer.canaan-creative.com/resource](https://developer.canaan-creative.com/resource) Select the corresponding dataset zip sample to download.

![K230 Embedded AI Full Stack Development Guide - 321](../../../../../../docs/K230FullStackManual/images/image-321.png)

Here, I use the insect detection dataset zip package as an example, uploaded to the Cloud Training Platform.

![K230 Embedded AI Full Stack Development Guide - 322](../../../../../../docs/K230FullStackManual/images/image-322.png)

1.  **Create training tasks**

Click the "Training" button

![K230 Embedded AI Full Stack Development Guide - 323](../../../../../../docs/K230FullStackManual/images/image-323.png)

Fill in any task name, select K230, nncase version 2.9.0, set the number and volume of an iterative number, set the learning rate, and click to confirm.

![K230 Embedded AI Full Stack Development Guide - 324](../../../../../../docs/K230FullStackManual/images/image-324.png)

When the cloud server training resources are available, the task enters the training phase. Click Training Record and select Details as shown in the following figure:

The training status of the mission can be viewed as shown in the figure below:

![K230 Embedded AI Full Stack Development Guide - 325](../../../../../../docs/K230FullStackManual/images/image-325.png)

After the training, you can download the deployment package, which will be sent to your registered email address. Of course, you can also click on the “Training Record” option and click on “Download Material” to download the deployment resource package.

![K230 Embedded AI Full Stack Development Guide - 326](../../../../../../docs/K230FullStackManual/images/image-326.png)

After unzipping the deployment package, the contents are as follows:

![K230 Embedded AI Full Stack Development Guide - 327](../../../../../../docs/K230FullStackManual/images/image-327.png)

Table of contents:

```text
|-det_result # This directory stores the results of some test samples
|-*.kmodel # kmodel for development board deployment
|-deploy_config.json # Deployment Profiles
|-deployment_source.zip # C++ deployment resources
|-mp_deployment_source.zip # MicroPython Deployment Resources
```

1.  **Compile and run classification tasks**

**3.1 Unzipping the Deployment Resource Pack File**

Unzip the cpp&#92;_deployment&#92;_source.zip from the deployment resource package and move it to the cpp&#92;_deployment&#92;_source folder.

![K230 Embedded AI Full Stack Development Guide - 328](../../../../../../docs/K230FullStackManual/images/image-328.png)

**3.2 Copying the sample code to Ubuntu**

Transfer example&#92;_code &#92;_k230 to k230 under _sdk directory in Ubuntu Virtual Machinesrc/big/nncaseDown.

**3.3 Modifying the source code in the k230&#92;_deploy folder to fit the corresponding screen and camera**

1.  Modification **vi\_vo.h** Documents
2.  Here we directly modify the K230&#92;_CANMV configuration, changing the channel of the display and the width and height of the OSD overlay.

```text
#if defined(CONFIG_BOARD_K230_CANMV)
#define SENSOR_CHANNEL (3)    
#define SENSOR_HEIGHT (720)  
#define SENSOR_WIDTH (1280)   
#define ISP_CHN0_WIDTH  (960)
#define ISP_CHN0_HEIGHT (540)
#define ISP_INPUT_WIDTH (1920)
#define ISP_INPUT_HEIGHT (1080)
#define vicap_install_osd                   (1)
#define osd_id                              K_VO_OSD3
#define osd_width                           (540)
#define osd_height                          (560)
```

![K230 Embedded AI Full Stack Development Guide - 329](../../../../../../docs/K230FullStackManual/images/image-329.png)

1.  The display is called NT33516.

```text
#if defined(CONFIG_BOARD_K230_CANMV)
    k_connector_type connector_type = NT35516_MIPI_2LAN_540X960_30FPS;
```

![K230 Embedded AI Full Stack Development Guide - 330](../../../../../../docs/K230FullStackManual/images/image-330.png)

1.  Because our screen resolution is better in landscape mode, we added CANMV configuration after the K230D, so that we can rotate the screen in landscape mode when compiling.

```text
    #if defined(CONFIG_BOARD_K230D_CANMV) || defined(CONFIG_BOARD_K230_CANMV)
    info.act_size.width = ISP_CHN0_HEIGHT;//1080;//640;//1080;
    info.act_size.height = ISP_CHN0_WIDTH;//1920;//480;//1920;
    info.format = PIXEL_FORMAT_YVU_PLANAR_420;
    info.func = K_ROTATION_90;
```

![K230 Embedded AI Full Stack Development Guide - 331](../../../../../../docs/K230FullStackManual/images/image-331.png)

1.  Modifying the camera we use to GC2093

```text
    #if defined(CONFIG_BOARD_K230_CANMV)
    sensor_type = GC2093_MIPI_CSI2_1920X1080_30FPS_10BIT_LINEAR;
```

![K230 Embedded AI Full Stack Development Guide - 332](../../../../../../docs/K230FullStackManual/images/image-332.png)

1.  Modification **main.c** Main procedure

Finding a function **video\_proc\_ob\_det** This function is used for the video stream target detection task, and since the overlapping ost frame also needs to be rotated, the K230D also needs to be configured with K230&#92;_CANMV.

```text
#if defined(CONFIG_BOARD_K230D_CANMV) || defined(CONFIG_BOARD_K230_CANMV)
        {
            ScopedTiming st("osd draw", atoi(argv[3]));
            cv::rotate(osd_frame, osd_frame, cv::ROTATE_90_COUNTERCLOCKWISE);
            Utils::draw_cls_res(osd_frame, results, {osd_height, osd_width}, {SENSOR_WIDTH, SENSOR_HEIGHT});
            cv::rotate(osd_frame, osd_frame, cv::ROTATE_90_CLOCKWISE);
        }
```

![K230 Embedded AI Full Stack Development Guide - 333](../../../../../../docs/K230FullStackManual/images/image-333.png)

**3.4 Compiling executable programs**

&#42;&#42;Note:&#42;&#42; If the Kmodel model conversion environment has been activated, ignore steps 1 and 2.

1.  Create a new terminal in Ubuntu and go to the k230&#92;_SDK directory

```text
cd k230_sdk/
```

![K230 Embedded AI Full Stack Development Guide - 334](../../../../../../docs/K230FullStackManual/images/image-334.png)

1.  Activate Kmodel Model Transformation Environment

```text
sudo docker run -u root -it -v $(pwd):$(pwd) -v $(pwd)/toolchain:/opt/toolchain -w $(pwd) ghcr.io/kendryte/k230_sdk /bin/bash
```

![K230 Embedded AI Full Stack Development Guide - 335](../../../../../../docs/K230FullStackManual/images/image-335.png)

1.  Since we previously modified the source code for the configuration of K230&#92;_CANMV, we need to prepare the environment for K230&#92;_CANMV

```text
make CONF=k230_canmv_defconfig prepare_memory
```

1.  Compile multimedia-related source code.

```text
make mpp
```

1.  Enter the source directory for the image classification task.

```text
cd src/big/nncase/example_code_k230/
```

1.  Compile executable programs for image classification.

```text
./build_app.sh
```

1.  Exit the docker environment.

```text
exit
```

**3.5 Running executable programs**

1.  Go to the source directory and use adb to transfer the compiled program to the development board.

```text
cd src/big/nncase/example_code_k230/
adb push k230_bin/main.elf /sharefs
```

1.  The kmodel model file and the deploy&#92;_config.json deployment configuration file from the deployment resource pack are transferred to the development board. Here, I transfer the model file and the configuration file to the Ubuntu end in the example&#92;_code&#92;_k230 directory.

```text
adb push deploy_config.json /sharefs
adb push *.kmodel /sharefs
```

Note: of which\*.kmodel needs to be replaced with your actual kmodel model file name.

1.  Open serial port B on the development board and access the serial port of the rt-smart big core system. Since the rt-smart system has a boot program, you can enter q + return to end the boot program.
2.  Enter the executable directory in the development board

```text
cd /sharefs/
```

1.  Video Stream inference

```text
./main.elf deploy_config.json None 0
```

The camera will then show the result on the screen in real time.

---

Copyright Shenzhen 100ASK Technology Co., Ltd.
Unauthorized copying, reproduction, modification, or distribution of this manual may result in legal action.
