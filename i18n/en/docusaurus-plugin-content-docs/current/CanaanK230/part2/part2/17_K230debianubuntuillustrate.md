---
sidebar_position: 17
---

# Debian and Ubuntu on the K230

## 1. image description {#1镜像说明}

Please contact us. [Developer Community](https://www.kendryte.com/resource?selected=0-0-1) Download, on the Canaan Developer Community websitek230/imagesYou can find the Debian and Ubuntu related files below.

1.1). Similar to the xxxx_debian_sdcard_x.x.img.gz file is the Debian image package for k230:

What is used?trixie/sid The Debian version (debian13) will start up with the Welcome to Debian message. GNU/Linux trixie/sidPrint.

1.2) The file similar to xxxx_ubuntu_sdcard_x.x.img.gz is a k230 ubuntu image zip package:

If you are using Ubuntu 23.10, you will see the message Welcome to Ubuntu 23.10! Printing;

1.3) debian13.ext4.tar.gz is the k230 debian root file system.

1.4. ubuntu23_rootfs.ext4.gz is k230 ubuntu root filesystem

> Note 1: The first identifier is the name of the plate, e.g.canmv/k230_evbetc.
>
> Note 2: Flash needs to unzip the files first
>
> If the port is not found, reboot the bottom board,

## 2 k230 debian root file system creation and verification {#2-k230-debian根文件系统制作及验证}

### 2.1 Environment {#21-环境}

I have created a Debian root file system under ubuntu21.04 (other systems should be able to do the same), and it requires root permissions;

```
wangjianxin@v:~/t$ lsb_release  -a
 No LSB modules are available.
 Distributor ID: Ubuntu
 Description:    Ubuntu 21.04
 Release:        21.04
 Codename:       hirsute
```



### 2.2 Debian Rootfs {#22-debian-rootfs制作}

The following commands build the Debian root file system;

```
sudo rm -rf debian13
sudo apt-get update
sudo apt install qemu-user-static binfmt-support debootstrap debian-ports-archive-keyring systemd-container rsync wget
sudo debootstrap --arch=riscv64  unstable debian13 https://mirrors.aliyun.com/debian/
sudo chroot debian13/
echo "root:root" | chpasswd

cat >>/etc/network/interfaces <<EOF
auto lo
iface lo inet loopback
auto eth0
iface eth0 inet dhcp
EOF
apt-get install -y  net-tools ntpdate
ntpdate ntp.ntsc.ac.cn
exit
sudo  mkfs.ext4 -d debian13  -r 1 -N 0 -m 1 -L "rootfs" -O ^64bit debian13.ext4 1G
tar -czvf debian13.ext4.tar.gz debian13.ext4
#Debian13.ext4.tar.gz is a debian ext4 root filesystem compression package
```



### 2.3 Mirroring {#23-镜像制作}

1). Download k230 sdk and compile: Note: sdk compilation related issues please [see](https://www.kendryte.com/k230/zh/dev/01_software/board/K230_SDK_使用说明.html#id12)

```
git clone git@github.com:kendryte/k230_sdk.git
cd k230_sdk
source tools/get_download_url.sh && make prepare_sourcecode
docker build -f tools/docker/Dockerfile -t k230_docker tools/docker
docker run -u root -it -v $(pwd):$(pwd) -v $(pwd)/toolchain:/opt/toolchain -w $(pwd) k230_docker /bin/bash
make CONF=k230_canmv_only_linux_defconfig
#The target file is output/k230_canmv_only_linux_defconfig/images/sysimage-sdcard.img
```



2. Unzip the debian13.ext4.tar.gz tooutput/k230_canmv_only_linux_defconfig/images/ Directory below

```
tar -xvf debian13.ext4.tar.gz  -C output/k230_canmv_only_linux_defconfig/images/
```



3).k230_sdk code is modified as follows:

```
#Add the following to board/common/gen_image_cfg/genimage-sdcard.cfg:
 partition debian { 
        image = "debian13.ext4" 
 }
#Replace botcmd in board/common/env/default.env with the following:
bootcmd=setenv bootargs "root=/dev/mmcblk1p5 loglevel=8 rw rootdelay=4 rootfstype=ext4 console=ttyS0,115200 earlycon=sbi";k230_boot auto auto_boot;
```



