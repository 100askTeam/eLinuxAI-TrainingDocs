---
sidebar_position: 8
---
# 8. Develop with the cloud training platform

> **Note:**
>
> - **This chapter is implemented using SDK1.1.0 and nncase2.4.0 versions, for further changes please refer to: [Canaan Developer Community (canaan-creative.com)](https://www.kendryte.com/resource)-&#62; Download -&#62; Tools -&#62; Cloud Training Platform -&#62; Online Training Platform Use Document V2**。
> - **Development needs to be made with reference links to the version, k230_sdk and nncase: [K230 SDK nncase Reciprocal - K230 Document (canaan-creative.com)](https://www.kendryte.com/k230/dev/zh/03_other/K230_SDK_nncase版本对应关系.html)。**
> - **MicroPython needs to be developed with a reference to the version, k230_canmv (MicroPython) and k230_sdk, nncase: [CanMV-K230_SDK_nncase Version Correlation - K230 CanMV Document (canaan-creative.com)](https://www.kendryte.com/k230_canmv/dev/zh/CanMV-K230_SDK_nncase版本对应关系.html)**。
> - **Related teaching videos, see reference section link.**

This chapter introduces the application of the online training platform and the deployment of models on the K230 development board. With the example of image classification and target detection, it provides a detailed usage flow to help users get started as quickly as possible and successfully run tasks on the K230 development board using the online training platform. The online training platform is suitable for no computing resources and does not care about the user use of the training process.

## 8.1 Using an online platform to perform image classification tasks {#81-使用在线平台实现图像分类任务}

### 8.1.1 Platform Registration {#811-平台注册}

First, new users need to access [Canaan Developer Community (canaan-creative.com)](https://www.kendryte.com/model/training) Registration, and after registration login to the system.

### 8.1.2 Creating a project {#812-创建项目}

Click the "Create Project" button to create a vegetable classification project.

![Create a project](../../../../../../docs/CanaanK230/part4/${images}/create_pro.png)

Then click to select the item as the current item.

### 8.1.3 Creating a dataset {#813-创建数据集}

Select the Data Sets tab and click the Create Data Set button.

![Creating a Dataset](../../../../../../docs/CanaanK230/part4/${images}/create_dataset.png)

Click the "Bind" button to bind the newly created dataset to the currently selected project. Then upload the image and complete the annotation.

![Upload a picture](../../../../../../docs/CanaanK230/part4/${images}/upload_cls_dataset.png) Select all images in a category each time, add tags and select them, then click Start Upload, repeating the above process. An example of data upload is shown in the following figure:

![Data upload examples](../../../../../../docs/CanaanK230/part4/${images}/upload_cls_example.png)

Once the dataset has been uploaded, it can be previewed by clicking on the Dataset tab.

![Preview data set](../../../../../../docs/CanaanK230/part4/${images}/view_cls_dataset.png)

### 8.1.4 Creating Training Tasks {#814-创建训练任务}

Go to the "Training Record" tab and click the "Create Task" button.

![Create a task](../../../../../../docs/CanaanK230/part4/${images}/create_cls_task.png)

Configure training parameters and create new tasks.

![New mandate](../../../../../../docs/CanaanK230/part4/${images}/new_task.png)

Note: The checkbox limitation is a training parameter for the target detection task, and the default value can be used when creating the image classification parameter.

After creating a new task, wait for the task training to complete, and click the "Details" button to view the task performance.

![Mission articles](../../../../../../docs/CanaanK230/part4/${images}/cls_task_state.png)

When the cloud server training resources are available, the task enters the training phase. Clicking the "Details" button shows the task's training status, as shown in the figure below.

![Training Details](../../../../../../docs/CanaanK230/part4/${images}/task_cls_view.png)

The deployment package can be downloaded after the training and will be sent to your registered email address.

After unzipping the deployment package, the contents are as follows:

![Classification mission deployment kit](../../../../../../docs/CanaanK230/part4/${images}/cls_deploy_bag.png)

Table of contents:

```
|-cls_result # This directory contains example images of the correct category
|-*.kmodel # kmodel for development board deployment
|-deploy_config.json # Deployment Profiles
|-deployment_source.zip # C++ deployment resources
|-mp_deployment_source.zip # MicroPython Deployment Resources
```



### 8.1.5 Boarding preparation {#815-上板准备}

The kmodel is now deployed on the CanMV-K230 development board. The CanMV-K230 development board is shown in the following diagram:

![CanMV-K230](../../../../../../docs/CanaanK230/part4/${images}/CanMV-K230_front-1721612312943-23.png)

Before you start the onboard deployment, you need to prepare:

- One CanMV-K230 development board;
- One USB-TypeC data cable;
- One SD card;
- One card reader;
- One HDMI monitor, 1080P;
- One network cable, or file copying directly from SD card without network transfer;

#### 8.1.5.1 image flash {#8151-镜像烧录}

First of all, [Canaan Developer Community (canaan-creative.com)](https://www.kendryte.com/resource), select K230_canmv_sdcard_v #_nncase_v #. img.gz, and select the image for the corresponding version by viewing the nncase_version field in deploy_config.json, which is available in the previous section.

> **Note:**
>
> **The k230_sdk and nncase correspondence can be found at the link:**
>
> **[CanMV-K230_SDK_nncase Version Correlation - K230 CanMV Document (canaan-creative.com)](https://www.kendryte.com/k230_canmv/dev/zh/CanMV-K230_SDK_nncase版本对应关系.html)**

**Linux:**

Before inserting the SD card into the host, enter:

```
ls -l /dev/sd\*
```



View the current storage device.

After inserting the TF card into the host, enter again:

```
ls -l /dev/sd\*
```



Look at the storage device at this time, the new addition is the TF card device node.

Assumptions/dev/sdcThat is TF card device node, execute the following command to flash TF card:

```
sudo dd if=sysimage-sdcard.img of=/dev/sdc bs=1M oflag=sync
```



**Windows:**

Windows can flash the TF card with the Rufus tool. [Download Address:](http://rufus.ie/downloads/)。

1) Insert the SD card into the PC, then launch the Rufus tool, click the "Select" button on the tool interface, and select the firmware to be burned.

![rufus-flash-from-file](../../../../../../docs/CanaanK230/part4/${images}/rufus_select.png)

2) Click the "Start" button to start burning, the burning process has a progress bar display, after burning ends prompts "ready".

![rufus-flash](../../../../../../docs/CanaanK230/part4/${images}/rufus_start.png)

![rufus-sure](../../../../../../docs/CanaanK230/part4/${images}/rufus_sure.png)

![rufus-warning](../../../../../../docs/CanaanK230/part4/${images}/rufus_warning.png)

![rufus_finish](../../../../../../docs/CanaanK230/part4/${images}/rufus_finish.png)

After flashing, insert the SD card into the development board and power it up:

![Board line connection](../../../../../../docs/CanaanK230/part4/${images}/CanMV-K230-poweron.png)

Displays connected to HDMI port, which requires networking to connect to the port.

#### 8.1.5.2 Network configuration {#8152-网络配置}

You can skip this step if you choose to copy files offline using a card reader.

- Serial Port Tool Debugging

Install serial port debugger: MobaXterm Installation: in https://mobaxterm.mobatek.net/download.html 

After launching MobaXterm, select Session –&#62;Serial:

Serial Port selects two consecutive serial ports, and Port Rate Speed (bps) selects 115200.

The little core serial port is required to log in, enter root login; the big core serial port is not required to log in, enter and press "q" to exit the autostart facial recognition program.

![Dual-core serial port](../../../../../../docs/CanaanK230/part4/${images}/CanMV-K230-run.png)

- Windows PC Network Configuration

Control Panel -&#62; Network and Sharing Center -&#62; Change Adapter Settings -&#62; Ethernet Adapter -&#62; Right-click Properties -&#62; Check (TCP/IPv4(-&#62; Properties

Configuring IP address, mask, gateway, DNS server address:

![net_config_0](../../../../../../docs/CanaanK230/part4/${images}/net_config_0.png)

- Development Board Network Configuration

Enter the little core command line and run:

```
# See if there's an eth0.
ifconfig
# Configuration of the IP of the development board and the PC under the same segment
ifconfig eth0 192.168.1.22
# View IP Configuration
ifconfig
```



Note: The network configuration commands must be re-executed after each power failure.

#### 8.1.5.3 Copying of documents {#8153-文件拷贝}

- **Description of the project**

```
# Enter the little core root directory
cd /
# View the catalog
ls
# The sharefs directory is the big little core shared directory, so files copied from little core to the sharefs directory are visible to big core.
```



- **Offline card reader copy**

The breakout removes the SD card from the PC copy file to the size nuclear share directory Sharefs, which corresponds to the Sharefs directory.

- **Local network TFTP copy**

Install the TFTP communication tool, download at: https://bitbucket.org/phjounin/tftpd64/downloads/

Start tftpd64, configure the directory for the files to be transferred and the service network card

![net_config_1](../../../../../../docs/CanaanK230/part4/${images}/net_config_1.png)

```
# The following code is executed on the little core serial port:
# Transfer files from the tftpd64 configuration storage directory on the PC to the current directory on the development board
tftp -g -r your_file 192.168.1.2
# Transfer files from the current directory of the development board to the tftpd64 configuration storage directory
tftp -p -r board_file 192.168.1.2
```



- **SCP copy**

In Linux, the PC connects to the network normally, and the development board can connect to other ports under the gateway of the PC via a network cable, and transfer files through the scp command.

The little core is the main component of the little core system.

```
# Copy files from PC to development board
scp 用户名@域名或IP:文件所在目录 开发板目的目录
#Copy folder
scp -r 用户名@域名或IP:文件所在目录 开发板目的目录
# Copy files from the development board to PC
scp 开发板待拷贝目录 用户名@域名或IP:PC目的目录
# Copy folder
scp -r 开发板待拷贝目录 用户名@域名或IP:PC目的目录
```



- Files to be copied

| Documents                                           | Description                 |
| ---------------------------------------------- | -------------------- |
| *.kmodel                                       | Project generated by kmode      |
| deploy_config.json                             | Deployment Profiles         |
| deployment_source.zipelfs/main_canmv.elf | Compiled executable files |
| test.jpg                                       | Static Graphics Testing       |

For the above image classification task, a new subfolder test_cls can be created under sharefs, copying:

kmodel file, main_canmv.elf, select a test sample test.jpg, deploy_config.json file to test_cls directory.

### 8.1.6 On-board operation {#816-上板运行}

- Static graph inference

Connect to the big core serial port and run the following command:

```
cd /sharefs/test_cls
# .elf <deploy_config.json> <input_path> <debug_mode>
# deploy_config.json: deployment configuration file;
# input_path: the path to the image, set to None if video stream is being inferred;
# debug_mode: Debug mode, 0 for no debug, 1 for simple debug, 2 for detailed debug;
./main_canmv.elf deploy_config.json test.jpg 0
```



Static map inference effect:

![Static graph inference results](../../../../../../docs/CanaanK230/part4/${images}/cls_result_image1.png)

- Video stream inference

Connect to the big core serial port and run the following command:

```
cd /sharefs/test_cls
# .elf <deploy_config.json> <input_path> <debug_mode>
# deploy_config.json: deployment configuration file;
# input_path: Deduce image path, video stream deduction set to None;
# debug_mode: Debug mode, 0 for no debug, 1 for simple debug, 2 for detailed debug;
./main_canmv.elf deploy_config.json None 0
```



Video stream inference effect:

![Video Stream inference Results](../../../../../../docs/CanaanK230/part4/${images}/cls_result_video1.png)

### 8.1.7 Running MicroPython {#817-micropython运行}

#### 8.1.7.1 image flash {#8171-镜像烧录}

The image of the flash MicroPython, in [Canaan Developer Community (canaan-creative.com)](https://www.kendryte.com/resource) Click on the link on the left to download the information pageK230/Images, select CanMV-K230_micropython_v ##_sdk_v ##__nncase_v # #. img.gz to download. The version is based on the "nncase_version" field in deploy_config.json. And burn the text using 8.1.5.1 chapters.

> **Note:**
>
> **For k230_canmv and k230_sdk and nncase versions, see links:**
>
> **[CanMV-K230_SDK_nncase Version Correlation - K230 CanMV Document (canaan-creative.com)](https://www.kendryte.com/k230_canmv/dev/zh/CanMV-K230_SDK_nncase版本对应关系.html)**

#### 8.1.7.2 Copying files {#8172-文件拷贝}

Use a card reader to make an offline copy, copying the kmodel file, deploy_config.json and test image files to a directory on the SD card and writing that directory.

#### 8.1.7.3 Installing the IDE {#8173-安装ide}

Install CanMV IDE, in [Canaan Developer Community (canaan-creative.com)](https://www.kendryte.com/resource) On the information download page, click Tools on the left and install the CanMV IDE installation packages according to your system.

![CanMV IDE](../../../../../../docs/CanaanK230/part4/${images}/canmv_ide.png)

#### 8.1.7.4 Power start {#8174-上电启动}

Connect the development board and power it up as shown in the following diagram:

![MicroPython Development Connection](../../../../../../docs/CanaanK230/part4/${images}/micropython_Canmv_k230.png)

Start the CanMV IDE, open the file, select the cls_image.py file from the unzipped mp_deployment_source.zip, modify the file path in the red box below to your own copyed file path, and perform a single-image inferrence:

![Classification chart](../../../../../../docs/CanaanK230/part4/${images}/cls_image_ide1.png)

Or open the cls_video.py file, modify the file path to the directory that you copy for your file, and use video-deduce the effect of which is as follows:

![Video inference](../../../../../../docs/CanaanK230/part4/${images}/cls_video_ide1.png)

When the lower left corner of the connection state changes to the following graphic state: ![canmv_ide_connect](../../../../../../docs/CanaanK230/part4/${images}/canmv_ide_connect.png)

Click the button to connect to the serial port. Select a third serial port besides the big little core serial port:

![canmv_ide_port](../../../../../../docs/CanaanK230/part4/${images}/canmv_ide_port.png) After connecting, click the green triangle button to run.

The single-graph inference results are shown in the figure:

![Single graph inference results](../../../../../../docs/CanaanK230/part4/${images}/cls_result_mp_image1.png)

The video inference results are shown in the figure below:

![Video inference Results](../../../../../../docs/CanaanK230/part4/${images}/cls_result_mp_video1.png)

## 8.2 Using an online platform to perform target detection tasks {#82-使用在线平台实现目标检测任务}

### 8.2.1 Platform Registration {#821-平台注册}

First, new users need to access [Canaan Developer Community (canaan-creative.com)](https://www.kendryte.com/model/training) Registration, and after registration login to the system.

### 8.2.2 Creating a project {#822-创建项目}

Click the Create Project button to create an insect detection project.

![Create a project](../../../../../../docs/CanaanK230/part4/${images}/create_pro_det.png)

Then click to select the item as the current item.

### 8.2.3 Creating a dataset {#823-创建数据集}

Select the Data Sets tab and click the Create Data Set button.

![Creating a Dataset](../../../../../../docs/CanaanK230/part4/${images}/create_det_dataset.png)

Click the "Bind" button to bind the newly created dataset to the currently selected project.

![Binding data sets](../../../../../../docs/CanaanK230/part4/${images}/bind_det_dataset.png)

Then upload the image and annotate it. Follow the steps below to complete.

![Data collection](../../../../../../docs/CanaanK230/part4/${images}/collect_det_dataset.png)

If you choose to upload an image type, please select the image and click “Start upload”:

![Upload detection images](../../../../../../docs/CanaanK230/part4/${images}/det_image_upload.png)

Then click on “Mark data” to complete the marking of the uploaded dataset:

![Annotation Detection Data Set](../../../../../../docs/CanaanK230/part4/${images}/det_label_image.png)

If you choose to upload in zip format, please organize your data as required:

![Detecting the archive data set](../../../../../../docs/CanaanK230/part4/${images}/det_zip_upload.png)

Once the dataset has been uploaded, it can be previewed by clicking on the Dataset tab.

![Preview data set](../../../../../../docs/CanaanK230/part4/${images}/view_det_dataset.png)

### 8.2.4 Creating training tasks {#824-创建训练任务}

Go to the "Training Record" tab and click the "Create Task" button.

![Create a task](../../../../../../docs/CanaanK230/part4/${images}/create_det_task.png)

Configure training parameters and create new tasks.

![New mandate](../../../../../../docs/CanaanK230/part4/${images}/new_det_task.png)

Note: The box limit is a training parameter for the target detection task, indicating that each box should be at least 5&#42;5 boxes, in units of px.

After creating a new task, wait for the task training to complete, and click the "Details" button to view the task performance.

When the cloud server training resources are available, the task enters the training phase. Clicking the "Details" button shows the task's training status, as shown in the figure below.

![Detection Mission Training Details](../../../../../../docs/CanaanK230/part4/${images}/task_det_view.png)

The deployment package can be downloaded after the training and will be sent to your registered email address.

After unzipping the deployment package, the contents are as follows:

![Classification mission deployment kit](../../../../../../docs/CanaanK230/part4/${images}/det_deploy_bag.png)

Table of contents:

```
|-det_result # This directory stores the results of some test samples
|-*.kmodel # kmodel for development board deployment
|-deploy_config.json # Deployment Profiles
|-deployment_source.zip # C++ deployment resources
|-mp_deployment_source.zip # MicroPython Deployment Resources
```



### 8.2.5 Boarding preparation {#825-上板准备}

The kmodel is now deployed on the CanMV-K230 development board. The CanMV-K230 development board is shown in the following diagram:

![CanMV-K230](../../../../../../docs/CanaanK230/part4/${images}/CanMV-K230_front-1721612422224-87.png)

Before you start the onboard deployment, you need to prepare:

- One CanMV-K230 development board;
- One USB-TypeC data cable;
- One SD card;
- One card reader;
- One HDMI monitor, 1080P;
- One network cable, or file copying directly from SD card without network transfer;

#### 8.2.5.1 image flash {#8251-镜像烧录}

First of all, [Canaan Developer Community (canaan-creative.com)](https://www.kendryte.com/resource), select K230_canmv_sdcard_v #_nncase_v #. img.gz, and select the image for the corresponding version by viewing the nncase_version field in deploy_config.json, which is available in the previous section.

> **Note:**
>
> **The k230_sdk and nncase correspondence can be found at the link:**
>
> **[CanMV-K230_SDK_nncase Version Correlation - K230 CanMV Document (canaan-creative.com)](https://www.kendryte.com/k230_canmv/dev/zh/CanMV-K230_SDK_nncase版本对应关系.html)**

**Linux:**

Before inserting the SD card into the host, enter:

```
ls -l /dev/sd\*
```



View the current storage device.

After inserting the TF card into the host, enter again:

```
ls -l /dev/sd\*
```



Look at the storage device at this time, the new addition is the TF card device node.

Assumptions/dev/sdcThat is TF card device node, execute the following command to flash TF card:

```
sudo dd if=sysimage-sdcard.img of=/dev/sdc bs=1M oflag=sync
```



**Windows:**

Windows can flash the TF card with the Rufus tool. [Download Address:](http://rufus.ie/downloads/)。

1) Insert the SD card into the PC, then launch the Rufus tool, click the "Select" button on the tool interface, and select the firmware to be burned.

![rufus-flash-from-file](../../../../../../docs/CanaanK230/part4/${images}/rufus_select-1721612425083-90.png)

2) Click the "Start" button to start burning, the burning process has a progress bar display, after burning ends prompts "ready".

![rufus-flash](../../../../../../docs/CanaanK230/part4/${images}/rufus_start-1721612426819-93.png)

![rufus-sure](../../../../../../docs/CanaanK230/part4/${images}/rufus_sure-1721612429260-96.png)

![rufus-warning](../../../../../../docs/CanaanK230/part4/${images}/rufus_warning-1721612431201-99.png)

![rufus_finish](../../../../../../docs/CanaanK230/part4/${images}/rufus_finish-1721612433220-102.png)

After flashing, insert the SD card into the development board and power it up:

![Board line connection](../../../../../../docs/CanaanK230/part4/${images}/CanMV-K230-poweron-1721612436035-105.png)

Displays connected to HDMI port, which requires networking to connect to the port.

#### 8.2.5.2 Network configuration {#8252-网络配置}

You can skip this step if you choose to copy files offline using a card reader.

- Serial Port Tool Debugging

Install serial port debugger: MobaXterm Installation: in https://mobaxterm.mobatek.net/download.html 

After launching MobaXterm, select Session –&#62;Serial:

Serial Port selects two consecutive serial ports, and Port Rate Speed (bps) selects 115200.

The little core serial port is required to log in, enter root login; the big core serial port is not required to log in, enter and press "q" to exit the autostart facial recognition program.

![Dual-core serial port](../../../../../../docs/CanaanK230/part4/${images}/CanMV-K230-run-1721612439112-108.png)

- Windows PC Network Configuration

Control Panel -&#62; Network and Sharing Center -&#62; Change Adapter Settings -&#62; Ethernet Adapter -&#62; Right-click Properties -&#62; Check (TCP/IPv4(-&#62; Properties

Configuring IP address, mask, gateway, DNS server address:

![net_config_0](../../../../../../docs/CanaanK230/part4/${images}/net_config_0-1721612440841-111.png)

- Development Board Network Configuration

Enter the little core command line and run:

```
# See if there's an eth0.
ifconfig
# Configuration of the IP of the development board and the PC under the same segment
ifconfig eth0 192.168.1.22
# View IP Configuration
ifconfig
```



Note: The network configuration commands must be re-executed after each power failure.

#### 8.2.5.3 Copying of documents {#8253-文件拷贝}

- **Description of the project**

```
# Enter the little core root directory
cd /
# View the catalog
ls
# The sharefs directory is the big little core shared directory, so files copied from little core to the sharefs directory are visible to big core.
```



- **Offline card reader copy**

The breakout removes the SD card from the PC copy file to the size nuclear share directory Sharefs, which corresponds to the Sharefs directory.

- **Local network TFTP copy**

Install the TFTP communication tool, download at: https://bitbucket.org/phjounin/tftpd64/downloads/

Start tftpd64, configure the directory for the files to be transferred and the service network card

![net_config_1](../../../../../../docs/CanaanK230/part4/${images}/net_config_1-1721612444061-114.png)

```
# The following code is executed on the little core serial port:
# Transfer files from the tftpd64 configuration storage directory on the PC to the current directory on the development board
tftp -g -r your_file 192.168.1.2
# Transfer files from the current directory of the development board to the tftpd64 configuration storage directory
tftp -p -r board_file 192.168.1.2
```



- **SCP copy**

In Linux, the PC connects to the network normally, and the development board can connect to other ports under the gateway of the PC via a network cable, and transfer files through the scp command.

The little core is the main component of the little core system.

```
# Copy files from PC to development board
scp 用户名@域名或IP:文件所在目录 开发板目的目录
#Copy folder
scp -r 用户名@域名或IP:文件所在目录 开发板目的目录
# Copy files from the development board to PC
scp 开发板待拷贝目录 用户名@域名或IP:PC目的目录
# Copy folder
scp -r 开发板待拷贝目录 用户名@域名或IP:PC目的目录
```



- Files to be copied

| Documents                                           | Description                 |
| ---------------------------------------------- | -------------------- |
| *.kmodel                                       | Project generated by kmode      |
| deploy_config.json                             | Deployment Profiles         |
| deployment_source.zipelfs/main_canmv.elf | Compiled executable files |
| test.jpg                                       | Static Graphics Testing       |

For the above image classification task, a new subfolder test_det can be created under sharefs, copying:

kmodel file, main_canmv.elf, select a test sample test.jpg, deploy_config.json file to test_det directory.

### 8.2.6 On-board operation {#826-上板运行}

- Static graph inference

Connect to the big core serial port and run the following command:

```
cd /sharefs/test_det
# .elf <deploy_config.json> <input_path> <debug_mode>
# deploy_config.json: deployment configuration file;
# input_path: the path to the image, set to None if video stream is being inferred;
# debug_mode: Debug mode, 0 for no debug, 1 for simple debug, 2 for detailed debug;
./main_canmv.elf deploy_config.json test.jpg 0
```



Static map inference effect:

![Static graph inference results](../../../../../../docs/CanaanK230/part4/${images}/det_result_image1.png)

- Video stream inference

Connect to the big core serial port and run the following command:

```
cd /sharefs/test_det
# .elf <deploy_config.json> <input_path> <debug_mode>
# deploy_config.json: deployment configuration file;
# input_path: Deduce image path, video stream deduction set to None;
# debug_mode: Debug mode, 0 for no debug, 1 for simple debug, 2 for detailed debug;
./main_canmv.elf deploy_config.json None 0
```



Video stream inference effect:

![Video Stream inference Results](../../../../../../docs/CanaanK230/part4/${images}/det_result_video1.png)

### 8.2.7 Running MicroPython {#827-micropython运行}

#### 8.2.7.1 image flash {#8271-镜像烧录}

The image of the flash MicroPython, in [Canaan Developer Community (canaan-creative.com)](https://www.kendryte.com/resource) Click on the link on the left to download the information pageK230/Images, select CanMV-K230_micropython_v ##_sdk_v ##__nncase_v # #. img.gz to download. The version is based on the "nncase_version" field in deploy_config.json. And burn the text using 8.2.5.1 chapters.

> **Note:**
>
> **For k230_canmv and k230_sdk and nncase versions, see links:**
>
> **[CanMV-K230_SDK_nncase Version Correlation - K230 CanMV Document (canaan-creative.com)](https://www.kendryte.com/k230_canmv/dev/zh/CanMV-K230_SDK_nncase版本对应关系.html)**

#### 8.2.7.2 Copying files {#8272-文件拷贝}

Use a card reader to make an offline copy, copying the kmodel file, deploy_config.json and test image files to a directory on the SD card and writing that directory.

#### 8.2.7.3 Installing the IDE {#8273-安装ide}

Install CanMV IDE, in [Canaan Developer Community (canaan-creative.com)](https://www.kendryte.com/resource) On the information download page, click Tools on the left and install the CanMV IDE installation packages according to your system.

![CanMV IDE](../../../../../../docs/CanaanK230/part4/${images}/canmv_ide-1721612451704-121.png)

#### 8.2.7.4 Power start-up {#8274-上电启动}

Connect the development board and power it up as shown in the following diagram:

![MicroPython Development Connection](../../../../../../docs/CanaanK230/part4/${images}/micropython_Canmv_k230-1721612453505-124.png)

Start the CanMV IDE, open the file, select the cls_image.py file from the unzipped mp_deployment_source.zip, modify the file path in the red box below to the file path you copied yourself, and perform a single-image inferrence:

![Single-graph inference](../../../../../../docs/CanaanK230/part4/${images}/det_image_ide1.png)

Or open the cls_video.py file, change the file path to the directory where you copied the file, and perform the video inference:

![Video inference](../../../../../../docs/CanaanK230/part4/${images}/det_video_ide1.png)

When the lower left corner of the connection state changes to the following graphic state: ![canmv_ide_connect](../../../../../../docs/CanaanK230/part4/${images}/canmv_ide_connect-1721612459381-131.png)

Click the button to connect to the serial port. Select a third serial port besides the big little core serial port:

![canmv_ide_port](../../../../../../docs/CanaanK230/part4/${images}/canmv_ide_port-1721612460963-134.png) After connecting, click the green triangle button to run.

The single-figure inference is as follows:

![Single graph inference results](../../../../../../docs/CanaanK230/part4/${images}/det_result_mp_image1.png)

Video inference results:

![Video inference Results](../../../../../../docs/CanaanK230/part4/${images}/det_result_mp_video1.png)
