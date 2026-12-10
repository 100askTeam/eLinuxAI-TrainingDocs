---
sidebar_position: 2
---

# K230 memory optimization

## 1. Memory analysis {#1内存分析}

Please refer to the documentation

## 2. Memory optimization {#2内存优化}

## 3. little core memory optimization {#3小核内存优化}

### 3.1 Linux module removal {#31-linux模块删除}

You can delete unwanted modules or configuration information, such as the following, according to the ksize.py introduction in the memory usage analysis guide.

- DeleteCONFIG_IKCONFIG/CONFIG_IKCONFIG_PROCIn-kernel .config support, also known as IKCONFIG, allows system administrators to build copies of the configuration used when building the kernel into the kernel itself. This allows checking the kernel configuration while the kernel is running without worrying about whether the kernel source directory has been changed or cleaned after compilation.
- Remove CONFIG_KPROBES
- Deletes CONFIG_ACORN_&#42;, Acorn is an application packaged and deployed framework to simplify the process of running applications on Kubernetes.
- Delete Config_SGI_PARTITION
- Delete CONFIG_ULTRIX_PARTITION
- Remove CONFIG_IPV6
- Remove CONFIG_IP_PNP, which allows the kernel to boot based on information provided by the kernel command line or based on the kernel's own configuration.BOOTP/DHCP/RARPThe IP address and routing table are automatically configured.
- Remove CONFIG_NET_9P, which is one of the Linux kernel configuration options used to enable network file system support for 9P protocols.
- Remove CONFIG_VIRITO_NET, remove virtual network support
- Removing unwanted file system drivers, for example, using flash ubfis can remove support for ext2, ext4, nfs, jfss, 9pfs file systems
- Remove CONFIG_FTRACE Remove FTRACE debugging option
- CONFIG_SCTION_ALIGN_4KB=y, change the kernel segment alignment size to 4KB This option effectively avoids the kernel static size taking up too much memory due to segment alignment
- Remove SWIOTLB, which is used to handle the DMA controller's ability to access insufficient address space, and is not required by K230.arch/riscv/KconfigDelete from `select SWIOTLB if MMU`

In the current Linux code, the following truncated defconfig file can be referred to, with the path to the file: `k230_sdk/src/little/linux/arch/riscv/configs`

```
k230_evb_fastboot_defconfig #Common Quick Start Profiles
k230_evb_doorlock_defconfig #Profiles for door locks, which are memory optimized by default
```



### 3.2 lvgl display memory optimization {#32-lvgl显示内存优化}

This is about how lvgl reduces the use of programs for display memory, e.g. lockpoc, code references `src/little/buildroot-ext/package/door_lock/src/ui/`

POC using ARGB4444 or RGB565 reference door lock `lvgl_port/k230/lv_port_disp.cpp` The following code is used:

```
static int disp_init(void)
{
  if (drm_dev_setup(&drm_dev, DRM_DEV_NAME_DEFAULT))
      return -1;

  drm_get_resolution(&drm_dev, &screen_width, &screen_height);
  input_map_set(0);

  for (int i = DRM_UI_BUF_SRART_IDX; i < DRM_UI_BUF_END_IDX; i++) {
      drm_bufs[i].width = ALIGNED_UP_POWER_OF_TWO(display_width, 3);
      drm_bufs[i].height = ALIGNED_DOWN_POWER_OF_TWO(display_height, 0);
      drm_bufs[i].offset_x = (screen_width - display_width) / 2;
      drm_bufs[i].offset_y = (screen_height - display_height);
      drm_bufs[i].fourcc = DRM_FORMAT_ARGB4444;
      drm_bufs[i].bpp = 16;
      buf_mgt_reader_put(&ui_buf_mgt, (void *)i);
  }
}
```



Reduce the DRM buffer to 2, modify the lock POC `lvgl_port/k230/lv_port_disp.cpp` The following code is used:

```
#define DRM_UI_BUF_COUNT 2
```

## 4. Big core memory optimization {#4大核内存优化}

### 4.1 Memory reuse {#41-内存复用}

The current k230 isomorphic system based sdk, multimedia operations are usually placed on the big core, before the big core application is fully booted, it is possible to load the elf application of the big core via romfs to the mmz address space, this method has the disadvantage that the program can only run once, currently only supports spinor flash booting

Use in the k230_sdk directory `make menuconfig` Command to configure the memory allocation of the sdk, select after entering the command `Memory configuration--->spi nor cfg part configuration` To configure.

Reference to the profile of the POC door lock `k230_sdk/configs/k230_evb_doorlock_defconfig`

```
CONFIG_MEM_MMZ_BASE=0x5c00000
CONFIG_MEM_MMZ_SIZE=0x2000000
CONFIG_MEM_RTAPP_BASE=0x5c00000 #Reuse of mmz address space
CONFIG_MEM_RTAPP_SIZE=0x2000000
```

### 4.2 Multimedia memory optimization {#42-多媒体内存优化}

The number of vb's is reduced to the minimum, while satisfying the needs of the program itself. This is optimized by entering cat / on the msh command line after the program starts running.proc/umap/vbView the vb usage information. The MinFree property of each pool determines the optimum maximum number of vb.

