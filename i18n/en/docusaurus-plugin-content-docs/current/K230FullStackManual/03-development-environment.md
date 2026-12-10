---
sidebar_position: 4
title: "Set up the development environment"
description: "K230 Embedded AI Full-Stack Development Handbook: Set up the development environment"
toc_max_heading_level: 3
---

# Set up the development environment

> Adapted from the K230 Development Manual, version 1.0 (November 30, 2024). The text, tables, sample code, and figures come from the original manual.

Prerequisite: Ubuntu20.04. Ubuntu virtual machine from accessible data CD

If you do not have Ubuntu environment can be used virtual machine, VMware download link: [https://www.vmware.com/products/desktop-hypervisor.html](https://www.vmware.com/products/desktop-hypervisor.html)

## Booting Ubuntu Virtual Machine with VMware {#使用vmware开启ubuntu虚拟机}

Access the 03&#92;_Ubuntu Virtual Machine/ file in the resource directory.

![K230 Embedded AI Full Stack Development Manual - 040](../../../../../docs/K230FullStackManual/images/image-040.png)

This directory contains the VMware installation package and the Ubuntu virtual machine. The following demonstrates how to install VMware and open the Ubuntu virtual machine.

-   Double-click to open the VMware-workstation-full-17.5.2-23775571.exe file

![K230 Embedded AI Full Stack Development Manual - 041](../../../../../docs/K230FullStackManual/images/image-041.png)

Keep clicking Next to install the VMware virtual machine software.

-   Unzip the Ubuntu Virtual Machine zip file Ubuntu&#92;_20.04.4&#92;_VM.zip
-   Boot Ubuntu virtual machine with VMware:
-   Open the VMware software
-   View the tab at the top of the software, click **Documents** As shown in the figure below:

![K230 Embedded AI Full Stack Development Manual - 042](../../../../../docs/K230FullStackManual/images/image-042.png)

-   Click Open, pops up the file manager, here we need to jump to the path of the unzipped Ubuntu virtual machine
-   Select the Ubuntu image file Ubuntu&#92;_20.04.4&#92;_VM&#92;_LinuxVMImages.COM.vmx in the Ubuntu&#92;_20.04.4&#92;_VM directory, as shown in the following figure:

![K230 Embedded AI Full Stack Development Manual - 043](../../../../../docs/K230FullStackManual/images/image-043.png)

-   Click to open this virtual machine

![K230 Embedded AI Full Stack Development Guide - 044](../../../../../docs/K230FullStackManual/images/image-044.png)

-   The first time you open the dialog box that tells you that the virtual machine has been duplicated, click **I have copied the virtual machine**

![K230 Embedded AI Full Stack Development Guide - 045](../../../../../docs/K230FullStackManual/images/image-045.png)

-   Wait a few seconds, the system will automatically start up, after it starts up, mouse click **Ubuntu** The word, you can enter the login dialog box, enter the password ubuntu to log into the Ubuntu system.

## K230 SDK Environment Build {#k230-sdk环境搭建}

### Configuring the RT-Smart SDK environment {#配置rt-smart-sdk环境}

1.  **Install packages using apt**

Update the apt source:

```text
sudo apt update
```

Install package:

```text
sudo apt-get install -y --fix-broken --fix-missing --no-install-recommends \
  sudo vim wget curl git git-lfs openssh-client net-tools sed tzdata expect mtd-utils inetutils-ping locales \
  sed make binutils build-essential diffutils gcc g++ bash patch gzip bzip2 perl tar cpio unzip rsync file bc findutils \
  dosfstools mtools bison flex autoconf automake \
  libc6-dev-i386 libncurses5:i386 libssl-dev \
  python3 python3-pip python-is-python3 \
  lib32z1 scons libncurses5-dev \
  kmod fakeroot pigz tree doxygen gawk pkg-config libyaml-dev libconfuse2 libconfuse-dev cmake
```

1.  **Change pips for the source**

Edit the pip profile file and set global pip configuration options

```text
sudo vi /etc/pip.conf
```

The amendment reads as follows:

```text
[global]
timeout = 60
index-url = https://pypi.tuna.tsinghua.edu.cn/simple
extra-index-url = https://mirrors.aliyun.com/pypi/simple/ https://mirrors.cloud.tencent.com/pypi/simple
```

1.  **Installing software using pip**

```text
python3 -m pip install -U pyyaml pycryptodome gmssl \
numpy==1.19.5 protobuf==3.17.3 Pillow onnx==1.9.0 onnx-simplifier==0.3.6 onnxoptimizer==0.2.6 onnxruntime==1.8.0 cmake
```

&#42;&#42; Note: &#42;&#42; If you encounter the ModuleNotFoundError: No module named 'setuptools.extern.six' error, skip it and continue down.

1.  **Install Microsoft packages**
2.  Using wget, download a file named "packages-microsoft-prod.deb" and save it to the current directory.

```text
wget https://packages.microsoft.com/config/ubuntu/20.04/packages-microsoft-prod.deb -O packages-microsoft-prod.deb
```

1.  Install the package with the "dpkg" tool.

```text
sudo dpkg -i packages-microsoft-prod.deb && rm packages-microsoft-prod.deb
```

1.  Update software sources

```text
sudo apt-get update
```

1.  Installation of the development library for two software packages, .NET and ICU (international component)

```text
sudo apt-get install -y dotnet-runtime-7.0 libicu-dev
```

1.  **Installing Disk Mirroring Tool**
2.  Create a temporary folder

```text
mkdir tmp
```

1.  Get Disk Mirroring Tool Installation Package

```text
wget https://github.com/pengutronix/genimage/releases/download/v16/genimage-16.tar.xz -O ./tmp/genimage-16.tar.xz
```

1.  Enter the temporary folder

```text
cd tmp/
```

1.  Unzip the installation zip

```text
tar -xf genimage-16.tar.xz
```

1.  Access the tool source directory

```text
cd genimage-16
```

1.  Compile source code

```text
./configure \
&& make -j \
```

1.  Installation program

```text
sudo make install && cd ../../
```

1.  **Cleaning the cache**

```text
sudo rm -rf /var/lib/apt/lists/*
```

1.  **Set the default system language and character encoding**

```text
sudo localedef -i en_US -c -f UTF-8 -A /usr/share/locale/locale.alias en_US.UTF-8
```

1.  **Create Tool Link Path**

```text
sudo mkdir -p /opt/toolchain/
```

### Compile RT-Smart + Linux SDK {#编译rt-smart--linux-sdk}

1.  **Enter the SDK root directory**

```text
cd k230_sdk
```

1.  **Download toolchain**

```text
source tools/get_download_url.sh && make prepare_sourcecode
```

1.  **Enter the docker environment**

```text
sudo docker run -u root -it -v $(pwd):$(pwd) -v $(pwd)/toolchain:/opt/toolchain -w $(pwd) ghcr.io/kendryte/k230_sdk /bin/bash
```

1.  **Compile SDK**

```text
make CONF=k230_canmv_dongshanpi_defconfig
```

Note: sdk does not support multi-process compilation, so do not add any -j32-like multi-process compilation parameters.

If you want to exit the docker environment **exit**

After compilation, in the &#92;&#96;output/xx\_defconfig/imagesThe compiled output is displayed under the &#92;&#96; directory.

```text
.
├── big
│   ├── mpp
│   └── rt-smart
├── common
│   ├── big-opensbi
│   ├── cdk
│   └── little-opensbi
├── images
│   ├── big-core
│   ├── k230_canmv_dongshanpi_sdcard_v1.6_nncase_v2.8.3.img.gz -> sysimage-sdcard.img.gz
│   ├── little-core
│   ├── sysimage-sdcard.img
│   └── sysimage-sdcard.img.gz
└── little
├── buildroot-ext
├── linux
└── uboot
```

The image files under the “images” directory are described as follows:

“sysimage-sdcard.img” – a non-secure boot image of sd and emmc;

"sysimage-sdcard.img.gz" – a non-secure boot image package for SD and emmc (gzip-compressed file of the sysimage-sdcard.img file), which must be unzipped before flashing.

"sysimage-sdcard&#92;_aes.img.gz" is an aes safe boot image package for SD and emmc, which must be unzipped before flashing.

"sysimage-sdcard&#92;_sm.img.gz" is a sm safe boot image package for SD and emmc, which must be unzipped before flashing.

Security image are not generated by default, if security image are required, refer to 4.3.4 to enable security image.

The build writes the big-core system files to "images/big-core"Catalogue".

The little core system is a compiled product.images/little-core"Catalogue".

## K230&#92;_SDK User Guide {#k230_sdk使用指南}

### Overview {#概述}

1.  **SDK Software Architecture Overview**

The K230 SDK is a software development kit for the K230 development board, containing source code, toolchains and other related resources needed to develop Linux&RT-smart dual-core isotopic systems.

The K230 SDK software architecture hierarchy is shown in Figure 1-1:

![K230 Embedded AI Full Stack Development Manual - 046](../../../../../docs/K230FullStackManual/images/image-046.png)

Figure 1-1 K230 SDK Software Architecture

### SDK compilation {#sdk-编译}

1.  **Introduction to Compiler**

K230 SDK supports one-click compilation of large little core operating system and public components, generating burnable image files for deployment to the development board to start running. The user name of the Linux system on the device is root without password;

1.  **SDK Configuration**

The K230 SDK uses Kconfig as the SDK configuration interface, with default board-level configuration support placed in the configs directory.

The K230 SDK uses Kconfig as the SDK configuration interface, with default board-level configuration support placed in the configs directory.

2.1 **Profile File Description**

"k230&#92;_evb&#92;_defconfig": Default SDK configuration file based on K230 USIP LP3 EVB

"k230&#92;_evb&#92;_usiplpddr4&#92;_defconfig": Default SDK configuration file based on K230 USIP LP4 EVB

"k230d&#92;_defconfig": Default SDK configuration file based on K230-SIP-EVB

"k230&#92;_evb&#92;_nand&#92;_defconfig": Default SDK configuration file based on K230 USIP LP3 EVB that generates nand image

"k230&#92;_canmv&#92;_defconfig": Default SDK configuration file based on K230-PI (canmv)

"k230&#92;_canmv&#92;_dongshanpi&#92;_defconfig": Default SDK configuration file based on Dongshan PI (canmv)

### SDK Product Introduction {#sdk产物介绍}

For compiling the SDK, refer to the section on building the SDK environment.

1.  **Compile output**

After the compilation is complete, in the “output/xx\_defconfig/imagesThe output of the compilation can be seen in the directory.

![K230 Embedded AI Full Stack Development Manual - 047](../../../../../docs/K230FullStackManual/images/image-047.png)

The image files under the “images” directory are described as follows:

“sysimage-sdcard.img” – a non-secure boot image of sd and emmc;

"sysimage-sdcard.img.gz" – a non-secure boot image package for SD and emmc (gzip-compressed file of the sysimage-sdcard.img file), which must be unzipped before flashing.

"sysimage-sdcard&#92;_aes.img.gz" is an aes safe boot image package for SD and emmc, which must be unzipped before flashing.

"sysimage-sdcard&#92;_sm.img.gz" is a sm safe boot image package for SD and emmc, which must be unzipped before flashing.

Security image are not generated by default, if security image are required, refer to 4.3.4 to enable security image.

The build writes the big-core system files to "images/big-core"Catalogue".

The little core system is a compiled product.images/little-core"Catalogue".

1.  **Non-fast image**

The sdk compiles the quickboot image by default (uboot boots directly, not through the uboot command line). If you need to use the uboot command line, please see below for how to unconfigure "CONFIG&#92;_QUICK&#92;_BOOT":

In the sdk root directory, run make menuconfig, select board configuration, and uncheck quick boot configuration.

A fast start system method: enter uboot to execute "setenv quick&#92;_boot true; saveenv;"

1.  **Security image**

sdk does not generate security image by default, if you need a security image, see the add below **CONFIG\_GEN\_SECURITY\_IMG** Configuration:

In the sdk root directory, run "make menuconfig", select "board configuration", and add the "create security image" option.

1.  **debug image**

sdk generates a release image by default, if you need a debug image, see the addition below **CONFIG\_BUILD\_DEBUG\_VER** Configuration:

The library is a library that contains the library of the sdk. debug/release "Debug" option.

### SDK memory configuration {#sdk内存配置}

In k230 &#92; _sdk Run &#92; 'make menuconfig-&#62;Memory configuration&#92;&#96;can configure memory spaces used in each region or can be compiled directlyconfigs/k230&#92;_evb&#92;_defconfig modified, region descriptions as follows

```text
CONFIG_MEM_TOTAL_SIZE="0x20000000"      #内存总体容量          不支持配置
CONFIG_MEM_PARAM_BASE="0x00000000"      #参数分区起始地址       不支持配置
CONFIG_MEM_PARAM_SIZE="0x00100000"      #参数分区大小           不支持配置
CONFIG_MEM_IPCM_BASE="0x00100000"       #核间通讯起始地址       不支持配置
CONFIG_MEM_IPCM_SIZE="0x00100000"       #核间通讯共享内存大小    不支持配置
CONFIG_MEM_RTT_SYS_BASE="0x00200000"    #大核RTT起始地址        支持配置
CONFIG_MEM_RTT_SYS_SIZE="0x07E00000"    #大核RTT使用的地址范围   支持配置
CONFIG_MEM_AI_MODEL_BASE="0x1FC00000"   #AI模型加载起始地址      支持配置
CONFIG_MEM_AI_MODEL_SIZE="0x00400000"   #AI模型加载地址区域      支持配置
CONFIG_MEM_LINUX_SYS_BASE="0x08000000"  #小核linux起始地址       支持配置
CONFIG_MEM_LINUX_SYS_SIZE="0x08000000"  #小核linux地址区域       支持配置
CONFIG_MEM_MMZ_BASE="0x10000000"        #mmz共享内存其实地址     支持配置
CONFIG_MEM_MMZ_SIZE="0x0FC00000"        #mmz 共享内存区域       支持配置
CONFIG_MEM_BOUNDARY_RESERVED_SIZE="0x00001000"  #隔离区         不支持配置
```

## Common commands {#常用命令}

### Common commands {#常用命令-1}

1.  Basic compiler commands

| Order | Explanation |
| --- | --- |
| source tools/get_download_url.sh && make prepare_sourcecode | Download toolchain and prepare source code |
| sudo mount --bind $(pwd)/toolchain /opt/toolchain | Mount Tool Chain Directory |
| make CONF=k230_canmv_dongshanpi_defconfig prepare_memory | Configuration board-level model |
| make CONF=k230_canmv_dongshanpi_defconfig | Compile SDK |

1.  Parsing all commands

| Order | Explanation |
| --- | --- |
| make CONF=k230_canmv_dongshanpi_defconfig | Compile dshanpi-canmv development board configuration, which will compile firmware to generate the corresponding configuration |
| make | Build all k230 SDK configurations |
| make prepare_sourcecode | Download and prepare source code |
| make little-core-opensbi | Build k230 small core opensbi |
| make big-core-opensbi | Build k230 Large Core opensbi |
| make mpp-apps | Build sample code for mpp kernel driver user api lib and k230 |
| make rt-smart | Build mpp rtsmart kernel, userapps and opensbi |
| make rt-smart-kernel | Build the rtsmart kernel |
| make rt-smart-apps | Build rtsmart user applications |
| make cdk-kernel | Build CDK kernel code |
| make cdk-kernel-install | Installing the compiled product of the CDK kernel to rt-smart and rootfs |
| make cdk-user | Build CDK user code |
| make cdk-user-install | Install CDK user compiled products on rt-smart and rootfs |
| make uboot | Build the k230 uboot code with defconfig |
| make uboot-menuconfig | The uboot menu, select save to save to output/xxx_defconfig/little/uboot/.config |
| make uboot-savedefconfig | Save the uboot configuration tooutput/xxx_defconfig/little/uboot/defconfig |
| make uboot-rebuild | Rebuild k230 uboot |
| make uboot-clean | Run clean in the k230 uboot build directory, run make uboo-reputation to build all source code |
| make linux | Build k230 Linux code with defconfig |
| make linux-rebuild | Rebuild k230 Linux kernel |
| make linux-menuconfig | Linux kernel Menufonig, select Save to save tooutput/xxx_defconfig/little/linux/.config |
| make linux-savedefconfig | Save Linux kernel configuration tooutput/xxx_defconfig/little/linux/defconfig |
| make linux-clean | Clean the Linux kernel build directory, run make linux-restart to build all source code |
| make buildroot | Build k230 buildroot with defconfig |
| make buildroot-rebuild | Rebuild k230 buildroot |
| make buildroot-menuconfig | k230 Menufonig of buildroot, choose to save tooutput/xxx_defconfig/little/buildroot-ext/.config |
| make buildroot-savedefconfig | Save the buildroot configuration tosrc/little/buildroot-ext/configs/xxx_defconfig |
| make buildroot-clean | Clean the k230 buildroot build directory, after which make buildroot-reputation will fail because the build directory does not exist. Run buildroot to build; |
| make build-image | Build a image of the k230 rootfs |

## Transfer files to the board {#开发板文件传输}

**Software requirements:**

1.  Ubuntu20.04

**Hardware requirements:**

1.  DshanPI-CanMV Development Board
2.  Antenna x1
3.  ADB
4.  SCP
5.  TFTP

You can choose one of them for file transfer!!**ADB** File transfer!

### File Transfer Using ADB {#使用adb进行文件传输}

Before using ADB to transfer files, please make sure that the OTG port of the development board is connected to the computer with a Type-C data cable before powering it! After connecting, connect debug & 5V to charge. After powering, wait for little core Linux to start up, you can find the ADB device on the computer side, as shown below:

![K230 Embedded AI Full Stack Development Guide - 048](../../../../../docs/K230FullStackManual/images/image-048.png)

It is recommended to choose one of the methods for file transfer!

1.  **Windows File Transfer**

Note: If you have started a virtual machine, newly connected devices may be blocked by VMware! Please select ADB device connected to Windows host.

Open the command prompt on your Windows computer (you can open it by searching or pressing &#92;&#96;win+r&#92;&#96; and typing &#92;&#96;cmd&#92;&#96;), and then type &#92;&#96;adb devices&#92;&#96; in the terminal, as shown below:

![K230 Embedded AI Full Stack Development Guide - 049](../../../../../docs/K230FullStackManual/images/image-049.png)

We can see that there is a device called "k230-adb-dev", and we can use adb to transfer files.

If you want to transfer the 1.txt file from Windows to the root directory of the development board, you can type "adb push &lt; file path &gt; &lt; path to the development board &gt; " for example:

```text
C:\Users\100ASK-R>adb push 1.txt /
1.txt: 1 file pushed. 0.0 MB/s (14 bytes in 0.002s)
```

How do I get the corresponding file from the development board?

Suppose I need to pull 2.txt from the root directory of the development board when Windows is in the current directory. I can enter "adb pull &lt; path to development board file &gt; &lt; path to windows save &gt; ", for example:

```text
C:\Users\100ASK-R>adb pull /2.txt ./
/2.txt: 1 file pulled. 0.0 MB/s (12 bytes in 0.001s)
```

If you want to use adb to log into the development board terminal, you can type "adb shell":

```text
C:\Users\100ASK-R>adb shell
/sys/kernel/config/usb_gadget/demo #
```

The default is to enter the working directory of adb. You can switch to the root directory or view files, etc., by using the command &#92;&#96;cd /&#92;&#96;

```text
/sys/kernel/config/usb_gadget/demo # cd /
/ # ls
1.txt        dev          lib64        media        root         sys
2.txt        etc          lib64xthead  mnt          run          tmp
app          init         linuxrc      opt          sbin         usr
bin          lib          lost+found   proc         sharefs      var
```

1.  **Ubuntu for File Transfer**

Note: If you have started a virtual machine, newly connected devices may be blocked by VMware! Please select ADB device to connect to Ubuntu virtual machine

If you are using it for the first time or if you have not installed adb in Ubuntu, you will need to install adb first to use it properly, and run the following command in the terminal:

```text
sudo apt install adb -y
```

Open the Ubuntu terminal and enter “adb device”, which may be disabled due to the system’s safe mode, as shown below:

```text
ubuntu@ubuntu2004:~$ adb devices
List of devices attached
k230-adb-dev	no permissions (user in plugdev group; are your udev rules wrong?); see [http://developer.android.com/tools/device.html]
```

**Solutions:**

1. View the adb directory

```text
ubuntu@ubuntu2004:~$ which adb
/usr/bin/adb
```

2. Switch to the adb directory

```text
ubuntu@ubuntu2004:~$ cd /usr/bin/
ubuntu@ubuntu2004:/usr/bin$
```

3.Change User and User Group Membership

```text
ubuntu@ubuntu2004:/usr/bin$ sudo chown root:root ./adb
```

4. Change permissions

```text
ubuntu@ubuntu2004:/usr/bin$ sudo chmod 4777 ./adb
```

5. Restart Ubuntu

```text
ubuntu@ubuntu2004:/usr/bin$ reboot
```

After rebooting Ubuntu, reboot the board to connect to ADB, and then Ubuntu can use ADB functionality normally, enter "adb device" in the terminal:

```text
ubuntu@ubuntu2004:~$ adb devices
List of devices attached
* daemon not running; starting now at tcp:5037
* daemon started successfully
k230-adb-dev	device
```

Then we can use the ADB for file transfer.

If you want to transfer the 1.txt file from Ubuntu to the root directory of the development board, you can type "adb push &lt; file path &gt; &lt; path to the development board &gt; " for example:

```text
ubuntu@ubuntu2004:~$ adb push 1.txt /
1.txt: 1 file pushed. 0.0 MB/s (15 bytes in 0.008s)
```

How do I get the corresponding file from the development board?

Suppose I need to pull 2.txt from the root directory of the development board when Ubuntu is running in the current directory. I can enter "adb pull &lt; path to development board file&gt; &lt; path to windows save &gt; ", for example:

```text
C:\Users\100ASK-R>adb pull /2.txt ./
/2.txt: 1 file pulled. 0.0 MB/s (12 bytes in 0.001s)
```

If you want to use adb to log into the development board terminal, you can type "adb shell":

```text
ubuntu@ubuntu2004:~$ adb shell
/sys/kernel/config/usb_gadget/demo # 
```

The default is to enter the working directory of adb, and you can switch to the root directory or view files by using the command "cd /".

```text
/sys/kernel/config/usb_gadget/demo # cd /
/ # ls
1.txt        dev          lib64        media        root         sys
2.txt        etc          lib64xthead  mnt          run          tmp
app          init         linuxrc      opt          sbin         usr
bin          lib          lost+found   proc         sharefs      var
/ # 
```

1.  **FAQ**

Note: Please do not manually switch the ADB connection host/virtual machine

1. If manually switching the ADB connection platform, the computer does not recognize the device.

**Solutions:**

1. Restart the development board.

2. Re-select Connection Platform

It is recommended to save the connection rules, if you need to switch the connection platform, you can click in VMware software "Virtual Machine" -&#62; "Mobile Device" -&#62; "100ASK K230 ADB" -&#62; "Forget Connection Rules". After selecting again, restart the development board, choose the platform you want to switch!

### Setting the Ubuntu virtual machine to bridge mode {#设置ubuntu虚拟机为桥接模式}

Before you start, make sure that your CanMV development board has successfully connected to the Internet. Using SCP and TFTP file transfers requires first modifying the network connection mode of the Ubuntu virtual machine!

![K230 Embedded AI Full Stack Development Manual - 050](../../../../../docs/K230FullStackManual/images/image-050.png)

1.  **File transfer using SCP**

In Ubuntu, SCP (Secure Copy Protocol) is a command-line tool for securely copying files between local and remote computers. It encrypts data transfers based on the SSH (Secure Shell) protocol to ensure that data cannot be stolen or tampered with during the transfer process.

-   1.  **Confirm the IP address of the development board**

![K230 Embedded AI Full Stack Development Guide - 051](../../../../../docs/K230FullStackManual/images/image-051.png)

Here I confirm that my board IP address is: 192.168.0.153, you need to check your board IP address on the board end.

-   1.  **&#92;#### 2.1.2 Development board transfer files via SCP**

Note: The following commands are required to be executed on the Ubuntu side!

Uploading files to the development board:

```text
scp local_filename root@remote_ip:remote_folder
```

"remote&#92;_ip" fills out the development board ip address, and "remote&#92;_ip" completes the directory of the development board, e.g. root directory/home

Download Ubuntu from the development board:

```text
scp root@remote_ip:remote_file_path local_path
```

The remote&#92;_ip address is used to specify the IP address of the boards, the remote&#92;_file&#92;_path is used to specify the path of the files to be downloaded, and the local&#92;_path is used to specify the local Linux path.

For example, I need to transfer 1.txt from Ubuntu's home directory to the sharefs directory of the development board:

```text
ubuntu@ubuntu2004:~$ ls /home/ubuntu/
1.txt
buntu@ubuntu2004:~$ scp 1.txt root@192.168.0.153:/sharefs/
The authenticity of host '192.168.0.153 (192.168.0.153)' can't be established.
ECDSA key fingerprint is SHA256:iPcPuMuciiH7ckU+HvpWGIxmxGxLYE1wBgIrC+J2btI.
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added '192.168.0.153' (ECDSA) to the list of known hosts.
1.txt                                                                   100%   15     0.5KB/s   00:00
```

Note: Enter yes when you first transmit, to agree to the connection!

How to download files from the development board to Ubuntu? For example, we now have a text file 2.txt in the development board file sharing directory, transfer command is:

```text
buntu2004:~$ scp root@192.168.0.153:/sharefs/2.txt ./
2.txt                                                                   100%   14     2.4KB/s   00:00 
ubuntu@ubuntu2004:~$ cat 2.txt 
100ask canaan
```

-   1.  **FAQ**

1. Host key validation problem, error message:

```text
Please contact your system administrator.
Add correct host key in /home/ubuntu/.ssh/known_hosts to get rid of this message.
Offending ECDSA key in /home/ubuntu/.ssh/known_hosts:1
remove with:
ssh-keygen -f "/home/ubuntu/.ssh/known_hosts" -R "192.168.0.153"
ECDSA host key for 192.168.0.153 has changed and you have requested strict checking.
Host key verification failed.
lost connectio
```

**Solutions:**

```text
ssh-keygen -f "/home/ubuntu/.ssh/known_hosts" -R "192.168.0.153"
```

1.  **Using TFTP for File Transfer**

**2.1 Installing TFTP on Ubuntu**

Run the following command to install the TFTP service in Ubuntu:

```text
sudo apt-get install tftp-hpa tftpd-hpa
```

Then create the TFTP service working directory and open the TFTP service profile as follows:

```text
mkdir -p /home/ubuntu/tftpboot
chmod 777 /home/ubuntu/tftpboot
sudo gedit /etc/default/tftpd-hpa
```

In the profile file/etc/default/tftpd-hpaIn the paragraph 1.1.1, delete the original text and amend it to read:

```text
TFTP_USERNAME="tftp"
TFTP_ADDRESS=":69"
TFTP_DIRECTORY="/home/ubuntu/tftpboot"
TFTP_OPTIONS="-l -c -s"
```

Finally, restart the TFTP service

```text
sudo service tftpd-hpa restart
```

Check if the tftp service is running, run the following command to see if it is running in the background.

```text
ubuntu@ubuntu2004:~/Desktop$ ps -aux | grep “tftp”
ubuntu 4555 0.0 0.0 9040 652 pts/0 S+ 02:33 0:00 grep --color=auto “tftp”
```

**2.2 Transferring files from the board via tftp**

First, make sure that the tftp service directory in Ubuntu or Windows contains the files you want to download to the board, such as:

```text
ubuntu@ubuntu2004:~$ ls /home/ubuntu/tftpboot/
1.txt
```

Confirm Ubuntu's network IP, e.g.

![K230 Embedded AI Full Stack Development Guide - 052](../../../../../docs/K230FullStackManual/images/image-052.png)

For example, to download the 1.txt file from the Ubuntu server, run the following command on the development board (the IP of the Ubuntu bridge card is 192.168.0.162):

```text
[root@canaan ~ ]$ tftp -g -r 1.txt 192.168.0.162
```

How to upload files from the development board to Ubuntu? For example, we now create a text file 2.txt in the developer board home directory, transfer commands as:

```text
tftp -p -l 2.txt 192.168.0.162
```

Note: Upload/Download commands in TFTP must be executed on the development board

---

Copyright Shenzhen 100ASK Technology Co., Ltd.
Unauthorized copying, reproduction, modification, or distribution of this manual may result in legal action.
