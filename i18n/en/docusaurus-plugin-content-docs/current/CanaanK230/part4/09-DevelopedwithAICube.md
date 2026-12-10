---
sidebar_position: 9
---
# 9. Develop with AI Cube

> **Note:**
>
> - **This chapter is implemented using SDK1.1.0 and nncase2.4.0 versions, for further changes please refer to: [Canaan Developer Community (canaan-creative.com)](https://www.kendryte.com/resource)-&#62; Download -&#62; Tools -&#62; AI Cube -&#62; AI_Cube_V##_User Guide**。
> - **Development needs to be made with reference links to the version, k230_sdk and nncase: [K230 SDK nncase Reciprocal - K230 Document (canaan-creative.com)](https://www.kendryte.com/k230/dev/zh/03_other/K230_SDK_nncase版本对应关系.html)。**
> - **MicroPython needs to be developed with a reference to the version, k230_canmv (MicroPython) and k230_sdk, nncase: [CanMV-K230_SDK_nncase Version Correlation - K230 CanMV Document (canaan-creative.com)](https://www.kendryte.com/k230_canmv/dev/zh/CanMV-K230_SDK_nncase版本对应关系.html)**。
> - **Related teaching videos, see reference section link.**
> - **AI Cube does not support AMD training graphics cards.**

This chapter describes how to use AI Cube tools on Ubuntu and Windows platforms, using image classification and target detection as examples, and how to deploy the tasks on the K230 development board. AI Cube is an offline training tool suitable for users with computing resources who seek data security but are not concerned about the training code.

## 9.1 Using AI Cube to Implement Image Classification Tasks {#91-使用ai-cube实现图像分类任务}

### 9.1.1 Software installation {#911-软件安装}

AI Cube is an offline development tool provided by Gannan for developers, the platform ensures data security and realizes visualized local training. The platform supports image classification, target detection, semantic splitting, OCR detection, OCR recognition, measurement learning, multi-label classification, anomaly detection, 8 tasks in total.

Now, using the Ubuntu version of AI Cube to implement vegetable classification and deploy on CanMV-K230 as an example, we will describe the process of rapid development using AI Cube. Please prepare an ubuntu system PC with interface, install the cuda driver.

First, in [Canaan Developer Community (canaan-creative.com)](https://www.kendryte.com/resource) The information download page, select Tools, download the Linux version of AI Cube, recommended using V1.2 version.

![Download AI Cube_V1.2_Linux](../../../../../../docs/CanaanK230/part4/${images}/download_ubuntu_aicube.png)

Unzip the installation package in the download directory:

```
unzip AI_Cube_for_Linux_v1.2.zip
```



After unzipping, the internal directory is shown as follows:

![AI Cube Catalog](../../../../../../docs/CanaanK230/part4/${images}/ubuntu_ai_cube_folder.png)

Open a new Terminal and install dotnet sdk 7.0 first, following the steps below. Skip this step if your computer already has dotnet sdk 7.0 installed.

```
wget https://packages.microsoft.com/config/ubuntu/20.04/packages-microsoft-prod.deb -O packages-microsoft-prod.deb
dpkg -i packages-microsoft-prod.deb
apt update
apt install -y apt-transport-https
apt install -y dotnet-sdk-7.0
```



In Terminal, enter the unzipped directory and launch AI Cube:

```
./run.sh
```



### 9.1.2 Function page introduction {#912-功能页介绍}

AI Cube contains five function pages, the "Project" page mainly realizes project management function, displaying current projects and recent projects; "Image" page displays the data set information of the current project, and the user can view the image of the data set; "Split" page displays split information, statistical split category and different split sets images; "Training" page realizes training parameter configuration, training information and training curve display; "Evaluation" page realizes model evaluation and evaluation information display, and can be configured to deploy necessary parameters to generate deployment package.

Project page icons:

![Project page](../../../../../../docs/CanaanK230/part4/${images}/ubuntu_ai_cube_project.png)

The “images” page icons:

![Image pages](https://www.kendryte.com/ai_docs/zh/main/_images/ubuntu_ai_cube_image.png)

The “Split” page is illustrated:

![Split pages](../../../../../../docs/CanaanK230/part4/${images}/ubuntu_ai_cube_split.png)

Training page graphic:

![Training pages](../../../../../../docs/CanaanK230/part4/${images}/ubuntu_ai_cube_train.png)

The “Assessment” page is illustrated as follows:

![Evaluation page](../../../../../../docs/CanaanK230/part4/${images}/ubuntu_ai_cube_test.png)

### 9.1.3 Creating a dataset {#913-创建数据集}

The dataset formats are available on the Project page by clicking on the new project button, and we provide example data sets for different tasks, which can be found in the AI Cube/example_datasetUnder /, vegetable_cls is an example dataset for image classification tasks.

The corresponding example data sets for different missions are as follows:

| Dataset Name     | Corresponding mandate   | Description                   |
| -------------- | ---------- | ---------------------- |
| vegetable_cls  | Image classification   | Vegetable Classification Scene           |
| insect         | Target detection   | Insect detection scene           |
| Ocular_lesions | Semantic split   | Eyeball lesion region division scene   |
| dataset_td100  | OCR detection    | OCR text detection scenarios        |
| ProductionDate | OCR recognition    | Production date identification scenarios       |
| drink          | Measure learning   | Beverage bottle classification scenario         |
| multilabel2000 | Multi-label classification | Natural landscape multi tag categorization scene |
| bottle         | Abnormality detection   | Bottle nose anomaly detection scenario       |

You can use either our sample dataset or organize your own dataset according to the corresponding format. Here is the structure of the dataset for the vegetable classification scenario:

![Classification of vegetables](../../../../../../docs/CanaanK230/part4/${images}/ubuntu_dataset_cls.png)

Each category has a subdirectory, which contains all images in the corresponding category.

### 9.1.4 Creating a project {#914-创建项目}

Go to the "Project" page - &#62; click on the "New Project" button - &#62; select the task type - &#62; import data set - &#62; select the project storage path - &#62; add the project name - &#62; create the project.

The new project interface is shown in the following diagram:

![New projects](../../../../../../docs/CanaanK230/part4/${images}/ubuntu_new_project.png)

When the project is created, you are automatically taken to the Image page where you can see details of your dataset. On the Split page, you can split the dataset to a custom proportion and view statistics for the split set.

### 9.1.5 Initial training {#915-启动训练}

Go to the Training page and configure the model, data enhancement and training parameters on the left.

Common parameter analysis:

| Platform parameter name     | Common parameter definition            | Parameter semantics analysis                                                 |
| ---------------- | ----------------------- | ------------------------------------------------------------ |
| Model             | model                   | Network models with different structures for different tasks;                     |
| Backbone         | model backbone          | Feature extraction from models of part of network structures, such as models for detecting and splitting tasks;     |
| Whether pre-training       | pretrain                | Whether to load the pre-trained model provided by AI Cube;                             |
| Pre-training model language   | pretrain language       | Task-specific parameters identified by OCR, selecting the sample language for training the pre-training model;        |
| Model size         | model size              | n, s, m, l, x, variants of the same model, differing in model size and input resolution, used for balancing accuracy and speed; |
| Model width         | model width             | The wider the width, the larger the parameters;                                        |
| Image size         | image size              | The model input resolution, where single values represent inputs of &#91;x,x&#93; and double values represent inputs of &#91;x,y&#93;;    |
| ASPP vacuum rate       | ASPP dilation rate      | Parameters for semantic segmentation, different scales of gap bulking and pooling operations, gap bulking at different gap rates that can expand the field of sensation and provide wider contextual information; |
| Code length         | embedding length        | Measures the task-specific parameters of learning, the vector length of the sample that is vectorized;             |
| Automatic data enhancement     | TrivialAugment          | Automatic data enhancement for single charts without parameters;                                  |
| Other data enhancement methods | —                       | Brightness, contrast, saturation, hue, sharpness, flip, rotation, random scale, random crop, perspective transformation, Gaussian blur, histogram balance, grayscale world algorithm, CutOut, random erasing, mask; |
| Learning rate           | learning rate           | Parameters of the optimization algorithm, adjustment step length per iteration;                         |
| Number of iterations         | epoch                   | An epoch is the process of training the neural network once using the entire training sample;          |
| Training batch size       | batchsize               | (a) The number of samples used per forward and reverse propagation;                           |
| Optimizer           | optimizer               | Optimization functions used in network optimization, such as SGD, Adam, etc.;              |
| AutoAnchor       | autoanchor              | Anchor boxes in target detection missions adapt;                                 |
| NMS Options          | nms option              | (a) Differentiating non-maximum suppression options within and between classes in target detection tasks;             |
| Confidence threshold       | confidience threshold   | Filtering for the category of projection boxes, all projection boxes below this threshold will be deleted;         |
| Merged threshold       | IOU threshold           | Maximum value screening of multiple overlapping boxes, calculating the scores of all the test boxes, successively compared to the test box with the highest score, and the test boxes greater than this threshold are removed; similar to the Box threshold in OCR testing; |
| Automatic mixing accuracy     | AMP                     | Different data accuracy for different layers to save memory and increase computing speed;     |
| Index Moving Average     | EMA                     | Smoothing method, to prevent the impact of anomalies, with weights decreasing with time indices;             |
| Early stop             | Early Stopping          | Methods to increase model generalization and prevent overfitting;                           |
| Preheating strategy         | WarmUp                  | Operating learning rate in the initial stages of training, to accelerate model convergence;          |
| Multi-scale training       | MST                     | Training input images at different scales and improving the generalization of the detection model to detect objects of different sizes; |
| loss function         | loss function           | The degree of difference between the model predictions and the actual values used to assess the model, the smaller the loss, the better the model performance; |
| Learning rate scheduling       | learning rate scheduler | Learning rate adjustment strategies, dynamic adjustment of learning rates during training to adapt to gradient decrease processes, including StepLR, CosineAnnealingLR, LinearLR, MultiStepLR, etc.; |
| Loss refresh step length     | loss refresh step       | Frequency of drawing the interface loss curve, in batch;                        |
| GPU index          | gpu index               | Graphic card index number;                                                 |

After the corresponding parameters have been configured according to different tasks, you can click on the "Enhanced Sample" button to view some samples that have been enhanced by data; click on the "Learning Rate Curve" button to view the learning rate changes caused by different learning rate strategies; click on the "Start Training" button, training information will be displayed in the upper right panel, loss curve and indicator curve will be drawn in the middle position; the predicted results of the sample sample will be iteratively displayed in the lower right panel, showing the change in each epoch.

![Training process](../../../../../../docs/CanaanK230/part4/${images}/ubuntu_ai_cube_train-1721612589786-37.png)

### 9.1.6 Model testing {#916-模型测试}

Go to the "Evaluation" page, select the trained model, and then select the test method. The test method is as follows:

| Testing method     | Description                                                         |
| ------------ | ------------------------------------------------------------ |
| Test Set Testing   | Test evaluation of the split test sets and output of test indicator data;           |
| Additional data testing | Testing using and training annotated data in the same format as the data set, outputting test indicator data; |
| Image Catalog Testing | Only the selected models and parameters for training are used to reason all unmarked samples under the image catalog, without test indicators; |

Click the "Start Testing" button to test, and after the test is complete, see your model's performance against the evaluated indicators; double-click the entries in the test data list to view a larger picture of the inference results.

### 9.1.7 Model deployment {#917-模型部署}

If the model's performance meets your needs, you can configure the deployment parameters in the chip adaptor panel, mainly the input resolution of the model and some basic parameters, and click the "Deploy" button to generate the deployment package.

![Deployment package generation](../../../../../../docs/CanaanK230/part4/${images}/ubuntu_ai_cube_deploy.png)

After the deployment package is generated, you can find the following files in the root directory of the current project:

- deployment_source.zip
- mp_deployment_source.zip
- *.kmodel
- deploy_config.json

![Project documentation](../../../../../../docs/CanaanK230/part4/${images}/ubuntu_deployment_bag.png)

### 9.1.8 Boarding preparation {#918-上板准备}

After completing the steps 4.1.1 to 4.1.7, the AI Cube is finished and the kmodel is now deployed on the CanMV-K230 development board. The CanMV-K230 development board is shown in the following diagram:

![CanMV-K230](../../../../../../docs/CanaanK230/part4/${images}/CanMV-K230_front.png)

Before you start the onboard deployment, you need to prepare:

- One CanMV-K230 development board;
- One USB-TypeC data cable;
- One SD card;
- One card reader;
- One HDMI monitor, 1080P;
- One network cable, or file copying directly from SD card without network transfer;

#### 9.1.8.1 image flash {#9181-镜像烧录}

First of all, [Canaan Developer Community (canaan-creative.com)](https://www.kendryte.com/resource), select K230_canmv_sdcard_v##_nncase_v##. img.gz, and select the image for the corresponding version of the nncase_version field from deploy_config.json, which is available from 9.1.7.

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

#### 9.1.8.2 Network configuration {#9182-网络配置}

You can skip this step if you choose to copy files offline using a card reader.

- Serial Port Tool Debugging

Install serial port debugger: MobaXterm Installation: in https://mobaxterm.mobatek.net/download.html 

After launching MobaXterm, select Session –&#62;Serial:

Serial Port selects two consecutive serial ports, and Port Rate Speed (bps) selects 115200.

The little core serial port is required to log in, enter root login; the big core serial port is not required to log in, enter and press "q" to exit the autostart facial recognition program.

![Dual-core serial port](https://www.kendryte.com/ai_docs/zh/main/_images/CanMV-K230-run.png)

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

#### 9.1.8.3 Copying of documents {#9183-文件拷贝}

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

Start tftpd64 and configure the directory for the files to be transferred and the service network adapter.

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

| Documents                                               | Description                                                         |
| -------------------------------------------------- | ------------------------------------------------------------ |
| AICube project directory/&#42;.kmodel                            | Project Generated kmodel                                             |
| AICube project directory/deploy_config.json                  | Deployment Profiles                                                 |
| AI Cube Installer Directory/on_board/elfs/canmv/main_canmv.elf | Compiled executable files                                         |
| test.jpg                                           | Static Graphics Testing                                               |
| deployment_source.zip Other files after unzipping              | For example, ocr missions require copies of Asci0816.zf, HZKf2424.hz and corresponding dictionary files. |

For the above image classification task, a new subfolder test_cls can be created under sharefs, copying:

kmodel file, main_canmv.elf, select a test sample test.jpg, deploy_config.json file to test_cls directory.

### 9.1.9 On-board operation {#919-上板运行}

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

![Static graph inference results](../../../../../../docs/CanaanK230/part4/${images}/cls_result_image.png)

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

![Video Stream inference Results](../../../../../../docs/CanaanK230/part4/${images}/cls_result_video.png)

### 9.1.10 Running MicroPython {#9110-micropython运行}

#### 9.1.10.1 image flash {#91101-镜像烧录}

The image of the flash MicroPython, in [Canaan Developer Community (canaan-creative.com)](https://www.kendryte.com/resource) Click on the link on the left to download the information pageK230/Images, select CanMV-K230_micropython_v ##_sdk_v ##__nncase_v # #. img.gz to download. The version is based on the "nncase_version" field in deploy_config.json. And burn the text using 9.1.8.1 chapters.

> **Note:**
>
> **For k230_canmv and k230_sdk and nncase versions, see links:**
>
> **[CanMV-K230_SDK_nncase Version Correlation - K230 CanMV Document (canaan-creative.com)](https://www.kendryte.com/k230_canmv/dev/zh/CanMV-K230_SDK_nncase版本对应关系.html)**

#### 9.1.10.2 Copying of documents {#91102-文件拷贝}

Use a card reader to make an offline copy, copying the kmodel file, deploy_config.json and test image files to a directory on the SD card and writing that directory.

#### 9.1.10.3 Installing the IDE {#91103-安装ide}

Install CanMV IDE, in [Canaan Developer Community (canaan-creative.com)](https://www.kendryte.com/resource) On the information download page, click Tools on the left and install the CanMV IDE installation packages according to your system.

![CanMV IDE](../../../../../../docs/CanaanK230/part4/${images}/canmv_ide-1721612628530-66.png)

#### 9.1.10.4 Power start-up {#91104-上电启动}

Connect the development board and power it up as shown in the following diagram:

![MicroPython Development Connection](../../../../../../docs/CanaanK230/part4/${images}/micropython_Canmv_k230-1721612631659-69.png)

Start the CanMV IDE, open the file, select the cls_image.py file from the unzipped mp_deployment_source.zip, modify the file path in the red box below to the file path you copied yourself, and perform a single-image inferrence:

![Single-graph inference](../../../../../../docs/CanaanK230/part4/${images}/cls_image_ide.png)

Or open the cls_video.py file, change the file path to the directory where you copied the file, and perform the video inference:

![Video inference](../../../../../../docs/CanaanK230/part4/${images}/cls_video_ide.png)

When the lower left corner of the connection state changes to the following graphic state: ![canmv_ide_connect](../../../../../../docs/CanaanK230/part4/${images}/canmv_ide_connect-1721612638427-76.png)

Click the button to connect to the serial port. Select a third serial port besides the big little core serial port:

![canmv_ide_port](../../../../../../docs/CanaanK230/part4/${images}/canmv_ide_port-1721612639786-79.png) After connecting, click the green triangle button to run.

The single-graph inference results are shown in the figure:

![Single graph inference results](../../../../../../docs/CanaanK230/part4/${images}/cls_result_mp_image.png)

The video inference results are shown in the figure below:

![Video inference Results](../../../../../../docs/CanaanK230/part4/${images}/cls_result_mp_video.png)

## 9.2 Target Detection Tasks Using AI Cube {#92-使用ai-cube实现目标检测任务}

### 9.2.1 Software installation {#921-软件安装}

Use Windows version AI Cube to perform target testing and deploy on CanMV-K230 as an example of a process that is being developed quickly using AI Cube. Please prepare a PC with Windows system and a cuda drive.

Install the dotnet sdk 7.0, download address: [.NET Download (Linux, macOS, and Windows) (microsoft.com)](https://dotnet.microsoft.com/zh-cn/download/dotnet) Please install the appropriate version of the system download and add it to the environment variable.

![Download dotnet sdk 7.0](../../../../../../docs/CanaanK230/part4/${images}/windows_dotnet.png)

First, in [Canaan Developer Community (canaan-creative.com)](https://www.kendryte.com/resource) The information download page, select Tools, download the Windows version of AI Cube, recommended using V1.2 version.

![AI Cube for Windows](../../../../../../docs/CanaanK230/part4/${images}/download_windows_aicube.png)

Download the installation package and unzip it. The directory structure after unzipping is as follows:

![AI Cube Directory Structure](../../../../../../docs/CanaanK230/part4/${images}/windows_ai_cube.png)

Double-click AI_Cube.exe to launch the software. For specific instructions, refer to the user guide. The example_dataset directory is an example dataset for the eight types of tasks provided; example_projects are example projects for the eight tasks provided; The on_board directory contains CanMV-k230 flash image, MicroPython flash image, EVB flash image and executable elf files on CanMV-k230 and EVB development boards; canmv_ide-4.0.5.exe is a IED software developed using MicroPython.

### 9.2.2 Function page introduction {#922-功能页介绍}

AI Cube contains five function pages, the "Project" page mainly realizes project management function, displaying current projects and recent projects; "Image" page displays the data set information of the current project, and the user can view the image of the data set; "Split" page displays split information, statistical split category and different split sets images; "Training" page realizes training parameter configuration, training information and training curve display; "Evaluation" page realizes model evaluation and evaluation information display, and can be configured to deploy necessary parameters to generate deployment package.

Project page icons:

![Project page](../../../../../../docs/CanaanK230/part4/${images}/windows_ai_cube_project.png)

The “images” page icons:

![Image pages](https://www.kendryte.com/ai_docs/zh/main/_images/windows_ai_cube_image.png)

The “Split” page is illustrated:

![Split pages](../../../../../../docs/CanaanK230/part4/${images}/windows_ai_cube_split.png)

Training page graphic:

![Training pages](../../../../../../docs/CanaanK230/part4/${images}/windows_ai_cube_train.png)

The “Assessment” page is illustrated as follows:

![Evaluation page](../../../../../../docs/CanaanK230/part4/${images}/windows_ai_cube_test.png)

### 9.2.3 Creating a dataset {#923-创建数据集}

The dataset formats are available on the Project page by clicking on the new project button, and we provide example data sets for different tasks, which can be found in the AI Cube/example_datasetUnder /directory, insect is the sample dataset for target detection tasks.

You can either use the sample data sets we provide or organize your data set according to the corresponding format. Below is the structure of the data set for insect detection scenarios, formatted in accordance with the VOC data set format:

```
insect
|---JPEGImages
    |---0001.jpg
    |---0002.jpg
    |---0003.jpg
    |---...
|---Annotations
    |---0001.xml
    |---0002.xml
    |---0003.xml
    |---...
```



Note: Target detection data sets also support YOLO data formats and CoCo data formats, see software new projects.

### 9.2.4 Creating a project {#924-创建项目}

Go to the "Project" page - &#62; click on the "New Project" button - &#62; select the task type - &#62; import data set - &#62; select the project storage path - &#62; add the project name - &#62; create the project.

The new project interface is shown in the following diagram:

![New target detection project](../../../../../../docs/CanaanK230/part4/${images}/windows_ai_cube_new_project.png)

When the project is created, you are automatically taken to the Image page where you can see details of your dataset. On the Split page, you can split the dataset to a custom proportion and view statistics for the split set.

### 9.2.5 Initial training {#925-启动训练}

The description of the training parameters and their configuration is provided in section 4.1.5.

After the corresponding parameters are configured, you can click on the "Enhanced Sample" button to view the samples that have been enhanced by data; click on the "Learning Rate Curve" button to view the learning rate changes caused by different learning rate strategies; click on the "Start Training" button, training information will be displayed in the upper right panel, loss curve and indicator curve will be drawn in the middle position; the predicted results of the samples will be displayed in the lower right panel iteratively showing the changes in each epoch.

![Target detection training](../../../../../../docs/CanaanK230/part4/${images}/windows_ai_cube_train-1721612664103-102.png)

### 9.2.6 Model testing {#926-模型测试}

Go to the "Evaluation" page, select the trained model, and then select the test method. The test method is as follows:

| Testing method     | Description                                                         |
| ------------ | ------------------------------------------------------------ |
| Test Set Testing   | Test evaluation of the split test sets and output of test indicator data;           |
| Additional data testing | Testing using and training annotated data in the same format as the data set, outputting test indicator data; |
| Image Catalog Testing | Only the selected models and parameters for training are used to reason all unmarked samples under the image catalog, without test indicators; |

Click the "Start Testing" button to test, and after the test is complete, see your model's performance against the evaluated indicators; double-click the entries in the test data list to view a larger picture of the inference results.

### 9.2.7 Model deployment {#927-模型部署}

If the model's performance meets your needs, you can configure the deployment parameters in the chip adaptor panel, mainly the input resolution of the model and some basic parameters, and click the "Deploy" button to generate the deployment package.

![Model deployment](../../../../../../docs/CanaanK230/part4/${images}/windows_ai_cube_deploy.png)

After the deployment package is generated, you can find the following files in the root directory of the current project:

- deployment_source.zip
- mp_deployment_source.zip
- *.kmodel
- deploy_config.json

![Preparation of documents](../../../../../../docs/CanaanK230/part4/${images}/windows_ai_cube_bag.png)

### 9.2.8 Boarding preparation {#928-上板准备}

After completing the steps 4.2.1 to 4.2.7, the AI Cube is finished and the kmodel is now deployed on the CanMV-K230 development board. The CanMV-K230 development board is shown in the following diagram:

![CanMV-K230](../../../../../../docs/CanaanK230/part4/${images}/CanMV-K230_front-1721612672227-109.png)

Before you start the onboard deployment, you need to prepare:

- One CanMV-K230 development board;
- One USB-TypeC data cable;
- One SD card;
- One card reader;
- One HDMI monitor, 1080P;
- One network cable, or file copying directly from SD card without network transfer;

#### 9.2.8.1 image flash {#9281-镜像烧录}

First of all, [Canaan Developer Community (canaan-creative.com)](https://www.kendryte.com/resource), select K230_canmv_sdcard_v##_nncase_v##. img.gz, and select the image for the corresponding version of the nncase_version field from deploy_config.json, which is available from 9.2.7.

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

![rufus-flash-from-file](../../../../../../docs/CanaanK230/part4/${images}/rufus_select-1721612675762-112.png)

2) Click the "Start" button to start burning, the burning process has a progress bar display, after burning ends prompts "ready".

![rufus-flash](../../../../../../docs/CanaanK230/part4/${images}/rufus_start-1721612676896-115.png)

![rufus-sure](../../../../../../docs/CanaanK230/part4/${images}/rufus_sure-1721612679427-118.png)

![rufus-warning](../../../../../../docs/CanaanK230/part4/${images}/rufus_warning-1721612683931-121.png)

![rufus_finish](../../../../../../docs/CanaanK230/part4/${images}/rufus_finish-1721612686362-124.png)

After flashing, insert the SD card into the development board and power it up:

![Board line connection](../../../../../../docs/CanaanK230/part4/${images}/CanMV-K230-poweron-1721612689216-127.png)

Displays connected to HDMI port, which requires networking to connect to the port.

#### 9.2.8.2 Network configuration {#9282-网络配置}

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

![net_config_0](../../../../../../docs/CanaanK230/part4/${images}/net_config_0-1721612696260-132.png)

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

#### 9.2.8.3 Copying of documents {#9283-文件拷贝}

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

![net_config_1](../../../../../../docs/CanaanK230/part4/${images}/net_config_1-1721612699674-135.png)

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

| Documents                                               | Description                                                         |
| -------------------------------------------------- | ------------------------------------------------------------ |
| AICube project directory/&#42;.kmodel                            | Project Generated kmodel                                             |
| AICube project directory/deploy_config.json                  | Deployment Profiles                                                 |
| AI Cube Installer Directory/on_board/elfs/canmv/main_canmv.elf | Compiled executable files                                         |
| test.jpg                                           | Static Graphics Testing                                               |
| deployment_source.zip Other files after unzipping              | For example, ocr missions require copies of Asci0816.zf, HZKf2424.hz and corresponding dictionary files. |

For the above image classification task, a new subfolder test_det can be created under sharefs, copying:

kmodel file, main_canmv.elf, select a test sample test.jpg, deploy_config.json file to test_det directory.

If you want to compile your own C++ source code, you can refer to: [kendryte/k230_sdk: Kendryte K230 SDK (github.com)](https://github.com/kendryte/k230_sdk) Build a compilation environment that will deploy the package deployment_source.zip after the pressure is lifted."canmv/example_code_k230"A copy of the directory to 'k230_sdk Roots/src/big/nncaseUnder and enter into the example_code_k230 directory, giving permission to compile scripts and compile them:

```
chmod +x build_app.sh
./build_app.sh
```



If you do not want to compile yourself, you can skip the above compilation steps and use the elf files we provide directly.

### 9.2.9 On-board operation {#929-上板运行}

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

![Static graph inference results](../../../../../../docs/CanaanK230/part4/${images}/det_result_image.png)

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

![Video Stream inference Results](../../../../../../docs/CanaanK230/part4/${images}/det_result_video.png)

### 9.2.10 Running MicroPython {#9210-micropython运行}

#### 9.2.10.1 image flash {#92101-镜像烧录}

The image of the flash MicroPython, in [Canaan Developer Community (canaan-creative.com)](https://www.kendryte.com/resource) Click on the link on the left to download the information pageK230/Images, select CanMV-K230_micropython_v ##_sdk_v ##__nncase_v # #. img.gz to download. The version is based on the "nncase_version" field in deploy_config.json. And burn the text using 9.2.8.1 chapters.

> **Note:**
>
> **For k230_canmv and k230_sdk and nncase versions, see links:**
>
> **[CanMV-K230_SDK_nncase Version Correlation - K230 CanMV Document (canaan-creative.com)](https://www.kendryte.com/k230_canmv/dev/zh/CanMV-K230_SDK_nncase版本对应关系.html)**

#### 9.2.10.2 Copying of documents {#92102-文件拷贝}

Use a card reader to make an offline copy, copying the kmodel file, deploy_config.json and test image files to a directory on the SD card and writing that directory.

#### 9.2.10.3 Installing the IDE {#92103-安装ide}

Install CanMV IDE, in [Canaan Developer Community (canaan-creative.com)](https://www.kendryte.com/resource) On the information download page, click Tools on the left and install the CanMV IDE installation packages according to your system.

![CanMV IDE](../../../../../../docs/CanaanK230/part4/${images}/canmv_ide.png)

#### 9.2.10.4 Power start-up {#92104-上电启动}

Connect the development board and power it up as shown in the following diagram:

![MicroPython Development Connection](../../../../../../docs/CanaanK230/part4/${images}/micropython_Canmv_k230.png)

Start the CanMV IDE, open the file, select the cls_image.py file from the unzipped mp_deployment_source.zip, modify the file path in the red box below to the file path you copied yourself, and perform a single-image inferrence:

![Single-graph inference](../../../../../../docs/CanaanK230/part4/${images}/det_image_ide.png)

Or open the cls_video.py file, change the file path to the directory where you copied the file, and perform the video inference:

![Video inference](../../../../../../docs/CanaanK230/part4/${images}/det_video_ide.png)

When the lower left corner of the connection state changes to the following graphic state: ![canmv_ide_connect](../../../../../../docs/CanaanK230/part4/${images}/canmv_ide_connect.png)

Click the button to connect to the serial port. Select a third serial port besides the big little core serial port:

![canmv_ide_port](../../../../../../docs/CanaanK230/part4/${images}/canmv_ide_port.png) After connecting, click the green triangle button to run.

The single-figure inference is as follows:

![Single graph inference results](../../../../../../docs/CanaanK230/part4/${images}/det_result_mp_image.png)

Video inference results:

![Video inference Results](../../../../../../docs/CanaanK230/part4/${images}/det_result_mp_video.png)