4. Execute the following command:

```
make build-image
```



5). Flash to TF card and restart the device

Take it.output/k230_canmv_only_linux_defconfig/images/sysimage-sdcard.img The flash file to the TF card, insert the TF card into the device and restart the device. [see](https://www.kendryte.com/k230/zh/dev/01_software/board/K230_SDK_使用说明.html#id21)。

Note: Port is unstable, if it cannot be found, please restart the device and try again.

### 2.3 GCC validation {#23-gcc验证}

Note: The port is unstable, if it is not found, please try again.

Main orders:

```
dhclient
date -s 20231027
apt-get update
apt-get install gcc
apt-get install ssh
apt-get install parted;parted /dev/mmcblk1 print; parted /dev/mmcblk1 resizepart 3 16G;resize2fs /dev/mmcblk1p3
scp wangjianxin@10.10.1.94:~/t/a.c .
gcc a.c
./a.out 
```



## 3 k230 ubuntu23 system making and verification {#3-k230-ubuntu23系统制作及验证}

### 3.1 Environment {#31-环境}

k230 ubuntu23, an operating system that requires ubuntu23, which I have built using the ubuntu system set out below.

Build command: docker build -t ubuntu23:v1 . -f Dockerfile23

```
#Build ubuntu23.04 container;
#docker build -t ubuntu23:v1 . -f ~/tools/docker/Dockerfile23 
#docker run  --privileged  -u root -it  -v $(pwd):$(pwd)    -w $(pwd) ubuntu23:v1  /bin/bash
FROM ubuntu:23.04
# config for default software install
ARG DEBIAN_FRONTEND=noninteractive
# install 32 bit lib for toolchain
RUN dpkg --add-architecture i386
# config ubuntu apt repo to tsinghua
RUN sed -i 's/archive.ubuntu.com/mirrors.tuna.tsinghua.edu.cn/g' /etc/apt/sources.list
RUN sed -i 's/security.ubuntu.com/mirrors.tuna.tsinghua.edu.cn/g' /etc/apt/sources.list
# install software
RUN apt-get update
RUN apt install -y debootstrap  qemu-user-static binfmt-support dpkg-cross
# set default timezone
ENV TZ=Asia/Shanghai
RUN ln -snf /usr/share/zoneinfo/$TZ /etc/localtime && echo $TZ > /etc/timezone
```



### 3.2 k230 ubuntu root file system making {#32-k230-ubuntu根文件系统制作}

Use the following script to create a k230 ubuntu23 root file system.

```
docker run  --privileged  -u root -it  -v $(pwd):$(pwd)    -w $(pwd) ubuntu23:v1  /bin/bash

rm -rf ubuntu23_rootfs
debootstrap --arch=riscv64   mantic ubuntu23_rootfs https://mirrors.aliyun.com/ubuntu-ports/
chroot ubuntu23_rootfs /bin/bash

cat >/etc/apt/sources.list <<EOF
deb https://mirrors.aliyun.com/ubuntu-ports mantic main restricted

deb https://mirrors.aliyun.com/ubuntu-ports mantic-updates main restricted

deb https://mirrors.aliyun.com/ubuntu-ports mantic universe
deb https://mirrors.aliyun.com/ubuntu-ports mantic-updates universe

deb https://mirrors.aliyun.com/ubuntu-ports mantic multiverse
deb https://mirrors.aliyun.com/ubuntu-ports mantic-updates multiverse

deb https://mirrors.aliyun.com/ubuntu-ports mantic-backports main restricted universe multiverse

deb https://mirrors.aliyun.com/ubuntu-ports mantic-security main restricted
deb https://mirrors.aliyun.com/ubuntu-ports mantic-security universe
deb https://mirrors.aliyun.com/ubuntu-ports mantic-security multiverse
EOF
echo "root:root" | chpasswd
echo k230>/etc/hostname
exit 

mkfs.ext4  -d ubuntu23_rootfs  -r 1 -N 0 -m 1 -L "rootfs" -O ^64bit ubuntu23_rootfs.ext4 1G
tar -czvf ubuntu23_rootfs.ext4.tar.gz ubuntu23_rootfs.ext4
```



### 3.3 Mirroring and verification {#33-镜像制作及验证}

1). Download k230 sdk and compile: Note: sdk compilation related issues please [see](https://www.kendryte.com/k230/zh/dev/01_software/board/K230_SDK_使用说明.html#id16)

```
git clone git@github.com:kendryte/k230_sdk.git
cd k230_sdk
source tools/get_download_url.sh && make prepare_sourcecode
docker build -f tools/docker/Dockerfile -t k230_docker tools/docker
docker run -u root -it -v $(pwd):$(pwd) -v $(pwd)/toolchain:/opt/toolchain -w $(pwd) k230_docker /bin/bash
make CONF=k230_canmv_only_linux_defconfig
#The target file is output/k230_canmv_only_linux_defconfig/images/sysimage-sdcard.img
```



2). Compress ubuntu23_rootfs.ext4.tar.gz tooutput/k230_evb_only_linux_defconfig/images/ Directory below

