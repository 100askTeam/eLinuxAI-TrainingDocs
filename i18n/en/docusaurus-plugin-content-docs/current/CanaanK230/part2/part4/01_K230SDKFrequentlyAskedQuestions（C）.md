---
sidebar_position: 1
---

# K230 SDK FAQ (C)

## 1 TF boot failed with exit code 13

TF card boot failed with exit code 13 error

Answer: The reasons are as follows 1. error in the file inside the boot media. 2. error in the setup of the boot pipe.

Special note for TF card start tube foot settings: The two start tube feet are only started from the TF card when the level is high (the need to dial to 1 and 2 of the silk print, that is, the opposite direction of ON).

## 2 bootrom boot error code {#2-bootrom启动错误码}

Question: What does bootrom boot error code mean?

The bootrom fails to boot and displays an error like the following: boot failed with exit code 19. The last number is the reason for the error.

| Value   | Meaning                                                |
| ---- | --------------------------------------------------- |
| 13   | File error inside boot media                                |
| 19   | Failed to initialize boot media, e.g. no SD card inserted                |
| 17   | The otp requires a secure image, but the files in the media are not secure image |

## 3 spi nor and spi nand flash recognition {#3-spi-nor-和-spi-nand-flash识别}

Question: How do I know if the spi nor or spi nand flash is connected on the evb board?

Answer: Method 1: Subboard silk print is different, silk print will have nor or nand marking.

 Method 2: Linux boot log prints, for example, when connecting to spi nor will have a print like the following

```
[root@canaan ~ ]#dmesg | grep spi
[    1.299989] spi spi0.0: setup mode 0, 8 bits/w, 100000000 Hz max --> 0
[    1.306704] spi-nor spi0.0: gd25lx256e (32768 Kbytes)
[    1.311786] 2 fixed-partitions partitions found on MTD device spi0.0
[    1.318147] Creating 2 MTD partitions on "spi0.0":
```



## 4 perf use {#4-perf-使用}

Question: How is perf compiled to support which hardware events?

Answer: perf can be compiled using raw events such as perf Stat-e r12, perf tool as follows:

```
cd src/little/linux/tools
make CROSS_COMPILE=riscv64-unknown-linux-gnu- ARCH=riscv perf V=1 WERROR=0
#The target file is perf/perf, and you can copy it to the board.
```



Special note: 1.1 previous version modified as follows

```
#src/little/linux/arch/riscv/boot/dts/kendryte/k230_evb.dtsi Add
pmu_thead: pmu_thead {
    interrupt-parent = <&cpu0_intc>;
    interrupts = <17>;
    compatible = "thead,c900_pmu";
};
#src/little/linux/arch/riscv/configs/k230_evb_defconfig   Add the following configuration to the file
CONFIG_KALLSYMS=y
CONFIG_KALLSYMS_ALL=y
CONFIG_PERF_EVENTS=y
CONFIG_DEBUG_PERF_USE_VMALLOC=y
CONFIG_KUSER_HELPERS=y
CONFIG_DEBUG_INFO=y
CONFIG_FRAME_POINTER=y
```



```
[root@canaan ~ ]#perf list hw cache  > a ;cat a
  branch-instructions OR branches                    [Hardware event]
  branch-misses                                      [Hardware event]
  bus-cycles                                         [Hardware event]
  cache-misses                                       [Hardware event]
  cache-references                                   [Hardware event]
  cpu-cycles OR cycles                               [Hardware event]
  instructions                                       [Hardware event]
  ref-cycles                                         [Hardware event]
  stalled-cycles-backend OR idle-cycles-backend      [Hardware event]
  stalled-cycles-frontend OR idle-cycles-frontend    [Hardware event]
  L1-dcache-load-misses                              [Hardware cache event]
  L1-dcache-loads                                    [Hardware cache event]
  L1-dcache-store-misses                             [Hardware cache event]
  L1-dcache-stores                                   [Hardware cache event]
  L1-icache-load-misses                              [Hardware cache event]
  L1-icache-loads                                    [Hardware cache event]
  LLC-load-misses                                    [Hardware cache event]
  LLC-loads                                          [Hardware cache event]
  LLC-store-misses                                   [Hardware cache event]
  LLC-stores                                         [Hardware cache event]
  dTLB-load-misses                                   [Hardware cache event]
  dTLB-loads                                         [Hardware cache event]
  dTLB-store-misses                                  [Hardware cache event]
  dTLB-stores                                        [Hardware cache event]
  iTLB-load-misses                                   [Hardware cache event]
  iTLB-loads                                         [Hardware cache event]
[root@canaan ~ ]#
```



