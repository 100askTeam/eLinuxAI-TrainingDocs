---
sidebar_position: 4
---

# K230 boot optimization

## 1.k230 boot sequence {#1k230启动顺序}

k230 The overall start-up process is shown in the chart below.

![k230 whole start flowchart](../../../../../../../docs/CanaanK230/part2/part2/${images}/boot.png)

## 2. Startup time measurement {#2启动时间测量}

### 2.1 Software measurement {#21-软件测量}

The k230 CPU core is a RISCV, and users can get the current time using the following code in any software with a little core.

```
uint64_t perf_get_smodecycles(void)
{
    uint64_t cnt;
    __asm__ __volatile__(
        "rdcycle %0" : "=r"(cnt)
    );
    return cnt;
}
```

The value obtained is the number of clock cycles that the current CPU is running, divided by the CPU frequency, which is the time of the current run. k230_sdk defaults to a clock frequency of 1.6GHz for the big core and 800MHz for the little core.

### 2.2 Hardware measurements {#22-硬件测量}

The edge changes of the GPIO are added at the point where they need to be measured, and more accurate timing is obtained by logic analyzer or oscilloscope. The power signal of the development board can be detected through the 14 pins of the K230_EVB_LPDDR3_UNSIP board J1 (short-circuiting 15, 16 pins with jumper caps is required). ![Logic Analyzer Statistics Startup Time](../../../../../../../docs/CanaanK230/part2/part2/${images}/boot_time_edge.jpg)

### 2.3 External observation {#23-外部观测}

Video recording the entire system start-up process, the board power light is lit to indicate the system power, VO display VI image represents video pipeline completed and can be displayed. The appearance of the box box face shows completed facial recognition. ![Clip software analysis start time](../../../../../../../docs/CanaanK230/part2/part2/${images}/boot_time_video.jpg)

## 3. System Trimming {#3系统裁剪}

The first step after booting the bootrom is to load the image of the big little core, so the first step in optimizing the boot time is to cut the big little core image.

### 3.1 Little core cutting {#31-小核裁剪}

#### 3.1.1 Linux mirroring {#311-linux镜像裁剪}

Refer to the Linux module deletion section in the documentation .

#### 3.1.2 Rootfs Trimming {#312-rootfs裁剪}

Remove programs or libraries that will not be used in rootfs, for the door lock POC project mainly includes the following, trimming process reference document `k230_sdk/board/k230_evb_doorlock/gen_image_script/gen_doorlock_image.sh`

```
rm -rf usr/bin/fio;
rm -rf usr/bin/lvgl_demo_widgets;
rm -rf usr/bin/ssh*
rm -rf usr/bin/sftp
rm -rf usr/bin/lat*
rm -rf usr/bin/hostapd_cli
rm -rf usr/bin/*test*
rm -rf usr/bin/k230_timer_demo
rm -rf usr/bin/gpio_keys_demo
rm -rf lib/modules/5.10.4+/kernel/drivers/gpu/
rm -rf lib/tuning-server;
rm -rf usr/bin/stress-ng  bin/bash usr/sbin/sshd usr/bin/trace-cmd usr/bin/lvgl_demo_widgets;
```

#### 3.1.3 File system selection {#313-文件系统选型}

The current file system supported by nor flash is ubifs and jffs2, the doorlock POC uses the image of ubifs by default. They are both compressed file systems, ubifs read-write performance is better than jffs2. Note that when using ubifs file system, before the system power off, little core needs to enter the halt command first, then power off otherwise it may cause damage to the file system

### 3.2 Big Core Haircuts {#32大核裁剪}

#### 3.2.1 Big core application trimming {#321-大核应用程序裁剪}

Strip removes symbolic and debugging information from the application and library, significantly reducing space occupancy. The POC lock will be compiled when you `k230_sdk/board/k230_evb_doorlock/gen_image_script/gen_doorlock_image.sh` Trim big core applications.

```
/opt/toolchain/riscv64-linux-musleabi_for_x86_64-pc-linux-gnu/bin/riscv64-unknown-linux-musl-strip fastboot_app.elf;
```

### 3.3 Trimming effects {#33-裁剪效果}

The POC project for the door locks uses the image by default, which is cropped and has the following sizes:

- little core rootfs.ubifs 11M
- little core system image linux_system.bin(opensbi + image + dtb) 3.8M
- big core system image compressed rtt_system.bin(opensbi + rtthread.bin) 1.2M
- big core application fastboot_app.elf 11M
- Big core AI model mbface.kmodel + retinaface.kmodel 1.9M

## 4.Uboot boot optimization {#4uboot启动优化}

k230_sdk for uboot code, integrated quickstart configuration, uboot itself runs in two sections SPL+UBOOT, when enable quickstart SPL is responsible for loading the next little core image and run, when no quickstart, SPL loads the second half of UBOOT code run. Code location `little/uboot/board/canaan/common/k230_spl.c`

```
int spl_board_init_f(void)
{
    int ret = 0;
    device_disable();
    g_bootmod = sysctl_boot_get_boot_mode();
    ddr_init_training();
    memset(__bss_start, 0, (ulong)&__bss_end - (ulong)__bss_start);
    if(quick_boot()){//默认快起
        //record_boot_time_info("ls");
        ret += k230_img_load_boot_sys(BOOT_SYS_AUTO);
    }
    ret = k230_img_load_boot_sys(BOOT_SYS_UBOOT);
    if(ret )
        printf("uboot boot failed\n");

    return ret;
}
```