```
-----VB PUB CONFIG--------------------------------------------------------------
MaxPoolCnt
        10
-----VB SUPPLEMENT ATTR---------------------------------------------------------
Config  Size    VbCnt
1       204     21
-----COMMON POOL CONFIG---------------------------------------------------------
PoolConfId        BlkSize           Count   RemapMode
0                 8294400           5       CACHED
1                 8192              3       NONE
2                 4096              5       NOCACHE
-----MODULE COMMON MOD POOL CONFIG of [2]---------------------------------------
PoolConfId        BlkSize           Count   RemapMode
0                 4096              5       CACHED
1                 8192              3       NONE

-------------------------------------------------------------------------------------
PoolId  PhysAddr            VirtAddr            IsComm  Owner  BlkSz     BlkCnt  Free    MinFree
0       0x18001000          0xc00d1000          1       -1     8294400   5       2       2
BLK   VI    VENC  VDEC  VO    USER  AI    AREC  AENC  ADEC  AO    V_VI  V_VO  DMA   DPU
0     0     0     0     0     1     0     0     0     0     0     0     0     0     0
1     0     0     0     0     1     0     0     0     0     0     0     0     0     0
2     0     0     0     0     1     0     0     0     0     0     0     0     0     0
Sum   0     0     0     0     3     0     0     0     0     0     0     0     0     0

-------------------------------------------------------------------------------------
PoolId  PhysAddr            VirtAddr            IsComm  Owner  BlkSz     BlkCnt  Free    MinFree
1       0x1a78f000          0x0                 1       -1     8192      3       3       3

-------------------------------------------------------------------------------------
PoolId  PhysAddr            VirtAddr            IsComm  Owner  BlkSz     BlkCnt  Free    MinFree
2       0x1a796000          0xc2860000          1       -1     4096      5       5       5

-------------------------------------------------------------------------------------
PoolId  PhysAddr            VirtAddr            IsComm  Owner  BlkSz     BlkCnt  Free    MinFree
3       0x1a79c000          0xc2866000          1       2      4096      5       5       5

-------------------------------------------------------------------------------------
PoolId  PhysAddr            VirtAddr            IsComm  Owner  BlkSz     BlkCnt  Free    MinFree
4       0x1a7a2000          0x0                 1       2      8192      3       3       3
```

### 4.3 ISP memory optimization {#43-isp内存占用优化}

To enable MCM's memory dynamic allocation functionality, when using kd_mpi_vicap_set_dev_attr to configure the vicap, it is necessary to set dev_attr.pipe_ctrl.bits.dnr3_enable to 0.

### 4.4 rt-smart system memory optimization {#44-rt-smart系统内存优化}

#### 4.4.1 Heap memory optimization {#441-堆内存优化}

The free command and list_page command on the msh command line can be used to obtain the maximum heap memory and page memory usage for the entire system, and the heap memory and page memory size can be adjusted according to the maximum values obtained. `tools/menuconfig_to_code.sh` In the case of the rt-smart, when compiling the CONFIG option of the lock POC, the heap memory size is set to 4M.

```
  if [ "${CONFIG_BOARD_NAME}" = "k230_evb_doorlock" ]; then RT_HW_HEAP_END_SIZE="0x400000"; fi;
```

#### 4.4.2 page memory optimization {#442-page内存优化}

Based on the size of optimized heap memory, the static occupancy of the rt-smart image itself and the maximum value obtained by the list_page command, the memory size required for the entire rt-smart system is obtained. This size can be entered by entering it in k230_sdk `make menuconfig` To configure

## 5. Memory optimization {#5内存优化效果}

After the above configuration optimization, k230 lock POC program only needs 128M physical memory to run. Door lock POC modules memory usage can be referred to the document `k230_sdk/configs/k230_evb_doorlock_defconfig`

```
CONFIG_MEM_TOTAL_SIZE=0x8000000 #Total memory usage 128M
CONFIG_MEM_QUICK_BOOT_CFG_BASE=0x00000000 #uboot quickboot parameter memory space
CONFIG_MEM_QUICK_BOOT_CFG_SIZE=0x00040000
CONFIG_MEM_SENSOR_CFG_BASE=0x00040000 #sensor configuration parameter memory space
CONFIG_MEM_SENSOR_CFG_SIZE=0x000c0000
CONFIG_MEM_IPCM_BASE=0x00100000 #Inter-core communication memory space
CONFIG_MEM_IPCM_SIZE=0x00100000
CONFIG_MEM_RTT_SYS_BASE=0x0200000 #Big core rt-smart memory space
CONFIG_MEM_RTT_SYS_SIZE=0x02000000
CONFIG_MEM_LINUX_SYS_BASE=0x2200000 #Little Core Linux 1.0.0.1
CONFIG_MEM_LINUX_SYS_SIZE=0x3a00000
CONFIG_MEM_AI_MODEL_BASE=0x7d00000 #Memory space used by AI models
CONFIG_MEM_AI_MODEL_SIZE=0x0200000
CONFIG_MEM_FACE_DATA_BASE=0x7c00000 #Memory space used by facial data
CONFIG_MEM_FACE_DATA_SIZE=0x040000
CONFIG_MEM_SPECKLE_BASE=0x7c40000 #Memory space used by scatter data, only used by OV9286
CONFIG_MEM_SPECKLE_SIZE=0x10000
CONFIG_MEM_MMZ_BASE=0x5c00000 #Multimedia memory space
CONFIG_MEM_MMZ_SIZE=0x2000000
CONFIG_MEM_RTAPP_BASE=0x5c00000 #Memory space occupied by rt-smart applications in romfs
CONFIG_MEM_RTAPP_SIZE=0x2000000
```