## 5 big core running vector linux {#5大核运行vector-linux}

Question: How do I run Linux with vector?

A: Please use the following command to compile

```
make CONF=k230_canmv_only_linux_defconfig
#k230_canmv_only_linux_defconfig This is the image with the vector big core Linux
```



## 6  big core serial port id {#6-大核串口id}

How do I change the serial id of the big core?

Response: The profile under configsCONFIG_RTT_CONSOLE_ID represents the big core chain, so change to the correct value.

## 7 uboot command line {#7-uboot命令行}

How to build a version that can be accessed from the uboot command line

Response: The profile below configs CONFIG_QUICK_BOOT represents the quick start, modified to CONFIG_QUICK_BOOT =n, and can generate a version of the uboot command line.

## 8. How to Make a Smoothie {#8-慢启怎么变快启动}

Answer: Enter the uboot command line and execute the following command:

```
setenv quick_boot true;saveenv;reset;
```



## 9. How to change the size of the last partition {#9-linux如何修改最后一个分区大小}

Answer: You can dynamically change the size of the last partition using the parted tool, referring to the following command:

```
umount /sharefs/
parted   -l /dev/mmcblk1
parted  -a minimal  /dev/mmcblk1  resizepart 4  31.3GB
mkfs.ext2 /dev/mmcblk1p4
mount /dev/mmcblk1p4 /sharefs
#The operation log is as follows:
[root@canaan ~ ]#parted   -l /dev/mmcblk1
Model: SD SD32G (sd/mmc)
Disk /dev/mmcblk1: 31.3GB
Sector size (logical/physical): 512B/512B
Partition Table: gpt
Disk Flags: 
 
Number  Start   End     Size    File system  Name        Flags
 1      10.5MB  31.5MB  21.0MB               rtt
 2      31.5MB  83.9MB  52.4MB               linux
 3      134MB   218MB   83.9MB  ext4         rootfs
 4      218MB   487MB   268MB   fat16        fat32appfs
 
 
[root@canaan ~ ]#umount /sharefs/
[root@canaan ~ ]#parted  -a minimal  /dev/mmcblk1  resizepart 4  31.3GB
Information: You may need to update /etc/fstab.
 
[root@canaan ~ ]#parted   -l /dev/mmcblk1
Model: SD SD32G (sd/mmc)
Disk /dev/mmcblk1: 31.3GB
Sector size (logical/physical): 512B/512B
Partition Table: gpt
Disk Flags: 
 
Number  Start   End     Size    File system  Name        Flags
 1      10.5MB  31.5MB  21.0MB               rtt
 2      31.5MB  83.9MB  52.4MB               linux
 3      134MB   218MB   83.9MB  ext4         rootfs
 4      218MB   31.3GB  31.1GB  fat16        fat32appfs
 
 
[root@canaan ~ ]#mkfs.ext2 /dev/mmcblk1p4
Filesystem label=
OS type: Linux
Block size=4096 (log=2)
Fragment size=4096 (log=2)
1896832 inodes, 7586811 blocks
379340 blocks (5%) reserved for the super user
First data block=0
Maximum filesystem blocks=8388608
232 block groups
32768 blocks per group, 32768 fragments per group
8176 inodes per group
Superblock backups stored on blocks:
32768, 98304, 163840, 229376, 294912, 819200, 884736, 1605632, 2654208, 4096000
[root@canaan ~ ]#parted   -l /dev/mmcblk1
Model: SD SD32G (sd/mmc)
Disk /dev/mmcblk1: 31.3GB
Sector size (logical/physical): 512B/512B
Partition Table: gpt
Disk Flags: 
 
Number  Start   End     Size    File system  Name        Flags
 1      10.5MB  31.5MB  21.0MB               rtt
 2      31.5MB  83.9MB  52.4MB               linux
 3      134MB   218MB   83.9MB  ext4         rootfs
 4      218MB   31.3GB  31.1GB  ext2         fat32appfs
 
 
[root@canaan ~ ]#mount /dev/mmcblk1p4 /sharefs/
[  332.688642] EXT4-fs (mmcblk1p4): mounted filesystem without journal. Opts: (null)
[root@canaan ~ ]#df -h
Filesystem                Size      Used Available Use% Mounted on
/dev/root                73.5M     60.9M     10.2M  86% /
devtmpfs                 41.7M         0     41.7M   0% /dev
tmpfs                    51.8M         0     51.8M   0% /dev/shm
tmpfs                    51.8M     56.0K     51.7M   0% /tmp
tmpfs                    51.8M     36.0K     51.7M   0% /run
/dev/mmcblk1p4           28.5G     20.0K     27.0G   0% /sharefs
[root@canaan ~ ]#
 
```