The returned results of quick_boot are affected by the uboot environment variable quick_boot, which can be configured manually by the user via the setnv command under uboot or in k230_sdk. `make menuconfig-->board configuration` Configure quick_boot.

## 5. Linux boot optimization {#5linux启动优化}

### 5.1 Removing kernel boot printing {#51-删除内核启动打印}

In the default environment variable configuration of uboot, set fw_devlink in the flash bootargs to off and the source file location to `src/little/uboot/board/canaan/common/k230_img.c` The Linux console no longer prints the boot log when Linux starts, and after entering the Linux command line, the kernel boot log can be viewed by using dmesg.

```
char *board_fdt_chosen_bootargs(void){
    char *bootargs = env_get("bootargs");
    if(NULL == bootargs) {
        if(g_bootmod == SYSCTL_BOOT_SDIO0)
            bootargs = "root=/dev/mmcblk0p3 loglevel=8 rw rootdelay=4 rootfstype=ext4 console=ttyS0,115200 crashkernel=256M-:128M earlycon=sbi";
        else if(g_bootmod == SYSCTL_BOOT_SDIO1)
            bootargs = "root=/dev/mmcblk1p3 loglevel=8 rw rootdelay=4 rootfstype=ext4 console=ttyS0,115200 crashkernel=256M-:128M earlycon=sbi";
        else  if(g_bootmod == SYSCTL_BOOT_NORFLASH)
            //bootargs = "root=/dev/mtdblock9 rw rootwait rootfstype=jffs2 console=ttyS0,115200 earlycon=sbi";
            //bootargs = "ubi.mtd=9 rootfstype=ubifs rw root=ubi0_0 console=ttyS0,115200 earlycon=sbi";
            bootargs = "ubi.mtd=9 rootfstype=ubifs rw root=ubi0_0 console=ttyS0,115200 earlycon=sbi fw_devlink=off quiet";
    }
    //printf("%s\n",bootargs);
    return bootargs;
```

### 5.2 Modulating time-consuming drivers {#52-将耗时的驱动编为模块}

The POC requires a USB drive to connect to the network and a MMC drive to import face data. These two driver probes are time consuming and trigger the probe process for external drives, so you need to compile these drivers into modules that will be loaded automatically by the kernel using the modprobe mechanism. `k230_sdk/src/little/linux/arch/riscv/configs/k230_evb_doorlock_defconfig`

```
CONFIG_MMC=m
# CONFIG_MMC_TEST is not set
CONFIG_MMC_SDHCI=m
CONFIG_MMC_SDHCI_PLTFM=m
CONFIG_MMC_SDHCI_OF_KENDRYTE=m
CONFIG_USB=y
CONFIG_USB_ANNOUNCE_NEW_DEVICES=y
CONFIG_USB_STORAGE=y
CONFIG_USB_DWC2=m
CONFIG_USB_TEST=m
CONFIG_USB_GADGET=m
CONFIG_USB_SNP_UDC_PLAT=m
CONFIG_USB_CONFIGFS=m
CONFIG_USB_CONFIGFS_MASS_STORAGE=y
CONFIG_USB_CONFIGFS_F_LB_SS=y
CONFIG_USB_CONFIGFS_F_UVC=y
```

### 5.3 Application startup optimization {#53-应用程序启动优化}

Advance the runtime of applications by modifying / in the root file systemetc/inittabThe first process to get it working is the process that we need to start first. `k230_sdk/board/k230_evb_doorlock/inittab` In the document, the first process that the system starts is `sysinit:nice -n -20 /app/door_lock/ui/ui &` The init file replaces the original / in rootfs when the lock image is compiled.etc/inittabFile. The ui program is the little core application of the door lock POC

## 6. Big core boot optimization {#6大核启动优化}

### 6.1 rt-smart boot {#61-rt-smart启动}

Modify the rt-smart kernel source code to run an init.sh script before the shell thread is built, defining the big core programs to be run in the script. `big/rt-smart/kernel/rt-thread/components/finsh/shell.c`

```
if(shell_thread_first_run) {
    shell_thread_first_run = 0;
    msh_exec("/bin/init.sh", 13);
    continue;
}
```

### 6.2 Application optimization {#62-应用程序优化}

For example: `k230_sdk/src/reference/business_poc/doorlock/big/`

Applications can initialize devices in parallel through multithreading. For example, inter-kernel communication and initialization of vo can be done separately in different threads.

```
    pthread_create(&ipc_message_handle, NULL, ipc_msg_server, NULL);
    pthread_create(&exit_thread_handle, NULL, exit_app, NULL);
    pthread_create(&vo_thread_handle, NULL, sample_vo_thread, NULL);
```

## 7. Other optimization {#7其他优化}

- The k230 has a built-in hardware decompression unit, the flash image compiled by the SDK is a compressed image, uboot uses the hardware decompression unit to decompress the subsequent little core image, and the loading speed has been improved.

## 8. Optimize the effect {#8优化效果}

Startup time statistics for the door lock POC, measured on June 9, may differ from the current latest sdk version![Door lock POC start time](../../../../../../../docs/CanaanK230/part2/part2/${images}/door_lock_boot_time.png)