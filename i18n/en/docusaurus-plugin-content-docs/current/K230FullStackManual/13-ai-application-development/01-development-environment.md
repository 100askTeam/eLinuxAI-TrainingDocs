---
sidebar_position: 1
title: "Set up the AI development environment"
description: "K230 AI - Build an AI Application Development Environment"
toc_max_heading_level: 3
---

# Set up the AI development environment

> Adapted from the K230 Development Manual, version 1.0 (November 30, 2024). The text, tables, sample code, and figures come from the original manual.

Because each AI algorithm uses a different environment and K230 requires specific libraries for model conversion, the virtual machine with Ubuntu 20.04 version used by VMware was prepared in advance.

## Booting Ubuntu Virtual Machine with VMware {#使用vmware开启ubuntu虚拟机}

Access the 03&#92;_Ubuntu Virtual Machine/ in the resource directory

![K230 Embedded AI Full Stack Development Guide - 141](../../../../../../docs/K230FullStackManual/images/image-141.png)

This directory contains the VMware installation package and the Ubuntu virtual machine. The following demonstrates how to install VMware and open the Ubuntu virtual machine.

-   Double-click to open the VMware-workstation-full-17.5.2-23775571.exe file

![K230 Embedded AI Full Stack Development Guide - 142](../../../../../../docs/K230FullStackManual/images/image-142.png)

Keep clicking Next to install the VMware virtual machine software.

-   Unzip the Ubuntu Virtual Machine zip file Ubuntu&#92;_20.04.4&#92;_VM.zip
-   Boot Ubuntu virtual machine with VMware:
-   Open the VMware software
-   View the tab at the top of the software, click **Documents** As shown in the figure below:

![K230 Embedded AI Full Stack Development Guide - 143](../../../../../../docs/K230FullStackManual/images/image-143.png)

-   Click Open, pops up the file manager, here we need to jump to the path of the unzipped Ubuntu virtual machine
-   Select the Ubuntu image file Ubuntu&#92;_20.04.4&#92;_VM&#92;_LinuxVMImages.COM.vmx in the Ubuntu&#92;_20.04.4&#92;_VM directory, as shown in the following figure:

![K230 Embedded AI Full Stack Development Guide - 144](../../../../../../docs/K230FullStackManual/images/image-144.png)

-   Click to open this virtual machine

![K230 Embedded AI Full Stack Development Guide - 145](../../../../../../docs/K230FullStackManual/images/image-145.png)

-   The first time you open the dialog box that tells you that the virtual machine has been duplicated, click **I have copied the virtual machine**

![K230 Embedded AI Full Stack Development Guide - 146](../../../../../../docs/K230FullStackManual/images/image-146.png)

-   Wait a few seconds, the system will automatically start up, after it starts up, mouse click **Ubuntu** The word, you can enter the login dialog box, enter the password ubuntu to log into the Ubuntu system.

## Experience different development environments {#体验不同的开发环境}

Because of the development process we need to switch between different environments, be sure to experience and become familiar with the use and switching of different environments.

1.  **Enter the face model environment**

Create a new terminal in Ubuntu and enter the following command directly in the terminal:

```text
conda activate py39_mobilenet
```

Ubuntu has this environment installed by default and can be activated directly. You can also see the packages installed in this environment.

If you want to exit the conda environment,

```text
conda deactivate
```

&#42;&#42;Note:&#42;&#42; If you want to create your own conda environment, you can do the following:

```text
conda create -n py39_mymobilenet python=3.9
conda activate py39_mymobilenet
```

The requirements.txt file, which contains the environment for the facial model algorithm, is available in the Ai application development material under the 02/face model directory. The file can be transferred to the Ubuntu virtual machine (by dragging it directly into the virtual machine).

```text
pip install -r requirements.txt 
```

1.  **Enter the target detection environment**

Create a new terminal in Ubuntu and enter the following command directly in the terminal:

```text
conda activate py39_yolov8
```

Ubuntu has this environment installed by default and can be activated directly. You can also see the packages installed in this environment.

If you want to exit the conda environment, you can execute:

```text
conda deactivate
```

&#42;&#42;Note:&#42;&#42; If you want to create your own conda environment, you can do the following:

```text
conda create -n py39_yolov8 python=3.9
pip3 install torch==2.4.1 torchvision==0.19.1 torchaudio==2.4.1
pip install ultralytics==8.3.31
pip install onnx==1.17.0 onnxruntime==1.19.2 onnxsim==0.4.36
pip install numpy==1.26.4
```