## 10 How to Modify Bootargs {#10如何修改bootargs}

The first step is to create a new file in the env file.board/common/env/default.envAdd the following to the document:

```
bootargs=root=/dev/mmcblk1p3 loglevel=8 rw rootdelay=4 rootfstype=ext4 console=ttyS0,115200 earlycon=sbi；
```



Method 2: Go to the uboot command line, and refer to the following command to modify bootargs.

```
setenv bootargs  "root=/dev/mmcblk1p3 loglevel=8 rw rootdelay=4 rootfstype=ext4 console=ttyS0,115200 earlycon=sbi" ;saveenv;reset;
```



## 11 How to View Bootargs {#11如何查看bootargs}

Answer: Method 1: Type cat /proc/cmdline See

```
[root@canaan ~ ]#cat /proc/cmdline 
root=/dev/mmcblk0p3 loglevel=8 rw rootdelay=4 rootfstype=ext4 console=ttyS0,115200 crashkernel=256M-:128M earlycon=sbi
[root@canaan ~ ]#
```



Method 2: Use the command line to open the file manager

```
[root@canaan ~ ]#dmesg | grep  command
[    0.000000] Kernel command line: root=/dev/mmcblk0p3 loglevel=8 rw rootdelay=4 rootfstype=ext4 console=ttyS0,115200 crashkernel=256M-:128M earlycon=sbi
[root@canaan 
```



## 12 little core serial port modification {#12小核默认串口修改}

A: The little core serial port is currently set to 0 by default in the sdk, if you need to change it to another serial port (e.g. serial port 2), please refer to the following:

Change 1: See the following modifications to the uboot device tree (e.g.arch/riscv/dts/k230_evb.dts)：

```
aliases {
        uart2 = &serial2;
    };

    chosen {
        stdout-path = "uart2:115200n8";
    };
    
    serial2: serial@91402000 {
    compatible = "snps,dw-apb-uart";
    reg = <0x0 0x91402000 0x0 0x400>;
    clock-frequency = <50000000>;
    clock-names = "baudclk";
    reg-shift = <2>;
    reg-io-width = <4>;
    u-boot,dm-pre-reloc;
};
```



2: Remember to change the device tree (for example,arch/riscv/boot/dts/kendryte/k230_evb.dts)

```
aliases {
        serial2 = &uart2;
    };
chosen {
        stdout-path = "serial2";
    };
    
&uart2 {
    status = "okay";
};
```



Change 3: Modify the bootargs used in the env file (reference 2.10).

For example,board/common/env/default.envAdd the following to the document:

```
bootargs=root=/dev/mmcblk1p3 loglevel=8 rw rootdelay=4 rootfstype=ext4 console=ttyS2,115200 earlycon=sbi；
```



## 13 How to Recreate Sdk {#13如何彻底重编sdk}

Answer: After updating or modifying the SDK source code, or after modifying the SDK source code, it is recommended to enter the following command to completely rebuild the sdk.

```
make clean; make;
```



## 14 Where is the sensor list supported {#14-支持的sensor-list在哪里}

