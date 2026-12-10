---
sidebar_position: 23
---

# K230 SDK storage guide

## 1. Overview {#1-概述}

### 1.1 Purpose of preparation {#11-编写目的}

Introduction to K230 EMMC partitioning, &#60;0xE2&#62;&#60;0xBD&#62;&#60;0x82&#62;part system and other storage related information.



### 1.2 Scope of application {#12-适用范围}

K230 SDK V1.6 and later.



## 2. Zone management {#2分区管理}

### 2.1 Partitioning files {#21-分区文件}

In the Ganan platform, through `genimage-sdcard.cfg` The size of the file configuration partition, which is located in the following path:

```
k230_sdk/board/common/gen_image_cfg/genimage-sdcard.cfg
```



### 2.2 Common partitions and uses {#22-常见分区和用途}

| Partition name | Use              | Size             |
| ------ | ----------------- | ---------------- |
| vfat   | Shared File Partitioning      | Set up according to your needs     |
| rtt    | RT-Smart Partition      | Use the default size |
| linux  | Linux Partition         | Use the default size |
| rootfs | linux root file system mirror | Use the default size |



### 2.3 Adjust shared file partitioning {#23-调整共享文件分区}

The size of the shared file is specified by the size in app.vfat.

```
image app.vfat {
        vfat {
                files = {
                        "big-core/app",
                }
        }
        # empty =true
        size = 256M
}
```

If you want to set the size of the shared file partition to 1024M, you can set size to 1024M, as shown below:

```
image app.vfat {
        vfat {
                files = {
                        "big-core/app",
                }
        }
        # empty =true
        size = 1024M
}
```

Similarly, if you want the shared file partition to be 7GB, you can set size to 7168M.

> Note: Since the image of K230 is FAT formatted, it will grow with the size setting, so if you set the size to 7GB, the image generated will also be 7GB, so please set the image size according to your actual needs!

