---
sidebar_position: 1
---
# Build the Linux SDK

This guide uses the SDK and Ubuntu 20.04 virtual machine supplied with the board. To set up your own environment, clone the official SDK from [GitHub](https://github.com/kendryte/k230_linux_sdk) or [Gitee](https://gitee.com/kendryte/k230_linux_sdk), follow the README for your revision, and use `k230_canmv_dongshanpi_defconfig` for this board.

> **LPDDR3 2GB core module:** Follow the [Linux U-Boot configuration steps](../lpddr3-2gb/linux.md) to select the 2GB DDR settings before building the system image.

## 1. Build the image {#1编译源码}

1. In the board support package, open `02_开发工具/【Vmware】搭建好Linux环境的Ubuntu20.04` and extract `Ubuntu_20.04.4_VM.zip`.

![image-20250721163427192](../../../../../../docs/CanaanK230/part18/${images}/image-20250721163427192.png)

2. In VMware Workstation, choose **File → Open** and select `Ubuntu_20.04.4_VM_LinuxVMImages.COM.vmx`. If you need to install VMware first, the installer is in `02_开发工具/【Windows】VMwareWorkstation安装包`.
3. Click **Power on this virtual machine**. If VMware asks whether you moved or copied it, choose **I copied it**.

![image-20250721163912101](../../../../../../docs/CanaanK230/part18/${images}/image-20250721163912101.png)

4. At the Ubuntu login screen, enter the password `ubtunu`.

![image-20250721164353258](../../../../../../docs/CanaanK230/part18/${images}/image-20250721164353258.png)

5. Right-click the desktop and select **Open in Terminal**.

![image-20250721164816570](../../../../../../docs/CanaanK230/part18/${images}/image-20250721164816570.png)

6. Open `~/work`. It contains the SDK source archive and toolchain archive.

```
ubuntu@ubuntu2004:~/Desktop$ cd 
ubuntu@ubuntu2004:~$ ls
Desktop  Documents  Downloads  Music  Pictures  Public  snap  Templates  Videos  work
ubuntu@ubuntu2004:~$ cd work
ubuntu@ubuntu2004:~/work$ ls
k230_linux_sdk-v0.6.4.tar.gz  Xuantie-900-gcc-linux-6.6.0-glibc-x86_64-V3.0.2-20250410.tar.gz
```

7. Extract the SDK. The archive is large, so wait for extraction to finish.

```
tar -xzf k230_linux_sdk-v0.6.4.tar.gz
```

8. Open the extracted source directory.

```
ubuntu@ubuntu2004:~/work$ cd k230_linux_sdk/
ubuntu@ubuntu2004:~/work/k230_linux_sdk$ ls
buildroot-overlay  dl  docs  LICENSE  Makefile  output  README.md  tools
```

9. Build the image.

```
make
```

The supplied SDK archive contains prebuilt files, so `make` can package the image directly. A build from the official source may take one to two hours. Find the generated firmware in `output/k230_canmv_dongshanpi_defconfig/images/`.

![image-20250721170138520](../../../../../../docs/CanaanK230/part18/${images}/image-20250721170138520.png)

Copy the image out of the virtual machine and [flash it to eMMC](../part1/04-UpdateEMMCsystem.md). Linux writes its serial console output to **UART0**.

## 2. Boot Linux {#2系统启动}

At the serial login prompt, enter `root` and press **Enter**.

![image-20250721171414412](../../../../../../docs/CanaanK230/part18/${images}/image-20250721171414412.png)

## 3. Test face detection {#3系统测试}

Open `/app/face_detect` on the board.

![image-20250721171612608](../../../../../../docs/CanaanK230/part18/${images}/image-20250721171612608.png)

Run the `run_cv.sh` script to start face detection.

![image-20250721172441296](../../../../../../docs/CanaanK230/part18/${images}/image-20250721172441296.png)