A: Please refer to the following [K230_Camera_Sensor Adaptation Guide](https://www.kendryte.com/k230/zh/dev/01_software/board/mpp/K230_Camera_Sensor适配指南.html) Section 4.1 "Supported sensor types", currently supported

ov9732

ov9286

imx335

sc035

ov5647

sc201

## Can 15canmmv board be debugged with the cklink of Hiraki? {#15canmmv板子是否可以使用平头哥的cklink进行jtag调试}

Answer: By default, you can't (uboot will turn off jtag function), you need to make the following modifications to use the cklink to debug jtag.

```
    #src/little/uboot/arch/riscv/dts/k230_canmv.dts Files gpio5 and gipi6 were modified to read as follows:
    (IO5 ) ( 1<<SEL | 0<<SL | BANK_VOLTAGE_IO2_IO13 <<MSC | 1<<IE | 0<<OE | 0<<PU | 0<<PD | 4<<DS | 0<<ST )
    (IO6 ) ( 1<<SEL | 0<<SL | BANK_VOLTAGE_IO2_IO13 <<MSC | 1<<IE | 0<<OE | 1<<PU | 0<<PD | 4<<DS | 0<<ST )
```



> After the change, you need to recompile the uboot code.

## 16 How to quickly compile a software package under the buildroot {#16-如何快速编译buildroot下面的某一个软件包}

A: The following command is used to quickly rebuild a package under buildroot.

```
    #Recomposed lvgl package command reference   
    cd output/k230_canmv_defconfig/little/buildroot-ext/; #Take k230_canmv_defconfig as an example.
    make  lvgl-dirclean;
    make  lvgl && make;
    cd -  #Switch to the sdk root directory;
    make build-image #Regenerate the image    
```



For more information, search on Baidu for buildroot how to rebuild packages.

## 17 Canmv How to run only rtt system and mount sd card? {#17-canmv如何仅运行rtt系统并且挂载sd卡}

A: Please use the following command to compile

```
make CONF=k230_canmv_only_rtt_defconfig
#k230_canmv_only_rtt_defconfig image only run the rtt system, and rtt mounts sd.
```



## 18. How quickly do you verify that the next series of incoming and outgoings is normal under 18 linux? {#18-linux下如何快速验证下串口收发是否正常}

Answer: Referring to the following order,

```
#For serial port 2, please modify the command according to the actual situation
stty -a  -F  /dev/ttyS2  #View serial port configuration;
stty  -F  /dev/ttyS2 115200   #Set the port rate, default is 9600
echo 00000000000000000000000000000011111111111111 > /dev/ttyS2  #Send strings, the computer can receive correct data
cat  /dev/ttyS2   #Accept serial data
```



## 19 How quickly to modify the linux configuration? {#19-如何快速修改linux配置}

Answer: 1. Makefile linux-savedefconfig target to the following content (around line 382):

```
linux-savedefconfig:
	cd $(LINUX_SRC_PATH); \
	make O=$(LINUX_BUILD_DIR) CROSS_COMPILE=$(LINUX_EXEC_PATH)/$(LINUX_CC_PREFIX) ARCH=riscv savedefconfig; \
	cp $(LINUX_BUILD_DIR)/defconfig  arch/riscv/configs/$(LINUX_KERNEL_DEFCONFIG);\
	cd -
```



2). Change the save Linux configuration

```
make linux-menuconfig #Modifying Linux Configuration
make linux-savedefconfig #Save Linux Configuration
```



## How to switch the 20 nuclears from the start-up process {#20大核如何切换自启动程序}

Answer: If the autostart program is in the /bin directory, the modification method is as follows:

```
//The file src/big/rt-smart/init.sh is the file that you need to start the program, for example,
/bin/fastboot_app.elf /bin/test.kmodel
```



If the autostart process is in the shared file system, two places need to be modified, refer to the following method:

Amendment 1: Amendmentsrc/big/rt-smart/init.shDocuments

```
//1. In the src/big/rt-smart/init.sh file, change the following:
cd /sdcard/app/onboard
./sample_vo.elf
/sharefs/onboard/xxxx.sh
```



Change 2 Add waiting file system action (for sdk 1.5 and later)

```
//File src/big/rt-smart/kernel/bsp/maix3/applications/main.c, line 34, change to read:
        
    struct stat stat_buf;
    while(stat("/sharefs/onboard",&stat_buf));// 请根据实际情况修改为正确的文件 
    msh_exec("/bin/init.sh", 13); // 需要自启动的脚本,请根据实际情况修改为正确的文件
```



Change 2 Add waiting file system actions (for sdk 1.4 and earlier)

```
//src/big/rt-smart/kernel/rt-thread/components/finsh/shell.c file, line 456 nearby, be modified to read:
        if(shell_thread_first_run) {
            struct stat stat_buf;
            // shell_thread_first_run = 0;
            // msh_exec("/bin/init.sh", 13);
            if(0 == stat("/sharefs/onboard",&stat_buf)){ // 请根据实际情况修改为正确的文件
                shell_thread_first_run = 0;               
                msh_exec("/bin/init.sh", 13); // 需要自启动的脚本,请根据实际情况修改为正确的文件
            }
            continue;
        }
```



## 21 Can you use libxml2? {#21是否可以使用libxml2}

Response: Yes, please refer to the following method that enabled BR2_PACKAGE_LIBXML2 to be used in the buildroot.

Enabling libxml2 Method 1: Remarks sdk compiled