References: [YOLOv8 - Ultralytics YOLO Documentation](https://docs.ultralytics.com/zh/models/yolov8/)

1.  **Enter the Kmodel model conversion environment**

Enter the k230 SDK directory

```text
cd k230_sdk
```

② Activation

```text
sudo docker run -u root -it -v $(pwd):$(pwd) -v $(pwd)/toolchain:/opt/toolchain -w $(pwd) ghcr.io/kendryte/k230_sdk /bin/bash
```

3 Installed nncase Library

```text
pip install nncase==2.9.0
pip install nncase-kpu==2.9.0
```

**Note: **If you want to exit docker, type**exit** And press return.

If you want to configure your docker environment from scratch, you can create a new terminal in Ubuntu and install the docker package.

```text
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
#Get K230 Docker image
docker pull ghcr.io/kendryte/k230_sdk
```

After the acquisition is complete, you can perform steps ① and ② to enter the docker environment.

If any problems occur during the installation process and the installation fails, the default docker environment in Ubuntu can be used.

## Accessing the Serial Terminal on the Development Board {#访问开发板串口终端}

Since the K230 has two systems, one for the rt-smart big core system and one for the Linux little core, there are two serial ports on the K230, one serial port A, which accesses the Linux system, and the other serial port B, which accesses the RT-Smart system. In the following documentation, the serial port for accessing the Linux little core system is abbreviated as serial port A; the serial port for accessing the RT-Smart big core system is abbreviated as serial port B.

![K230 Embedded AI Full Stack Development Guide - 147](../../../../../../docs/K230FullStackManual/images/image-147.png)

The following will be used [MobaXterm](https://mobaxterm.mobatek.net/) Serial application accesses the port number. Below is a guide to use serial access to debug console on the development board, click **Session** Session, and select Serial serial port, as shown in the following figure:

![K230 Embedded AI Full Stack Development Guide - 148](../../../../../../docs/K230FullStackManual/images/image-148.png)

In the steps you can select serial port A and serial port B, respectively to access Linux little core serial information and RT-Smart big core serial information.

## File Transfer with Ubuntu {#开发板与ubuntu的文件传输}

The development board and Ubuntu can be transferred using ADB function, connected to the PC end with two data cables, and wait for the development board system to boot completely (about 1 minute), when the Ubuntu virtual machine is in the on state, the ADB device tab pops up, as shown below:

![K230 Embedded AI Full Stack Development Guide - 149](../../../../../../docs/K230FullStackManual/images/image-149.png)

1.  Click Connect to Virtual Machine
2.  Select Ubuntu 20.04 virtual machine
3.  Click Remember my choice and do not ask again (the next development board starts will automatically connect to the virtual machine)
4.  Click to confirm

If no device is displayed, VMware may have selected it automatically. Switching connections to devices can be done in the following ways.

1.  You can click on the option box above VMware **Virtual machine**

![K230 Embedded AI Full Stack Development Guide - 150](../../../../../../docs/K230FullStackManual/images/image-150.png)

1.  Select mobile devices
2.  Find equipment **Linux Foundation 100ASK\_K230** ADB equipment
3.  Click **Connection (disconnect from host)**

If you have a virtual machine, you can use the following command to create a virtual machine:

```text
sudo adb devices
```

The implementation structure is as follows:

![K230 Embedded AI Full Stack Development Guide - 151](../../../../../../docs/K230FullStackManual/images/image-151.png)

You can see the corresponding adb device, and you can use adb to transfer files between the board and Ubuntu.

If you need to transfer the 1.txt file from Ubuntu to the development board, you can do the following:

1.  Create a 1.txt file

```text
touch 1.txt
echo 100ask > 1.txt
```

![K230 Embedded AI Full Stack Development Guide - 152](../../../../../../docs/K230FullStackManual/images/image-152.png)

1.  Transfer the file to the development board using adb (where 1.txt can replace any file)

```text
adb push 1.txt /sharefs
```

![K230 Embedded AI Full Stack Development Guide - 153](../../../../../../docs/K230FullStackManual/images/image-153.png)

1.  Open serial port A to enter the Linux little core serial console

```text
cd /sharefs/
cat 1.txt
```

![K230 Embedded AI Full Stack Development Guide - 154](../../../../../../docs/K230FullStackManual/images/image-154.png)

&#42;&#42;Note:&#42;&#42; Files in the /sharefs directory, accessible by both rt-smart and Linux

If you need to pull files from the development board to the Ubuntu side, you can do the following:

1.  Create a new 2.txt in the little core directory and write any text

```text
touch 2.txt
echo 100ask > 2.txt
```

1.  On Ubuntu, create a new terminal and run the following command:

```text
adb pull /sharefs/2.txt
```

![K230 Embedded AI Full Stack Development Guide - 155](../../../../../../docs/K230FullStackManual/images/image-155.png)

The extracted files are saved in the current directory.

1.  Run the following command to view the current directory and extracted files

```text
ls
cat 2.txt
```

![K230 Embedded AI Full Stack Development Guide - 156](../../../../../../docs/K230FullStackManual/images/image-156.png)

---

Copyright Shenzhen 100ASK Technology Co., Ltd.
Unauthorized copying, reproduction, modification, or distribution of this manual may result in legal action.