```
tar -xvf ubuntu23_rootfs.ext4.gz  -C output/k230_canmv_only_linux_defconfig/images/
```



3).k230_sdk code is modified as follows:

```
#Add the following to board/common/gen_image_cfg/genimage-sdcard.cfg:
 partition debian { 
        image = "ubuntu23_rootfs.ext4" 
 }
#Replace botcmd in board/common/env/default.env with the following:
bootcmd=setenv bootargs "root=/dev/mmcblk1p5 loglevel=8 rw rootdelay=4 rootfstype=ext4 console=ttyS0,115200 earlycon=sbi";k230_boot auto auto_boot;
```



4). Execute after modification

```
make build-image
```



5). Flash to TF card and restart the device

Take it.output/k230_canmv_only_linux_defconfig/images/sysimage-sdcard.img The flash file to the TF card, insert the TF card into the device and restart the device. [see](https://www.kendryte.com/k230/zh/dev/01_software/board/K230_SDK_使用说明.html)。

Note: Port is unstable, if it cannot be found, please restart the device and try again.

### 3.4 GCC validation {#34-gcc-验证}

Main orders:

```
dhcpcd 
date -s "20240507 15:06"
apt-get update
apt-get install gcc
apt-get install ssh
apt-get install parted;parted /dev/mmcblk1 print; parted /dev/mmcblk1 resizepart 3 16G;resize2fs /dev/mmcblk1p3
scp wangjianxin@10.10.1.94:~/t/a.c .
gcc a.c
./a.out 
```



## 4 Add Qt and lxqt support {#4-添加qt及lxqt支持}

### 4.1 Installing Qt, lxqt {#41-安装qt-lxqt}

see [Debian Root File System](https://www.kendryte.com/k230/zh/dev/03_other/K230_debian_ubuntu说明.html#debian-rootfs) or [Ubuntu root file system](https://www.kendryte.com/k230/zh/dev/03_other/K230_debian_ubuntu说明.html#k230-ubuntu) Steps

```
chroot /path/to/rootfs
apt-get install openssh-server
apt-get install libdrm-dev
apt-get install qtbase5-dev qtbase5-examples
apt-get install lxqt
systemctl disable sddm
```



### 4.2 Running Qt example {#42运行qt-example}

Create a new QPA output profile and copy the following to `kms_config.json`

```
{
  "device": "/dev/dri/card0",
  "outputs": [
    { "name": "DSI1", "format": "argb8888" }
  ]
}
```



Create a new QPA environment variable file and copy the following to it: `env.sh`

```
export QT_QPA_PLATFORM=linuxfb
export QT_QPA_FB_DRM=1
export QT_QPA_EGLFS_KMS_CONFIG="/root/kms_config.json"
```



Run Qt example with the following command

```
source env.sh
/usr/lib/riscv64-linux-gnu/qt5/examples/gui/analogclock/analogclock
```



### 4.3 Running lxqt {#43-运行lxqt}

The lxqt is currently only displayed on PCs or other platforms via X11Forwarding, connected to the board via ssh -X and then executed `startlxqt`

## 5 References {#5-参考资料}

https://wiki.debian.org/RISC-V [carlosedp/riscv-bringup](https://github.com/carlosedp/riscv-bringup/blob/master/Ubuntu-Rootfs-Guide.md)