```
#Use the libxml2 method (for example k230_canmv_defconfig) to run the following command in the sdk root directory
make -C output/k230_canmv_defconfig/little/buildroot-ext/ menuconfig
#Target packages -->Libraries--->JSON/XML--> libxml2 
#Enable the libxml2 library and save the configuration;
make -C output/k230_canmv_defconfig/little/buildroot-ext/ savedefconfig  #Save Configuration
make -C output/k230_canmv_defconfig/little/buildroot-ext/  #Compile buildroot
make build-image
```



Enabling libxml2 method 2: sdk not compiled

```
#Use the libxml2 method (for example, k230_canmv_defconfig) to run the following command in the sdk root directory
echo "BR2_PACKAGE_LIBXML2=y" >> src/little/buildroot-ext/configs/k230_evb_defconfig
make CONF=k230_canmv_defconfig
```



Use examples of libxml2

```
//Save the following code as io.c, see compilation below
#include <libxml/parser.h>

#if defined(LIBXML_TREE_ENABLED) && defined(LIBXML_OUTPUT_ENABLED)
int main(void)
{

    xmlNodePtr n;
    xmlDocPtr doc;
    xmlChar *xmlbuff;
    int buffersize;

    /*
     * Create the document.
     */
    doc = xmlNewDoc(BAD_CAST "1.0");
    n = xmlNewDocNode(doc, NULL, BAD_CAST "root", NULL);
    xmlNodeSetContent(n, BAD_CAST "content");
    xmlDocSetRootElement(doc, n);

    /*
     * Dump the document to a buffer and print it
     * for demonstration purposes.
     */
    xmlDocDumpFormatMemory(doc, &xmlbuff, &buffersize, 1);
    printf("%s", (char *) xmlbuff);

    /*
     * Free associated memory.
     */
    xmlFree(xmlbuff);
    xmlFreeDoc(doc);

    return (0);

}
#else
#include <stdio.h>

int main(void)
{
    fprintf(stderr,
            "library not configured with tree and output support\n");
    return (0);
}

//Compilation method 
/* Assumes that the sdk home directory is SDK=/home/wangjianxin/k230_sdk
SDK=/home/wangjianxin/k230_sdk
BD=${SDK}/output/k230_canmv_defconfig/little/buildroot-ext
gcc=${SDK}/toolchain/Xuantie-900-gcc-linux-5.10.4-glibc-x86_64-V2.6.0/bin/riscv64-unknown-linux-gnu-gcc

all:
    ${gcc} io.c --sysroot=${BD}/host/riscv64-buildroot-linux-gnu/sysroot   -I=${sysroot}/usr/include/libxml2 -lxml2
*/
#endif
```



Special note: sdk does not support multi-process compilation, do not add -j32-like multi-process compilation options.

## 22 What are the supported screens? {#22-支持的屏有哪些}

A: The new screen is transferred, please refer [K230_LCD Adaptation Guide](https://www.kendryte.com/k230/zh/dev/01_software/board/mpp/K230_LCD适配指南.html) We currently support the following screens:

| Brand     | Model          | Screen driver model | Resolution                     | Frame rate                 | Notes |
| -------- | ------------- | -------- | -------------------------- | -------------------- | ---- |
| Michio Kaku   | FPC55MH907C   | HX8399   | 1080x1920                  | 30                   |      |
| Dashen Weiyi | D350T1013V1   | ST7701   | 480x800                    | 60                   |      |
| Dongda Display Control | TC045IVFS-V40 | ST7701   | 480x854                    | 30                   |      |
| Long Xue     | LT9611        |          | 1920x1080 1280x720 640x480 | 30/50/60 30/50/60 60 | HDMI |

Existing driver ports, note the reset, backlight foot tube and i2c used in the driver, which are all defined ink230_sdk/src/big/mpp/include/comm/k_board_config_comm.hIn the document, different boards may have different definitions. They are distinguished by the macro definition of the board.

```
#elif defined(CONFIG_BOARD_K230_CANMV)
// display gpio
#define DISPLAY_LCD_RST_GPIO                            20
#define DISPLAY_LCD_BACKLIGHT_EN                        25
#elif defined(CONFIG_BOARD_K230_CANMV_V2)
// display gpio
#define DISPLAY_LCD_RST_GPIO                            22
#define DISPLAY_LCD_BACKLIGHT_EN                        25
```



Canmv-K230-V1.0 and V2.0 boards have different reset tube feet, please change the tube foot number when you transfer.